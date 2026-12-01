# RFC 9846 (TLS 1.3)

**Summary**: Source summary of RFC 9846 (July 2026), the current TLS 1.3 specification that replaces RFC 8446: what changed, what it says about key exchange and downgrade, and what it does not define.

**Sources**: [rfc-9846](sources.md#rfc-9846), [rfc-10024](sources.md#rfc-10024)

**Last updated**: 2026-11-30

---

## What it is

RFC 9846 specifies TLS 1.3. It obsoletes RFC 8446 (and RFCs 5077, 5246, 6961, 7627 and 8422) and updates RFCs 5705 and 6066. It is a **minor, backward-compatible update** that keeps the same protocol version, tightens some requirements and fixes unclear text ([rfc-9846 §1.2](sources.md#rfc-9846)). Cite this RFC, not RFC 8446, for TLS 1.3.

## Changes that matter to us

| Change | Why it matters here |
|--------|---------------------|
| The key-exchange wording is now generic, no longer only (EC)DHE, to reflect KEM-based exchange ([§1.2](sources.md#rfc-9846)) | Lets a KEM such as ML-KEM sit in the handshake. The RFC does **not** define a hybrid group itself (see below) |
| Reusing a key share between connections is forbidden; a receiver must still tolerate a peer that does ([§4.3.8](sources.md#rfc-9846)) | Every benchmark handshake must generate fresh key material. Our T10 design (new connection, full handshake, no resumption) already does |
| The requirement to start a key update before exceeding the key usage limits is stronger, and the number of permitted KeyUpdate messages is limited ([§1.2](sources.md#rfc-9846), [§4.7.3](sources.md#rfc-9846), [§5.5](sources.md#rfc-9846)) | No effect on short Phase 1 handshakes. Relevant to a long-lived telemetry connection in Phase 2 |
| TLS 1.0 and 1.1 may not be negotiated; clients must ignore NewSessionTicket if they do not support resumption ([§1.2](sources.md#rfc-9846)) | We pin TLS 1.3 and turn tickets off anyway |

## Downgrade protection covers versions, not groups

The downgrade mechanism is in the server's random value: a TLS 1.3 server that negotiates TLS 1.2 or below sets the last 8 bytes specially ([§4.2.3](sources.md#rfc-9846)). It protects the **protocol version**. This RFC gives no equivalent protection for the choice of key-exchange group. So a hybrid-only link must refuse a classical group by configuration, which is why the group is pinned on both ends. See [OpenSSL TLS 1.3](openssl-tls13-hybrid.md); our T04 result is in [results.md](../results.md).

## Cipher suite

`TLS_AES_128_GCM_SHA256` is the mandatory-to-implement suite when no application profile says otherwise ([§9.1](sources.md#rfc-9846)), and it is the suite our benchmarks use. The extraction scrambled the sentence on which key-exchange groups are required, so it is not recorded here *(needs source: read §9.1 in the PDF)*.

## What it does not cover

- **The hybrid group `X25519MLKEM768`.** A search of the extracted text for hybrid, ML-KEM and `X25519MLKEM` found nothing. The group is defined in [RFC 10024](src-rfc-10024.md).
- **Post-quantum authentication.** Certificates and signatures are unchanged; see [ML-DSA](ml-dsa.md).

## Related pages

- [OpenSSL TLS 1.3 and the hybrid group](openssl-tls13-hybrid.md)
- [ML-KEM](ml-kem.md)
- [RFC 10024 (hybrid groups)](src-rfc-10024.md)
- [Hybrid mode](decisions/hybrid-mode.md)
