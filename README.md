<div align="center">

# pre1540-corpus

**A catalogued corpus of everything written before 1540**

![works](https://img.shields.io/badge/works-153%2C022-7a3e1d) ![languages](https://img.shields.io/badge/language%20codes-46-a8642f) ![sources](https://img.shields.io/badge/sources-69-c98d4a) ![cut-off](https://img.shields.io/badge/cut--off-1539-3b2a1a)

</div>

> Training and retrieval data for a counterfactual language model: a model that has never seen the scientific revolution.

The catalogue holds 153,022 works in 46 language codes from 69 sources. Every work has a 22-column metadata record covering date, language, licence and contamination, and no `date_start` in the catalogue is later than 1539.

<p align="center"><img src="figures/catalogue_languages.png" width="62%" alt="The catalogue by language"></p>

*Source code is kept private and is available on request.*

## Why

A model trained only on pre-1540 text can show what reasoning looked like before modern science. That needs a corpus where every text is dated, attributed and free of later knowledge, and that is what this project builds.

## The corpus

| | |
|---|---|
| Catalogued works | 153,022 |
| Original-language works | 149,189 |
| Raw source data | 26 GB |
| Cleaned reading copies | 8.7 GB |
| OCR drafts from manuscript scans | 2,783 |
| Largest groups | Persian 48,108 · Egyptian 24,579 · Arabic 23,135 · Latin 10,102 · Classical Chinese 8,999 |

Sources include Perseus and First1KGreek, Kanripo and CBETA, OpenITI, Ganjoor, the Thesaurus Linguae Aegyptiae, ORACC, SuttaCentral, GRETIL and SARIT, Sefaria, ONCOJ, Universal Dependencies treebanks, and medieval Danish, Swedish, Dutch, Galician-Portuguese, Spanish, French and Old English collections.

<p align="center"><img src="figures/corpus_layers.png" width="95%" alt="Corpus layers"></p>

## Seven rules

1. Originals in `1-raw/` are never edited.
2. Raw data is organised by source, not by century: one source, one folder, one licence.
3. Every source carries its licence; for 51 of 71 raw source folders the licence file is still being added.
4. Every work is one row in `catalog.csv`.
5. The 1540 cut-off and contamination are flagged in metadata, not deleted; filtering happens when a training set is generated.
6. Synthetic material stays in a quarantine layer and never enters training data.
7. Views by century, region, language and domain are generated from the catalogue, not copied.

The clean training core is `pre1540 == true`, `is_original_language == true` and empty `contamination_flags`.

## Quality pipeline

- **Flag, do not delete.** 61,587 rows carry contamination or licence flags; 1,031 post-1540 rows and 1,369 Ming-era rows sit in quarantine files instead of being lost.
- **Date audit** across the whole catalogue, with garbage metrics applied to raw Latin-script scans.
- **Human review:** 562 OCR drafts reviewed with a keep or drop verdict (153 kept, 409 dropped).
- **Snapshots** before bulk changes, and dated quarantine files for removed rows.
- **Documented rejections**, for example a large corpus whose dates are publication years rather than composition years.

**OCR at scale.** The first version called kraken once per page: more than 120 s per cold page against about 20 s with models loaded, and a load average of about 19 on 8 cores. The rewrite loads kraken and the CATMuS medieval model once per process, caps OCR concurrency across processes with a file-lock semaphore and spreads processes over GPUs.

## Encoder experiments

| Method | Outcome | Use |
|---|---|---|
| OCR-noise detection by pseudo-perplexity (LaBerta, 150 clean + 95 noisy Latin texts) | median 2.11 clean vs 5.29 noisy | prioritising human review |
| Duplicate search by sentence embeddings (SPhilBerta, 400 Latin texts) | 669 pairs above cosine 0.80, none above 0.95 | genre clustering |
| Cross-lingual matching (SPhilBerta) | John 1:1 Latin vs Greek cosine 0.975; unrelated pair 0.43 | finding translation pairs |

## Data sources and their terms

Texts come from third-party corpora under their own terms, recorded per work in the `license` and `commercial_ok` columns (CC0, MIT, CC BY, CC BY-SA, non-commercial and research-use licences among them).

---

Copyright © 2026 Serghei Brinza. All rights reserved.
