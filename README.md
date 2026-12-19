# JQ Freeman Labs: research ledger anchors

This is a public, append-only record of fingerprints from JQ Freeman Labs' private research ledger. That ledger holds pre-registered hypotheses, forward forecasts and their scored outcomes.

Each row in `anchors.csv` contains:

- `snapshot_sha256`: the SHA-256 of a ledger snapshot file.
- `ledger_head`: the hash of the last entry in that snapshot. Each entry in the ledger includes the hash of the entry before it.
- `tsa_time`: the time Sectigo's RFC 3161 timestamp authority signed that SHA-256.
- `tsr`: the signed timestamp token, stored in `tsr/`.

The ledger itself is private and is not in this repo. If we publish a result later, we will release the matching snapshot. You can then check that its SHA-256 matches a row here, and verify the token with:

```
openssl ts -verify -data SNAPSHOT.jsonl -in tsr/FILE.tsr -CAfile <Sectigo TSA chain>
```

That proves the hypothesis or forecast existed before the stated time. Because this history is public, we also can't quietly keep a second chain.

Research only. Not investment advice.
