# Workflow Recovery Decisions knowledge pack

**Knolo Open-Source Challenge, Lane 3**, [challenge #294](https://github.com/HiveForensics-AI/knolo-core/issues/294). Entrant: Eric Gilligan / Runtime Forge. AI-assisted development by Martin (OpenAI), reviewed by Eric, who confirmed the right to publish this original contribution under Apache-2.0. The pack is intentionally small and has no proprietary or private corpus.

Three original educational notes describe separate operational decisions: deduplicate completed schedule keys; renew a stopped authorized read-only observation; reconcile a possibly landed effect before replay while independently eligible work continues. These are generic synthetic examples, not evidence that a real task ran or was authorized. Knolo's portable receipt verifies query replay and pack integrity; it does not establish truth, production permissions, or task completion.

## Pinned image and actual verification

- SHA-256: `e5093270dbad8a12b856fa960397ae3a82c9cd136b4244b199a476dfbc89b380`
- stateRoot: `sha256-459069064288e4c5fe9a876d4b5829a1f5e299749fcbf66528ab055d64368e40`
- Native tools: @knolo/cli 6.2.14, @knolo/box 0.1.4, @knolo/mcp 0.2.7. Actual local receiver mount, no model call and no hosted service.

| Query | Receipt | Actual export / verify / cite |
|---|---|---|
| amber schedule deduplication | qr_a732657185f64f0996caf516 | 0 / 0 / 0 |
| cobalt observation renewal | qr_16398679af184288a97fe7ec | 0 / 0 / 0 |
| jade independent continuation | qr_e21e1d7933224cf1b0f6e276 | 0 / 0 / 0 |

Each returned one matching synthetic note. All three redacted receipt bundles independently verified against the same exact bytes and stateRoot. A one-byte modified image was rejected (digest mismatch, exit 1); the actual negative log is included.

## Verify locally

Use Node 22+ and a fresh directory. The pinned tools lockfile is in `tools/`; install only these dependencies. No model/account/credentials required.

```sh
npm ci --ignore-scripts --no-audit --no-fund --prefix tools
KNOLO="$PWD/tools/node_modules/.bin/knolo"
for case in duplicate observation uncertain; do
  "$KNOLO" receipt verify "receipts/$case.receipt.json" --pack image/skills.v5
  "$KNOLO" receipt cite "receipts/$case.receipt.json" --pack image/skills.v5
done
```

To build from source, follow the [official pack-share and mount guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/pack-share-mount.md) with an isolated fresh HOME. Use the three directories under `source/` as skills; create an empty managed-skills directory. Do not include private memory or transcripts. Use `knolo-box init`, `build`, and `export` with Apache-2.0; mount a copy using the image's own new native pin and policy and query the three phrases above. Follow the [receipt bundle guide](https://github.com/HiveForensics-AI/knolo-core/blob/main/docs/guides/receipt-bundle.md) to export redacted bundles, verify and cite. New builds may have different byte digests; the archived receipts are for the exact archived image.

This submission uses Knolo as published, with no changes to its runtime behavior. Licence: Apache-2.0.
