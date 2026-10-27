# Backend

Crypton's native backend is implemented in [`backend.cpp`](https://github.com/Daniel523-dev/Crypton/blob/main/backend.cpp) and compiled into a Python extension named `backend`. The extension provides the low-level TCP transport used by `network.py` on both the client and server.

The backend is responsible for socket I/O, frame boundaries, message queues, exchange-ID routing, callback scheduling, connection lifecycle, backpressure, and resource limits. The Python networking layer is responsible for Crypton's application-level handshake, authentication decisions, session-key setup, and encrypted message contents.

**Source code:** [backend.cpp](https://github.com/Daniel523-dev/Crypton/blob/main/backend.cpp)  
**Existing documentation:** [backend-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/backend-README.md)  
**Related pages:** [[Home]] · [[Network]] · [[Authentication]] · [[Application layer]] · [[Module portability]]

## 1. Responsibilities

The backend handles the transport mechanics that `network.py` would otherwise need to implement itself:

- Creates and manages native TCP sockets on Windows and Linux.
- Resolves addresses, connects clients, binds/listens on the server, and accepts incoming connections.
- Uses non-blocking sockets and polling so a slow connection does not require a blocking read or write on the main I/O loop.
- Tunes socket options, including requested 64 KiB send and receive buffers and `TCP_NODELAY`; enables `SO_KEEPALIVE` on non-Windows builds.
- Sends an initial framing greeting and wraps payloads in a length-delimited frame with start/end markers.
- Handles partial TCP reads and writes, combines fragmented input, and parses multiple frames from one read buffer.
- Separates unauthenticated handshake messages from authenticated exchanges.
- Queues outbound and inbound messages and lets Python wait for a message matching a specific exchange ID.
- Generates and tracks exchange IDs (EIDs), expires inactive IDs, and limits the number of active IDs per connection.
- Dispatches handshake and exchange callbacks to worker pools rather than running all callback work directly on the socket I/O loop.
- Applies explicit and automatic receive-side backpressure.
- Enforces limits on payload sizes, connection counts, queues, worker pools, buffered memory, connection setup time, and unauthenticated connection lifetime.
- Wakes waiting threads when messages arrive or a connection closes, and clears queued data and buffers during shutdown.

## 2. What the backend does not handle

`backend.cpp` is a transport implementation, not the full Crypton network protocol.

It does **not** decide whether a password, TOTP code, client identity, or signature is valid. It does not derive Crypton's session keys or encrypt/decrypt application messages. It carries opaque byte payloads, tracks whether Python has marked a connection as authenticated, and applies the appropriate framing and API restrictions for that state.

Those protocol responsibilities live in [`network.py`](https://github.com/Daniel523-dev/Crypton/blob/main/network.py), which uses the cryptographic functions from [`Encryption.py`](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption.py). The backend's framing markers and exchange IDs are not substitutes for cryptographic authentication or encryption.

The current implementation uses native TCP sockets. It is not the ZeroMQ backend mentioned by older documentation.

## 3. TCP connection handling

### Server side

`backend.Server` resolves the configured listening address, creates a TCP listener, enables address reuse where supported, and starts an I/O thread. The listener is non-blocking. Incoming sockets are accepted in batches and configured before being added to the connection collection.

Each new server-side connection receives a temporary connection ID (`temp_cid`) before application authentication. The Python handshake worker uses that temporary ID to exchange handshake payloads. After Python completes authentication, it calls `auth_finished()` to associate the connection with its normal client ID (`cid`).

### Client side

`backend.Client` resolves the server address and attempts a non-blocking TCP connection. Connection establishment has a five-second deadline. Once connected, the client waits up to five seconds to receive the server's initial 16-byte framing greeting.

### Platform handling

The implementation contains platform-specific socket code:

- **Windows:** Winsock initialization, Windows socket handles, `ioctlsocket`, and `WSAPoll`.
- **Linux/POSIX:** file-descriptor sockets, `fcntl`, `poll`, and platform random-number APIs.

The common connection, framing, queue, and callback logic is implemented in C++ and exposed to Python through `pybind11`.

## 4. Frame format and stream parsing

TCP is a byte stream: a single read is not guaranteed to contain one complete message. The backend therefore frames payloads explicitly and buffers incoming bytes until a complete frame is available.

At server initialization, the backend creates two different random eight-byte markers, `MAGIC1` and `MAGIC2`. The server sends the two markers to the client as a 16-byte greeting. The markers are also used to identify the start and end of frames. They are framing values, not secret keys.

The current frame layouts are:

- **Unauthenticated handshake frame:** `MAGIC1`, a two-byte big-endian payload length, the payload, and `MAGIC2`.
- **Authenticated-format frame:** `MAGIC1`, a four-byte big-endian payload length, a one-byte flag, an eight-byte EID, the payload, and `MAGIC2`.

The backend checks the authenticated-format flag for the expected character values and validates the trailing marker. If it encounters malformed framing, it attempts to resynchronize at a subsequent `MAGIC1` marker rather than treating every arbitrary read boundary as a message boundary.

The frame format distinguishes the pre-authentication transport from normal exchanges. It does not encrypt the payload or prove that the sender is trusted; those protections belong to the Python protocol layer.

### Bounded parsing and I/O work

The implementation deliberately caps work in each I/O-loop iteration so one busy connection cannot consume unlimited work in a single turn.

| Limit | Value | What it controls |
|---|---:|---|
| Read budget per connection per I/O turn | 64 KiB | Maximum bytes read during one read-ready pass |
| Write budget per connection per I/O turn | 64 KiB | Maximum bytes written during one write-ready pass |
| Accepted connections per accept pass | 32 | Bounds accept-loop work |
| Frames parsed per buffered parse call | 32 | Bounds frame parsing in one call |
| Parsing steps per buffered parse call | 128 | Bounds scanning/resynchronization work in one call |
| Maximum per-connection input buffer | 33 MiB | Bounds buffered input before parsing can continue |
| Polling interval | 20 ms | Poll timeout used by the I/O loops |

The backend keeps track of a partially written frame and continues sending it on later write-ready passes. It does not assume that one call to `send()` writes the complete frame.

## 5. Exchange IDs (EIDs)

An exchange ID, or EID, associates a request with its matching response. EIDs let the Python layer wait for a particular exchange even when other messages are in flight on the same TCP connection.

### EID format and generation

- An EID is exactly **eight bytes**. The backend rejects EIDs of any other length.
- `send(data, cid, eid=None)` on the server and `send(data, eid=None)` on the client accept an optional EID.
- If the caller omits the EID, the backend generates a random eight-byte value and returns it to Python.
- If the caller supplies an existing EID, the backend refreshes that EID's activity time.
- Authenticated `recv()` calls require an EID and return the payload for that EID, or `None` if the wait times out without a matching message.
- Handshake messages do not use EIDs. They use the temporary connection ID and the separate `send_handshake()` / `recv_handshake()` methods.

### EID tracking and limits

The backend maintains an activity timestamp for each active EID on a connection.

| EID safeguard | Value | Behavior |
|---|---:|---|
| EID size | 8 bytes | Required length for authenticated exchange IDs |
| Active EIDs per connection | 2,048 | Bounds the per-connection EID-tracking table |
| Inactivity lifetime | 60 seconds | An EID expires after a minute without activity |
| Cleanup interval | 1 second | Periodically removes expired EIDs and queued messages associated with them |
| Random generation attempts | Up to 16 | Maximum attempts when generating a fresh unique EID before reporting failure |

A newly observed authenticated EID can trigger the `on_exchange` callback. A repeated EID is treated as an existing exchange ID and refreshes its activity timestamp; it does not count as a new EID for callback scheduling.

If an outbound request would exceed the active-EID limit, `send()` raises a value error. If an incoming message introduces a fresh EID while the connection is already at the active-EID limit, the receive path closes that connection. These are separate from the message queue limit.

**EIDs are correlation identifiers, not authentication tokens.** They do not encrypt data, identify a trusted user, or replace Crypton's authentication protocol.

## 6. Queues and queue limits

Each connection has an outbound queue (`sendq`) and an inbound receive queue (`recvq`). The exported constant `backend.QUEUE_LIMIT` is `8`.

| Queue or buffer | Limit | Behavior when full |
|---|---:|---|
| Outbound message queue per connection | 8 pending messages | `send()` raises a value error instead of adding another message |
| Inbound receive queue per connection | 8 queued messages | The backend pauses reading/parsing more frames until queue capacity becomes available |
| Server handshake callback queue | Derived from worker count, between 32 and 1,024 pending tasks | A submission can be refused when the pending-task queue is full |
| Exchange callback queue | Derived from worker count, between 32 and 1,024 pending tasks | A submission can be refused when the pending-task queue is full |

`QUEUE_LIMIT` is a **message-count limit per connection**, not an eight-byte or eight-kilobyte limit. It applies separately to the pending send queue and receive queue. A frame currently being written has its own wire buffer, so it is not the same thing as an item waiting in `sendq`.

When a Python consumer reads a queued message, the receive queue has room again and the I/O loop can resume parsing buffered frames and reading from the socket.

### Callback worker pools

`backend.Server` has separate worker pools for `handshake_worker` and `on_exchange`. `backend.Client` has an exchange callback pool. The default worker concurrency is four for each configured pool.

- A worker pool accepts a concurrency value from 1 to 64 workers.
- The pending-task queue limit is computed from the worker count: `max(32, min(1024, workers * 64))`.
- With the default four workers, the pending callback queue limit is 256 tasks.
- Python callbacks are invoked with the Python GIL acquired. The native I/O code releases the GIL while waiting on blocking condition-variable operations exposed to Python.
- Callback exceptions are logged, with repeated error messages rate-limited.

**Operational nuance:** the queue's submit operation can return `false` when its pending-task limit is reached. The current callback-dispatch call sites do not turn that return value into a retry or a persistent backlog. Do not treat callback scheduling as an unlimited or durable job queue.

## 7. Backpressure

Backpressure prevents a connection from continuously reading data when the application or its receive queues cannot keep up.

The backend has two receive-side protections:

1. **Automatic queue backpressure:** When `recvq` reaches its eight-message limit, the backend stops scheduling socket reads and stops parsing additional buffered frames into the queue. Once messages are consumed and capacity is available, processing can continue.
2. **Explicit backpressure:** Python can pause or resume incoming reads through `set_backpressure()`.

The API differs slightly between server and client:

- Server: `server.set_backpressure(cid, True)` pauses reads for one authenticated client connection; pass `False` to resume.
- Client: `client.set_backpressure(True)` pauses reads on the client connection; pass `False` to resume.

The flag disables receive readiness and makes the read handler return without consuming more socket input. It does **not** disable writes, empty the queues, or itself impose a limit on Python's application-level work. The operating system and TCP flow control can eventually slow the remote sender as unread data accumulates, but that is not an instantaneous application-level throttle.

Explicit backpressure is useful when the application needs to pause inbound delivery temporarily—for example, while a downstream handler catches up. Queue capacity remains enforced even if the explicit flag is disabled.

## 8. Memory accounting and resource safeguards

The backend accounts for memory used by message queues and transport buffers. It uses per-connection quotas plus a broader quota to stop buffered data from growing without bound.

| Resource safeguard | Value in `backend.cpp` | Scope |
|---|---:|---|
| Server-wide buffered-memory quota | 512 MiB | Shared by the server's connections and their accounted buffers |
| Per-connection buffered-memory quota | 128 MiB | Applies to each server-side connection |
| Client buffered-memory quota | 128 MiB | The client has one connection, with a matching per-connection quota |
| Per-connection input buffer maximum | 33 MiB | Limits unparsed incoming bytes |
| Maximum active connections | 200 | Server-wide connection count |
| Maximum unauthenticated connections | 128 | Server-wide count before authentication completes |
| Maximum active connections from one peer address | 64 | Per-peer active connection limit |
| New connections per peer per minute | 120 | Rate limit on accepted connections from a peer address |
| Peer rate-limit buckets | 4,096 | Bounds tracking structures for peer connection rates |

The backend reserves memory against quotas for input buffers, queued messages, and frames being written. If an outbound message cannot be enqueued because the memory budget is exhausted, the operation raises an error. Some receive-side memory-budget failures cause a frame to be discarded rather than delivered. Fatal allocation or I/O failures can close a connection.

These are implementation safeguards, not a promise of a fixed throughput or supported client count. Actual behavior also depends on payload sizes, operating-system socket limits, CPU, network conditions, and how quickly Python consumes messages.

## 9. Connection and timeout protections

| Protection | Value | Purpose |
|---|---:|---|
| TCP connection attempt timeout | 5 seconds | Bounds how long a client tries to establish the socket connection |
| Framing greeting timeout | 5 seconds | Bounds how long the client waits for the server's 16-byte framing greeting |
| Unauthenticated connection lifetime | 30 seconds | Closes connections that do not complete the application handshake in time |
| I/O polling interval | 20 milliseconds | Keeps the I/O loop responsive to socket and shutdown changes |
| EID cleanup interval | 1 second | Periodically removes expired exchange state |
| EID inactivity expiry | 60 seconds | Cleans stale exchange identifiers and associated queued messages |

`recv()` and `recv_handshake()` accept an optional timeout. `None` means wait without a timeout; a numeric timeout must be finite and between zero and 365 days. A timed-out receive returns `None` rather than treating the timeout itself as a socket error.

When a connection closes, waiting receive calls are notified. The backend clears connection queues, EID tracking, and transport buffers during connection cleanup.

## 10. Authentication state and connection IDs

The backend distinguishes between a temporary connection ID and the normal client ID.

- **`temp_cid`:** A random eight-byte identifier used before the Python handshake completes.
- **`cid`:** The ID assigned by Python when the server calls `auth_finished(temp_cid, new_cid, confirmation_payload=None)`.
- **Client authentication state:** The client calls `auth_finished()` after its Python-side handshake succeeds.

On the server, `auth_finished()` requires a non-empty client ID no longer than 256 bytes and rejects IDs already in use. It optionally queues a final unauthenticated confirmation payload, associates the connection with the new ID, switches the backend's connection state to authenticated, and removes the temporary ID mapping.

These methods change the transport's state; they do not themselves verify passwords, TOTP codes, identity keys, or session-key proofs. Python must only call them after completing the actual protocol checks.

The backend also assigns an internal connection-generation ID. Callback tasks check that the connection still exists and still has the expected generation before dispatching, which helps prevent queued work from being applied to a replaced or closed connection.

## 11. Python API

The extension exposes `backend.Server` and `backend.Client`.

### `backend.Server`

Constructor:

```python
backend.Server(
    host,
    port,
    handshake_worker=None,
    on_exchange=None,
    simult_handshakes=4,
    simult_exchanges=4,
)
```

| Member | Purpose |
|---|---|
| `start()` / `stop()` | Start or stop the listener and server I/O loop |
| `send(data, cid, eid=None)` | Queue an authenticated payload for a client and return the exchange ID |
| `recv(cid, eid, timeout=None)` | Wait for the matching authenticated exchange payload |
| `send_handshake(temp_cid, data)` | Queue a pre-authentication payload |
| `recv_handshake(temp_cid, timeout=None)` | Wait for a pre-authentication payload |
| `auth_finished(temp_cid, new_cid, confirmation_payload=None)` | Mark the server-side connection authenticated and assign its client ID |
| `is_authed(cid)` | Check the backend's authentication-state flag for a client ID |
| `set_backpressure(cid, value)` | Pause or resume receiving for one client connection |
| `close_client(cid)` | Close and remove a client connection by its ID |
| `MAGIC1`, `MAGIC2` | Read-only properties exposing the framing markers |

`handshake_worker` is called with the temporary connection ID when a newly accepted unauthenticated connection receives its first handshake message. `on_exchange` is called with the client ID and a newly observed authenticated EID.

### `backend.Client`

Constructor:

```python
backend.Client(
    host,
    port,
    on_exchange=None,
    simult_exchanges=4,
)
```

| Member | Purpose |
|---|---|
| `close()` | Close the client connection and stop its I/O thread |
| `send(data, eid=None)` | Queue an authenticated payload and return its EID |
| `recv(eid, timeout=None)` | Wait for a payload matching the supplied EID |
| `send_handshake(data)` | Queue a pre-authentication payload |
| `recv_handshake(timeout=None)` | Wait for a pre-authentication payload |
| `auth_finished()` | Mark the client-side connection authenticated after the Python handshake succeeds |
| `is_authed` | Read-only authentication-state property |
| `cid` | Read-only client ID property; empty before authentication |
| `set_backpressure(value)` | Pause or resume receiving on the client connection |
| `MAGIC1`, `MAGIC2` | Read-only properties exposing the framing markers |

Normal `send()` and `recv()` operations are only available after the backend connection has been marked authenticated. Handshake traffic must use the handshake methods.

## 12. Exported constants and a documentation discrepancy

The extension exports these values:

| Constant | Value defined by `backend.cpp` | Meaning |
|---|---:|---|
| `MAX_UNAUTH_PAYLOAD` | 65,535 bytes | Maximum unauthenticated payload |
| `MAX_AUTH_PAYLOAD` | 34,603,008 bytes (33 MiB) | Authenticated payload limit defined by the current C++ source |
| `QUEUE_LIMIT` | 8 | Per-connection send and receive queue item limit |

There is currently a discrepancy between the source and the accompanying `backend-README.md`: the README lists `MAX_AUTH_PAYLOAD` as 33,554,431 bytes, but the C++ source defines `MAX_AUTH` as `33 * 1024 * 1024`, or 34,603,008 bytes. The source's outbound error text also refers to a "25-bit length limit" while the authenticated framing currently writes the payload length into a four-byte field. This page reports the constant defined by the source and records the mismatch so the documentation can be reconciled rather than silently presenting both values as if they agreed.

## 13. Build requirements

`backend.cpp` is compiled as a Python extension module. It is not a pure-Python module, and its compiled binary must match the operating system, CPU architecture, and Python interpreter that will import it.

Requirements include:

- A C++17-capable compiler.
- Python development headers matching the Python interpreter.
- `pybind11` and `setuptools` installed in that Python environment.
- On Windows, MSVC C++ build tools and the Windows SDK.

Install the build tools with:

```bash
python -m pip install pybind11 setuptools
```

### Linux build

Run this command from the directory containing `backend.cpp`:

```bash
c++ -O3 -Wall -shared -std=c++17 -fPIC -pthread \
  $(python3 -m pybind11 --includes) backend.cpp \
  -o "backend$(python3-config --extension-suffix)"
```

Use the same Python installation for the build and runtime. If multiple Python versions are installed, match `python3`, `python3-config`, and the interpreter used to launch Crypton.

### Import check

```bash
python -c "import backend; print(backend.__doc__)"
```

The imported module should report `Networking v2.0 queued TCP backend (resource-hardened)`.

See [SETUP.md](https://github.com/Daniel523-dev/Crypton/blob/main/SETUP.md) and [backend-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/backend-README.md) for the current build instructions, including the setuptools recipe for Windows.

## 14. Summary

`backend.cpp` is Crypton's native transport and resource-management layer. It handles TCP sockets, framing, buffering, queues, EID tracking, callback dispatch, backpressure, connection limits, and cleanup. It deliberately leaves Crypton's authentication decisions, cryptographic protocol, session establishment, and encrypted message contents to `network.py` and `Encryption.py`.

For the message protocol, see [[Network]]. For the reasoning behind authentication and identity design, see [[Authentication]]. For using the native extension outside Crypton, see [[Module portability]].
