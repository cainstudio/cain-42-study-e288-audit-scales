# e288-audit-scales-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000251 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T15:50:09Z |
| Merkle root | `49adddbbf9e8c3d9c2cf43c7d16d2754e3d227cde5dc4560ebfb26e5f1c301b9` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e288-audit-scales-2026-11-25/`.

## Contents

- `E288_ACCEPTANCE_REGISTRY.json`
- `E288_DEVIATIONS.json`
- `E288_EXTERNAL_REVIEW_STATUS.json`
- `E288_FINAL_REPORT.md`
- `E288_LIMITATIONS.md`
- `E288_MANIFEST.json`
- `E288_NEXT_PLAN.md`
- `E288_OMEGA_SEAL.json`
- `E288_PREREGISTRATION.json`
- `E288_PREREGISTRATION_FREEZE.json`
- `E288_PUBLIC_SUMMARY.md`
- `E288_RUN_REPORT.json`
- `E288_SALT_REVEALED.json`
- `E288_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e288_offline.py`
