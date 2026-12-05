# Tibia Foundry data

Public datasets of the Tibia Foundry character tracker, published automatically. Do not edit: every publication
replaces this repository's content.

Source: [TibiaData](https://tibiadata.com/), collected by Tibia Foundry.

- `manifest.json` - read it first: the publication id and every dataset's version, file count, sizes and update time.
- `files.json.gz` - every file with the sha256 of its JSON.
- `v1/<file>.json.gz` - the datasets (gzip-compressed JSON, the same shapes as the tracker API's answers).
- `v1/history/` - closed months and years are final and never rewritten.

Publication 6616e9dac721132e, 2026-12-05T18:51:15Z.
