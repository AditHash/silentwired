# SilentWired

A privacy-first, one-to-one messaging project exploring end-to-end encryption, networking, and distributed systems.

**Status: experimental; not suitable for sensitive or real-world private communication.** No messaging or cryptographic implementation exists yet.

## Mission

Only the intended, verified endpoints should be able to decrypt private messages. The server should transport ciphertext and never hold users' private messaging keys or plaintext conversations. No master decryption key or plaintext fallback.

## Development

Development begins with the `v0` branch: isolated networking and cryptography experiments, documentation, and small incremental implementations. See the [v0 branch](https://github.com/AditHash/silentwired/tree/v0) for the development plan once available.

Production cryptography must use established, reviewed protocols and implementations. A public launch is optional and depends on security review, reliability, privacy and operational readiness. No security guarantees are claimed at this stage.

License and production technology choices are pending.
