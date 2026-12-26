# ARYX Core — 2027 Worldwide Genesis Release

**Live Countdown & Offline Verification Challenge:** https://arixjp.github.io/aryx-genesis-2027/  
**Architect & IP Owner:** inż. Ariel Wiktor Ziajkiewicz — Ziajkiewicz Intelligence Studios (`ariel@ziajkiewicz.dev`)

---

## Worldwide Offline Auditor Verification Challenge (`2027-01-01 00:00:00 UTC`)

**ARYX Core** is a 100% self-hosted, sovereign cryptographic WORM evidence ledger designed for **DORA, NIS2, and EU AI Act** compliance — zero SaaS lock-in, zero telemetry, zero server trust required for external auditors.

Verify the sample Auditor Evidence Bundle completely offline using **pure Python 3 stdlib** (zero external dependencies):

```bash
unzip ARYX_SAMPLE_AUDITOR_BUNDLE.zip -d bundle && cd bundle
python verify_bundle.py
```

Expected output:

```text
[VERIFIED OK] blocks=3 merkle_root=a24e3358344610a7394a658d94044cc824eba4bfd647cccb558b0f73b649f209 schema=ARES-EVIDENCE-1.0
```

Then modify **1 single byte** inside `worm_chain.jsonl` and re-run `python verify_bundle.py` to observe immediate fail-closed rejection (`[VERIFICATION FAILED]`).

### Official Checksums
- `ARYX_SAMPLE_AUDITOR_BUNDLE.zip` (`SHA-256`): `cc9b59f91c60b344bd81a915b858ba12ebf3484aac5927d8a06cf7aaec3e5599`
- Expected `Merkle Root (SHA-256d)`: `a24e3358344610a7394a658d94044cc824eba4bfd647cccb558b0f73b649f209`
- Full checksum list: [`SHA256SUMS.txt`](./SHA256SUMS.txt)

---

## Q1 2027 Sovereign PoC Program (5 Slots)
Request a 30-day self-hosted Proof-of-Concept deployment on your own infrastructure: **ariel@ziajkiewicz.dev**

> *Note: This repository hosts only the public static showcase and sample Auditor Evidence Bundle. ARYX Core source code is proprietary (All Rights Reserved).*
