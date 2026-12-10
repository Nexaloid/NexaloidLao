# NexaloidLao

The **Lao repository** of the Nexaloid tokenizer family. Lao is written without spaces
between words, so segmentation is a lexicon problem: this repository holds the corpus
provenance, the frozen evaluation split, the lexicon and the language pack.

General capability stays in `Nexaloid` (core, pack builder, quality gate) and
`NexaloidData` (generic data tools).

## Status

- **Evaluation**: 122 dev + 119 test sentences from Lao Wikipedia random article
  extracts. The labels are **silver**: `laonlp` 1.3.0 segmentation, not human gold.
  Sentences whose silver tokens split a grapheme cluster are dropped (26 dev, 4 test).
- **Lexicon**: 1,255 entries, frequency + length scored, from the same corpus.
- **Pack**: builds for `lo` (NFC, no case folding) and passes the L1 gate against the
  silver reference: **boundary F1 0.713** vs the cluster baseline **0.171**
  (error reduction 0.654), merge ratio 0.019.
- **Not released.** A silver reference is not a human gold standard; the corpus is
  small (79 articles) and the pack is a pilot until someone reviews the segmentation
  or a human treebank exists. The pilot snapshot is tagged `pilot-v0.1.0`.

## Build and verify

```powershell
cd NexaloidLao
python tools/check_repo.py                 # invariants, no native library needed
python tools/build_pack.py --version 0.1.0 # lexicon -> releases/pack-lo
python tools/check_release.py              # gate against the silver test split
```

`tools/fetch_corpus.py` refetches the Lao Wikipedia extracts (it records a SHA-256
for the download); the tracked gold is a frozen subset, so a refetch does not change it.

## Licence

Code: Apache-2.0. The lexicon and pack derive from Lao Wikipedia (**CC BY-SA 4.0**)
and must carry attribution and share-alike. `laonlp` is Apache-2.0 and contributes
evaluation labels only; it is not shipped. See `NOTICE.md`.
