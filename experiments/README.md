# Isolated learning experiments

These experiments are not production code. Bind local services to loopback by default, use synthetic data and never reuse demonstration keys.

## Experiment 01 — TCP echo

Build a small TCP server and two terminal clients using the standard library. Learn connection lifecycle, byte streams, framing (TCP does not preserve application message boundaries), partial reads, coalesced writes, disconnects and backpressure.

Acceptance: two clients can connect and exchange test data; split and combined writes are handled correctly once framing is introduced; disconnects do not crash the server. Document observations before moving to a WebSocket relay.

Later: isolated AEAD and authenticated key-exchange demonstrations, then evaluate production protocol libraries. No experimental crypto should be promoted into the product.
