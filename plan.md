# Internship Finder: Implementation Plan

A local tool that pulls job and internship offers from the France Travail API, filters and scores them for data-related roles, and shows them in a small dashboard. Built for a student looking for a stage or alternance in data engineering, BI, ML, QA or software engineering.

> For Claude Code: implement the phases below in order. Finish and test each phase before starting the next. Ask the user if a decision is not covered here.

## 1. Goals

- Collect fresh offers every day, with no manual searching.
- Keep only relevant ones (data / BI / ML / QA / SWE tracks, right city, right contract type).
- Rank them with a transparent score so the best offers come first.
- Track the application status of each offer (interested / applied / ignored).
- Run fully on her own laptop: no cloud, no hosting, no cost.

## 2. Architecture

```
 Task Scheduler (daily 08:00)
        |
        v
 run_collect.bat --> collect.py <-- config.yaml
                        |   ^
                        |   +-- France Travail API (phase 1)
                        |   +-- La Bonne Alternance (phase 5, optional)
                        v
                 SQLite  jobs.db   (offers, score, status)
                        |
              +---------+----------+
              v                    v
   app.py (Streamlit,        Windows notification
   http://localhost:8501)    (optional)
```

- **Backend:** `collect.py` (fetch, dedupe, score, store).
- **Storage:** one SQLite file, `jobs.db`.
- **Frontend:** `app.py`, a Streamlit app. Python only, no HTML/JS to write.
- **Scheduler:** Windows Task Scheduler. On Mac/Linux use cron.

## 3. Stack

- Python 3.11+
- `requests`, `pyyaml`, `python-dotenv`, `pandas`
- `streamlit` (frontend)
- `sqlite3` (standard library)
- `pytest` (tests)

## 4. Project structure

```
internship-finder/
├── plan.md
├── README.md
├── requirements.txt
├── .env.example          # FT_CLIENT_ID, FT_CLIENT_SECRET
├── .gitignore            # .env, jobs.db, *.log, .venv/
├── config.yaml           # keywords, location, weights (user-editable)
├── collect.py            # entry point for the daily run
├── app.py                # Streamlit dashboard
├── run_collect.bat       # called by Task Scheduler
├── src/
│   ├── francetravail.py  # auth + search + pagination
│   ├── db.py             # schema + upserts
│   ├── scoring.py        # score(offer, config) -> int
│   └── normalize.py      # API JSON -> flat offer dict
└── tests/
    ├── test_scoring.py
    └── test_normalize.py
```

## 5. Configuration (`config.yaml`)

All tuning happens here, not in code.

```yaml
location:
  city: "Paris"            # used for the location bonus
  departments: ["75", "92", "93", "94"]
  remote_ok: true

contract_types: ["stage", "alternance"]   # see API notes, codes must be verified

tracks:
  data_engineering: ["data engineer", "ingénieur data", "etl", "airflow", "spark", "dbt"]
  bi:               ["power bi", "tableau", "excel", "data analyst", "business intelligence"]
  ml:               ["machine learning", "data scientist", "deep learning", "nlp"]
  qa:               ["qa", "test logiciel", "testeur", "quality assurance", "selenium"]
  swe:              ["développeur", "software engineer", "backend", "python", "java"]

active_tracks: ["data_engineering", "bi", "ml", "qa", "swe"]

exclude_keywords: ["commercial", "vendeur", "chauffeur"]

scoring:
  title_match: 40
  description_match: 5      # per distinct keyword, capped at 25
  description_cap: 25
  location_match: 15
  remote_bonus: 10
  fresh_bonus_days: 3       # published within N days
  fresh_bonus: 10
  min_score_to_show: 30
```

## 6. Database schema (SQLite)

```sql
CREATE TABLE IF NOT EXISTS offers (
  id            TEXT PRIMARY KEY,      -- France Travail offer id
  source        TEXT NOT NULL,         -- 'francetravail', later 'labonnealternance'
  title         TEXT NOT NULL,
  company       TEXT,
  city          TEXT,
  department    TEXT,
  contract_type TEXT,
  description   TEXT,
  url           TEXT,
  published_at  TEXT,                  -- ISO date
  first_seen_at TEXT NOT NULL,
  track         TEXT,                  -- best matching track
  score         INTEGER DEFAULT 0,
  status        TEXT DEFAULT 'new'     -- new | interested | applied | ignored
);
CREATE INDEX IF NOT EXISTS idx_offers_score ON offers(score DESC);
CREATE INDEX IF NOT EXISTS idx_offers_status ON offers(status);
```

Rules:
- Upsert by `id`. On conflict, update the offer content and score but never overwrite `status` or `first_seen_at`.
- Also dedupe on a hash of `lower(company)+lower(title)+city` to catch reposted offers.

## 7. Scoring

`score = title keyword hit (40) + description hits (5 each, max 25) + location match (15) + remote bonus (10) + freshness bonus (10)`, using the weights from `config.yaml`.

Hard filters, applied before scoring:
- Drop offers containing any `exclude_keywords` in the title.
- Drop offers outside the configured contract types.
- Drop offers with no keyword match in any active track.

`track` is the track with the most keyword hits. Keep `scoring.py` as pure functions so it is easy to unit test.

## 8. Implementation phases

### Phase 0: Setup
- Create the structure above, a virtual environment, `requirements.txt`, `.gitignore`.
- The user registers an app at https://francetravail.io (free), subscribes to the "Offres d'emploi" API, and puts `FT_CLIENT_ID` and `FT_CLIENT_SECRET` in `.env`.
- **Done when:** `pip install -r requirements.txt` works and `.env` is loaded.

### Phase 1: Collector
- `francetravail.py`: OAuth2 client-credentials token (cache it until expiry), search function with pagination, retry with backoff on 429/5xx, throttle requests (stay well under the rate limit).
- `normalize.py`: map API JSON to the flat offer dict.
- `db.py`: create tables, upsert offers.
- `collect.py`: for each active track keyword group, search, normalize, store. Log counts (fetched / new / updated) to the console and `collect.log`.
- **Done when:** `python collect.py` fills `jobs.db` with real offers and a second run adds no duplicates.

### Phase 2: Filtering and scoring
- Implement `scoring.py` and the hard filters, called from `collect.py` before storing.
- Unit tests with a few hand-written offers (match, no match, excluded, remote, fresh).
- **Done when:** tests pass and `SELECT title, score FROM offers ORDER BY score DESC LIMIT 20` looks sensible.

### Phase 3: Dashboard
`app.py` with Streamlit:
- Sidebar filters: track, city/department, contract type, minimum score, "new today only", status.
- Main table (`st.dataframe`): title, company, city, score, date, clickable link.
- Per-offer buttons: interested / applied / ignored, saved back to SQLite.
- Counters at the top (new today, applied, total) and one chart of offers per track.
- **Done when:** `streamlit run app.py` shows results, filters work, and status changes persist after a restart.

### Phase 4: Scheduling
- `run_collect.bat`:
  ```bat
  @echo off
  cd /d C:\path\to\internship-finder
  .venv\Scripts\python.exe collect.py >> collect.log 2>&1
  ```
- Register it:
  ```bat
  schtasks /create /tn "InternshipCollector" /tr "C:\path\to\internship-finder\run_collect.bat" /sc daily /st 08:00
  ```
- In the task's Settings, enable "Run task as soon as possible after a scheduled start is missed" so a laptop that was off still runs it.
- **Done when:** the task runs by itself and `collect.log` shows a successful run.

### Phase 5 (optional)
- Windows notification after a run when new offers score above a threshold (e.g. `win10toast` or `plyer`).
- Add La Bonne Alternance as a second source (same `normalize` and `upsert` flow, `source` column set accordingly).
- Add one more internship-focused source if France Travail returns too few internships (see risks).
- Static `jobs.html` export for sharing without running Streamlit.

## 9. France Travail API notes

Verify everything below against the current official docs at https://francetravail.io/data/api before coding. Endpoints, scopes and codes may have changed.

- **Auth:** OAuth2 client credentials. The token endpoint and the scope for the "Offres d'emploi v2" API are in the docs (the scope name starts with `api_offresdemploiv2`).
- **Search:** `GET /partenaire/offresdemploi/v2/offres/search`. Useful parameters: `motsCles`, `departement` or `commune`, `typeContrat`, `range` (e.g. `0-149`, paginated), `publieeDepuis`, `sort`.
- **Responses:** an empty result may come back as HTTP 204, and a partial page as 206. Handle both.
- **Limits:** there is a maximum page size and a maximum total reachable range per query, plus a request rate limit. Paginate and throttle.
- **Contract types:** confirm how internships and work-study are labeled (contract type and nature fields). Inspect real responses and fix the `contract_types` mapping in `config.yaml` accordingly. Do not guess.

## 10. Risks and mitigations

- **Few internship offers on France Travail.** It covers jobs and alternance well, internships less so. After phase 1, check how many stage offers come back. If very few, prioritize phase 5 (additional source).
- **Keyword noise.** Words like "python" or "java" appear in unrelated offers. Rely on title weighting and `exclude_keywords`, and let the user tune `config.yaml`.
- **Secrets.** Never commit `.env` or `jobs.db`. Only `.env.example` goes in the repo.
- **Terms of use.** Use only official APIs. Do not scrape sites that forbid it.

## 11. Definition of done

- Daily run happens automatically and logs its result.
- The dashboard shows scored, filtered offers with working status tracking.
- Tuning keywords, city or weights requires editing only `config.yaml`.
- README explains setup in under 10 steps.
- Tests for scoring and normalization pass.
