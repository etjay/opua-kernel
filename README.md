# Opua Kernel (dex.ink)

Distribution of the Opua kernel for `dex.ink` clients (server: `https://dex.ink:11901`).

- Kernel version: 153.0.8010.36
- File: `kernel.zip`
- Size: 179868012 bytes
- SHA256: `ba2df80c7a9f75fe01909c426a0873defbfc73bf4bc6f277827d0b0dfbafc406`

## Integrity
Clients verify the download using the `sha256` + RSA `sig` fields in `meta.json`
(served by the dex.ink server at `GET /api/kernel/info`). The hosting host is **not**
part of the trust chain — authenticity comes from the signature, not the CDN.

## Download
See the Releases page for the `kernel.zip` asset. Supports HTTP Range (206).
