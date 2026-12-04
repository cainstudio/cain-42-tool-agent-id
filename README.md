# CAIN-42 service — agent-id

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

AgentID -- a hosted, signed agent-identity and delegation-token issuer.

**Status:** prototype service · **tests:** 1 test files, `============================== 12 passed in 2.60s ==============================` on this host.

## API

| Method | Path |
|---|---|
| GET | `/health` |
| GET | `/metrics` |
| POST | `/v1/tokens` |
| POST | `/v1/tokens/verify` |
| POST | `/v1/tokens/revoke` |
| GET | `/v1/public_key` |

## What is verified

- The service's own test suite passes: `python3 -m pytest -q` → `============================== 12 passed in 2.60s ==============================` (recorded in `VERIFICATION.json`).
- The API list above is read from the source at build time.

## What is not

- The source is withheld (FIRME AI CORPORATION IP), so a third party cannot re-run these tests from this repository.
- This is **not** a third-party audit, not a production SLA, not SOC 2 and not a certification.
- No customer deployment is claimed.

## Related sealed evidence

- `e234-governed-nonidentity-2026-11-24` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e235-coverage-nonidentity-2026-11-24` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `e402c-identity-regeneration-2026-11-26` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)
- `real-memory-multi-agent-2026-11-29` — see [cain-42-rsi-evidence](https://github.com/cainstudio/cain-42-rsi-evidence)

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
