# Task C1 Dataset — OPUS-100 English–Urdu Parallel Corpus

- **Source:** Hugging Face `Helsinki-NLP/opus-100` (config `en-ur`)
- **URL:** https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Model:** https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation:** Zhang, B., Williams, P., Titov, I., & Sennrich, R. (2020). Improving massively multilingual neural machine translation and zero-shot translation. *ACL 2020*.
- **License:** OPUS / CC BY 4.0 (varies by constituent corpus)

## How to Obtain
Loaded programmatically in `C1_notebook.ipynb` via:
```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
