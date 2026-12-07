# Egyptian Place-Name Retrieval

**When حلوان becomes 7elwan**

Machine Learning research project — Mohamed Mohsen Borham, December 2026.

The project studies how to retrieve Egyptian places when users enter Arabic, Latin, Arabizi or mixed-script names, including spelling errors. The goal is to rank geographic entities in a fixed catalogue, not to parse full addresses or predict coordinates.

## Method

The proposed model uses four similarity features:

- Fuzzy matching with RapidFuzz
- Character-level TF-IDF with 2–5 character n-grams
- Cosine similarity using pretrained multilingual E5-small embeddings
- Cross-script similarity using Uroman and simple Arabizi digit normalization

The cross-script feature takes the maximum fuzzy score obtained by direct romanization and by Arabizi normalization followed by romanization. Alias scores are aggregated by their maximum for each place. The top 20 candidates per signal are combined without duplicates (up to 80 candidates). A StandardScaler and regularized Logistic Regression classifier learn to rank query–candidate pairs. The target `is_match` is 1 when the candidate ID matches the gold ID and 0 otherwise. E5 is not fine-tuned.

## Dataset

Source: [GeoNames Egypt country export](https://download.geonames.org/export/dump/EG.zip), [data documentation](https://www.geonames.org/export/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

| Item | Count |
| --- | ---: |
| Original records | 35,030 |
| Retained administrative and populated places | 12,289 |
| Normalized alias entries | 60,587 |
| Synthetic queries | 6,657 |
| Target entities in synthetic benchmark | 998 |
| AI-authored development queries | 200 |

The catalogue was filtered to feature classes A and P and normalized. Synthetic queries were derived from source aliases using spelling changes, Arabizi and mixed-script rules. The 200 development queries target disjoint entities; they were used during method development, not classifier fitting. They are not an independent human-reviewed test.

## Results

The synthetic benchmark uses five-fold GroupKFold, grouped by the target entity ID. The entire search catalogue remains available in every fold. Mean ± standard deviation is reported in percentage points.

| Method | Synthetic Accuracy@1 (%) | Development Accuracy@1 (%) |
| --- | ---: | ---: |
| Fuzzy | 89.05 ± 0.80 | 64.50 |
| TF-IDF | 72.18 ± 1.40 | 50.50 |
| E5 | 71.19 ± 1.49 | 60.00 |
| Fixed three-feature hybrid | 84.50 ± 0.50 | 62.00 |
| Learned three-feature hybrid | 88.25 ± 1.04 | 67.50 |
| Fixed four-feature hybrid | 91.98 ± 0.75 | 68.00 |
| Improved fuzzy | 96.12 ± 0.35 | 69.50 |
| **Improved hybrid (primary model)** | **97.82 ± 0.53** | **73.00** |

The primary model also achieved 99.88% Recall@5 and 98.74% MRR@10 on synthetic queries, and 84.00% Recall@5 and 78.47% MRR@10 on development queries.

The ablation without TF-IDF reached 98.12% synthetic Accuracy@1, slightly higher than the primary four-feature configuration. All ablations are reported in the saved results. They use the same four-retriever candidate pool to isolate the effect of features in the ranker.

![Recorded synthetic comparison including ablations](results/accuracy.png)

The largest development gain was on mixed-script queries (15.79% to 63.16%, n=19). Median CPU latency was 163.24 ms for the full model, 25.84 ms for improved fuzzy and 15.08 ms for fuzzy matching, measured on 40 synthetic queries.

## How to reproduce

### Google Colab (recommended)

1. Download or clone this repository.
2. Open [Google Colab](https://colab.research.google.com/) and upload `Egyptian_Place_Name_Retrieval_Final.ipynb` via **File > Upload notebook**.
3. Upload `heldout_queries_200.csv` and the original `EG.zip` to the Colab runtime working directory (normally `/content`). Keep their filenames unchanged. Use the exact data snapshot described below for the reported results.
4. Select a Python runtime. CPU was used for the recorded run; GPU is optional for embedding generation. The notebook switches to CPU for latency measurements.
5. Select **Runtime > Run all**. Cell 1 installs the required additional libraries. Internet access is needed for dependencies and the pretrained model.
6. The notebook generates `final_results/` and `final_research_results.zip`. Compare the new `summary.csv`, `development_summary.csv` and `latency.csv` with the recorded files in `results/`. Timing varies across machines.

### Original data snapshot

The supplied results use the GeoNames ZIP member dated 2026-12-07. The original raw archive must be added separately if it is not present in the repository. The recorded SHA-256 checksum of `EG.zip` is:

```text
112dbbfd2ce14c3d8904882f839a9865dd4171614c67fd076ecfe2b71ed47517
```

The notebook can download the current export when `EG.zip` is absent, but GeoNames is updated over time and a newer snapshot can change the sampled entities, queries and results. If the development-set ID check fails, use the original ZIP. `results/cleaned_places.csv` preserves the processed catalogue but is not a drop-in replacement for the raw ZIP in the notebook.

To check the ZIP in Colab before running the notebook:

```python
import hashlib
from pathlib import Path
print(hashlib.sha256(Path('EG.zip').read_bytes()).hexdigest())
```

### Experiment settings

| Setting | Value |
| --- | --- |
| Random seed | 42 |
| Grouped folds | 5 |
| Candidate limit per retriever | 20 |
| Query batch size | 32 |
| E5 model | `intfloat/multilingual-e5-small` |
| E5 revision | `614241f622f53c4eeff9890bdc4f31cfecc418b3` |
| Maximum encoder sequence length | 64 |
| Logistic Regression | C=1, max_iter=1000, balanced class weights |
| Recorded Python | 3.13.18 |
| Recorded CPU threads | 2 (where controlled) |

`requirements.txt` records the exact package versions from the successful run; it is an environment record, not a tested universal installer. The recorded PyTorch CPU build may require a platform-specific package index. Use the Colab installation cell for the recommended workflow. Full environment metadata, versions and the dataset fingerprint are in [`results/manifest.json`](results/manifest.json).

## Repository files

| File | Purpose |
| --- | --- |
| [Egyptian_Place_Name_Retrieval_Final.ipynb](Egyptian_Place_Name_Retrieval_Final.ipynb) | Final 16-cell notebook |
| [heldout_queries_200.csv](heldout_queries_200.csv) | AI-authored development queries |
| [research_paper.pdf](research_paper.pdf) | Research paper |
| [presentation.pptx](presentation.pptx) | Presentation |
| [requirements.txt](requirements.txt) | Recorded package versions |
| [results/](results/) | Recorded results from the completed run |

The results folder includes the cleaned catalogue, synthetic and development queries, per-query predictions, grouped splits, performance tables, error cases, confidence intervals, figures and the experiment manifest. The notebook is supplied without execution outputs; the recorded results are stored separately.

## Limitations

- The synthetic generator shares some conventions with the Arabizi normalization rules, so synthetic results may be optimistic.
- The 200-query set influenced development and is not an independent or human-reviewed evaluation.
- Exact matches were excluded from the synthetic benchmark by construction; this explains the zero exact-match baseline.
- Similar or ambiguous names and entities missing from the candidate pool can still cause errors.
- The full model increases CPU latency relative to simpler alternatives.
- Exact repeatability depends on the original dataset snapshot, model revision, software versions and execution environment. Independent reproduction by the evaluator has not yet been demonstrated.

## Attribution

GeoNames provides the source data under CC BY 4.0. The derived catalogue and synthetic data include filtering, normalization and generated variants. Uroman: [ISI NLP](https://github.com/isi-nlp/uroman) (Apache-2.0). E5: [multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small) (MIT). The full academic references are included in the research paper. No additional license is asserted for the project code or paper.
