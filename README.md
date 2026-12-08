# Korean Short Comment Detection Dataset (KSCD)

KSCD is a Korean-language dataset for the detection of LLM-generated short comments. It contains 160,000 comments, consisting of 80,000 human-written comments and 80,000 LLM-generated comments, organized into four token-length buckets.

The original 160,000-comment dataset is publicly available through this repository for non-commercial academic research and evaluation, subject to the usage terms below.

The dataset accompanies the manuscript *Binoculars-Inspired Multi-Observer Scoring for Detecting LLM-Generated Korean Short Comments* by Dong-Hoon Ryu, Dong Young Yoo, and Giseop Noh.

## Dataset Composition

| Length bucket | Token range | Human-written | LLM-generated | Total |
| --- | ---: | ---: | ---: | ---: |
| UVS (Ultra Very Short) | 5–20 | 20,000 | 20,000 | 40,000 |
| VS (Very Short) | 21–40 | 20,000 | 20,000 | 40,000 |
| S (Short) | 41–80 | 20,000 | 20,000 | 40,000 |
| M (Middle) | 81–160 | 20,000 | 20,000 | 40,000 |
| **Total** | **5–160** | **80,000** | **80,000** | **160,000** |

Length buckets were defined using the `google/gemma-2-9b-it` tokenizer, excluding special tokens. The exported files retain the length-bucket assignments recorded in the source CSV files.

## Data Collection

Human-written comments were collected from a Korean plant-related online community between January 2020 and December 2023. The comments were collected as naturally occurring online text. User account identifiers were excluded during collection.

LLM-generated comments were produced using EXAONE 3.5 7.8B in a local Ollama environment. Post titles and bodies were used as contextual inputs for comment generation. The collection and generation procedures are described in the accompanying manuscript.

## Dataset Files

The dataset is distributed as four UTF-8 encoded CSV files.

| File | Records |
| --- | ---: |
| `Data/KSCD_UVS_005-020.csv` | 40,000 |
| `Data/KSCD_VS_021-040.csv` | 40,000 |
| `Data/KSCD_S_041-080.csv` | 40,000 |
| `Data/KSCD_M_081-160.csv` | 40,000 |

## Data Format

Each row represents one Korean comment.

| Column | Description |
| --- | --- |
| `sample_id` | SHA-256 hash of the comment text |
| `text` | Korean comment text |
| `label` | 0: human-written; 1: LLM-generated |
| `length_bucket` | UVS, VS, S, or M |
| `split` | Calibration, validation, or test partition (lowercase values) |
| `common_subset` | 1: included in the common comparison subset; 0: otherwise |

## Dataset Splits

Partition assignments were reconstructed using the deterministic SHA-256-based procedure described in the experimental implementation. The partition counts match Table 12 of the manuscript.

| Partition | Full dataset | Common comparison subset |
| --- | ---: | ---: |
| Calibration | 31,886 | 800 |
| Validation | 32,341 | 4,000 |
| Test | 95,773 | 12,000 |
| **Total** | **160,000** | **16,800** |

The common comparison subset contains 100 calibration, 500 validation, and 1,500 test comments per authorship class and length bucket. Use the `split` and `common_subset` fields to select evaluation samples.

## Usage

```python
from pathlib import Path
import pandas as pd

dataset = pd.concat(
    [pd.read_csv(path, keep_default_na=False)
     for path in sorted(Path("Data").glob("KSCD_*.csv"))],
    ignore_index=True,
)

calibration = dataset[dataset["split"] == "calibration"]
validation = dataset[dataset["split"] == "validation"]
test = dataset[dataset["split"] == "test"]
common_test = test[test["common_subset"] == 1]
```

## Scope and Limitations

- The dataset covers a single online community and a single generation model.
- The two authorship classes are balanced within each length bucket, but their exact token-count and surface-feature distributions may differ.
- The partitions are comment-disjoint, not post-disjoint.
- The dataset is intended for research on LLM-generated text detection. Detector performance on this dataset should not be interpreted as evidence of authorship for individual comments in other settings.

This repository covers the original 160,000-comment dataset only. The strictly matched 120,000-comment dataset, experimental code, generation prompts, and model scores are not included.

## Citation

When using this dataset, please cite the accompanying manuscript and the repository version used in your experiments.

Dong-Hoon Ryu, Dong Young Yoo, and Giseop Noh. *Binoculars-Inspired Multi-Observer Scoring for Detecting LLM-Generated Korean Short Comments*. Manuscript.

## Data Availability and Usage Terms

The original 160,000-comment dataset is publicly accessible through this repository. It is intended for non-commercial academic research and evaluation of LLM-generated text detection methods.

- Human-written comments remain subject to applicable third-party rights. The dataset maintainers do not claim ownership of the original comments or grant rights beyond those they are authorized to grant.
- LLM-generated comments are subject to the [EXAONE AI Model License Agreement 1.1 - NC](https://huggingface.co/LGAI-EXAONE/EXAONE-3.5-7.8B-Instruct/blob/main/LICENSE), including its restrictions on commercial use and the development or improvement of other models using model outputs.
- Public access does not constitute permission for unrestricted reuse or redistribution. Users must comply with applicable copyright, privacy requirements, and third-party license terms. No commercial-use rights are granted by this notice.
- Users should not attempt to identify the original comment authors.

Please cite KSCD and acknowledge the EXAONE model when reporting research results based on the dataset.

## Data Provenance and Verification

The released CSV files preserve the comment text and length-bucket assignments in the supplied source files, including some emoji-like characters. The split assignments and common-subset membership were reconstructed from the experimental implementation; their aggregate counts match Table 12 of the manuscript. Exact correspondence to the final emoji-normalized experimental corpus and the stored common-subset identifiers has not yet been independently verified. Accordingly, the released files should not be assumed to reproduce every reported experimental result exactly.
