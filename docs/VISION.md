# Vision

SilentWired begins as a personal learning project focused on confidential one-to-one messaging, inspired by privacy-first messengers. A future public launch is optional.

## Non-negotiable design goals

- End-to-end encryption by default for private messaging, with no downgrade path.
- Only intended, verified client endpoints hold decryption keys.
- The server must not hold plaintext chat content or a master decryption key.
- Minimize retained metadata; define deletion and backup policies explicitly.
- Clearly distinguish demonstrated security from aspirations.

## Initial non-goals

Groups, channels, calls, social feeds, bots, large-scale distributed infrastructure and commercialization. Start with two clients and a relay, using test data only.
