# Threat model — initial draft

## Assets and trust boundaries

Message plaintext, private identity/session keys, local history, device credentials and metadata. Trust verified client endpoints and their software supply chain; treat the relay, network and server storage as potentially hostile for message confidentiality.

| Threat | Proposed mitigation / limitation |
| --- | --- |
| Network eavesdropping | TLS and authenticated E2EE |
| Server or database compromise | Ciphertext only; private keys remain on endpoints |
| Malicious public-key substitution | Out-of-band identity verification, key-change warnings; evaluate key transparency |
| Tampering and replay | Established authenticated protocol and replay handling |
| Lost or compromised endpoint | OS-backed key storage, device revocation; E2EE cannot protect an actively compromised endpoint |
| Metadata observation | Minimize routing metadata and retention; E2EE does not automatically hide IPs, timing or participants |
| Malicious client update | Review and protect release pipeline; assess signed distribution and reproducibility |
| Delivery disruption and spam | Limits, queue expiry, abuse controls; relay can still deny delivery |

Recipients can copy or share plaintext. Backups, notifications and logs must not bypass encryption. Forward secrecy and post-compromise security are desired protocol properties, not implemented guarantees.

## Validation

Use synthetic messages only. Test wrong keys, altered envelopes, replays, unexpected identity changes and relay inspection. Require independent review before public use.
