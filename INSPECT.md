# 🧬 BioDEX Benchmark — Inspection Notes

> **Repository:** [BioDEX](https://arxiv.org/abs/2305.13395) — Large-Scale Biomedical Adverse Drug Event Extraction for Real-World Pharmacovigilance
> **Date:** 2026-02-28

---

## 📋 Table of Contents

1. [What is BioDEX?](#what-is-biodex)
2. [Concrete Example: Input → Output](#concrete-example-input--output)
3. [Input Format Details](#input-format-details)
4. [Output Format Details](#output-format-details)
5. [Lakehouse Architecture (Presto/Spark)](#lakehouse-architecture-prestospark)
6. [Storing Long Text in a Lakehouse](#storing-long-text-in-a-lakehouse)

---

## 🔬 What is BioDEX?

BioDEX is a **text-to-text extraction benchmark** for biomedical pharmacovigilance.

- **Task:** Given a PubMed biomedical article, extract a structured drug safety report (ICSR — Individual Case Safety Report)
- **Scale:** 65k abstracts, 19k full-text papers, 256k+ associated FDA FAERS drug safety reports
- **Dataset splits:** 9,624 train / 2,407 validation / 3,628 test

> ⚠️ **What this benchmark is NOT:**
> - ❌ No CSV files as input
> - ❌ No natural language questions (not a QA benchmark)
> - ❌ No images
> - ❌ No JSON at inference time

---

## 🧪 Concrete Example: Input → Output

### 🟦 INPUT — `fulltext_processed` field

The model receives a **plain text string** — a concatenation of the article's title, abstract, and full body text:

```
TITLE:
Amlodipine and lisinopril overdose leading to refractory shock

ABSTRACT:
A 45-year-old female presented to the emergency department after intentional
ingestion of amlodipine besylate and lisinopril. She developed refractory
vasoplegic shock, severe metabolic acidosis, and required vasopressor support...

TEXT:
[full article body, references stripped, up to ~2048 tokens total]
```

### 🟩 TARGET (Ground Truth) — `target` field

Written by a **medical expert**, sourced from the **FDA FAERS database**:

```
serious: 1 patientsex: 2 drugs: AMLODIPINE BESYLATE, LISINOPRIL reactions: Intentional overdose, Metabolic acidosis, Shock
```

### 🤖 Model Predictions

| Model | Prediction |
|---|---|
| **Flan-T5-large** | `serious: 1 patientsex: 2 drugs: AMLODIPINE BESYLATE, LISINOPRIL reactions: Intentional overdose, Metabolic acidosis, Shock` ✅ |
| **GPT-4** | `serious: 1 patientsex: 1 drugs: amlodipine, lisinopril reactions: refractory vasoplegic shock, hypotension, overdose` ⚠️ |

---

## 📥 Input Format Details

The input is **plain text only** — no images, no CSV, no questions.

It is constructed from three article fields:

```python
def get_fulltext_input(row):
    data = ['\nTITLE:', row['title'], '\nABSTRACT:', row['abstract'], '\nTEXT:', row['fulltext']]
    return ('\n').join(data).strip()
```

### Article fields available (from PubMed / Medline XML):

| Field | Description |
|---|---|
| `title` | Title of the article |
| `abstract` | Abstract text |
| `fulltext` | Full article body (PubMed Central OA Subset, if available) |
| `fulltext_license` | e.g. `CC BY`, `CC0`, `CC BY-NC` |
| `pmid` | PubMed ID |
| `pubdate` | Publication year |
| `journal` | Journal name |
| `mesh_terms` | MeSH terms, semicolon-separated |
| `keywords` | Keywords, semicolon-separated |
| `authors` | Authors, semicolon-separated |
| `doi` | DOI |

---

## 📤 Output Format Details

The output is a **flat structured text string** with 4 fields:

```
serious: {0|1|2} patientsex: {0|1|2} drugs: {DRUG1, DRUG2, ...} reactions: {REACTION1, REACTION2, ...}
```

### Field definitions:

| Field | Meaning | Values |
|---|---|---|
| `serious` | Was the ADE serious? | `1` = yes (death/hospitalization/disability/etc.), `2` = no |
| `patientsex` | Patient sex | `0` = unknown, `1` = male, `2` = female |
| `drugs` | Active substance names | Comma-separated, e.g. `ASPIRIN, IBUPROFEN` |
| `reactions` | Adverse reactions | MedDRA standardized terms, e.g. `Acute kidney injury, Gastrointestinal haemorrhage` |

### Evaluation metric:

Weighted **F1 score** across all 4 fields:

```
weights: serious=1/6, patientsex=1/6, drugs=1/3, reactions=1/3
```

- `serious` and `patientsex`: exact match accuracy
- `drugs` and `reactions`: set-level precision/recall/F1

---

## 🏗️ Lakehouse Architecture (Presto/Spark)

### ✅ Feasibility

**Fully feasible.** The data maps cleanly to relational tables. The flat article fields go directly to SQL columns; the nested report fields (drugs, reactions) need to be exploded into child tables.

### Proposed Schema

```
biodex.articles          ← one row per article (flat)
biodex.reports           ← one row per safety report
biodex.report_drugs      ← one row per drug per report (exploded)
biodex.report_reactions  ← one row per reaction per report (exploded)
```

### Article Table (flat, SQL-friendly)

| Column | Type | Example |
|---|---|---|
| `pmid` | STRING | `"34567890"` |
| `title` | STRING | `"Case Report: Perioperative Kounis Syndrome..."` |
| `abstract` | STRING | `"A 12-year-old male patient..."` |
| `fulltext_processed` | STRING | `"TITLE:\n...\nABSTRACT:\n...\nTEXT:\n..."` |
| `target` | STRING | `"serious: 1 patientsex: 2 drugs: AMLODIPINE..."` |
| `pubdate` | STRING | `"2021"` |
| `fulltext_license` | STRING | `"CC BY"` |
| `journal` | STRING | `"NEJM"` |
| `mesh_terms` | STRING | `"D000161:Acoustic Stimulation; ..."` |

### Report Drugs Table (exploded)

| Column | Type | Example |
|---|---|---|
| `safetyreportid` | STRING | `"12345678-0"` |
| `pmid` | STRING | `"34567890"` |
| `drug_name` | STRING | `"AMLODIPINE BESYLATE"` |
| `drug_route` | STRING | `"048"` (oral) |
| `drug_indication` | STRING | `"Hypertension"` |
| `drug_characterization` | INT | `1` (suspect) |

### Report Reactions Table (exploded)

| Column | Type | Example |
|---|---|---|
| `safetyreportid` | STRING | `"12345678-0"` |
| `pmid` | STRING | `"34567890"` |
| `reaction_meddrapt` | STRING | `"Metabolic acidosis"` |
| `reaction_outcome` | INT | `1` (recovered) |

---

### 🔷 Step 1 — SQL Query (Presto / Spark SQL)

```sql
SELECT
    a.pmid,
    a.fulltext_processed,
    a.target,
    r.serious,
    r.patientsex,
    rd.drug_name,
    rr.reaction_meddrapt
FROM biodex.articles a
JOIN biodex.reports r
    ON a.pmid = r.pmid
JOIN biodex.report_drugs rd
    ON r.safetyreportid = rd.safetyreportid
JOIN biodex.report_reactions rr
    ON r.safetyreportid = rr.safetyreportid
WHERE a.fulltext_license IN ('CC BY', 'CC0', 'CC BY-SA', 'CC BY-ND')
  AND a.pubdate >= '2021'
```

### 🔷 Step 2 — DataFrame Result

```
pmid      | fulltext_processed      | serious | patientsex | drug_name            | reaction_meddrapt
----------|------------------------|---------|------------|----------------------|-------------------
34567890  | TITLE:\nCase Report... | 1       | 2          | AMLODIPINE BESYLATE  | Metabolic acidosis
34567890  | TITLE:\nCase Report... | 1       | 2          | LISINOPRIL           | Shock
```

### 🔷 Step 3 — Python Code on the DataFrame

```python
import pandas as pd

# Group drugs and reactions back per article
df_grouped = (
    df.groupby(['pmid', 'fulltext_processed', 'serious', 'patientsex'])
    .agg(
        drugs=('drug_name', lambda x: ', '.join(sorted(set(x)))),
        reactions=('reaction_meddrapt', lambda x: ', '.join(sorted(set(x))))
    )
    .reset_index()
)

# Reconstruct the target string (same format the model expects)
df_grouped['target'] = df_grouped.apply(
    lambda row: (
        f"serious: {row['serious']} "
        f"patientsex: {row['patientsex']} "
        f"drugs: {row['drugs']} "
        f"reactions: {row['reactions']}"
    ),
    axis=1
)

# Feed to model
inputs  = df_grouped['fulltext_processed'].tolist()
targets = df_grouped['target'].tolist()

print(inputs[0][:200])
# TITLE:\nAmlodipine and lisinopril overdose...

print(targets[0])
# serious: 1 patientsex: 2 drugs: AMLODIPINE BESYLATE, LISINOPRIL reactions: Intentional overdose, Metabolic acidosis, Shock
```

---

### ⚠️ Key Challenges

| Challenge | Detail |
|---|---|
| **Long text in SQL** | `fulltext` can be 10k+ characters — Parquet handles this fine, but avoid `SELECT *` unless needed |
| **Nested reports** | Raw data has nested JSON (drugs/reactions as arrays) — must be exploded into child tables first |
| **No images** | Not an issue — this benchmark is 100% text |
| **No natural language questions** | The task is extraction, not QA — the "question" is implicit: *"extract the safety report from this article"* |
| **Target reconstruction** | After SQL aggregation, re-join drugs/reactions with commas to match the expected output format |

---

## 📚 Citation

```bibtex
@misc{doosterlinck2023biodex,
  title   = {BioDEX: Large-Scale Biomedical Adverse Drug Event Extraction for Real-World Pharmacovigilance},
  author  = {Karel D'Oosterlinck and François Remy and Johannes Deleu and Thomas Demeester
             and Chris Develder and Klim Zaporojets and Aneiss Ghodsi and Simon Ellershaw
             and Jack Collins and Christopher Potts},
  year    = {2023},
  eprint  = {2305.13395},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL}
}
```

---

## 🗄️ Storing Long Text in a Lakehouse

### The `fulltext_processed` Field

This field contains the full concatenated article text (title + abstract + body), which can be **10,000+ characters** per row. The question is: is it safe and efficient to store this in a lakehouse table column?

**Yes — completely fine.** Here is why:

---

### How a Lakehouse Actually Stores Data

In a lakehouse (Spark / Presto / Hive / Delta Lake), the **table is only a logical abstraction**. The data physically lives in files on object storage:

```
Object Storage (S3 / GCS / ADLS)
└── biodex/articles/
    ├── part-00000.parquet
    ├── part-00001.parquet
    └── ...
```

The "table" is just metadata in a catalog (Hive Metastore, AWS Glue, Unity Catalog) that points to those files and describes the schema. When a user queries the table, the engine reads the relevant Parquet files — the user sees rows and columns, but the storage is files.

```
Physical layer:   part-00000.parquet  (actual bytes on S3)
        ↓
Metastore layer:  Hive Metastore / AWS Glue / Unity Catalog
        ↓
Logical layer:    biodex.articles  (the "table" the user sees in SQL)
        ↓
Query layer:      Presto / Spark SQL  →  DataFrame  →  Python string
```

---

### Is Long Text OK in a Parquet Column?

| Concern | Reality |
|---|---|
| **Column size limit** | Parquet supports strings up to **2 GB per value** — a full-text article (~10k chars) is trivially small |
| **Storage efficiency** | Parquet uses **columnar compression** (Snappy / ZSTD) — long repetitive text compresses 5–10x efficiently |
| **Query performance** | If you only `SELECT pmid, target`, Parquet **skips reading** the `fulltext_processed` column entirely (columnar pushdown) |
| **SQL display** | Tools like Presto/Trino truncate long strings in the UI, but the **full value is always retrievable** in code |
| **DataFrame loading** | `spark.read.parquet(...)` or `pd.read_parquet(...)` loads the full string into memory as a normal Python `str` |

---

### Practical Tip: Fetch Long Text Only When Needed

When querying for model inference, filter rows first, then pull the long text — this keeps queries fast even at scale:

```sql
-- ✅ Efficient: filter first, then pull the long text column
SELECT
    pmid,
    fulltext_processed,
    target
FROM biodex.articles
WHERE pubdate >= '2021'
  AND fulltext_license = 'CC BY'
LIMIT 1000
```

Parquet's **row-group filtering** and **column pruning** mean you only read the bytes you actually need. The `fulltext_processed` column is only decompressed and loaded for the rows that pass the `WHERE` clause.

---

### Summary

> The table is the **display format** for the user — the data is **files** underneath.
> Storing long article text as a string column in Parquet is standard practice and works at any scale.
> The model ultimately receives it as a plain Python `str` — no special handling required.

---

## 📚 Citation

```bibtex
@misc{doosterlinck2023biodex,
  title   = {BioDEX: Large-Scale Biomedical Adverse Drug Event Extraction for Real-World Pharmacovigilance},
  author  = {Karel D'Oosterlinck and François Remy and Johannes Deleu and Thomas Demeester
             and Chris Develder and Klim Zaporojets and Aneiss Ghodsi and Simon Ellershaw
             and Jack Collins and Christopher Potts},
  year    = {2023},
  eprint  = {2305.13395},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL}
}
```

---

*Generated from inspection of the BioDEX repository source code and prediction files.*