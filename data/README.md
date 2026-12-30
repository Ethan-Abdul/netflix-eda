# Dataset Overview — Netflix Catalogue EDA

This document describes the source data, schema, and preprocessing plan for the Netflix catalogue exploratory data analysis (EDA) project.

## Structure & Shape

* **Dimensions:** 7,789 rows × 11 columns
* **Data types:** All columns are initially stored as objects (`object` / strings) and require targeted type conversions before EDA (for example, parsing dates and durations)
* **Completeness:** Most columns contain 7,789 non-null entries; missing values occur in `Director`, `Cast`, `Country`, `Release_Date`, and `Rating`
* **Sample preview:** Observed in `df.head()`, entries use identifiers such as `s1`–`s5` and formats such as `4 Seasons` or `93 min` for `Duration`

## Schema

| Column | Description | Notes from Preview & Profiling |
| --- | --- | --- |
| `Show_Id` | Unique catalogue identifier | 7,787 unique IDs out of 7,789 rows (2 duplicate records to remove) |
| `Category` | Content format | 5,379 Movies vs. 2,410 TV Shows |
| `Title` | Release title | E.g., `3%`, `07:19`, `23:59`, `9`, `21`[cite: 3] |
| `Director` | Director name(s) | Contains missing values (`NaN` in `s1`)[cite: 3] |
| `Cast` | Principal cast | Contains missing values; comma-separated strings[cite: 3] |
| `Country` | Production country/countries | Contains missing values; reports 681 unique strings due to comma-separated multi-country entries (vs. 195 commonly recognised countries, Worldometer, n.d.)[cite: 3] |
| `Release_Date` | Date added/released | Contains missing values; stored as string/object (e.g., `August 14, 2020`)[cite: 3] |
| `Rating` | Maturity/content rating | Contains missing values; 14 unique ratings (e.g., `TV-MA`, `R`, `PG-13`)[cite: 3] |
| `Duration` | Runtime or season count | Stored as text (e.g., `4 Seasons`, `93 min`)[cite: 3] |
| `Type` | Genre / catalogue tags | Referred to as `Genre` in analysis notes; predominantly comma-separated multi-value strings[cite: 3] |
| `Description` | Synopsis text | Free-text summary[cite: 3] |

## Data Quality Findings & Cleaning Plan

1. **Deduplication:** Remove the 2 duplicate `Show_Id` records so each identifier maps uniquely to a title.
2. **Missing values & type casting:** Handle nulls in `Director`, `Cast`, `Country`, `Release_Date`, and `Rating`, and cast dates, categories, and durations to appropriate types before analysis.
3. **Multi-value normalisation (`Country` and `Type`/Genre):** Split comma-separated entries and explode these columns into dedicated analytical DataFrames (planned under **3.5 Additional DataFrames for Analysis**) after missing-value handling and column manipulation so country and genre counts are not distorted by compound strings.

## Governance & Storage

* **Local only:** Do not commit raw CSV/Parquet exports or derived splits to Git; document exact provenance, licence terms, and checksums locally before sharing any outputs.
