# Sources

Registry of every source the wiki cites. Pages cite a source by linking to its ID here:
`[fips-203](sources.md#fips-203)`. The PDFs live on the maintainer's OneDrive
(`PQC_SOURCES\raw\`) and are not in git; use the URL to get your own copy.

IDs are lowercase with hyphens, and they never change once used, because pages link to
them. Add new sources in alphabetical order by ID.

Entry format:

```markdown
### <id>

- **Title**: Full title
- **Authors / org**: …
- **Year**: …
- **URL / DOI**: …
- **Licence**: Public domain (US gov) | Copyrighted: paraphrase only | CC-BY … | …
- **File**: `raw/<filename>` (on the source drive)
- **Ingested**: YYYY-MM-DD, extraction backend
```

---

### arch-arm-pi4-clock-forum

- **Title**: Forum threads "system time resets to incorrect time after reboot" and "systemd-timesyncd is unreliable on Raspberry Pi 4 (aarch64)"
- **Authors / org**: Arch Linux ARM forum users. **User reports, not authoritative; low trust; Arch Linux ARM, not Raspberry Pi OS**
- **Year**: 2021 and later
- **URL / DOI**: https://archlinuxarm.org/forum/viewtopic.php?p=68356 and https://archlinuxarm.org/forum/viewtopic.php?p=67275
- **Licence**: Copyrighted: paraphrase only
- **File**: none (web)
- **Ingested**: 2026-10-11, read from search summaries only; the threads themselves were not opened

### debian-openssl-tracker

- **Title**: Debian Security Tracker, source package `openssl` (available versions per release)
- **Authors / org**: Debian Security Team
- **Year**: 2026 (read 2026-10-11; changes with every update)
- **URL / DOI**: https://security-tracker.debian.org/tracker/source-package/openssl
- **Licence**: Public web page; cite and paraphrase
- **File**: none (web)
- **Ingested**: 2026-10-11, fetched

### expressvpn-pq-wireguard-guide

- **Title**: Post-Quantum WireGuard: A Practical Implementation Guide
- **Authors / org**: Membrey P, Beyel T (writing as ExpressVPN). **Vendor white paper: not peer-reviewed, no citations; low trust**, see [summary](src-expressvpn-pq-wireguard-guide.md)
- **Year**: 2025 (August 5)
- **URL / DOI**: not printed — needs URL
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/Post-Quantum+WireGuard_+A+Practical+Implementation+Guide.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### fips-203

- **Title**: Module-Lattice-Based Key-Encapsulation Mechanism Standard (FIPS 203)
- **Authors / org**: National Institute of Standards and Technology (NIST)
- **Year**: 2024 (published and effective August 13, 2024)
- **URL / DOI**: https://doi.org/10.6028/NIST.FIPS.203
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.FIPS.203.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### fips-204

- **Title**: Module-Lattice-Based Digital Signature Standard (FIPS 204)
- **Authors / org**: National Institute of Standards and Technology (NIST)
- **Year**: 2024 (published and effective August 13, 2024; final)
- **URL / DOI**: https://doi.org/10.6028/NIST.FIPS.204
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.FIPS.204.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### linux-ip-sysctl

- **Title**: IP Sysctl (Linux kernel documentation, `networking/ip-sysctl`)
- **Authors / org**: The Linux kernel community
- **Year**: 2026 (latest kernel docs)
- **URL / DOI**: https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html
- **Licence**: GPL-2.0 documentation; paraphrase and short quotes
- **File**: none (web)
- **Ingested**: 2026-10-11, fetched; only the TCP timer entries were read (first 100,000 of about 130,000 characters)

### lorawan-rp-1-0-3

- **Title**: LoRaWAN 1.0.3 Regional Parameters
- **Authors / org**: LoRa Alliance Technical Committee, Regional Parameters Workgroup
- **Year**: 2018 (Revision A, July 2018, released)
- **URL / DOI**: not printed — needs URL
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/lorawan_regional_parameters_v1.0.3reva_0.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### mavlink2-guide

- **Title**: Guide to MAVLink2
- **Authors / org**: MAVLink project (author not printed)
- **Year**: Not printed
- **URL / DOI**: not printed — needs URL (believed to be the `MAVLink2.md` guide from the MAVLink/pymavlink repositories; confirm)
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/MAVLink2.md` (on the source drive)
- **Ingested**: 2026-10-08, none (markdown, read directly)

### mpu-6050-datasheet

- **Title**: MPU-6000 and MPU-6050 Product Specification
- **Authors / org**: InvenSense (TDK)
- **Year**: 2013 (Revision 3.4, 19 Aug 2013)
- **URL / DOI**: https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/ps-mpu-6000a-00-mpu-6000-and-mpu-6050-datasheet.pdf` (on the source drive)
- **Ingested**: 2026-10-11, docling

### openssl-3-5-9

- **Title**: OpenSSL 3.5.9 source tree: manual pages (`doc/`), `CHANGES.md`, `NEWS.md`, `INSTALL.md`, demos and code, read at tag `openssl-3.5.9` (commit `45e844fa2a14ec92d146bd8f5778ac130b6625fb`, 29 Sep 2026)
- **Authors / org**: The OpenSSL Project
- **Year**: 2026
- **URL / DOI**: https://github.com/openssl/openssl/tree/openssl-3.5.9 (rendered manual pages: https://docs.openssl.org/3.5/)
- **Licence**: Apache-2.0 (`LICENSE.txt`); paraphrase and cite file paths
- **File**: none; shallow clone of the tag, read in a scratch folder. The tag signature was **not** verified
- **Ingested**: 2026-10-10, read directly (no extraction needed)

### pi-4-datasheet

- **Title**: Raspberry Pi 4 Model B Datasheet (RP-008341-DS-1), Release 1.1
- **Authors / org**: Raspberry Pi Ltd
- **Year**: 2024 (March)
- **URL / DOI**: https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-datasheet.pdf
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/RP-008341-DS-1-raspberry-pi-4-datasheet.pdf` (on the source drive)
- **Ingested**: 2026-10-11, docling

### pico-2-datasheet

- **Title**: Raspberry Pi Pico 2 Datasheet: An RP2350-based microcontroller board (RP-008299-DS-3, Release 5, build date 03/07/2026)
- **Authors / org**: Raspberry Pi Ltd
- **Year**: 2026 (copyright 2022-2026; first release 2024)
- **URL / DOI**: https://datasheets.raspberrypi.com/pico/pico-2-datasheet.pdf
- **Licence**: Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND), as printed in the colophon; paraphrase only
- **File**: `raw/RP-008299-DS-3-pico-2-datasheet.pdf` (on the source drive)
- **Ingested**: 2026-10-11, docling (the pinout figures are images and did not extract)

### pico-2-pinout

- **Title**: Raspberry Pi Pico Pinout, for Pico 1 and Pico 2 (poster RP-008301-DS-1)
- **Authors / org**: Raspberry Pi Ltd
- **Year**: not printed on the page
- **URL / DOI**: https://datasheets.raspberrypi.com/pico/Pico-2-Pinout.pdf
- **Licence**: Copyrighted: paraphrase only (no licence text on the page)
- **File**: `raw/RP-008301-DS-1-Pico-2-Pinout.pdf` (on the source drive)
- **Ingested**: 2026-10-11, docling gave only the title and legend; the pin labels are vector outlines, so pins were read from a rendered image of the page (pypdfium2) and checked by the lead

### rfc-10024

- **Title**: RFC 10024, Post-Quantum Traditional (PQ/T) Hybrid Key Agreement Mechanisms for TLS 1.3
- **Authors / org**: Kwiatkowski K (PQShield), Kampanakis P (AWS), Westerbaan B E (Cloudflare), Stebila D (University of Waterloo)
- **Year**: 2026 (August; Standards Track)
- **URL / DOI**: https://www.rfc-editor.org/rfc/rfc10024
- **Licence**: IETF Trust; paraphrase, short quotes only
- **File**: `raw/IETF.RFC10024.pdf`
- **Ingested**: 2026-11-30, docling (20,623 characters, 38 s). The extraction dropped the capitalised requirement keywords (MUST, SHOULD) from the body text, so check the PDF before quoting a requirement's strength

### rfc-6298

- **Title**: RFC 6298, Computing TCP's Retransmission Timer
- **Authors / org**: Paxson V, Allman M, Chu J, Sargent M (IETF)
- **Year**: 2011
- **URL / DOI**: https://www.rfc-editor.org/rfc/rfc6298
- **Licence**: IETF Trust; short quotes
- **File**: none (web)
- **Ingested**: 2026-10-11, fetched; sections 2.1, 2.5, 5.5 and 5.7 read

### rfc-9846

- **Title**: RFC 9846, The Transport Layer Security (TLS) Protocol Version 1.3 (obsoletes RFC 8446)
- **Authors / org**: Rescorla E (IETF, Independent)
- **Year**: 2026 (July; Standards Track)
- **URL / DOI**: https://www.rfc-editor.org/rfc/rfc9846
- **Licence**: IETF Trust; paraphrase, short quotes only
- **File**: `raw/IETF.RFC9846.pdf`
- **Ingested**: 2026-11-30, docling (310,125 characters, 449 s). The extraction dropped the capitalised requirement keywords (MUST, SHOULD, MAY) from the body text, so check the PDF before quoting a requirement's strength

### rfd900-datasheet

- **Title**: RFD900 Radio Modem Data Sheet
- **Authors / org**: RFDesign Pty Ltd
- **Year**: 2013 (dated 31/05/2013 in page footers; no revision printed)
- **URL / DOI**: not printed — needs URL (firmware: github.com/RFDesign/SiK)
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/RFD900 DataSheet.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### rm-mpu-6000a

- **Title**: MPU-6000 and MPU-6050 Register Map and Descriptions, Revision 4.0
- **Authors / org**: InvenSense
- **Year**: 2012 (Revision 4.0, 9 Mar 2012; the page footer says 2011)
- **URL / DOI**: https://invensense.tdk.com/products/motion-tracking/6-axis/mpu-6050/ (product page; a direct link to this PDF was not verified)
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/RM-MPU-6000A.pdf` (on the source drive)
- **Ingested**: 2026-10-11, docling

### rp2350-datasheet

- **Title**: RP2350 Datasheet: A microcontroller by Raspberry Pi (RP-008373-DS-3, Release 8, build date 01/10/2026)
- **Authors / org**: Raspberry Pi Ltd
- **Year**: 2022-2026 (this release 2026)
- **URL / DOI**: https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf
- **Licence**: Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND), as printed in the colophon; paraphrase only
- **File**: `raw/RP-008373-DS-3-rp2350-datasheet.pdf` (on the source drive)
- **Ingested**: 2026-10-11, read selectively (about 12 sections of 1,371 pages) from text dumped with pypdf; the docling run was started but not used, so no extracted `.md` is relied on

### rpi-docs-rtc

- **Title**: Raspberry Pi documentation, "Raspberry Pi hardware", Real Time Clock (RTC) section
- **Authors / org**: Raspberry Pi Ltd
- **Year**: 2026 (read 2026-10-11)
- **URL / DOI**: https://www.raspberrypi.com/documentation/computers/raspberry-pi.html
- **Licence**: Public web page; paraphrase
- **File**: none (web)
- **Ingested**: 2026-10-11, fetched; the section names only the Raspberry Pi 5 as having an RTC

### rpi-os-trixie-news

- **Title**: Raspberry Pi OS based on Debian 13 "Trixie" (news article)
- **Authors / org**: CNX Software (secondary report)
- **Year**: 2025 (6 Oct)
- **URL / DOI**: https://www.cnx-software.com/2025/10/06/raspberry-pi-os-debian-13-trixie/
- **Licence**: Copyrighted: paraphrase only
- **File**: none (web)
- **Ingested**: 2026-10-11, read from search summaries; the Raspberry Pi downloads page lists current trixie images

### sp-800-133r3-ipd

- **Title**: Recommendation for Cryptographic Key Generation (NIST SP 800-133 Rev. 3, initial public draft)
- **Authors / org**: Dang Q, Moody D, Regenscheid A, Silberg H (NIST)
- **Year**: 2026 (April; **initial public DRAFT**, comments April 17 – June 16, 2026)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-133r3.ipd
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-133r3.ipd.pdf` (on the source drive)
- **Ingested**: 2026-10-08, pdfplumber (docling failed)

### sp-800-227

- **Title**: Recommendations for Key-Encapsulation Mechanisms (NIST SP 800-227)
- **Authors / org**: Alagic G, Barker E, Chen L, Moody D, Robinson A, Silberg H, Waller N (NIST)
- **Year**: 2025 (September, final)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-227
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-227.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### sp-800-232

- **Title**: Ascon-Based Lightweight Cryptography Standards for Constrained Devices: Authenticated Encryption, Hash, and Extendable Output Functions (NIST SP 800-232)
- **Authors / org**: Sönmez Turan M, McKay KA, Chang D, Kang J, Kelsey J (NIST)
- **Year**: 2025 (August, final)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-232
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-232.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### sp-800-56c

- **Title**: Recommendation for Key-Derivation Methods in Key-Establishment Schemes (NIST SP 800-56C Rev. 2)
- **Authors / org**: Barker E, Chen L (NIST); Davis R (NSA)
- **Year**: 2020 (August, final, Revision 2)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-56Cr2
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-56Cr2.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### sp-800-57pt1

- **Title**: Recommendation for Key Management: Part 1 – General (NIST SP 800-57 Part 1 Rev. 5)
- **Authors / org**: Barker E (NIST)
- **Year**: 2020 (May, final, Revision 5)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-57pt1r5
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-57pt1r5.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### sp-800-90a

- **Title**: Recommendation for Random Number Generation Using Deterministic Random Bit Generators (NIST SP 800-90A Rev. 1)
- **Authors / org**: Barker E, Kelsey J (NIST)
- **Year**: 2015 (June, final, Revision 1)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-90Ar1
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-90Ar1.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### sp-800-90b

- **Title**: Recommendation for the Entropy Sources Used for Random Bit Generation (NIST SP 800-90B)
- **Authors / org**: Sönmez Turan M, Barker E, Kelsey J, McKay KA (NIST); Baish ML, Boyle M (NSA)
- **Year**: 2018 (January, final)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-90B
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-90B.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### sp-800-90c

- **Title**: Recommendation for Random Bit Generator (RBG) Constructions (NIST SP 800-90C)
- **Authors / org**: Barker E, Kelsey J, McKay K, Roginsky A, Sönmez Turan M (NIST)
- **Year**: 2025 (September, final)
- **URL / DOI**: https://doi.org/10.6028/NIST.SP.800-90C
- **Licence**: Public domain (US gov)
- **File**: `raw/NIST.SP.800-90C.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling

### ssd1306-datasheet

- **Title**: SSD1306 Advance Information: 128 x 64 Dot Matrix OLED/PLED Segment/Common Driver with Controller (the document says it describes a new product and is subject to change)
- **Authors / org**: Solomon Systech
- **Year**: 2008 (the document shows "Apr 2008"; revision not printed on the cover)
- **URL / DOI**: not printed in the document body; manufacturer site http://www.solomon-systech.com (needs a direct link)
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/SSD1306.pdf` (on the source drive)
- **Ingested**: 2026-10-11, docling (273 s, 265,588 characters)

### sx1276-datasheet

- **Title**: SX1276/77/78/79 – 137 MHz to 1020 MHz Low Power Long Range Transceiver (datasheet)
- **Authors / org**: Semtech Corporation
- **Year**: 2020 (Rev. 7, May 2020)
- **URL / DOI**: not printed — needs URL
- **Licence**: Copyrighted: paraphrase only
- **File**: `raw/DS_SX1276-7-8-9_W_APP_V7.pdf` (on the source drive)
- **Ingested**: 2026-10-08, docling (time-on-air formulas recovered from the PDF text layer)

### tc-netem-man

- **Title**: tc-netem(8), Network Emulator manual page
- **Authors / org**: Linux iproute2 project
- **Year**: n/a
- **URL / DOI**: https://www.mankier.com/8/tc-netem (also https://man7.org/linux/man-pages/man8/tc-netem.8.html)
- **Licence**: Free documentation; paraphrase
- **File**: none (web)
- **Ingested**: 2026-10-11, fetched from the mankier mirror
