# Crypton Wiki

**Crypton is a cross-platform, self-hosted remote storage system for Windows and Linux.** It combines a custom encrypted TCP messaging layer, a Python storage API, and native filesystem integration to make remote files accessible through familiar filesystem interfaces.

This wiki documents how Crypton works internally, why its components are designed the way they are, and how its modules can be reused independently of the main application.

> **Security scope:** Crypton encrypts application messages in transit, but the current server stores file contents as ordinary plaintext files. It is not end-to-end encrypted storage, and transport encryption does not protect files from a server administrator or a compromised server. See [SECURITY.md](https://github.com/Daniel523-dev/Crypton/blob/main/SECURITY.md).

## Start here

- **[[Setup troubleshooting]]** — Install dependencies, build the native backend, and resolve common setup problems.
- **[[Application layer]]** — Understand how the client and server work together.
- **[[Encryption]]** — Explore the cryptographic utilities and how Crypton uses them.
- **[[Network]]** — Learn how the custom TCP messaging layer works.
- **[[Authentication]]** — Understand the security decisions behind Crypton's authentication and enrollment design.

## Explore the components

### Security and communication

- **[[Encryption]]** — Hashing, password-based key derivation, symmetric encryption, key agreement, and digital signatures. Source: [`Encryption.py`](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption.py).
- **[[Network]]** — TCP messaging, framing, session setup, message protection, exchange IDs, and callback routing. Sources: [`network.py`](https://github.com/Daniel523-dev/Crypton/blob/main/network.py) and [`backend.cpp`](https://github.com/Daniel523-dev/Crypton/blob/main/backend.cpp).
- **[[Authentication]]** — The rationale behind administrator authentication, client identity, TOTP enrollment, and session security.

### Application and storage

- **[[Application layer]]** — How [`client.py`](https://github.com/Daniel523-dev/Crypton/blob/main/client.py) and [`server.py`](https://github.com/Daniel523-dev/Crypton/blob/main/server.py) turn network messages into remote storage operations.
- **[[Backend]]** — The native C++ TCP extension, its responsibilities, and its Python interface.
- **[[VFS]]** — The Linux FUSE filesystem, remote file operations, chunk caching, and synchronization.
- **[[WinFUSE]]** — The Windows Cloud Files API integration, placeholder files, on-demand hydration, and backing-store interface.
- **[[Admin Console]]** — Administrator access, client management, connection controls, and enrollment configuration.

### Development and portability

- **[[Module portability]]** — How `Encryption.py`, `backend.cpp`, `network.py`, `vfs.py`, and `winfuse3.py` can be separated from Crypton and adapted for other applications.
- **[[Setup troubleshooting]]** — Platform-specific dependencies, native extension compilation, filesystem prerequisites, and common failures.

## Design principles

Crypton's architecture is built around a few key ideas:

- **Separation of responsibilities:** Cryptographic helpers, network messaging, storage operations, and filesystem integration have distinct roles.
- **Shared communication layer:** Windows and Linux clients use the same application networking implementation.
- **Native transport with a Python interface:** `backend.cpp` handles low-level TCP operations while `network.py` provides the higher-level messaging protocol.
- **Filesystem independence:** Windows and Linux use different mount implementations rather than forcing one filesystem integration strategy onto both platforms.
- **Reusable modules:** Components with well-defined interfaces can be adapted for applications beyond Crypton, subject to their platform and dependency requirements.

## Source code and existing documentation

The wiki complements the existing repository documentation rather than replacing it.

| Resource | Purpose |
|---|---|
| [README.md](https://github.com/Daniel523-dev/Crypton/blob/main/README.md) | Project overview and quick start |
| [SETUP.md](https://github.com/Daniel523-dev/Crypton/blob/main/SETUP.md) | Installation and configuration |
| [SECURITY.md](https://github.com/Daniel523-dev/Crypton/blob/main/SECURITY.md) | Security policy and reporting |
| [Encryption-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption-README.md) | Cryptographic utility reference |
| [backend-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/backend-README.md) | Native TCP backend reference |
| [network-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/network-README.md) | Network protocol and authentication flow |
| [server-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/server-README.md) | Server behavior and storage |
| [client-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/client-README.md) | Client API and mount behavior |
| [vfs-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/vfs-README.md) | Linux filesystem implementation |
| [winfuse-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/winfuse-README.md) | Windows filesystem implementation |

## Where to go next

If you want to understand Crypton's security model, start with **[[Encryption]]**, followed by **[[Network]]** and **[[Authentication]]**.

If you want to understand how files move through the system, start with **[[Application layer]]**, then explore **[[Backend]]**, **[[VFS]]**, and **[[WinFUSE]]**.

If your goal is to reuse Crypton's components in another project, go directly to **[[Module portability]]**.

---

*This wiki describes the current implementation. Consult the source code alongside the documentation when investigating security-sensitive behavior or platform-specific details.*