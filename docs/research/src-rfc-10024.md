# RFC 10024 (Hybrid Groups for TLS 1.3)

**Summary**: Source summary of RFC 10024 (August 2026), the specification of the TLS 1.3 hybrid groups, including `X25519MLKEM768`: the code point, share and secret sizes, the checks it requires, and what it says about randomness.

**Sources**: [rfc-10024](sources.md#rfc-10024)

**Last updated**: 2026-11-30

---

## What it is

RFC 10024 defines three hybrid key agreement groups for TLS 1.3 that combine ML-KEM with an ECDHE exchange: `X25519MLKEM768`, `SecP256r1MLKEM768` and `SecP384r1MLKEM1024`. It applies the hybrid framework of RFC 9954 and uses the terminology of RFC 9794 ([rfc-10024 §1, §3](sources.md#rfc-10024)); neither is in this wiki *(needs source)*. It builds on [TLS 1.3 (RFC 9846)](src-rfc-9846.md) and [ML-KEM (FIPS 203)](src-fips-203.md). Our configuration B uses `X25519MLKEM768`.

## Code points

| Group | Value | Recommended | Source |
|-------|-------|-------------|--------|
| `X25519MLKEM768` | 4588 (0x11EC) | Yes | spec, [§7.1](sources.md#rfc-10024) |
| `SecP256r1MLKEM768` | 4587 (0x11EB) | No | spec, [§7.2](sources.md#rfc-10024) |
| `SecP384r1MLKEM1024` | 4589 (0x11ED) | No | spec, [§7.3](sources.md#rfc-10024) |

The pre-standard Kyber768 code points (`X25519Kyber768Draft00`, 25497, and `SecP256r1Kyber768Draft00`, 25498) are obsoleted ([§7.4](sources.md#rfc-10024)). These identifiers are for the final ML-KEM of FIPS 203 ([§7](sources.md#rfc-10024)).

## Sizes for `X25519MLKEM768` (spec)

| Item | Size | Made of | Source |
|------|------|---------|--------|
| Client key share | 1,216 B | 1,184 B ML-KEM-768 encapsulation key + 32 B X25519 | [§4.1](sources.md#rfc-10024) |
| Server key share | 1,120 B | 1,088 B ML-KEM-768 ciphertext + 32 B X25519 | [§4.2](sources.md#rfc-10024) |
| Shared secret | 64 B | 32 B ML-KEM secret, then 32 B X25519 secret | [§4.3](sources.md#rfc-10024) |

In the bytes, the ML-KEM part comes **first** even though the name lists X25519 first; the RFC calls this historical ([§4.1](sources.md#rfc-10024)). The ML-KEM secret goes first so that a FIPS-certified ML-KEM implementation satisfies the key-derivation condition of SP 800-56C ([§5](sources.md#rfc-10024); see [key derivation](key-derivation.md)).

## Checks the RFC requires

- The server checks the client's encapsulation key (FIPS 203 §7.2) and aborts with `illegal_parameter` if it fails.
- The client checks that the ciphertext length matches the group and aborts with `illegal_parameter` if not.
- Any other ML-KEM decapsulation failure aborts with `internal_error`.
- Both ends apply the X25519 all-zero shared-secret check and abort with `illegal_parameter` if it fails.

([§4.2, §4.3](sources.md#rfc-10024)). OpenSSL performs these, not our code. They are candidates for negative tests that are not in T01 to T10 today.

## Randomness

ML-KEM's encapsulation randomness is recovered by the client, so any information it carries about the generator's other outputs is exposed to the peer. A weak random generator therefore leaks more here than in ECDH, where the ephemeral scalars are never disclosed. The RFC tells implementers to follow the RBG guidance ([§6](sources.md#rfc-10024); see [random bit generation](random-bit-generation.md)).

## Caveat

The security analysis relies on the TLS 1.3 message transcript, and the RFC warns that a similar hybridization cannot be assumed secure in other protocols ([§6](sources.md#rfc-10024)). This is about key establishment only; it adds no post-quantum authentication (see [ML-DSA](ml-dsa.md)).

## Related pages

- [OpenSSL TLS 1.3 and the hybrid group](openssl-tls13-hybrid.md)
- [RFC 9846 (TLS 1.3)](src-rfc-9846.md)
- [ML-KEM](ml-kem.md)
- [Hybrid mode](decisions/hybrid-mode.md)
