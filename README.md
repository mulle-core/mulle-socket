# mulle-socket

#### 🧦 TCP that reads the same on both sides of the fence

Sockets without the platform leaking into your program: no `WSAStartup`, no
`SOCKET`-versus-descriptor fork in the caller, no `SIGPIPE` landing on the
process, no `WSAEINTR`-versus-`EINTR` in an error test, and no `setsockopt`
whose meaning changes from one platform to the other.

mulle-socket exists for the same reason mulle-spawn does — the platform
difference is real and it is not the caller's job to know it — and for one more:
what a socket *is* differs. On POSIX a socket is a descriptor and `read()` works
on it. On Windows it is a `SOCKET`, which is a handle, and `_read()` on one
fails. That is why the handle here is a `mulle_socket_t` and not an `int`, and
why the difference is settled once, in this library, instead of at every call
site.

| | POSIX | Windows |
|---|---|---|
| the handle | `int`, a descriptor | `SOCKET`, a handle |
| startup | nothing | `WSAStartup`, once, idempotent |
| I/O | `read`/`write`, plus `send` for the flag | `recv`/`send` only |
| errors | `errno` | `WSAGetLastError`, translated to `errno` names |
| `SIGPIPE` | `MSG_NOSIGNAL` (Linux) or `SO_NOSIGPIPE` (macOS/BSD) | the concept does not exist |
| `SOCKET` on a closed peer | `EPIPE` | `WSAESHUTDOWN`, reported as `EPIPE` |
| `SO_REUSEADDR` | set: lets a server rebind a port in `TIME_WAIT` | deliberately not set: there it means "let anyone bind this port" |
| unix domain sockets | offered | not offered (see below) |


| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/mulle-core/mulle-socket.svg) ![standard: C11](pix/c11.svg) ![apis: posix/windows](pix/apis-posix-windows.svg) ![memory: stack](pix/memory-stack.svg) ![threads: threadsafe](pix/thread-threadsafe.svg) [![Build Status](https://github.com/mulle-core/mulle-socket/workflows/CI/badge.svg)](//github.com/mulle-core/mulle-socket/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for mulle-socket](https://deepwiki.com/mulle-core/mulle-socket)


## API Guide

### A server and a client

```c
#include <mulle-socket/mulle-socket.h>

unsigned int     port;
mulle_socket_t   listener;
mulle_socket_t   connection;

/* 0 for the port asks the platform for one, and reports back which */
listener = mulle_socket_listen( "127.0.0.1", 0, &port);
if( listener == MULLE_SOCKET_INVALID)
   return( -1);

/* the next client, with TCP_NODELAY already set on it */
connection = mulle_socket_accept( listener);
if( connection == MULLE_SOCKET_INVALID)
   return( -1);

if( mulle_socket_write_all( connection, "+PONG\r\n", 7))
   return( -1);

mulle_socket_close( connection);
mulle_socket_close( listener);
```

```c
mulle_socket_t   client;

client = mulle_socket_connect( "127.0.0.1", port);
if( client == MULLE_SOCKET_INVALID)
{
   fprintf( stderr, "cannot connect: %s\n", strerror( mulle_socket_error()));
   return( -1);
}
```

Everything is blocking. `mulle_socket_find_free_port()` is the racy helper for
"a port for a server I am about to start": it binds port 0, reads back what it
got, and closes again, so the port is free when it returns rather than reserved.

### The three promises

1. **`SIGPIPE` never reaches your process.** `MSG_NOSIGNAL` on Linux,
   `SO_NOSIGPIPE` on the BSDs and macOS, and neither on Windows because there is
   nothing to suppress. A write to a peer that has gone gives `-1` and `EPIPE`
   on all three. A platform with neither flag fails to *build* rather than
   killing your process at the worst moment.

2. **`EINTR` is retried inside.** Every call that can be interrupted retries
   it, so callers never write that loop. Nothing else is retried: `accept` on a
   closed listener, a refused `connect` and a reset connection are all reported,
   with `mulle_socket_error()` for the reason.

3. **`mulle_socket_error()` is an `errno` value on every platform.** Winsock's
   codes that have a POSIX twin are translated (`WSAEWOULDBLOCK` to `EAGAIN`,
   `WSAECONNREFUSED` to `ECONNREFUSED`, `WSAESHUTDOWN` to `EPIPE`, and so on);
   the rest arrive as `EIO`, which is the honest answer for "it failed in a way
   this API has no name for". `strerror()` on the result is meaningful.

### Timeouts, and where they stop

`mulle_socket_set_read_timeout()` and `mulle_socket_set_write_timeout()` bound a
blocking read or write, in seconds, and an expiry arrives as `ETIMEDOUT`
on every platform — POSIX says `EAGAIN` for one and Winsock says `WSAETIMEDOUT`
for the other, and a caller should not have to know which. `0` means wait
forever, which is also the default.

Two boundaries are the caller's, and both are measured rather than assumed:

- **`accept` is bounded on Linux only.** Linux's kernel applies the receive
timeout to `accept`; BSD, macOS and Winsock do not, so an accept on an idle
listener there waits however small the timeout is. A caller who needs one wants
`select()`. The library does not wrap that, because wrapping it would change
what `accept` means on two platforms without the socket option that is supposed
to mean it.
- **`connect` is bounded nowhere.** No socket option expresses it; bounding a
connect means a non-blocking connect plus a readiness wait, and a half-open
socket to clean up when it expires.

`probe/timeout-probe.c` is what established all of this by hanging on exactly
the platforms that ignore the option, and it is kept — with its answers written
down in `probe/README.md` — for the next person who wonders whether the header
is right. There is still no
non-blocking mode: a call without a timeout can block indefinitely, and a caller
who needs a deadline for one of the two unbounded calls uses the platform's own
readiness wait on a `mulle_socket_t` — which is exactly what that call is for.
- **No peer address from `accept`.** Nothing in the tree needed one, and
  inventing a `getpeername` wrapper means deciding what to report when the peer
  has already vanished.
- **No unix domain sockets on Windows.** Windows has had `AF_UNIX` since 10
  1803, but whether `<afunix.h>` and `struct sockaddr_un` are there depends on
  the SDK in a way this library cannot paper over, and nothing here needed one.
  They are offered on POSIX, where `MULLE_SOCKET_HAVE_UNIX` is defined.
- **No `SO_REUSEADDR` on Windows**, on purpose and not as an omission — see the
  table above and `mulle_socket_set_reuseaddr()`, which is a no-op there that
  returns success so the call needs no platform guard.

### Where the callers live

`mulle-core-demo`'s miniredis is the first customer: its listener and accept
loop, its client `connect`, its port picking and its unix socket connect all go
through this library, which is what let its TCP transport and its four TCP
fixtures run on Windows. The `TCP_NODELAY` measurement that justifies setting it
on `accept` and `connect` — 16 pipelined 4 KB requests answering their last reply
in 34 ms instead of 0.15 ms — is recorded in `mulle-socket.h`, next to the calls
that set it.

### Verification

`test/10-api/socket.c` exercises this whole header in one process — a listener, a
client that connects to it, a 4 KB binary round trip, `shutdown` and the `EPIPE`
that follows, a refused connection, a rebind of the same port, `close` on
`MULLE_SOCKET_INVALID`, and the three timeouts — and `mulle-sde test run` is what
runs it. Its record is per platform: `socket.stdout` for Linux, and
`socket.stdout.darwin` and `socket.stdout.windows` where the differences below
are not cosmetic. Anything that varies run to run (ports, elapsed times) is
behind `--verbose` instead, so the records hold:

| | Linux | macOS | Windows (wine) |
|---|---|---|---|
| `test/10-api/socket.c` | **44 ok** | **41 ok** | **41 ok** |
| refused connection reads as | `ECONNREFUSED` (111) | `ECONNREFUSED` (61) | `ECONNREFUSED` (107, translated) |
| write after shutdown reads as | `EPIPE` (32) | `EPIPE` (32) | `EPIPE` (32, translated from `WSAESHUTDOWN`) |
| rebind after a connection, with no `SO_REUSEADDR` | works (it was set) | works (it was set) | works (it was not needed) |
| a 0.25 s read timeout | `ETIMEDOUT` @0.25s | `ETIMEDOUT` @0.25s | `ETIMEDOUT` @0.25s |
| a 0.25 s write timeout | `ETIMEDOUT` @0.77s | `ETIMEDOUT` @0.50s | `ETIMEDOUT` @0.25s |
| a 0.3 s accept timeout | `ETIMEDOUT` @0.30s | *not bounded by the option* | *not bounded by the option* |

The platform with the higher check count is the one where `accept` is bounded;
the other two say so in a line instead of asserting it. The write timeout differs
in wall-clock the other way round, and for a reason worth keeping: an expiring
POSIX send returns the bytes it did move, so `write_all` earns several timeouts'
worth of progress before it gives up, while Windows fails the send outright. On
macOS one megabyte made it through, on Linux two, on Windows none — the check
asserts the error and the bound, never the byte count.

The rebind check is the one that says the `SO_REUSEADDR` asymmetry is right: it
passes on all three, with the option set where it means "rebind" and not set
where it means "hijack".


## Documentation & Guides

* [API Summary](asset/dox/api/toc)




### You are here

![Overview](overview.dot.svg)





## Add

mulle-socket is a component of the [mulle-core](//github.com/mulle-core/mulle-core) library. So in your code include the mulle-core umbrella header:

``` c
#include <mulle-core/mulle-core.h>
```

### Add mulle-core to a cmake project

Add mulle-core to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

set( MULLE__CORE_TAG "master" CACHE STRING "branch or tag to fetch mulle-core from")

FetchContent_Declare( MULLE__CORE
   GIT_REPOSITORY https://github.com/mulle-core/mulle-core.git
   GIT_TAG        "${MULLE__CORE_TAG}")
FetchContent_MakeAvailable( MULLE__CORE)

target_link_libraries( ${PROJECT_NAME} PRIVATE mulle-core)
```


### Add mulle-core to a mulle-sde project

``` sh
mulle-sde add github:mulle-core/mulle-core
```

### Embed mulle-socket with clib

``` sh
clib install --out src mulle-core/mulle-socket
```

Append `src` to your include path (e.g. add `-isystem src`  to your `CFLAGS`)
and compile all the sources that were downloaded.

## Install

Use [mulle-sde](https://mulle-sde.github.io/) to build and install mulle-socket and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/mulle-core/mulle-socket/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [mulle-c11](https://github.com/mulle-c/mulle-c11)             | 🔀 Cross-platform C compiler glue (and some cpp conveniences)

Download the latest [tar](https://github.com/mulle-core/mulle-socket/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/mulle-core/mulle-socket/archive/refs/tags/latest.zip) archive and unpack it.

Install **mulle-socket** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



