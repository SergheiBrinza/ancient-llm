# pre1540-corpus

A catalogued corpus of texts written before 1540, built as training and retrieval data for a counterfactual language-model experiment: a model that has never seen the scientific revolution. The catalogue holds 153,022 works in 46 language codes from 69 sources, each with a 22-column metadata record covering date, language, licence and contamination. No `date_start` in the catalogue is later than 1539.

## In short

- 153,022 catalogued works; the largest groups are Persian (48,108), Egyptian (24,579), Arabic (23,135), Latin (10,102) and Classical Chinese (8,999).
- 26 GB of raw source data and 8.7 GB of cleaned reading copies; the catalogue is the single index.
- Flag, do not delete: 61,587 rows carry contamination or licence flags; 1,031 post-1540 rows and 1,369 Ming-era rows were moved to quarantine files instead of being lost.
- In a sample test of encoder-based cleaning, median pseudo-perplexity was 2.11 for clean Latin and 5.29 for OCR noise; the ranges overlap.

<p align="center"><img src="figures/largest_language_groups.png" width="85%" alt="Largest language groups among 153,022 catalogued works."></p>
<p align="center"><em>Largest language groups among 153,022 catalogued works.</em></p>

## What it does

- Harvests pre-modern texts from publicly available corpora under mixed licences (git repositories, APIs, Zenodo and Hugging Face datasets) into `1-raw/`, one folder per source, never edited after download.
- Records every work as one row in `catalog.csv` with `language`, `script`, `date_start`, `date_end`, `region`, `civilization`, `domain`, `license`, `commercial_ok`, `is_original_language`, `is_translation`, `pre1540` and `contamination_flags`, plus the path to its raw file.
- Parses selected sources (Latin literature, OpenITI, a CBETA sample) into plain-text reading copies in `2-clean/`.
- Runs handwritten-text recognition on pre-1540 manuscript scans from about 20 digital libraries and keeps the output as drafts in `5-ocr-draft/` (2,783 text files), separate from the clean layer.

Sources include Perseus and First1KGreek (Greek, Latin), Kanripo and CBETA (Classical Chinese), OpenITI, Ganjoor (Persian poetry), the Thesaurus Linguae Aegyptiae (Egyptian), ORACC, SuttaCentral (Pali), GRETIL and SARIT (Sanskrit), Sefaria, ONCOJ (Old Japanese), Universal Dependencies treebanks, and medieval Danish, Swedish, Dutch, Galician-Portuguese, Spanish, French and Old English collections.

## Method

Seven rules govern the corpus:

1. Originals in `1-raw/` are never edited.
2. Raw data is organised by source, not by century: one source, one folder, one licence.
3. A source without a licence is not accepted (not yet met in practice: 51 of 71 source folders lack a licence file).
4. Every work is one row in `catalog.csv`.
5. The 1540 cut-off and contamination are flagged in metadata, not deleted; filtering happens only when a training set is generated.
6. Synthetic material stays in a quarantine layer and never enters training data.
7. Views by century, region, language and domain are generated from the catalogue, not copied.

The clean core for training is defined as `pre1540 == true`, `is_original_language == true` and empty `contamination_flags`.

Quality control:

- A flag-only audit checks dates across the whole catalogue and applies garbage metrics only to raw Latin-script scans.
- 562 OCR drafts were reviewed by hand with a keep or drop verdict.
- Snapshots of the catalogue are kept before bulk changes, and removed rows are kept in dated quarantine files.
- Sources were rejected for documented reasons, for example a large corpus whose dates are publication years rather than composition years, and a Latin collection whose licence forbids bulk copying.

OCR pipeline: the first version called the kraken command-line tool once per page, which cost more than 120 s per cold page against about 20 s with models already loaded, and parallel fetchers drove an 8-core machine to a load average of about 19. The rewrite loads kraken and the CATMuS medieval model once per process, caps total OCR concurrency across processes with a file-lock semaphore (the heavy stages are CPU-bound) and spreads processes over GPUs, with the command-line tool as a fallback.

## Results

Catalogue state:

| Measure | Value |
|---|---|
| Catalogued works | 153,022 |
| Distinct language codes / sources | 46 / 69 |
| Original-language works | 149,189 |
| Rows with any flag | 61,587 |
| Rows flagged `license_unclear` | 59,701 |
| `commercial_ok` true / false | 82,205 / 70,817 |
| Quarantined rows (post-1540 / Ming-era Kanripo) | 1,031 / 1,369 |
| OCR drafts reviewed (keep / drop) | 153 / 409 |

Encoder pilot for cleaning, run on samples only, never on the full corpus:

| Method | Outcome | Verdict |
|---|---|---|
| OCR-noise detection by pseudo-perplexity (LaBerta, 150 clean + 95 noisy Latin texts) | median 2.11 clean vs 5.29 noisy | useful to prioritise human review, not for automatic deletion |
| Duplicate search by sentence embeddings (SPhilBerta, 400 Latin texts) | 669 pairs above cosine 0.80, none above 0.95; top pairs share a genre, not text | not a duplicate detector |
| Cross-lingual matching (SPhilBerta) | John 1:1 Latin vs Greek cosine 0.975; unrelated pair 0.43 | useful for finding translation pairs |
| Language-label check by comparing perplexities | Greek recognised in 17 of 40 cases | does not work |

## Status and limitations

- Paused. The training layer, the retrieval chunks and the generated views are defined but not built yet, and no model has been trained on the corpus.
- 59,701 works have an unclear licence, 7,596 are research-use-only and 70,817 are not cleared for commercial use; several sources are non-commercial, and one is non-commercial with no derivatives.
- Licence metadata is incomplete: many raw source folders lack their per-source licence file, and for one Arabic source the catalogue lists two different licences depending on the download channel.
- The working catalogue has changes that are not committed, because the file exceeds the commit size limit.

## Licence

No open licence is granted for the project code or catalogue. The texts come from third-party corpora under their own terms, recorded per work in the `license` and `commercial_ok` columns; these include CC0, MIT, CC BY, CC BY-SA, non-commercial (CC BY-NC, CC BY-NC-SA, CBETA) and CC BY-NC-ND licences, as well as research-use-only sources and sources whose licence is unclear. Anyone reusing the data must check the terms of each source.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
