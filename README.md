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
| 2026-12-11 | 99 | 8263–8361 | `34b8bf048ef9801a` | [2026-12-11.json](roots/2026-12-11.json) |
| 2026-12-10 | 99 | 8164–8262 | `596346e51fd5225b` | [2026-12-10.json](roots/2026-12-10.json) |
| 2026-12-09 | 99 | 8065–8163 | `3085d8c37f6e4b7e` | [2026-12-09.json](roots/2026-12-09.json) |
| 2026-12-08 | 99 | 7966–8064 | `a05e25a6b8b9cfcf` | [2026-12-08.json](roots/2026-12-08.json) |
| 2026-12-07 | 99 | 7867–7965 | `f349b324daa0e016` | [2026-12-07.json](roots/2026-12-07.json) |
| 2026-12-06 | 99 | 7768–7866 | `afb86bae81a2ad91` | [2026-12-06.json](roots/2026-12-06.json) |
| 2026-12-05 | 99 | 7669–7767 | `42b8f453ba7b4494` | [2026-12-05.json](roots/2026-12-05.json) |
| 2026-12-04 | 99 | 7570–7668 | `2c59c9e91232ce63` | [2026-12-04.json](roots/2026-12-04.json) |
| 2026-12-03 | 99 | 7471–7569 | `a4d3c121cfd63218` | [2026-12-03.json](roots/2026-12-03.json) |
| 2026-12-02 | 99 | 7372–7470 | `3100e1940ccd19aa` | [2026-12-02.json](roots/2026-12-02.json) |
| 2026-12-01 | 99 | 7273–7371 | `6039624ae968d1d2` | [2026-12-01.json](roots/2026-12-01.json) |
| 2026-11-30 | 99 | 7174–7272 | `d8926e3f51a7a826` | [2026-11-30.json](roots/2026-11-30.json) |
| 2026-11-29 | 99 | 7075–7173 | `1e49585944668d69` | [2026-11-29.json](roots/2026-11-29.json) |
| 2026-11-28 | 99 | 6976–7074 | `44963cf1de884da9` | [2026-11-28.json](roots/2026-11-28.json) |
| 2026-11-27 | 99 | 6877–6975 | `5273303bddab60c1` | [2026-11-27.json](roots/2026-11-27.json) |
| 2026-11-26 | 99 | 6778–6876 | `b5e8ec6ed35d8f30` | [2026-11-26.json](roots/2026-11-26.json) |
| 2026-11-25 | 99 | 6679–6777 | `7d0899b2f01ea9b0` | [2026-11-25.json](roots/2026-11-25.json) |
| 2026-11-24 | 99 | 6580–6678 | `62f3a29187adc5cd` | [2026-11-24.json](roots/2026-11-24.json) |
| 2026-11-23 | 99 | 6481–6579 | `3ac14ec55d1298dc` | [2026-11-23.json](roots/2026-11-23.json) |
| 2026-11-22 | 99 | 6382–6480 | `35af993c4e16676f` | [2026-11-22.json](roots/2026-11-22.json) |
| 2026-11-21 | 99 | 6283–6381 | `195794c413005608` | [2026-11-21.json](roots/2026-11-21.json) |
| 2026-11-20 | 99 | 6184–6282 | `9282a546044147ed` | [2026-11-20.json](roots/2026-11-20.json) |
| 2026-11-19 | 99 | 6085–6183 | `21c00f2c5246ebb2` | [2026-11-19.json](roots/2026-11-19.json) |
| 2026-11-18 | 99 | 5986–6084 | `4f1fd390cad95b3c` | [2026-11-18.json](roots/2026-11-18.json) |
| 2026-11-17 | 99 | 5887–5985 | `d447dc4dc777768f` | [2026-11-17.json](roots/2026-11-17.json) |
| 2026-11-16 | 99 | 5788–5886 | `386ba071984dd573` | [2026-11-16.json](roots/2026-11-16.json) |
| 2026-11-15 | 99 | 5689–5787 | `c610592ac1c750db` | [2026-11-15.json](roots/2026-11-15.json) |
| 2026-11-14 | 99 | 5590–5688 | `d50ecd84d0977963` | [2026-11-14.json](roots/2026-11-14.json) |
| 2026-11-13 | 99 | 5491–5589 | `60eae969ed062361` | [2026-11-13.json](roots/2026-11-13.json) |
| 2026-11-12 | 99 | 5392–5490 | `18bcccdba70d81bf` | [2026-11-12.json](roots/2026-11-12.json) |
| … | | | | 70 older file(s) in `roots/` |
<!-- roots-table:end -->
