# What is Cryptography
Cryptography is the use of mathematical techniques to protect information and communication.
The main security properties provided by cryptography are:
 - Confidentiality - Prevents unauthorized parties from reading information
 - Integrity - Ensures that information has not been modified.
 - Authenticity - Verifies the origin of information
 - Non-repudiation - Provides evidence that a particular party performed an action.
 - Replay Protection - Prevents previously transmitted messages from being reused maliciously.
Different cryptographic mechanisms provide different security properties.

# Cryptographic Primitives
A cryptographic primitive is a fundamental cryptographic mechanism used to build secure systems.

Hash - Provides integrity with a trusted reference hash, but it does not provide confidentiality or authenticity on its own

Symmetric encryption - provides confidentiality, but it does not provide integrity or authenticity on its own.

Asymmetric encryption - provides confidentiality, but it does not provide sender authenticity on its own.

MAC / HMAC - provides integrity and authenticity, but it does not provide non-repudiation or confidentiality on its own.

Digital signature - provides integrity, authenticity and non-repudiation, but it does not provide confidentiality on its own.

AEAD - provides confidentiality, integrity, message authenticity, but it does not non-repudiation

# Cryptographic Hashing
A cryptographic hash function takes an input arbitrary length and produces a fixed-length output called a hash or digest.
Hash functions are deterministic, meaning that the same input always produces the same output.
Hashing is a one-way operation, unlike encryption, which can be reversed using the appropriate key.

## Properties of cryptographic hash functions
Preimage Resistance - Given a hash, it should be computationally infeasible to find an input that produces that hash.

Second-Preimage Resistance - Given an existing input, it should be computationally infeasible to find a different input with the same hash.

Collision Resistance - It should be computationally infeasible to find any two different inputs that produce the same hash.

Avalanche Effect - A small change in the input should produce a significant change in the resulting hash.

# Encryption
Encryption converts readable information (plaintext) into unreadable information (ciphertext) using a cryptographic key.

## Symmetric Encryption
Symmetric encryption uses the same shared secret key for encryption and decryption.
It is fast and suitable for encrypting large amounts of data.
The main disadvantage is that both parties must obtain the shared secret securely.
Symmetric encryption alone does not necessarily provide integrity because encrypted data may still be modified.

## Asymmetric Encryption
Asymmetric Encryption uses two mathematically related keys.
Public key - Can be distributed publicly and used to encrypt information.
Private key - must remain secret and is used to decrypt information.
Asymmetric encryption eliminates the need for a previously shared secret but is slower than symmetric encryption.
Anyone with the recipient's public key can encrypt a message, meaning that encryption alone does not authenticate the sender.

## Hybrid Encryption
Modern secure communication system combine public-key mechanisms and symmetric encryption.
Public-key cryptography establishes a shared secret, while symmetric encryption protects the actual data.
This combines the advantages if secure key establishment and efficient encryption.

## AEAD (Authenticated Encryption with Associated Data)
AEAD combines encryption with integrity and message authentication.
It protects encrypted information against unauthorized reading and modification. It can also authenticate associated data without encrypting it.

# Secure Password Storage
Passwords should never be stored in plaintext or using reversible encryption when only password verification is required.
Instead, servers store password hashes and verify login attempts by comparing calculated hashes against stored values.

## Why not SHA-256
General-purpose hash functions such as SHA-256 are designed to be fast.
This is disadvantageous for password storage because an attacker possessing a stolen database can perform many password guesses offline without being affected by server-side login limits

# Salt, Pepper and Nonce
## Salt 
A salt is a unique random value combined with a password before hashing.
It is stored alongside the password hash and prevents identical passwords from producing identical hashes in different accounts.
Salting protects against reusable precomputed hash tables (rainbow tables), but does not prevent individual password guessing.

## Pepper
A pepper is an additional secret used during password hashing.
Unlike a salt, the pepper is stored separately from the password database, preferably in a secure vault.
If only the database is compromised, the attacker does not possess every input required to verify password guesses.

## Nonce
A nonce is a value intended to be used only once within the relevant cryptographic context.
Nonces help ensure message uniqueness and can support replay protection.
Reusing nonces in certain cryptographic algorithms, particularly ECDSA, can compromise private keys.

# Chain of Trust
Root Certificate -> Intermediate Certificate -> Leaf Certificate

Root Certificate - A trusted certificate stored in the operating system or browser's trust store.
Intermediate Certificate - A certificate authorized to issue other certificates.
Leaf Certificate - The certificate associated with the website or service.

A compromised CA private key can undermine trust in certificates issued through that authority.







