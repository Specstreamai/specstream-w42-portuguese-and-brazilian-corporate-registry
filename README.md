# Portuguese and Brazilian Corporate Registry Empresas CSV GitHub CLI 2026 Wave 42 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Portuguese and Brazilian Empresas Directory** (194,755 total rows across native Portuguese and Brazilian corporate registry B2B company directories on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=pt-empresas-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Portuguese and Brazilian Corporate Registry Empresas CSV GitHub CLI 2026 Wave 42"
```

## Sample Schema

Columns: `name`, `category`, `city`, `region`, `website`, `status`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/pt-empresas-lists
* Browse the complete family catalog: https://specstream.ai/data/pt-empresas-lists
* Pricing comparison (Japanese Brazilian Italian Company Lists 2026): https://specstream.ai/download-japanese-brazilian-italian-company-lists-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
