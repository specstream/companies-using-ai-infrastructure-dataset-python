# Companies Using AI Infrastructure 2026 Python Toolkit

Zero dependency Python lookup CLI for 5,000 companies running AI models, cloud, and developer infrastructure (CC BY 4.0 data, MIT code). Full catalog at specstream.ai/data/companies-using.

Updated December 6, 2026. Published by [SpecStream](https://specstream.ai), the live web data engine.

## Quick start

Search the bundled 100 row preview immediately (Python 3.9+, standard library only):

```bash
python3 lookup.py --query "Anthropic" --limit 5
```

Stream and filter the full 5,000 row zero PII sample directly from Hugging Face:

```bash
python3 lookup.py --remote --query "Anthropic" --limit 10 --json
```

## Schema (12 columns)

`Rank`, `Company`, `Domain`, `Website`, `Technology`, `Category`, `Detection source`, `Authority rank`, `Country`, `First seen`, `Last seen`, `Source`

All open sample rows pass strict zero PII validation (0 email addresses, 0 phone numbers).

## Cross platform mirrors and full live catalog

* **Full live web directory and CSV downloads:** [https://specstream.ai/data/companies-using](https://specstream.ai/data/companies-using)
* **Hugging Face (5,000 rows, CC BY 4.0):** [huggingface.co/datasets/SpecStreamAI/companies-using-ai-infrastructure-2026](https://huggingface.co/datasets/SpecStreamAI/companies-using-ai-infrastructure-2026)
* **Kaggle (5,000 rows, CC BY 4.0):** [kaggle.com/datasets/specstream/companies-using-ai-infrastructure-2026](https://www.kaggle.com/datasets/specstream/companies-using-ai-infrastructure-2026)
* **Live Search and Extract API ($2 free credit, no card):** [specstream.ai/signup](https://specstream.ai/signup)

## License

* Python lookup code (`lookup.py`): MIT License
* Dataset samples (`sample_preview.csv` and full 5,000 row CSV on Hugging Face and Kaggle): CC BY 4.0 (attribution to SpecStream with link to https://specstream.ai/data/companies-using)
