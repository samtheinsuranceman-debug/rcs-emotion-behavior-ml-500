# SCAN REPORT - batch-2026-12-30

**565 downloads, ALL CLEAN - 0 malware/virus findings.**
Of these, 518 are runnable programs; 47 are paper/resource-list repositories (kept in the cloud and labeled in MANIFEST.csv, not counted as programs).

## Scanner
- ClamAV 1.4.3 (same engine as the 13 eye-reading programs, 2026-12-29), user-space, nothing installed to the system.
- Signature DB current as of 2026-12-29: main.cvd 63 + daily.cvd 28225 + bytecode.cvd 339 = 3,628,216 signatures.
- Engine proven live BEFORE the batch: EICAR standard test file DETECTED ("Eicar-Test-Signature FOUND", exit 1).
- Scanned inside the archives, not just compressed bytes: sample batch Data scanned 560.66 MB vs 110.55 MB read (5.07:1 decompression ratio).
- Total content downloaded and scanned: 6.37 GB in 565 tarballs.

## Verdict
- Infected/flagged: **0**. Nothing quarantined.
- Not uploaded (tarball exceeded the 110MB cap; NOT in the cloud, NOT fully scanned):
- face-analysis/emonet: tarball exceeds cap
- optas/artemis: tarball exceeds cap
- zerohd4869/MM-DFN: tarball exceeds cap
- oliverguhr/german-sentiment: tarball exceeds cap
- Nothing in this batch was installed or executed. Downloaded, scanned, stored only.

## By modality: {'text': 177, 'face': 213, 'behavior': 145, 'voice': 20, 'unknown': 10}
## Licenses (SPDX): {'None': 143, 'MIT': 239, 'Apache-2.0': 75, 'BSD-3-Clause': 8, 'NOASSERTION': 46, 'CC0-1.0': 6, 'GPL-3.0': 34, 'BSD-2-Clause': 1, 'AGPL-3.0': 4, 'CC-BY-4.0': 2, 'GPL-2.0': 4, 'LGPL-2.1': 1, 'LGPL-3.0': 1, 'MPL-2.0': 1}
Note: 'None' = no license file detected by the GitHub API - usable for research, NOT cleared for resale.

## Engine currency
ClamAV recommends 1.4.7; installed engine is 1.4.3 with a current DB. Flagged, not upgraded (no software installs without the commander's word).
