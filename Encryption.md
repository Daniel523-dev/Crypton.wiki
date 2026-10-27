<html><body>
<!--StartFragment--><html><head></head><body><h1><span>Encryption</span></h1><p><strong><span>Crypton's </span></strong><code><strong><span>Encryption.py</span></strong></code><strong><span> module provides the cryptographic building blocks used throughout the project.</span></strong><span> It wraps Python's </span><code><span>cryptography</span></code><span> library and Argon2id to provide hashing, key derivation, symmetric encryption, key exchange, digital signatures, and certificate generation.</span></p><p><span>The module is designed to be reusable: its cryptographic operations are separated from Crypton's networking protocol and storage logic. Other applications can import the module without adopting the rest of Crypton, provided they supply its dependencies and </span><code><span>util.py</span></code><span>.</span></p><ul><li><p><strong><span>Source:</span></strong><span> </span><code><a href="https://github.com/Daniel523-dev/Crypton/blob/main/Encryption.py"><span>Encryption.py</span></a></code></p></li><li><p><strong><span>Existing reference:</span></strong><span> </span><code><a href="https://github.com/Daniel523-dev/Crypton/blob/main/Encryption-README.md"><span>Encryption-README.md</span></a></code></p></li><li><p><strong><span>Related pages:</span></strong><span> [[Home]] · [[Network]] · [[Authentication]] · [[Module portability]]</span></p></li></ul><h2><span>1. Where encryption fits into Crypton</span></h2><p><span>Crypton separates its cryptographic primitives from the network protocol that uses them.</span></p><pre><code><span>flowchart TD
    Network["network.py"]
    Encryption["Encryption.py"]
    Hash["Hashing and key derivation"]
    Symmetric["Symmetric encryption"]
    Exchange["Key exchange"]
    Signatures["Digital signatures"]
    Network --&gt; Encryption
    Encryption --&gt; Hash
    Encryption --&gt; Symmetric
    Encryption --&gt; Exchange
    Encryption --&gt; Signatures</span></code></pre><p><code><span>network.py</span></code><span> is responsible for deciding when to establish a session, authenticate a peer, encrypt a message, and validate its metadata. </span><code><span>Encryption.py</span></code><span> supplies the underlying operations.</span></p><p><span>This separation keeps protocol logic out of the cryptographic utility module and makes the cryptographic helpers easier to reuse independently.</span></p><h2><span>2. Cryptographic capabilities</span></h2>
Capability | Implementation | Purpose
-- | -- | --
Hashing | BLAKE3 or SHA-3/SHAKE fallback | Produce fixed-length digests
Password-based key derivation | Argon2id | Make password-derived keys more resistant to guessing
Lightweight key derivation | BLAKE3 or HKDF-SHA-512 fallback | Derive subkeys from existing key material and a salt
Symmetric encryption | AES-CTR, AES-GCM | Encrypt data; AES-GCM also authenticates it
Alternative symmetric encryption | ChaCha20, ChaCha20-Poly1305 | Provide stream encryption, with an authenticated option
Key agreement | X25519, X448 | Allow two peers to derive a shared secret
Digital signatures | Ed25519, Ed448 | Sign data and verify its authenticity
Certificate operations | X.509 and ECDSA/EdDSA | Generate certificates and work with key and certificate files

<p><span>The presence of a cryptographic primitive does not mean every feature is used by Crypton's network protocol. The following sections distinguish the general-purpose API from the operations currently used by </span><code><span>network.py</span></code><span>.</span></p><h2><span>3. Hashing and key derivation</span></h2><h3><span>Hashing</span></h3><p><code><span>HASH(data, l=32, hex=False)</span></code><span> calculates a digest from input bytes.</span></p><pre><code><span>import Encryption as enc

payload = b"sample data"

digest = enc.HASH(payload)
digest_hex = enc.HASH(payload, l=32, hex=True)</span></code></pre><p><span>When the optional </span><code><span>blake3</span></code><span> package is installed, the function uses BLAKE3. Otherwise, it falls back to SHA-3 or SHAKE, depending on the requested output length.</span></p><p><span>Hashing is useful for fingerprints and identifiers, but a fast hash is not a replacement for a password-hardening algorithm.</span></p><h3><span>Argon2id</span></h3><p><code><span>kdf(password, salt, level=5)</span></code><span> derives key material using Argon2id. The module exposes two convenience wrappers:</span></p><ul><li><p><code><span>kdf_fast(password, salt)</span></code><span> uses the lowest predefined cost level.</span></p></li><li><p><code><span>kdf_slow(password, salt)</span></code><span> uses the highest predefined cost level.</span></p></li></ul><p><span>The levels configure Argon2id's time and memory costs. Higher levels require more resources and can increase the cost of offline password guessing, but they also take longer to run.</span></p><pre><code><span>import os
import Encryption as enc

password = b"example password"
salt = os.urandom(16)

derived_key = enc.kdf(password, salt)</span></code></pre><p><span>Use a unique, securely generated salt for each independently derived password-based key. Store the salt alongside the protected material so the same key can be derived later.</span></p><p><strong><span>Important distinction:</span></strong><span> </span><code><span>basic_kdf()</span></code><span> is not intended to harden weak passwords. It is a lightweight derivation helper used by symmetric encryption functions. Use the Argon2id functions when the input is a human-chosen password.</span></p><h3><span>The optional BLAKE3 dependency</span></h3><p><span>The fallback behavior matters when deploying Crypton on multiple machines. When </span><code><span>blake3</span></code><span> is present, </span><code><span>HASH</span></code><span> and </span><code><span>basic_kdf</span></code><span> use BLAKE3. When it is absent, they use the alternative SHA-3/SHAKE and HKDF-SHA-512 paths.</span></p><p><span>Those alternatives do not produce identical results to the BLAKE3 implementations. Machines that need to reproduce the same derived values must use compatible implementations and configuration.</span></p><h2><span>4. Symmetric encryption</span></h2><p><span>Symmetric encryption uses a secret key to encrypt and decrypt data.</span></p><h3><span>AES-GCM</span></h3><p><code><span>encryptGCM(data, key, aad=None)</span></code><span> and </span><code><span>decryptGCM(encrypted, key, aad=None)</span></code><span> provide authenticated encryption using AES-GCM.</span></p><pre><code><span>import os
import Encryption as enc

key = os.urandom(32)
plaintext = b"Sensitive information"
aad = b"record:123"

encrypted = enc.encryptGCM(plaintext, key, aad=aad)
decrypted = enc.decryptGCM(encrypted, key, aad=aad)

assert decrypted == plaintext</span></code></pre><p><span>AES-GCM provides both confidentiality and integrity. If encrypted data is modified, or if the supplied associated data is incorrect, decryption fails authentication.</span></p><p><span>The helper generates a random salt and a 12-byte nonce, derives an AES key from the supplied key and salt, and returns a blob containing:</span></p><pre><code><span>[ 12-byte nonce ][ 32-byte salt ][ ciphertext + authentication tag ]</span></code></pre><p><span>The associated data (AAD) is authenticated but is not encrypted. It can bind metadata to a ciphertext without including that metadata in the encrypted plaintext.</span></p><p><span>The </span><code><span>aad</span></code><span> argument must have the same value during decryption as it did during encryption. The actual function signatures do not include a </span><code><span>secure_kdf</span></code><span> parameter.</span></p><h3><span>AES-CTR</span></h3><p><code><span>encrypt(data, key)</span></code><span> and </span><code><span>decrypt(encrypted, key)</span></code><span> use AES in Counter mode.</span></p><p><span>This mode is useful for stream-like processing and does not require padding, but </span><strong><span>AES-CTR does not authenticate ciphertext</span></strong><span>. An attacker who modifies the ciphertext can cause corresponding changes in the decrypted plaintext without triggering an authentication failure.</span></p><p><span>Use authenticated encryption such as AES-GCM when tamper detection is required.</span></p><h3><span>ChaCha20 and ChaCha20-Poly1305</span></h3><p><span>The module also supplies </span><code><span>encrypt_chacha()</span></code><span> and </span><code><span>decrypt_chacha()</span></code><span>.</span></p><p><span>With </span><code><span>auth=True</span></code><span>, the helpers use ChaCha20-Poly1305, which provides authenticated encryption. With </span><code><span>auth=False</span></code><span>, they use raw ChaCha20, which does not provide an authentication tag.</span></p><p><span>The authenticated option should be preferred whenever both confidentiality and integrity are required.</span></p><h2><span>5. Key exchange</span></h2><p><span>Crypton supports X25519 and X448 key agreement through </span><code><span>gen_x25519()</span></code><span> and </span><code><span>shared_secret()</span></code><span>.</span></p><p><span>Each peer generates a private/public key pair. By combining its private key with the other peer's public key, each side can derive the same shared secret.</span></p><pre><code><span>import Encryption as enc

alice_private, alice_public = enc.gen_x25519()
bob_private, bob_public = enc.gen_x25519()

alice_secret = enc.shared_secret(alice_private, bob_public)
bob_secret = enc.shared_secret(bob_private, alice_public)

assert alice_secret == bob_secret</span></code></pre><p><span>The </span><code><span>overkill=True</span></code><span> option selects X448 instead of X25519.</span></p><p><span>Key agreement alone does not authenticate the other party. A protocol must also establish whose public key is being used and protect the handshake against active interception. Crypton's networking layer adds protocol-specific authentication and session establishment around these primitives; see [[Network]].</span></p><h2><span>6. Digital signatures</span></h2><p><span>Digital signatures allow a receiver to verify that signed data corresponds to a signing key and has not been modified.</span></p><p><span>The module exposes </span><code><span>gen_ed25519()</span></code><span>, </span><code><span>ed25519_sign()</span></code><span>, and </span><code><span>ed25519_verify()</span></code><span>. With </span><code><span>overkill=True</span></code><span>, the key-generation helper selects Ed448.</span></p><pre><code><span>import Encryption as enc

private_key, public_key = enc.gen_ed25519()

message = b"Data to sign"
signed_blob = enc.ed25519_sign(private_key, message)

verified_message = enc.ed25519_verify(public_key, signed_blob)
assert verified_message == message</span></code></pre><p><span>The signing helper returns the signature followed by the original message:</span></p><pre><code><span>[ signature ][ original message ]</span></code></pre><p><span>Ed25519 signatures are 64 bytes; Ed448 signatures are 114 bytes. The verification helper determines which signature length to use based on the public-key format.</span></p><p><span>Signatures do not encrypt the message. Anyone with access to the signed blob can read the appended original data.</span></p><h2><span>7. TLS certificates and X.509</span></h2><p><code><span>Encryption.py</span></code><span> includes helpers for generating TLS certificates, creating certificate authorities, signing certificates, loading keys, and validating matching keys.</span></p><h3><span>Self-signed certificates</span></h3><p><code><span>generate_tls()</span></code><span> creates an ECDSA P-256 private key and a self-signed X.509 certificate. It can also accept DNS names and IP addresses for subject alternative names.</span></p><pre><code><span>import Encryption as enc

enc.generate_tls(
    cert_path="cert.pem",
    key_path="key.pem",
    common_name="localhost",
    san_dns=["localhost"],
    valid_days=365,
)</span></code></pre><p><span>The generated certificate is self-signed, so clients do not automatically trust it. The helper also writes the private key without encrypting it; operating-system permissions and protected storage are important.</span></p><p><span>The module additionally provides </span><code><span>gen_CA()</span></code><span> and </span><code><span>gen_keys()</span></code><span> for CA and certificate-related operations. These helpers should be reviewed carefully before use in a production certificate infrastructure.</span></p><h3><span>Important: this is not Crypton's transport encryption</span></h3><p><span>Although </span><code><span>Encryption.py</span></code><span> can generate TLS certificates, the current </span><code><span>network.py</span></code><span> and </span><code><span>backend.cpp</span></code><span> transport does not use the </span><code><span>generate_tls()</span></code><span> helper to establish a conventional TLS connection.</span></p><p><span>Crypton's networking layer implements its own handshake and encrypted message protocol using cryptographic primitives from </span><code><span>Encryption.py</span></code><span>. Generating a certificate does not automatically enable TLS, and using established primitives does not by itself make a custom protocol equivalent to TLS.</span></p><h2><span>8. What Crypton uses in its network protocol</span></h2><p><span>The networking layer uses a subset of the utility module's API:</span></p><ul><li><p><strong><span>X448:</span></strong><span> Used for the key-agreement operations because </span><code><span>network.py</span></code><span> calls </span><code><span>gen_x25519(True)</span></code><span>.</span></p></li><li><p><strong><span>Ed448:</span></strong><span> Used for selected signature and handshake-confirmation operations because the relevant signing-key generation uses </span><code><span>gen_ed25519(True)</span></code><span>.</span></p></li><li><p><strong><span>Argon2id:</span></strong><span> Used to derive protected key material where password-based derivation is required.</span></p></li><li><p><strong><span>AES-GCM:</span></strong><span> Used to encrypt and authenticate handshake and application messages.</span></p></li><li><p><strong><span>Random values and salts:</span></strong><span> Used as part of key derivation and encrypted message construction.</span></p></li></ul><p><span>The function names </span><code><span>gen_x25519()</span></code><span> and </span><code><span>gen_ed25519()</span></code><span> are retained for both algorithm choices; the </span><code><span>True</span></code><span> argument selects X448 and Ed448, respectively.</span></p><p><span>At a high level, the networking protocol combines key agreement, credential-based authentication, session-key derivation, and authenticated message encryption. Counters and authenticated associated data also bind messages to protocol metadata.</span></p><p><span>The precise protocol behavior belongs in [[Network]] and the design rationale belongs in [[Authentication]]. This page documents the underlying primitives rather than treating them as a complete protocol on their own.</span></p><h2><span>9. Security considerations</span></h2><p><span>Cryptographic operations are only one part of a security design. Correct usage, key storage, protocol construction, and deployment configuration matter just as much.</span></p><ul><li><p><strong><span>Prefer authenticated encryption.</span></strong><span> AES-CTR and raw ChaCha20 do not detect ciphertext modification. Use AES-GCM or ChaCha20-Poly1305 when authenticated encryption is required.</span></p></li><li><p><strong><span>Do not confuse key derivation with password hardening.</span></strong><span> </span><code><span>basic_kdf()</span></code><span> serves a different purpose from Argon2id. Use a password-hardening KDF for human-chosen passwords.</span></p></li><li><p><strong><span>Protect private keys and identity material.</span></strong><span> Restrict filesystem permissions and keep backups secure. Some helpers write unencrypted private keys.</span></p></li><li><p><strong><span>Keep implementations compatible.</span></strong><span> The optional BLAKE3 dependency changes how certain hashes and derived keys are produced.</span></p></li><li><p><strong><span>Do not treat encryption in transit as end-to-end encryption.</span></strong><span> Crypton's server processes application data and stores file contents as ordinary files. A server administrator or a compromised server can access data available to the server.</span></p></li><li><p><strong><span>Do not assume independent verification.</span></strong><span> The use of recognized cryptographic primitives does not establish that the complete custom protocol has been formally verified or independently audited.</span></p></li></ul><p><span>For the project's broader security scope and reporting guidance, see </span><code><a href="https://github.com/Daniel523-dev/Crypton/blob/main/SECURITY.md"><span>SECURITY.md</span></a></code><span>.</span></p><h2><span>10. Dependencies and reuse</span></h2><p><span>The module requires Python packages and Crypton's small local utility dependency.</span></p><pre><code><span>python -m pip install cryptography argon2-cffi</span></code></pre><p><span>For BLAKE3 support, install the optional dependency:</span></p><pre><code><span>python -m pip install blake3</span></code></pre><p><span>The local </span><code><span>util.py</span></code><span> module must also be available on the Python import path. </span><code><span>Encryption.py</span></code><span> is otherwise separate from the network and filesystem modules.</span></p><p><span>For instructions on reusing this component in another application, see [[Module portability]].</span></p><div><hr></div><p><strong><span>Related documentation:</span></strong><span> [[Home]] · [[Network]] · [[Authentication]] · [[Backend]] · [[Module portability]]</span></p></body></html><!--EndFragment-->
</body>
</html># Encryption

**Crypton's `Encryption.py` module provides the cryptographic building blocks used throughout the project.** It wraps Python's `cryptography` library and Argon2id to provide hashing, key derivation, symmetric encryption, key exchange, digital signatures, and certificate generation.

The module is designed to be reusable: its cryptographic operations are separated from Crypton's networking protocol and storage logic. Other applications can import the module without adopting the rest of Crypton, provided they supply its dependencies and `util.py`.

- **Source:** [`[Encryption.py](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption.py)`](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption.py)
- **Existing reference:** [`[Encryption-README.md](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption-README.md)`](https://github.com/Daniel523-dev/Crypton/blob/main/Encryption-README.md)
- **Related pages:** [[Home]] · [[Network]] · [[Authentication]] · [[Module portability]]

## 1. Where encryption fits into Crypton

Crypton separates its cryptographic primitives from the network protocol that uses them.

```mermaid
flowchart TD
    Network["network.py"]
    Encryption["Encryption.py"]
    Hash["Hashing and key derivation"]
    Symmetric["Symmetric encryption"]
    Exchange["Key exchange"]
    Signatures["Digital signatures"]
    Network --> Encryption
    Encryption --> Hash
    Encryption --> Symmetric
    Encryption --> Exchange
    Encryption --> Signatures
```

`network.py` is responsible for deciding when to establish a session, authenticate a peer, encrypt a message, and validate its metadata. `Encryption.py` supplies the underlying operations.

This separation keeps protocol logic out of the cryptographic utility module and makes the cryptographic helpers easier to reuse independently.

## 2. Cryptographic capabilities

| Capability | Implementation | Purpose |
|---|---|---|
| Hashing | BLAKE3 or SHA-3/SHAKE fallback | Produce fixed-length digests |
| Password-based key derivation | Argon2id | Make password-derived keys more resistant to guessing |
| Lightweight key derivation | BLAKE3 or HKDF-SHA-512 fallback | Derive subkeys from existing key material and a salt |
| Symmetric encryption | AES-CTR, AES-GCM | Encrypt data; AES-GCM also authenticates it |
| Alternative symmetric encryption | ChaCha20, ChaCha20-Poly1305 | Provide stream encryption, with an authenticated option |
| Key agreement | X25519, X448 | Allow two peers to derive a shared secret |
| Digital signatures | Ed25519, Ed448 | Sign data and verify its authenticity |
| Certificate operations | X.509 and ECDSA/EdDSA | Generate certificates and work with key and certificate files |

The presence of a cryptographic primitive does not mean every feature is used by Crypton's network protocol. The following sections distinguish the general-purpose API from the operations currently used by `network.py`.

## 3. Hashing and key derivation

### Hashing

`HASH(data, l=32, hex=False)` calculates a digest from input bytes.

```python
import Encryption as enc

payload = b"sample data"

digest = enc.HASH(payload)
digest_hex = enc.HASH(payload, l=32, hex=True)
```

When the optional `blake3` package is installed, the function uses BLAKE3. Otherwise, it falls back to SHA-3 or SHAKE, depending on the requested output length.

Hashing is useful for fingerprints and identifiers, but a fast hash is not a replacement for a password-hardening algorithm.

### Argon2id

`kdf(password, salt, level=5)` derives key material using Argon2id. The module exposes two convenience wrappers:

- `kdf_fast(password, salt)` uses the lowest predefined cost level.
- `kdf_slow(password, salt)` uses the highest predefined cost level.

The levels configure Argon2id's time and memory costs. Higher levels require more resources and can increase the cost of offline password guessing, but they also take longer to run.

```python
import os
import Encryption as enc

password = b"example password"
salt = os.urandom(16)

derived_key = enc.kdf(password, salt)
```

Use a unique, securely generated salt for each independently derived password-based key. Store the salt alongside the protected material so the same key can be derived later.

**Important distinction:** `basic_kdf()` is not intended to harden weak passwords. It is a lightweight derivation helper used by symmetric encryption functions. Use the Argon2id functions when the input is a human-chosen password.

### The optional BLAKE3 dependency

The fallback behavior matters when deploying Crypton on multiple machines. When `blake3` is present, `HASH` and `basic_kdf` use BLAKE3. When it is absent, they use the alternative SHA-3/SHAKE and HKDF-SHA-512 paths.

Those alternatives do not produce identical results to the BLAKE3 implementations. Machines that need to reproduce the same derived values must use compatible implementations and configuration.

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

AES-GCM provides both confidentiality and integrity. If encrypted data is modified, or if the supplied associated data is incorrect, decryption fails authentication.

The helper generates a random salt and a 12-byte nonce, derives an AES key from the supplied key and salt, and returns a blob containing:

```text
[ 12-byte nonce ][ 32-byte salt ][ ciphertext + authentication tag ]
```

The associated data (AAD) is authenticated but is not encrypted. It can bind metadata to a ciphertext without including that metadata in the encrypted plaintext.

The `aad` argument must have the same value during decryption as it did during encryption. The actual function signatures do not include a `secure_kdf` parameter.

### AES-CTR

`encrypt(data, key)` and `decrypt(encrypted, key)` use AES in Counter mode.

This mode is useful for stream-like processing and does not require padding, but **AES-CTR does not authenticate ciphertext**. An attacker who modifies the ciphertext can cause corresponding changes in the decrypted plaintext without triggering an authentication failure.

Use authenticated encryption such as AES-GCM when tamper detection is required.

### ChaCha20 and ChaCha20-Poly1305

The module also supplies `encrypt_chacha()` and `decrypt_chacha()`.

With `auth=True`, the helpers use ChaCha20-Poly1305, which provides authenticated encryption. With `auth=False`, they use raw ChaCha20, which does not provide an authentication tag.

The authenticated option should be preferred whenever both confidentiality and integrity are required.

## 5. Key exchange

Crypton supports X25519 and X448 key agreement through `gen_x25519()` and `shared_secret()`.

Each peer generates a private/public key pair. By combining its private key with the other peer's public key, each side can derive the same shared secret.

```python
import Encryption as enc

alice_private, alice_public = enc.gen_x25519()
bob_private, bob_public = enc.gen_x25519()

alice_secret = enc.shared_secret(alice_private, bob_public)
bob_secret = enc.shared_secret(bob_private, alice_public)

assert alice_secret == bob_secret
```

The `overkill=True` option selects X448 instead of X25519.

Key agreement alone does not authenticate the other party. A protocol must also establish whose public key is being used and protect the handshake against active interception. Crypton's networking layer adds protocol-specific authentication and session establishment around these primitives; see [[Network]].

## 6. Digital signatures

Digital signatures allow a receiver to verify that signed data corresponds to a signing key and has not been modified.

The module exposes `gen_ed25519()`, `ed25519_sign()`, and `ed25519_verify()`. With `overkill=True`, the key-generation helper selects Ed448.

```python
import Encryption as enc

private_key, public_key = enc.gen_ed25519()

message = b"Data to sign"
signed_blob = enc.ed25519_sign(private_key, message)

verified_message = enc.ed25519_verify(public_key, signed_blob)
assert verified_message == message
```

The signing helper returns the signature followed by the original message:

```text
[ signature ][ original message ]
```

Ed25519 signatures are 64 bytes; Ed448 signatures are 114 bytes. The verification helper determines which signature length to use based on the public-key format.

Signatures do not encrypt the message. Anyone with access to the signed blob can read the appended original data.

## 7. TLS certificates and X.509

`Encryption.py` includes helpers for generating TLS certificates, creating certificate authorities, signing certificates, loading keys, and validating matching keys.

### Self-signed certificates

`generate_tls()` creates an ECDSA P-256 private key and a self-signed X.509 certificate. It can also accept DNS names and IP addresses for subject alternative names.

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

The generated certificate is self-signed, so clients do not automatically trust it. The helper also writes the private key without encrypting it; operating-system permissions and protected storage are important.

The module additionally provides `gen_CA()` and `gen_keys()` for CA and certificate-related operations. These helpers should be reviewed carefully before use in a production certificate infrastructure.

### Important: this is not Crypton's transport encryption

Although `Encryption.py` can generate TLS certificates, the current `network.py` and `backend.cpp` transport does not use the `generate_tls()` helper to establish a conventional TLS connection.

Crypton's networking layer implements its own handshake and encrypted message protocol using cryptographic primitives from `Encryption.py`. Generating a certificate does not automatically enable TLS, and using established primitives does not by itself make a custom protocol equivalent to TLS.

## 8. What Crypton uses in its network protocol

The networking layer uses a subset of the utility module's API:

- **X448:** Used for the key-agreement operations because `network.py` calls `gen_x25519(True)`.
- **Ed448:** Used for selected signature and handshake-confirmation operations because the relevant signing-key generation uses `gen_ed25519(True)`.
- **Argon2id:** Used to derive protected key material where password-based derivation is required.
- **AES-GCM:** Used to encrypt and authenticate handshake and application messages.
- **Random values and salts:** Used as part of key derivation and encrypted message construction.

The function names `gen_x25519()` and `gen_ed25519()` are retained for both algorithm choices; the `True` argument selects X448 and Ed448, respectively.

At a high level, the networking protocol combines key agreement, credential-based authentication, session-key derivation, and authenticated message encryption. Counters and authenticated associated data also bind messages to protocol metadata.

The precise protocol behavior belongs in [[Network]] and the design rationale belongs in [[Authentication]]. This page documents the underlying primitives rather than treating them as a complete protocol on their own.

## 9. Security considerations

Cryptographic operations are only one part of a security design. Correct usage, key storage, protocol construction, and deployment configuration matter just as much.

- **Prefer authenticated encryption.** AES-CTR and raw ChaCha20 do not detect ciphertext modification. Use AES-GCM or ChaCha20-Poly1305 when authenticated encryption is required.
- **Do not confuse key derivation with password hardening.** `basic_kdf()` serves a different purpose from Argon2id. Use a password-hardening KDF for human-chosen passwords.
- **Protect private keys and identity material.** Restrict filesystem permissions and keep backups secure. Some helpers write unencrypted private keys.
- **Keep implementations compatible.** The optional BLAKE3 dependency changes how certain hashes and derived keys are produced.
- **Do not treat encryption in transit as end-to-end encryption.** Crypton's server processes application data and stores file contents as ordinary files. A server administrator or a compromised server can access data available to the server.
- **Do not assume independent verification.** The use of recognized cryptographic primitives does not establish that the complete custom protocol has been formally verified or independently audited.

For the project's broader security scope and reporting guidance, see [`[SECURITY.md](https://github.com/Daniel523-dev/Crypton/blob/main/SECURITY.md)`](https://github.com/Daniel523-dev/Crypton/blob/main/SECURITY.md).

## 10. Dependencies and reuse

The module requires Python packages and Crypton's small local utility dependency.

```bash
python -m pip install cryptography argon2-cffi
```

For BLAKE3 support, install the optional dependency:

```bash
python -m pip install blake3
```

The local `util.py` module must also be available on the Python import path. `Encryption.py` is otherwise separate from the network and filesystem modules.

For instructions on reusing this component in another application, see [[Module portability]].

---

**Related documentation:** [[Home]] · [[Network]] · [[Authentication]] · [[Backend]] · [[Module portability]]