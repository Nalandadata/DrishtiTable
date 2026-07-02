# DrishtiTable

**DrishtiTable** is a Table Structure Recognition (TSR) benchmark focused on complex, real-world Indian document tables — spanning government forms, financial reports, and academic documents.

[![Dataset](https://img.shields.io/badge/Dataset-HuggingFace-yellow)](https://huggingface.co/datasets/Nalandadata/DrishtiTable)
[![Leaderboard](https://img.shields.io/badge/Leaderboard-HuggingFace%20Space-blue)](https://huggingface.co/spaces/Nalandadata/DrishtiTable-Leaderboard)
[![Blog](https://img.shields.io/badge/Blog-nalandadata.ai-black)](https://nalandadata.ai/blog/drishtitable-8b-beats-all-frontier-models)
[![Website](https://img.shields.io/badge/Website-nalandadata.ai-orange)](https://nalandadata.ai/benchmarks/drishtitable)

## Overview

DrishtiTable evaluates vision-language models on table structure recognition using **TEDS** (Tree-Edit-Distance-based Similarity) and **S-TEDS** (structure-only TEDS) metrics.

| Metric | Description |
|--------|-------------|
| TEDS | Full table similarity (structure + content) |
| S-TEDS | Structure-only similarity |

## Leaderboard (Top Models)

| Rank | Model | TEDS | S-TEDS |
|------|-------|------|--------|
| 1 | DrishtiTable-Qwen3-VL-8B (Nalandadata) | **84.9%** | **90.4%** |
| 2 | DrishtiTable-Qwen2.5-VL-7B (Nalandadata) | 83.2% | 89.7% |
| 3 | Claude Sonnet 4.6 | 77.4% | 83.4% |
| 4 | Claude Opus 4.8 | 75.5% | 82.2% |

Full leaderboard: [HuggingFace Space](https://huggingface.co/spaces/Nalandadata/DrishtiTable-Leaderboard)

## Dataset

- **135 samples** of complex Indian document tables
- Multi-column, merged cells, nested headers
- Source documents: government, financial, academic

```python
from datasets import load_dataset
ds = load_dataset("Nalandadata/DrishtiTable")
```

## Evaluation

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run TEDS evaluation

```bash
python evaluate.py \
  --predictions predictions.jsonl \
  --output results.json
```

### Predictions format (`predictions.jsonl`)

```json
{"image_id": "001", "predicted_html": "<table>...</table>"}
{"image_id": "002", "predicted_html": "<table>...</table>"}
```

### Output format

```json
{
  "teds": 84.9,
  "steds": 90.4,
  "n_samples": 135
}
```

## Citation

```bibtex
@misc{nalandadata2025drishtitable,
  title  = {DrishtiTable: Table Structure Recognition Benchmark for Indian Documents},
  author = {Nalandadata},
  year   = {2025},
  url    = {https://github.com/Nalandadata/DrishtiTable}
}
```

## License

Apache 2.0 — see [LICENSE](LICENSE)
