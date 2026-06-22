<div align="center">

# France Public Procurement Dataset

**A structured, versioned collection of French tender notices for research, analysis, and opportunity discovery.**

23,608 records · 17,744 unique tender IDs · 14 sectors · JSONL

[Explore the data](#repository-layout) · [Understand the schema](#record-structure) · [Start analysing](#quick-start)

</div>

## Why this repository exists

French public procurement produces a rich stream of commercial and research signals, but working across thousands of notices is difficult without a consistent structure. This repository turns a broad collection of French tender text into line-delimited JSON that can be searched, filtered, and analysed with ordinary data tools.

The collection is useful for:

- suppliers mapping public-sector demand in France;
- analysts studying purchasers, sectors, CPV codes, and procurement activity;
- data teams building search, classification, or alerting prototypes;
- researchers experimenting with information extraction from tender text.

This is a historical dataset, not a live tender feed. Always verify deadlines and official requirements with the original procurement authority before acting on a notice.

## Dataset at a glance

| Attribute | Value |
|---|---:|
| Country | France |
| Format | JSON Lines (`.jsonl`) |
| Dataset files | 25 |
| Total records | 23,608 |
| Unique `TOT_ID` values | 17,744 |
| Sector labels | 14 |
| Published-date coverage | 16 September 2021 to 27 December 2025 |
| Latest file snapshot | 27 December 2025 |
| JSON validation | All rows parsed successfully during the June 2026 review |

The difference between total records and unique IDs is expected: the repository contains multiple snapshots, so some tenders appear more than once.

## Repository layout

All datasets are stored on the default branch. Files follow this convention:

```text
dataset_FR_<sector-index>_<YYYYMMDD_HHMMSS>.jsonl
```

For example:

```text
dataset_FR_1_20251227_110100.jsonl
```

The timestamp identifies when that snapshot was generated. Use the `Sector` field inside each record as the authoritative category label; the numeric sector index is an internal file grouping.

The collection covers areas including agriculture and food, IT, construction, defence and security, education, environment, finance, materials, mining, power and energy, printing and publishing, research, transport, and other services.

## Record structure

Each line is an independent JSON object with three top-level properties:

```json
{
  "instruction": "Extraction and classification task",
  "input": "Original tender text",
  "output": {
    "TOT_ID": "129701428",
    "Tender_Notice_No": "740292-2025",
    "Country": "France",
    "Purchaser_Name": "COMMUNITY OF COMMUNITIES VIENNE AND GARTEMPE",
    "Summary": "Supply and delivery of quarry materials",
    "Description": "Tender description",
    "Tender_Value": "50000",
    "Currency": "EUR",
    "USD_Tender_Value": "60860.05",
    "Published_Date": "2025-11-07",
    "Closing_Date": "2025-12-12",
    "Competition": "ICB",
    "Financier_Name": "Self Financed",
    "CPV": "14212000,14211000",
    "Sector": "Mining and Ores",
    "Sub_Sector": "Mining and Basic Metal",
    "More_Details": "https://tendersontime.com/register/"
  }
}
```

`Tender_Value`, `Currency`, and `USD_Tender_Value` are optional. Their absence means the value was not available in the normalized record; it should not be interpreted as zero.

## Quick start

The following Python example loads every snapshot and keeps the latest occurrence of each `TOT_ID`:

```python
from pathlib import Path
import json


def snapshot_time(path: Path) -> tuple[str, str]:
    return tuple(path.stem.rsplit("_", 2)[1:])


latest_by_id = {}

for path in sorted(Path(".").glob("dataset_FR_*.jsonl"), key=snapshot_time):
    with path.open(encoding="utf-8") as source:
        for line in source:
            row = json.loads(line)
            tender = row["output"]
            tender["_source_file"] = path.name
            latest_by_id[tender["TOT_ID"]] = tender

print(f"{len(latest_by_id):,} unique tenders loaded")
```

To inspect normalized records with `jq`:

```bash
jq -c '.output' dataset_FR_*.jsonl | head
```

## Data quality notes

- All 23,608 non-empty rows are valid JSON.
- Snapshot overlap creates 5,864 repeated `TOT_ID` occurrences.
- `TOT_ID` is the recommended deduplication key.
- Tender values and currencies are optional and have lower coverage than core descriptive fields.
- Descriptions may contain HTML entities inherited from source notices.
- Dates are stored as `YYYY-MM-DD` strings.
- A `More_Details` link may lead to a registration or access page rather than directly to the contracting authority.

For production use, normalize HTML entities, parse dates explicitly, retain the source filename, and verify important records against an official source.

## About TendersOnTime

[TendersOnTime](https://www.tendersontime.com) helps organizations discover public procurement opportunities across markets and sectors. This repository offers a structured sample of that work for France.

- [Browse current France tenders](https://www.tendersontime.com/france-tenders/)
- [Explore tenders by country](https://www.tendersontime.com/tendersby/country/)
- [Subscription options](https://www.tendersontime.com/subscribe/)
- [Contact the team](https://www.tendersontime.com/contact/)

## Usage and responsibility

Before redistributing or using this dataset commercially, review the [TendersOnTime Terms & Conditions](https://www.tendersontime.com/terms/) and [Privacy Policy](https://www.tendersontime.com/privacy/). This repository does not grant rights beyond those terms.

Tender information changes. Confirm eligibility, deadlines, values, documents, and submission instructions with the relevant official authority.

## Contributing

If you find malformed JSON, an incorrect classification, a duplicate that cannot be explained by snapshot overlap, or a documentation issue, open a GitHub issue with the filename and `TOT_ID`. Avoid posting confidential or account-specific information.

---

Maintained by [TendersOnTime](https://www.tendersontime.com) · Documentation refreshed 22 June 2026
