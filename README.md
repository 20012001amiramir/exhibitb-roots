# EXHIBIT B — daily roots

Every day at 00:05 UTC, the receipts sealed the previous day are hashed into one Merkle root and
that root is committed here. Each file is signed and carries the previous day's root, so the files
form a chain of their own: a root published on the 4th cannot be quietly rewritten on the 9th
without breaking every file after it.

This repository exists so that the record does not live only in our database. If our service
disappears, a receipt you hold still verifies against these files, with our open-source verifier,
offline.

```
roots/
  2026-09-04.json      one signed root per UTC day
  latest.json          a copy of the most recent root
keys.json              the public keys receipts and roots are signed with
```

## Verifying a receipt against a root

```bash
npx exhibitb verify receipt.json --proof proof.json --root roots/2026-09-04.json --keys keys.json
```

`proof.json` comes from the issuer (`/api/receipt/<id>/proof`) and lists the audit path from your
receipt's hash to the day's root. The verifier recomputes the root from your receipt alone and
compares it with the signed file here. Nothing in this repository reveals any document, quotation,
or client material: a root is a hash of hashes.

## Root file format

```jsonc
{
  "v": 1,
  "kind": "exhibitb.root",
  "date": "2026-09-04",
  "first_seq": 1801,          // first receipt sealed that day (null on an empty day)
  "last_seq": 1899,
  "count": 99,
  "root": "<hex sha256>",     // RFC 6962 Merkle root over the day's receipt hashes, in seq order
  "prev_root": "<hex sha256>",
  "head_hash": "<hex sha256>", // hash of the last receipt in the chain at publication time
  "key_id": "eb-root-2026-09",
  "self_hash": "<hex sha256>",
  "signatures": [{ "key_id": "eb-root-2026-09", "alg": "ed25519", "sig": "<base64>" }]
}
```

The canonical form the hashes are taken over, the leaf and node rules, and the verifier's check
order are specified in `spec/RECEIPT.md` of the verifier repository.

## What a root proves, and what it does not

A root proves that a receipt existed, unchanged, on the day the root was published. It says nothing
about whether a cited source is any good, and nothing about the conclusions of the report the
receipt belongs to.

*Attests what was checked, against which sources, at what time. Not a claim of truth.*

## Published roots

Newest first. Every file is signed and carries the previous day's root.

<!-- roots-table:start -->
| Date | Receipts | Seq | Root (sha256, first 16) | File |
|---|---|---|---|---|
| 2027-01-01 | 99 | 10342–10440 | `e62db5a503c02fce` | [2027-01-01.json](roots/2027-01-01.json) |
| 2026-12-31 | 99 | 10243–10341 | `ac2c61967fb42a34` | [2026-12-31.json](roots/2026-12-31.json) |
| 2026-12-30 | 99 | 10144–10242 | `ff37d10444939fff` | [2026-12-30.json](roots/2026-12-30.json) |
| 2026-12-29 | 99 | 10045–10143 | `5da2004cf2bebcf8` | [2026-12-29.json](roots/2026-12-29.json) |
| 2026-12-28 | 99 | 9946–10044 | `a1cb97b40bad3b19` | [2026-12-28.json](roots/2026-12-28.json) |
| 2026-12-27 | 99 | 9847–9945 | `a40a5339e31e1660` | [2026-12-27.json](roots/2026-12-27.json) |
| 2026-12-26 | 99 | 9748–9846 | `1a6a1e9d33f55f39` | [2026-12-26.json](roots/2026-12-26.json) |
| 2026-12-25 | 99 | 9649–9747 | `099af427f15d755b` | [2026-12-25.json](roots/2026-12-25.json) |
| 2026-12-24 | 99 | 9550–9648 | `13ef735f4e74634f` | [2026-12-24.json](roots/2026-12-24.json) |
| 2026-12-23 | 99 | 9451–9549 | `e77dc3ef988b167f` | [2026-12-23.json](roots/2026-12-23.json) |
| 2026-12-22 | 99 | 9352–9450 | `9a5e7514a111b433` | [2026-12-22.json](roots/2026-12-22.json) |
| 2026-12-21 | 99 | 9253–9351 | `a3502581fd1071d7` | [2026-12-21.json](roots/2026-12-21.json) |
| 2026-12-20 | 99 | 9154–9252 | `a720e2f52152f612` | [2026-12-20.json](roots/2026-12-20.json) |
| 2026-12-19 | 99 | 9055–9153 | `1dff7d9a247dfde8` | [2026-12-19.json](roots/2026-12-19.json) |
| 2026-12-18 | 99 | 8956–9054 | `ac6541974ca87363` | [2026-12-18.json](roots/2026-12-18.json) |
| 2026-12-17 | 99 | 8857–8955 | `3c6714ef9b7b1890` | [2026-12-17.json](roots/2026-12-17.json) |
| 2026-12-16 | 99 | 8758–8856 | `dba34b802995cbbd` | [2026-12-16.json](roots/2026-12-16.json) |
| 2026-12-15 | 99 | 8659–8757 | `ae648e94e4ec62e0` | [2026-12-15.json](roots/2026-12-15.json) |
| 2026-12-14 | 99 | 8560–8658 | `951689da64973c7a` | [2026-12-14.json](roots/2026-12-14.json) |
| 2026-12-13 | 99 | 8461–8559 | `3ce925da00ff1453` | [2026-12-13.json](roots/2026-12-13.json) |
| 2026-12-12 | 99 | 8362–8460 | `6a34d64c9e6fdece` | [2026-12-12.json](roots/2026-12-12.json) |
| 2026-12-11 | 99 | 8263–8361 | `34b8bf048ef9801a` | [2026-12-11.json](roots/2026-12-11.json) |
| 2026-12-10 | 99 | 8164–8262 | `596346e51fd5225b` | [2026-12-10.json](roots/2026-12-10.json) |
| 2026-12-09 | 99 | 8065–8163 | `3085d8c37f6e4b7e` | [2026-12-09.json](roots/2026-12-09.json) |
| 2026-12-08 | 99 | 7966–8064 | `a05e25a6b8b9cfcf` | [2026-12-08.json](roots/2026-12-08.json) |
| 2026-12-07 | 99 | 7867–7965 | `f349b324daa0e016` | [2026-12-07.json](roots/2026-12-07.json) |
| 2026-12-06 | 99 | 7768–7866 | `afb86bae81a2ad91` | [2026-12-06.json](roots/2026-12-06.json) |
| 2026-12-05 | 99 | 7669–7767 | `42b8f453ba7b4494` | [2026-12-05.json](roots/2026-12-05.json) |
| 2026-12-04 | 99 | 7570–7668 | `2c59c9e91232ce63` | [2026-12-04.json](roots/2026-12-04.json) |
| 2026-12-03 | 99 | 7471–7569 | `a4d3c121cfd63218` | [2026-12-03.json](roots/2026-12-03.json) |
| … | | | | 91 older file(s) in `roots/` |
<!-- roots-table:end -->
