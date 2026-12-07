# Austria Packaged Food CPG Retail Catalog v2 2026 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global CPG and Packaged Food Products v2 Directory** (4,493,576 total rows across 193K global CPG and food product lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Austria Packaged Food CPG Retail Catalog v2 2026"
```

## Sample Schema

Columns: `name`, `brand`, `barcode`, `category`, `country`, `nutri_score`, `labels`, `primary_label`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-cpg-food-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
