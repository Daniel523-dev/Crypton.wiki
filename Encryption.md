# Encryption

`Encryption.py` provides Crypton with reusable cryptographic utilities for hashing, key derivation, symmetric encryption, key agreement, digital signatures, and certificate generation.

The module is separate from Crypton's networking and filesystem implementations. Other Python applications can reuse it without adopting the rest of Crypton, provided its dependencies and the project-local `util.py` are available.

**Source code:** [Encryption.py](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption.py)

**Existing documentation:** [Encryption-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption-README.md)

**Related pages:** [[Home]] · [[Network]] · [[Authentication]] · [[Module portability]]

## 1. Overview

Crypton's networking implementation calls `Encryption.py` for key agreement, key derivation, and authenticated encryption. `network.py` manages the protocol, while `Encryption.py` supplies the underlying cryptographic operations.

The module also contains general-purpose functions that Crypton's current networking protocol does not use, including alternative encryption algorithms, digital signatures, and certificate utilities.

Keeping these operations separate has two main advantages:

- **Separation of responsibilities:** cryptographic primitives are implemented independently of network messaging and application logic.
- **Portability:** the module can be reused without adopting Crypton's networking protocol or filesystem implementations.

## 2. Cryptographic capabilities

| Capability | Implementation | Purpose |
|---|---|---|
| Hashing | BLAKE3, or SHA-3/SHAKE fallback | Generate digests |
| Password-based key derivation | Argon2id | Increase the cost of password guessing |
| Lightweight key derivation | BLAKE3, or HKDF-SHA-512 fallback | Derive key material |
| Symmetric encryption | AES-CTR | Encrypt data without built-in authentication |
| Authenticated encryption | AES-GCM | Encrypt data and authenticate its integrity |
| Alternative symmetric encryption | ChaCha20 and ChaCha20-Poly1305 | Stream encryption, with an authenticated option |
| Key agreement | X25519 and X448 | Establish shared secret material |
| Digital signatures | Ed25519 and Ed448 | Sign and verify data |
| Certificate utilities | X.509, ECDSA, Ed25519 and Ed448 | Generate and manage keys and certificates |

Not every available function is used by Crypton's networking protocol. The module exposes a broader toolkit than the application currently needs.

## 3. Hashing and key derivation

### Hashing

`HASH(data, l=32, hex=False)` generates a digest from input bytes.

```python
import Encryption as enc

payload = b"sample data"

digest = enc.HASH(payload)
digest_hex = enc.HASH(payload, l=32, hex=True)
```

When the optional `blake3` package is installed, the function uses BLAKE3. Otherwise, it falls back to SHA-3 or SHAKE, depending on the requested digest length.

Hashing is useful for fingerprints and identifiers, but a fast hash is not a substitute for password hardening.

### Argon2id

`kdf(password, salt, level=5)` derives key material using Argon2id. The module includes two convenience wrappers:

- `kdf_fast(password, salt)` uses level 0.
- `kdf_slow(password, salt)` uses level 10.

The configured levels increase both the time and memory cost. In the current implementation, level 0 uses 32 MiB of memory and level 10 uses 512 MiB. The KDF also returns 512 bytes of derived material. These settings can have a significant effect on performance, so choose parameters with the deployment's security and resource requirements in mind.

```python
import os
import Encryption as enc

password = b"example password"
salt = os.urandom(16)

derived_key = enc.kdf(password, salt)
```

Use a unique, securely generated salt for each independently derived password-based key. Store the salt alongside the protected material so the key can be derived again when needed.

### Lightweight key derivation

`basic_kdf(master_pw, salt, length=32)` provides lightweight deterministic key derivation. It is not intended to harden weak passwords.

When BLAKE3 is installed, the function derives output using BLAKE3 over the master key material and salt. Otherwise, it uses HKDF-SHA-512.

These implementations do not produce identical results. Systems that need identical derived values must use compatible algorithms, dependencies, and configurations. This is particularly important when sharing data or key material between machines.

## 4. Symmetric encryption

Symmetric encryption uses a secret key to encrypt and decrypt data.

### AES-GCM

`encryptGCM(data, key, aad=None)` and `decryptGCM(encrypted, key, aad=None)` provide authenticated encryption using AES-GCM.

```python
import os
import Encryption as enc

key = os.urandom(32)
plaintext = b"Sensitive information"
aad = b"record:123"

encrypted = enc.encryptGCM(plaintext, key, aad=aad)
decrypted = enc.decryptGCM(encrypted, key, aad=aad)

assert decrypted == plaintext
```

AES-GCM provides confidentiality and integrity. If the ciphertext is modified or the supplied associated data is incorrect, authentication fails.

The helper generates a random 12-byte nonce and a 32-byte salt, derives a subkey using `basic_kdf`, and returns a byte string with this layout:

```text
[ 12-byte nonce ][ 32-byte salt ][ ciphertext + authentication tag ]
```

Associated authenticated data (AAD) is authenticated but not encrypted. It can bind metadata to a ciphertext without including that metadata in the encrypted plaintext. The same AAD must be supplied during decryption.

The actual function signatures do not include a `secure_kdf` parameter.

### AES-CTR

`encrypt(data, key)` and `decrypt(encrypted, key)` use AES in Counter mode.

AES-CTR encrypts data without requiring padding, but it does not authenticate ciphertext. An attacker who modifies the ciphertext can cause corresponding changes in the decrypted plaintext without triggering an authentication failure.

Use authenticated encryption when tamper detection is required.

### ChaCha20 and ChaCha20-Poly1305

The module also provides `gen_chacha20()`, `encrypt_chacha()`, and `decrypt_chacha()`.

With `auth=True`, the encryption functions use ChaCha20-Poly1305, which provides authenticated encryption. With `auth=False`, they use raw ChaCha20, which does not provide an authentication tag.

The authenticated option should be preferred whenever both confidentiality and integrity are required.

## 5. Key agreement

Crypton supports X25519 and X448 key agreement through `gen_x25519()` and `shared_secret()`.

Each peer generates a private/public key pair. Each side combines its private key with the other peer's public key to derive the same shared secret.

```python
import Encryption as enc

alice_private, alice_public = enc.gen_x25519()
bob_private, bob_public = enc.gen_x25519()

alice_secret = enc.shared_secret(alice_private, bob_public)
bob_secret = enc.shared_secret(bob_private, alice_public)

assert alice_secret == bob_secret
```

Setting `overkill=True` selects X448 instead of X25519. The private key must remain secret.

Key agreement alone does not authenticate the other party. A protocol must establish whose public key is being used and protect the handshake against active interception. Crypton's networking implementation combines X448 key agreement with its own authentication and session-establishment logic.

See [[Network]] for the protocol implementation and [[Authentication]] for the reasoning behind the design.

## 6. Digital signatures

Digital signatures allow a receiver to verify that signed data corresponds to a signing key and has not been modified.

The module provides `gen_ed25519()`, `ed25519_sign()`, and `ed25519_verify()`. Setting `overkill=True` selects Ed448 for key generation.

```python
import Encryption as enc

private_key, public_key = enc.gen_ed25519()

message = b"Data to be signed"
signed_blob = enc.ed25519_sign(private_key, message)
verified_message = enc.ed25519_verify(public_key, signed_blob)

assert verified_message == message
```

The signing helper returns the signature followed by the original message:

```text
[ signature ][ original message ]
```

Ed25519 signatures are 64 bytes, while Ed448 signatures are 114 bytes. The verification helper uses the public-key length to determine the signature length.

Digital signatures do not encrypt messages. Anyone with access to the signed blob can read the appended original data.

These signature helpers are available in `Encryption.py`, but the current `network.py` protocol does not call them as part of its handshake or message encryption flow.

## 7. Certificates and TLS utilities

`Encryption.py` includes helpers for generating self-signed X.509 certificates, creating certificate authorities, and working with key and certificate files. Keep in mind, this was designed to make a browser compatible site, it was never intended to secure anything.

### Self-signed certificates

`generate_tls()` creates an ECDSA P-256 private key and a self-signed X.509 certificate. It supports DNS names and IP addresses through subject alternative names.

```python
import Encryption as enc

enc.generate_tls(
    cert_path="cert.pem",
    key_path="key.pem",
    common_name="localhost",
    san_dns=["localhost"],
    valid_days=365,
)
```

A self-signed certificate is not automatically trusted by other clients. The helper writes the private key without encrypting it, so filesystem permissions and protected storage are important. It also returns without generating new files when both the certificate and key paths already exist.

### Certificate authorities

`gen_CA()` generates a CA key pair and a self-signed certificate. It can use Ed25519 or Ed448 and can encrypt the private key when a password is supplied.

`gen_keys()` creates a key pair and a certificate signed by an existing CA. Review the implementation and certificate-validation requirements carefully before using these helpers for production certificate infrastructure.

## 8. How Crypton uses encryption

The current networking implementation uses a subset of the utilities exposed by `Encryption.py`.

| Operation | Purpose in Crypton |
|---|---|
| X448 key agreement | Establish shared secret material during the handshake |
| AES-GCM | Encrypt and authenticate handshake and application messages |
| Argon2id | Derive the server's and client's at-rest keys from passwords; also derive handshake material where used by the protocol |
| Lightweight key derivation | Derive message-related and protocol key material |
| Random values and salts | Support key derivation, session setup, and authentication |

At a high level, the networking protocol combines key agreement, authentication, session-key derivation, and authenticated message encryption. The protocol uses message counters and authenticated associated data to bind encrypted payloads to the exchange and direction. The implementation rejects non-increasing counters in application exchanges and requires the expected next counter during the handshake.

These details describe the implementation, not a proof of security. Crypton's protocol is custom, and its complete handshake and authentication flow should be independently reviewed before being relied on for high-risk data.

See [[Network]] for message flow and [[Authentication]] for the design rationale.

## 9. Security considerations

Cryptographic primitives are only one part of a security design. Correct usage, key storage, protocol construction, and deployment configuration are equally important.

- **Prefer authenticated encryption.** AES-CTR and raw ChaCha20 do not detect ciphertext modification. Use AES-GCM or ChaCha20-Poly1305 when authenticated encryption is required.
- **Do not confuse key derivation with password hardening.** `basic_kdf()` serves a different purpose from Argon2id.
- **Protect private keys.** Restrict filesystem permissions and protect backups. Some helpers write unencrypted private keys.
- **Keep implementations compatible.** Installing or removing the optional BLAKE3 dependency changes the output of certain functions.
- **Preserve expected data formats.** Do not modify ciphertext layouts or reuse nonces with the same key when using authenticated encryption.
- **Understand the server's trust boundary.** Transport encryption is not end-to-end encryption. Crypton's server processes application data and stores file contents as ordinary files, so a server administrator or compromised server may access data available to it.
- **Do not assume a security audit has been performed.** Using recognized cryptographic primitives does not establish that the complete custom protocol is secure.

For the broader project security scope and reporting guidance, see [SECURITY.md](https://github.com/Daniel523-dev/Crypton/blob/main/SECURITY.md).

## 10. Dependencies and portability

Install the Python package dependencies with:

```bash
python -m pip install cryptography argon2-cffi blake3
```

The project-local `util.py` module must also be available on the Python import path. BLAKE3 is used when installed; alternative implementations are used when it is absent.

Because the fallback implementations produce different results, applications that exchange derived keys or stored values must use compatible configurations.

`Encryption.py` is separate from the networking and filesystem modules, making it a candidate for reuse in other Python applications. Dependencies, fallback behavior, key formats, and security requirements must still be considered when integrating it elsewhere.

See [[Module portability]] for instructions on reusing this module independently of Crypton.

---

**Related pages:** [[Home]] · [[Network]] · [[Authentication]] · [[Backend]] · [[Module portability]]
