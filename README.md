# LinkedIn AI & Data Science Job Postings, Salaries & Skills Dataset (Parquet)

[![Format: ZSTD Parquet](https://img.shields.io/badge/Format-ZSTD%20Parquet-2563eb.svg)](dist/)
[![Records](https://img.shields.io/badge/Records-36,669-16a34a.svg)](data/sample_1k.csv)
[![Zenodo DOI](https://img.shields.io/badge/Zenodo%20DOI-10.5281%2Fzenodo.25296259-0ea5e9.svg)](https://doi.org/10.5281/zenodo.25296259)
[![License](https://img.shields.io/badge/License-Apache--2.0-f59e0b.svg)](#provenance--attribution)

> **Ready-to-query columnar ZSTD Parquet dataset (36,669 records, 2 typed columns)** with zero ETL overhead in DuckDB, Polars, and Pandas.
> Full interactive benchmarks, 121-platform live telemetry, and reproducible scripts: **[BestDataAPI Open Datasets](https://bestdataapi.com/datasets/?ref=g3-gh-lijobs-a)** · **[MIT Benchmark Harness](https://github.com/open-data-benchmarks/data-api-benchmark-harness)**.
> Need **live real-time production API / MCP access** beyond static historical snapshots? Try **[EveryInfra Unified 121-Platform Data API ($0.50/1k USD, $0/mo min)](https://everyinfra.com/?ref=g3-gh-lijobs-a&utm_source=github&utm_medium=dataset&utm_campaign=g3)**.

## 1-Line DuckDB Quickstart

```sql
SELECT * FROM read_parquet('dist/job_summary.parquet') LIMIT 20;
```

```python
import duckdb
df = duckdb.sql("SELECT * FROM read_parquet('dist/job_summary.parquet') LIMIT 100").df()
print(df.head())
```

## Live 5-Row Sample Preview (`dist/job_summary.parquet`)

| job_link | job_summary |
| --- | --- |
| https://www.linkedin.com/jobs/view/senior- | Company Description Jobs for Humanity is p |
| https://www.linkedin.com/jobs/view/princip | Who We Are Aurora (Nasdaq: AUR) is deliver |
| https://www.linkedin.com/jobs/view/senior- | Location: New York City, NY Position Summa |
| https://www.linkedin.com/jobs/view/senior- | Responsibilities: Candidate must have sign |
| https://www.linkedin.com/jobs/view/lead-da | Dice is the leading career destination for |

## Packaged Files

- `dist/job_summary.parquet` (12.20 MB ZSTD Parquet)
- `dist/job_skills.parquet` (1.58 MB ZSTD Parquet)
- `dist/job_postings.parquet` (0.54 MB ZSTD Parquet)
- `data/sample_1k.csv` — 1,000-row UTF-8 CSV preview sample

## Companion Research & Permanent DOIs

1. *2026 Web & Social Data API Price & Reliability Index (121 Platforms)* — CERN Zenodo DOI: [`10.5281/zenodo.25296259`](https://doi.org/10.5281/zenodo.25296259)
2. *Self-Healing Tool Calls for Coding Agents (3.84M Calls, 72.2% Auto-Failover, 10,644 Live MCP Calls)* — CERN Zenodo DOI: [`10.5281/zenodo.25315581`](https://doi.org/10.5281/zenodo.25315581)
3. *Cross-Platform Anti-Bot Latency & Availability Dynamics Across 123 Platforms* — CERN Zenodo DOI: [`10.5281/zenodo.25315587`](https://doi.org/10.5281/zenodo.25315587)
4. **Live Cost & MCP Benchmarks**: [API Pricing Index](https://apipricingindex.com/) · [MCPServerRank](https://mcpserverrank.com/) · [Hugging Face Mirror](https://huggingface.co/datasets/everyinfra/linkedin-ai-data-jobs-skills-2026)

## Provenance & Attribution

- Repackaged into ZSTD Parquet from public Kaggle dataset `asaniczka/data-science-job-postings-and-skills` (original license & credit preserved).
- Standardized into ZSTD Parquet with UTF-8 normalization by **Open Data Benchmarks** (`open-data-benchmarks`).
