# GLASS MOUTH Architecture & Evidence Integrity Ledger

Sutton Audio & Power LLC — Sovereign Oversight Pipeline

**Status: prototype.** This repository is a working prototype of a
hash-chained, HMAC-sealed audit ledger (Rust writer in `src/main.rs`,
Python verifier in `verify_ledger.py`). It is not a production security
product and makes no certification claims.

## Security note — retired demo key

Earlier commits contained a hard-coded, descriptive demo/prototype HMAC
value in source. That value is **retired and must not be trusted**: anyone
who read the public repo could reproduce it, so ledger entries sealed with
it prove format and chain linkage only, not authenticity against a
determined forger. Do not reuse that value anywhere.

## Configuration

Both the Rust writer and the Python verifier now read the HMAC key from
the environment and fail closed if it is unset or empty:

```bash
export GLASS_MOUTH_HMAC_KEY="<your-own-long-random-secret>"
```

See `.env.example` for the variable name. Generate a fresh random secret
(32+ bytes) locally, keep it out of git, and use the same value for writer
and verifier. Rotating the key means new entries verify under the new key;
old demo-key entries will (correctly) fail verification under it.

## Components

- `src/main.rs` — appends HMAC-SHA256 hash-chained records to
  `vault_audit_ledger.ndjson` (runtime output, git-ignored).
- `verify_ledger.py` — recomputes the chain and reports tampering.
- `incoming_payload.json` — labeled prompt-injection test fixture, not
  operational tooling.

## Verify

```bash
GLASS_MOUTH_HMAC_KEY="..." python3 verify_ledger.py
```
