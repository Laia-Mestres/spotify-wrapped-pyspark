# Spotify Wrapped with PySpark

End-to-end batch data pipeline that recreates a **Spotify Wrapped** from raw music-streaming data. It is built with **PySpark** and follows the **Medallion architecture** (Bronze → Silver → Gold).

![Medallion pipeline](images/pipeline.png)

## Business question

> Which artists and songs are listened to the most? We want global rankings and a personal Wrapped for every user.

## Dataset

Two raw CSV exports. The song catalog is real; the plays and users are fictional.

| File | Content |
|------|---------|
| `data/reproduccions.csv` | One row per play: `reproduccio_id`, `usuari_id`, `canco_id`, `segons_escoltats`, `data_hora` |
| `data/cancons.csv` | Song catalog: `canco_id`, `titol`, `artista`, `genere`, `durada_s` |

The raw files contain dirty data on purpose (stray whitespace, duplicates, invalid values, bad formats, songs missing from the catalog). Part of the work is finding these problems and handling them.

## Pipeline

### 🥉 Bronze: raw ingestion
- Reads each CSV with an **explicit schema** (no `inferSchema`).
- Keeps every line of the source file, so no data is lost.
- Adds lineage metadata: `_font` (source file) and `_ingesta_ts` (load timestamp).

### 🥈 Silver: trusted data under a data contract
Each Silver table matches an exact contract (column names and types). The rules:
- Text fields are trimmed and no mandatory field can be null.
- There is one row per key (deduplication).
- Records that break the contract are discarded.

| Table | Specific rules |
|-------|----------------|
| `silver_cancons` | Genre in lowercase; duration is an integer number of seconds greater than 0 |
| `silver_reproduccions` | `data_hora` parsed from `yyyy-MM-dd HH:mm:ss` to timestamp; listened seconds between 1 and 900 |
| `silver_escoltes` | Plays joined with the catalog (only songs that exist in it). Adds `data` (date) and `es_stream`, which is true when the play lasts at least 30 s, as on Spotify |

A **data quality report** counts the rows at each step: Bronze vs Silver, discarded plays, and plays with no matching song.

### 🥇 Gold: business-ready tables
Every Gold table is built from Silver and counts **streams only** (plays of 30 s or more).

| Table | Answers |
|-------|---------|
| `gold_top_artistes` | Top 10 artists by streams, with minutes listened and unique listeners |
| `gold_top_cancons` | Top 10 songs by streams |
| `gold_generes` | Streams, minutes and unique listeners per genre |
| `gold_artista_top_genere` | Most-streamed artist in each genre |
| `gold_wrapped` | **Per-user Wrapped**: total streams, total minutes and favorite artist |

All layers are written as **Parquet** into a local lakehouse:

```
lakehouse/
├── bronze/   reproduccions, cancons
├── silver/   reproduccions, cancons, escoltes
└── gold/     top_artistes, top_cancons, generes, artista_top_genere, wrapped
```

## Naming

The code uses Catalan identifiers because the course was taught in Catalan. Here is what they mean:

| Catalan | English |
|---------|---------|
| reproduccions | plays |
| cancons | songs |
| escoltes | listens |
| artistes | artists |
| generes | genres |
| usuari | user |
| segons_escoltats | seconds listened |

## How to run

Requirements: Python 3.9+ and Java 17+.

```bash
pip install pyspark jupyter
jupyter notebook spotify_wrapped.ipynb
```

Spark runs in local mode (`local[1]`), so no cluster is needed. The notebook is committed with its cells already executed, so you can see every result without running it.

## Repository structure

```
spotify-wrapped-pyspark/
├── README.md
├── spotify_wrapped.ipynb
├── data/
│   ├── reproduccions.csv
│   └── cancons.csv
└── images/
    └── pipeline.png
```

## Tech stack

PySpark · Spark SQL · Python · Parquet · Jupyter

---

Project for the *Big Data* module of the Master in Artificial Intelligence and Big Data at Escola Jesuïtes el Clot (Barcelona), 2026.
