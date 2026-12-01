# Research Wiki Log

Append-only record of every change to the research wiki, newest first. The format is
described in [README.md](README.md#log-entry-format).

## 2026-11-30 — Ingest: RFC 10024 (hybrid groups for TLS 1.3)

- **Source**: `rfc-10024` (Kwiatkowski, Kampanakis, Westerbaan, Stebila, August 2026), docling (38 s, 20,623 characters). Docling dropped the capitalised requirement keywords; requirement strength was not relied on.
- **Created**: `src-rfc-10024.md`.
- **Updated**: `sources.md`, `index.md`, `src-rfc-9846.md`, `openssl-tls13-hybrid.md`, `decisions/hybrid-mode.md` and `random-bit-generation.md`.
- **Contradictions**: none. The key-share sizes in `openssl-tls13-hybrid.md` moved from our estimate to spec, and the server-side growth matches our measurement. The 8 B shortfall on the client side is not explained by the RFC.
- **Gaps**: RFC 9954 (hybrid framework) and RFC 9794 (terminology) are not in the wiki.

## 2026-11-30 — Ingest: RFC 9846 (TLS 1.3)

- **Source**: `rfc-9846` (Rescorla, July 2026), docling (449 s, 310,125 characters). Docling dropped the capitalised requirement keywords from the body text; requirement strength was not relied on.
- **Created**: `src-rfc-9846.md`.
- **Updated**: `sources.md`, `index.md`, `openssl-tls13-hybrid.md` and `decisions/hybrid-mode.md`.
- **Contradictions**: none with existing pages. RFC 9846 obsoletes RFC 8446, so any citation of RFC 8446 for TLS 1.3 is out of date.
- **Gaps**: the RFC does not define the `X25519MLKEM768` group; its defining IETF document is not yet ingested. The mandatory key-exchange groups in §9.1 were scrambled by extraction.

## 2026-10-11 — Ingest: SSD1306 datasheet

- **Source**: `ssd1306-datasheet` (Solomon Systech, Advance Information, Apr 2008), docling (273 s, 265,588
  characters). The I2C section, timing table, GDDRAM, reset state, power sequence and command table were read;
  the initialization flow chart is an image and was not.
- **Created**: `ssd1306.md`.
- **Updated**: `sources.md`, `index.md`, `pico-2.md` and `pico-2-pinout.md` (links).
- **Gaps**: no tested initialization sequence or charge-pump bit values in the text; module-specific supply,
  address and pull-ups are not covered. The document is preliminary and may differ from current modules.
- **Not ingested**: `RP-008307-DS-2-pico-datasheet.pdf` (the RP2040 Pico, not our board).

## 2026-10-11 — Ingest: Pi 4, Pico 2, MPU-6050 datasheets, MPU register map, Pico 2 pinout, RP2350

- **Sources**: `pi-4-datasheet`, `pico-2-datasheet`, `mpu-6050-datasheet`, `rm-mpu-6000a`, `pico-2-pinout`,
  `rp2350-datasheet`. Extraction: docling for the first four (85, 157, 113 and 208 s); the Pico 2 pinout is a
  vector graphic, so its pins were read from a rendered image; the RP2350 datasheet (1,371 pages) was
  dumped with pypdf and read selectively (about 12 sections), because the docling run was too slow.
- **How**: the Pico 2 datasheet, register map, pinout and RP2350 pages were written by subagents, one per
  document. Their numbers and register addresses were spot-checked against the extracted text, and the
  pinout was checked against the rendered poster.
- **Created**: `raspberry-pi-4.md`, `pico-2.md`, `pico-2-pinout.md`, `rp2350.md`, `mpu-6050.md`,
  `mpu-6050-registers.md`.
- **Updated**: `sources.md`, `index.md`, `certificates-and-time.md` (the Pi 4 datasheet lists no RTC).
- **Collisions and corrections**:
  - The file first supplied as the Pico datasheet (`RP-008307-DS-2-pico-datasheet.pdf`) is the original RP2040
    Pico, not the Pico 2, so it was **not** registered or used. It remains in `raw/`.
  - The pinout subagent marked the UART0 pair on pins 16/17 as the default shade; the rendered poster shows
    only pins 1 and 2 as default. Corrected.
  - The register map says the accelerometer's own output rate is fixed at 1 kHz; the datasheet describes a
    programmable output data rate. Both are kept on `mpu-6050.md`.
- **Filled gaps**: the Pico 2 pin numbers and UART0/I2C0 functions (all seven items of our Pico wiring
  confirmed), GPIO levels and 5 V tolerance, I2C pull-ups, UART limits, errata, and the MPU-6050 register
  map. Remaining: which RP2350 stepping the Pico 2 ships (erratum E9 affects A2), the SSD1306 datasheet.
- **Flagged for the team** (no code or rules changed during the ingest): consider recording CPU
  temperature and frequency in every benchmark log (the Pi 4 throttles to stay under 85 C). The Pico's I2C
  bus needs external pull-ups, and an MPU-6050 driver must wake the chip first (it resets asleep).

## 2026-10-11 — Research: Pi OpenSSL, certificates and clock, TCP under loss

- **Sources added**: `arch-arm-pi4-clock-forum` (low trust), `debian-openssl-tracker`,
  `linux-ip-sysctl`, `rfc-6298`, `rpi-docs-rtc`, `rpi-os-trixie-news`, `tc-netem-man`.
- **Created**: `certificates-and-time.md`, `tcp-under-loss.md`.
- **Updated**: `openssl-tls13-hybrid.md` (measured sizes, T04 result, Pi OS note), `sources.md`,
  `index.md`.
- **Findings**: Debian 13 (the base of current Raspberry Pi OS) ships OpenSSL 3.5.7, so a source build may
  be unnecessary (to be checked on a Pi); the official Raspberry Pi docs name only the Pi 5 as having an RTC;
  a lost SYN costs at least 1 s and a dead TCP connection can go unnoticed for about 15 minutes by
  default.
- **Our own measurements** (message sizes, T04 and clock tests on a development machine) went into
  `docs/results.md`, not the wiki.
- **Weak spots**: the Pi 4 RTC claim rests on forum posts; the netem direction behaviour and the Linux
  minimum RTO are not sourced.

## 2026-10-10 — Ingest: OpenSSL 3.5.9 source tree

- **Source**: `openssl-3-5-9`, a shallow clone of tag `openssl-3.5.9` read in a scratch folder
  (docs, `CHANGES.md`, `NEWS.md`, `INSTALL.md`, demos and the ML-KEM and TLS code). The tag
  signature was not verified.
- **Created**: `openssl-tls13-hybrid.md`.
- **Updated**: `sources.md`, `index.md`.
- **Findings**: the 3.5 default group list is hybrid-first, so configuration A must set the
  group explicitly; `s_time` has no group option and `speed` has no ML-KEM entry, so T10 needs our
  own benchmark client; the hybrid key shares are about 1,216 B and 1,120 B (estimates).
- **Not covered**: Raspberry Pi OS's OpenSSL version, Pi build time, certificates and the Pi
  clock, TCP under loss.

## 2026-10-10 — Decisions closed by the advisor (scope change)

- **No new sources.** The advisor's email set the final scope: the Build Guide governs,
  TLS 1.3 replaces the custom handshake, Ascon is a later research extension only.
- **Updated**: `decisions/radio-link.md` (Decided: Wi-Fi AP),
  `decisions/handshake-auth.md` (Decided: pinned classical certificate, no ML-DSA),
  `decisions/hybrid-mode.md` (Decided: hybrid is configuration B),
  `decisions/kdf-construction.md` (Superseded: TLS 1.3 key schedule), `open-questions.md`
  (scope note, Q14 answered), `index.md`, `ml-kem.md` (link fix).
- **Archive**: the custom stack was removed from `main` (tag `custom-stack-v1`). Wiki
  pages that mention `kem.h`, `kdf.c` or the shim describe archived code; `ml-kem.md` had its
  broken link to `kem.h` replaced.
- **Index**: added a relevance table (current, extension background, out of scope).
- **Not yet in the wiki**: the Build Guide and the Research Guide. They should be ingested
  with `/ingest`.

## 2026-10-08 — Ingest: 11 sources (radio, authentication, randomness and keys, MAVLink)

- **Sources**: `sx1276-datasheet`, `rfd900-datasheet`, `lorawan-rp-1-0-3`, `fips-204`,
  `expressvpn-pq-wireguard-guide`, `sp-800-90a`, `sp-800-90b`, `sp-800-90c`,
  `sp-800-133r3-ipd`, `sp-800-57pt1`, `mavlink2-guide`.
- **Extraction**:
  - All PDFs were extracted one at a time with docling.
  - SP 800-133r3 needed **pdfplumber** (docling failed silently).
  - The SX1276 time-on-air formulas were not decoded. A subagent recovered them from
    the PDF text layer, and they were verified against the LoRaWAN payload tables and
    an independent recomputation.
  - `mavlink2-guide` is markdown and was read directly.
- **Analysis**: three subagents analysed the radio, authentication and RBG/key groups in
  parallel and reported back. Their key claims were spot-checked against the extracted
  text. Pages were written after the user approved the combined takeaways.
- **Created**: `lora.md`, `sik-radios.md`, `ml-dsa.md`, `random-bit-generation.md`,
  `key-management.md`, `mavlink.md`, `src-sx1276-datasheet.md`,
  `src-rfd900-datasheet.md`, `src-lorawan-rp-1-0-3.md`, `src-fips-204.md`,
  `src-expressvpn-pq-wireguard-guide.md`, `src-sp-800-90.md` (one page for 90A/B/C),
  `src-sp-800-133r3-ipd.md`, `src-sp-800-57pt1.md`, `src-mavlink2-guide.md`.
- **Updated**:
  - `decisions/radio-link.md`: rewritten with handshake-time estimates per link and a
    tentative recommendation (UDP + netem with SiK-like, LoRa SF7 and LoRa SF10
    profiles).
  - `decisions/handshake-auth.md`: rewritten with ML-DSA sizes, the signer-role issue,
    a static-KEM option and a tentative PSK recommendation.
  - `decisions/kdf-construction.md`, `decisions/hybrid-mode.md`.
  - `open-questions.md`: Q4 and Q7 answered; new evidence for Q1, Q5 and Q10; Q11–Q18
    added.
  - `rekeying.md`, `ml-kem.md`, `ascon.md`, `key-derivation.md`, `kem-usage.md`,
    `index.md`, `sources.md`.
- **Collisions / contradictions**:
  - The ExpressVPN guide is not the academic PQ-WireGuard paper and contains a factual
    error. The user chose to keep it with a low-trust label.
  - SP 800-133r3 (draft) §5.3 is stricter than SP 800-227 §4.6.2 on combining keys.
    Both are recorded.
  - SP 800-57's strength table literally rates a ~253-bit curve at 112 bits (Q10).
- **Flagged for the team** (not changed during the ingest):
  - Add a rule that epoch n+1 keys are never derived from epoch n keys.
  - Pin and record radio settings in experiment configs (Q18).
  - Fragment header size (Q16).

## 2026-10-08 — Ingest: SP 800-227, SP 800-232, SP 800-56C Rev. 2

- **Sources**: `sp-800-227`, `sp-800-232` and `sp-800-56c`, all extracted with docling by a
  subagent, which analysed them and reported back; the pages were then written after
  the user reviewed the takeaways.
  - SP 800-227: the key-combiner and KC-key-split formulas weren't decoded; the prose
    covers both.
  - SP 800-232: undecoded formulas are only in the pseudocode.
  - SP 800-56C: clean.
  - Key claims were spot-checked against the extracted text.
- **Created**: `src-sp-800-227.md`, `src-sp-800-232.md`, `src-sp-800-56c.md`, `ascon.md`,
  `key-derivation.md`, `kem-usage.md`, `rekeying.md`, `open-questions.md`,
  `decisions/handshake-auth.md`.
- **Updated**:
  - `decisions/kdf-construction.md`: main evidence; Ascon-XOF128 not approved; HKDF and
    SHA3/KMAC approved.
  - `decisions/hybrid-mode.md`: approved combiners, the naive-combiner pitfall, X-Wing.
  - `decisions/radio-link.md`: 16-byte tag overhead; truncation trade-off.
  - `ml-kem.md`: key confirmation now sourced; single-use ephemeral keys.
  - `src-fips-203.md`, `index.md`, `sources.md`.
- **Collisions / contradictions**: no page collisions. One tension was recorded rather
  than resolved: "Ascon-XOF128 KDF" (README option) vs not approved by SP 800-56C /
  SP 800-232 §6. It is open question Q1/Q2.
- **Questions recorded**: Q1–Q10 in `open-questions.md`, for the team to answer later.

## 2026-10-08 — Ingest: FIPS 203 (ML-KEM standard)

- **Source**: `fips-203` (`raw/NIST.FIPS.203.pdf`), extracted with docling. The prose and
  Tables 1–3 were clean; some §3.2/§4.1 formulas weren't decoded, and none were needed.
- **Created**: `ml-kem.md`, `src-fips-203.md`, `decisions/kdf-construction.md`,
  `decisions/hybrid-mode.md`.
- **Updated**: `decisions/radio-link.md` (handshake payload per mode), `index.md`,
  `sources.md`.
- **Collisions / contradictions**: none. Checked our `KEM_MAX_*` constants in
  `src/crypto/kem.h` against Table 3: they match ML-KEM-1024.
- **Flagged for the team** (not changed during the ingest): the handshake needs key
  confirmation because of implicit rejection; CONTRIBUTING crypto rule 3 should name
  `src/crypto/` as the module boundary; whether `getrandom()` is an approved RBG goes
  in the threat model.

## 2026-10-08 — Tooling: wiki created

Set up the research wiki, adapted from the maintainer's personal LLM wiki.

- **Created**: `README.md` (schema), `index.md`, `sources.md`, `log.md`,
  `decisions/radio-link.md` (first decision page, no sources yet).
- **Linter**: `scripts/wiki_lint.py`.
- **Source drive**: `C:\Users\balta\OneDrive\PQC_SOURCES\` (`raw/`, `extracted/`).

