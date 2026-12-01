# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `deeta` | データ | data — JSON and YAML parsed (`parse(text, :yaml)`: YAML 1.2, core schema, held to yaml-rust2 by `blue-lang-yaml-diff`), read safely, written as JSON or YAML | 2026-08-03 | KEEP_WITH_NOTE | Katakana loanword for *data*, spelled with the full three mora `deeta` rather than the two-mora `deta` because **`deta` is a substring of the fleet's dense `data-` English words** (`dataset`, `datadog`, `data-plane`) and every `data`-prefixed identifier a search returns; `deeta` is contained in none of them. **Measured 2026-08-03** over `~/code/github/pleme-io/`: `deeta` = 6 hits — 5 inside blue, 1 base64 payload inside vendored `caixa-jpeg-decoder/jpeg-decoder.caixa.lisp` (the `emoji` noise class, not a live primitive). 0 fleet repos, 0 vocabulary entries. The GLOSS is the dense half — bare "data" would be the `kōshi` failure — so it is pinned to the JSON surface, and no live vocabulary entry glosses a primitive as just "data" (`dialeto`, `urdume`, `crivo` all carry specific data-*glosses*). Depends on nothing: the json primitives are runtime layer 4, so this is the leaf of leaves. 1 importer (zenbu). |
