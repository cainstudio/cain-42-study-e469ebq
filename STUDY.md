# e469-ebq-experiment-queue-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** A queue that trusts declared value is captured.

| | |
|---|---|
| OMEGA seal | OMEGA-000000817 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T20:56:43Z |
| Merkle root | `6f8d5e64b70419401b460d6887ede5973d41fdf1e2072c2d766ac0aa07a96907` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **EXPERIMENT_QUEUE_GOVERNANCE_SUPPORTED** |
| Files | 22 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e469-ebq-experiment-queue-2026-11-28/`.

## Contents

- `EBQ_ACCEPTANCE_REGISTRY.json`
- `EBQ_DEVIATIONS.json`
- `EBQ_EXTERNAL_REVIEW_STATUS.json`
- `EBQ_FINAL_REPORT.md`
- `EBQ_LIMITATIONS.md`
- `EBQ_MANIFEST.json`
- `EBQ_MEMORY.json`
- `EBQ_NEXT_PLAN.md`
- `EBQ_OMEGA_SEAL.json`
- `EBQ_PREREGISTRATION.json`
- `EBQ_PREREGISTRATION_FREEZE.json`
- `EBQ_PUBKEY.pem`
- `EBQ_PUBLIC_SUMMARY.md`
- `EBQ_RUN_REPORT.json`
- `EBQ_SIGNED_BODY.json`
- `EBQ_TAMPER_RESULTS.json`
- `EBQ_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_ebq_offline.py`
