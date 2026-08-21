# DuckDB Command Reference — Postgres Migration Workflow

INSTALL mysql;
LOAD mysql;

ATTACH 'host=localhost user=root password=root database=fineract_sarvp port=3306' AS mysql_db (TYPE mysql);

DETACH mysql_db;

CREATE TABLE m_client AS SELECT * FROM mysql_db.m_client;
CREATE TABLE m_loan AS SELECT * FROM mysql_db.m_loan;
CREATE TABLE m_loan_transaction AS SELECT * FROM mysql_db.m_loan_transaction;

Tailored to: `fineract_acme` legacy extraction → DuckDB → CSV/Excel handoff.

---

## 0. Setup (one time)

**Launcher** — save as `C:\duckdb\dd.bat`:

```bat
@echo off
C:\duckdb\duckdb.exe -init C:\duckdb\init.sql C:\data\migration.duckdb %*
```

**Config** — `C:\duckdb\init.sql`:

```sql
SET memory_limit = '8GB';          -- ~half your RAM; DuckDB spills to disk, does not crash
SET threads = 8;
SET temp_directory = 'D:/duckdb_tmp';   -- must exist; forward slashes
SET preserve_insertion_order = false;   -- big speedup on bulk loads
SET pg_pages_per_task = 10000;          -- larger read chunks from Postgres

INSTALL postgres;
LOAD postgres;

-- Remove this line once all tables are pulled locally:
ATTACH 'host=localhost port=5432 dbname=fineract_acme user=postgres password=root'
  AS pg (TYPE postgres, READ_ONLY);
```

Launch with `dd`.

### Three rules that cause most problems

| Rule | Why |
|---|---|
| **Always pass the `.duckdb` filename.** Bare `duckdb` = in-memory DB, everything vanishes on exit. | Silent data loss |
| **ATTACH does not persist across sessions.** Re-run every launch (or put it in `init.sql`). | `Catalog "pg" does not exist` |
| **One writer per `.duckdb` file.** CLI, `-ui`, and DBeaver are separate processes. | `File is already open in ... (PID nnnnn)` |

Lock stuck? `.quit` in the CLI, or `taskkill /PID <pid> /F`.

---

## 1. Dot commands (CLI meta)

| Command | Purpose |
|---|---|
| `.tables` | List tables |
| `.schema` | Show DDL for everything |
| `.maxrows 40` | Cap grid output — **set this before any `SELECT *`** |
| `.mode duckbox` | Default pretty table |
| `.mode line` | One field per line — **use for long text like view definitions** |
| `.mode csv` | Raw CSV to terminal |
| `.timer on` | Show query timings |
| `.read C:/data/script.sql` | Run a SQL file |
| `.output file.txt` / `.output` | Redirect results to file / back to screen |
| `.excel` | Open last result in Excel |
| `.help` | All dot commands |
| `.quit` | Exit cleanly (**releases the file lock**) |

---

## 2. Inspecting

```sql
-- Where am I?
SELECT current_database();
PRAGMA database_list;
PRAGMA database_size;

-- What's here?
.tables
SHOW ALL TABLES;                    -- includes attached DBs
SELECT table_name FROM information_schema.tables WHERE table_schema = 'main';

-- One table
DESCRIBE inst_plan_loan;            -- columns + types
SUMMARIZE inst_plan_loan;           -- min/max/nulls/distinct/avg — best first look
SELECT count(*) FROM inst_plan_loan;
FROM inst_plan_loan LIMIT 10;       -- SELECT * is optional in DuckDB
```

**Row counts for all tables at once:**

```sql
SELECT 'loan' t, count(*) c FROM loan
UNION ALL SELECT 'customer',              count(*) FROM customer
UNION ALL SELECT 'address_cust',          count(*) FROM address_cust
UNION ALL SELECT 'inst_plan_loan',        count(*) FROM inst_plan_loan
UNION ALL SELECT 'charges_loan',          count(*) FROM charges_loan
UNION ALL SELECT 'total_active_customer', count(*) FROM total_active_customer
UNION ALL SELECT 'vch',                   count(*) FROM vch
UNION ALL SELECT 'vch_n',                 count(*) FROM vch_n
UNION ALL SELECT 'vch_loan',              count(*) FROM vch_loan
UNION ALL SELECT 'config',                count(*) FROM config
UNION ALL SELECT 'account_code',          count(*) FROM account_code
UNION ALL SELECT 'accounting_category',   count(*) FROM accounting_category
UNION ALL SELECT 'account_code_loan',     count(*) FROM account_code_loan
UNION ALL SELECT 'country',               count(*) FROM country
UNION ALL SELECT 'state',                 count(*) FROM state
UNION ALL SELECT 'district',              count(*) FROM district
ORDER BY 2 DESC;
```

---

## 3. Postgres attach & pull

```sql
ATTACH 'host=localhost port=5432 dbname=fineract_acme user=postgres password=root'
  AS pg (TYPE postgres, READ_ONLY);

DETACH pg;                          -- cut the cord once pulls are done

-- Inspect source without transferring data
SHOW ALL TABLES;
SELECT table_schema, table_name FROM pg.information_schema.tables;
SELECT definition FROM pg.pg_catalog.pg_views WHERE viewname = 'v_loan';   -- use .mode line
```

**Size survey (runs on PG, transfers nothing):**

```sql
SELECT * FROM postgres_query('pg', $$
  SELECT relname, n_live_tup, pg_size_pretty(pg_total_relation_size(relid)) AS size
  FROM pg_stat_user_tables ORDER BY pg_total_relation_size(relid) DESC LIMIT 30
$$);
```

**Pull:**

```sql
CREATE OR REPLACE TABLE loan AS FROM pg.public.loan;        -- idempotent, safe to re-run

-- Filter on the way in — predicates push down to Postgres
CREATE OR REPLACE TABLE inst_plan_loan AS
FROM pg.public.inst_plan_loan
WHERE "date" >= DATE '2018-01-01';

-- Append a second slice
INSERT INTO inst_plan_loan FROM pg.public.inst_plan_loan WHERE "date" < DATE '2018-01-01';
```

**Generate 20 pull statements instead of typing them:**

```sql
SELECT 'CREATE OR REPLACE TABLE ' || table_name || ' AS FROM pg.public.' || table_name || ';'
FROM pg.information_schema.tables
WHERE table_schema = 'public'
  AND table_name IN ('loan','customer','inst_plan_loan','vch','vch_n','vch_loan','config');
```

Copy the output, paste, run.

**Arbitrary SQL on the Postgres side** (use when you need PG-specific functions or `::text` casts):

```sql
SELECT * FROM postgres_query('pg', $$ SELECT ... FROM ... $$);
```

---

## 4. ⚠️ The money-column check — never skip

Postgres `numeric` **with no precision** → DuckDB **`DOUBLE`** → float money → GL won't balance.
This is the #1 silent corruption in this workflow. Expression columns in views are the worst offenders.

**Find every float column in one shot:**

```sql
SELECT table_name, column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'main'
  AND data_type IN ('DOUBLE','FLOAT','REAL')
ORDER BY 1, 2;
```

**Re-pull through text if any amount column appears:**

```sql
CREATE OR REPLACE TABLE inst_plan_loan AS
SELECT * REPLACE (
  CAST(instalment            AS DECIMAL(19,6)) AS instalment,
  CAST(principal_outstanding AS DECIMAL(19,6)) AS principal_outstanding,
  CAST(charges               AS DECIMAL(19,6)) AS charges,
  CAST(interest_outstanding  AS DECIMAL(19,6)) AS interest_outstanding
)
FROM postgres_query('pg', $$
  SELECT id, loan_id, "date", sno, posted,
         instalment::text            AS instalment,
         principal_outstanding::text AS principal_outstanding,
         charges::text               AS charges,
         interest_outstanding::text  AS interest_outstanding
  FROM inst_plan_loan
$$);
```

`DECIMAL(x,y)` in `DESCRIBE` = safe. `DOUBLE` = fix it before you export anything.

---

## 5. Verification (your audit trail — save the output)

```sql
-- Counts + sums must match source EXACTLY
SELECT 'local' src, count(*) c, sum(instalment) s FROM inst_plan_loan
UNION ALL
SELECT 'pg', count(*), sum(instalment) FROM pg.public.inst_plan_loan;

-- Orphans: INNER JOINs silently drop these
SELECT count(*) AS orphan_scope_rows
FROM total_active_customer tac
LEFT JOIN loan l ON tac.loanid = l.id
WHERE l.id IS NULL;

-- In-scope loans with no schedule → will vanish from the extract
SELECT count(*) AS loans_without_schedule
FROM total_active_customer tac
JOIN loan l ON tac.loanid = l.id
LEFT JOIN inst_plan_loan p ON p.loan_id = l.id
WHERE p.loan_id IS NULL;

-- Coverage: these two numbers MUST be equal
SELECT
  (SELECT count(*) FROM total_active_customer) AS scope_loans,
  (SELECT count(DISTINCT p.loan_id)
     FROM inst_plan_loan p
     JOIN loan l ON p.loan_id = l.id
     JOIN total_active_customer tac ON tac.loanid = l.id) AS extracted_loans;

-- GL balance check (once v_loan is local)
SELECT sum(amount) AS should_be_zero FROM v_loan WHERE hidden = false;
```

---

## 6. Export

**Forward slashes in paths. No trailing semicolon inside `COPY (...)`.**

```sql
-- CSV — streams at constant memory, no size limit
COPY (SELECT * FROM v_migration_rows ORDER BY loanid, "date")
  TO 'C:/data/out.csv' (FORMAT csv, HEADER);

-- Parquet — typed, ~10x smaller, no date/quoting hell on re-import. Prefer this.
COPY (SELECT * FROM v_migration_rows)
  TO 'C:/data/out.parquet' (FORMAT parquet, COMPRESSION zstd);

-- Excel — HARD LIMIT 1,048,576 rows. Check count first.
INSTALL excel; LOAD excel;
COPY (SELECT * FROM summary) TO 'C:/data/summary.xlsx' (FORMAT xlsx, HEADER true);

-- Auto-split into chunks — replaces split_excel.py
COPY (
  SELECT * EXCLUDE (grp) FROM (
    SELECT *, (dense_rank() OVER (ORDER BY loanid) - 1) / 5000 AS grp
    FROM v_migration_rows
  ) ORDER BY loanid, "date"
) TO 'C:/data/out' (FORMAT csv, HEADER, PARTITION_BY grp, OVERWRITE_OR_IGNORE);
-- writes C:/data/out/grp=0/data_0.csv, grp=1/..., 5000 loans per file

-- Whole database dump (share with manager)
EXPORT DATABASE 'C:/data/export' (FORMAT parquet, COMPRESSION zstd);
IMPORT DATABASE 'C:/data/export';   -- on the receiving end
```

**Read files back in:**

```sql
SELECT * FROM 'C:/data/out.csv';
SELECT * FROM 'C:/data/*.parquet';                  -- glob works
CREATE TABLE t AS FROM read_csv('C:/data/out.csv', header=true);
```

---

## 7. Postgres → DuckDB syntax differences

| Postgres | DuckDB |
|---|---|
| `make_interval(days => n)` | `INTERVAL (n) DAY` |
| `to_date(x, 'yyyy-MM-dd')` | `strptime(x, '%Y-%m-%d')::DATE` |
| `date_trunc('month', d) + '1 mon -1 days'` | `last_day(d)` |
| `btrim(x)` | `trim(x)` |
| `x ~~* y` | `x ILIKE y` |
| `::character varying` | `::VARCHAR` |
| `to_char(d, 'yyyy-MM-dd')` | `strftime(d, '%Y-%m-%d')` |

**Date format trap:** `concat(date, ' 00:00:00')` renders per Postgres's `DateStyle` GUC, but **always ISO in DuckDB**. If the target expects DMY, pin it explicitly:

```sql
strftime(p."date", '%d-%m-%Y 00:00:00') AS "date"   -- 20-08-2018 00:00:00
strftime(p."date", '%Y-%m-%d 00:00:00') AS "date"   -- 2018-08-20 00:00:00
```

---

## 8. DuckDB niceties worth knowing

```sql
FROM tbl;                                  -- SELECT * is optional
SELECT * EXCLUDE (col_a, col_b) FROM tbl;  -- all columns except
SELECT * REPLACE (CAST(x AS DECIMAL(19,6)) AS x) FROM tbl;   -- swap one column's expr
SELECT COLUMNS('.*_amount') FROM tbl;      -- regex column selection
SELECT count(*) FILTER (WHERE status = 'ACTIVE') FROM loan;
SUMMARIZE tbl;                             -- instant profile of every column
```

---

## 9. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Catalog "pg" does not exist` | ATTACH lost on restart | Re-run `ATTACH`, or put it in `init.sql` |
| `database with name "pg" already exists` | Already attached | Just proceed, or `DETACH pg;` first |
| `File is already open in ... (PID n)` | Single-writer lock | `.quit` the other session, or `taskkill /PID n /F` |
| `.tables` empty after a pull | Running in-memory | Relaunch **with** `C:\data\migration.duckdb` |
| Pull hangs at 33% | Postgres computing a heavy view | Materialize on PG side first (below) |
| `Could not convert string to DECIMAL` | Bad value (`''`, `'N/A'`) in numeric col | `TRY_CAST(x AS DECIMAL(19,6))` |
| Money sums don't tie | `DOUBLE` columns | Re-pull via `::text` → `DECIMAL` |

**Heavy view stalling?** Snapshot it on the Postgres side once, then pull a plain table:

```sql
-- in pgAdmin
CREATE SCHEMA IF NOT EXISTS mig;
CREATE TABLE mig.v_loan_snap AS SELECT * FROM public.v_loan;
CREATE INDEX ON mig.v_loan_snap (loan_id);
```
```sql
-- in DuckDB
CREATE OR REPLACE TABLE v_loan AS FROM pg.mig.v_loan_snap;
```

Slow once, fast forever — and you get a frozen, auditable snapshot, which is what you want for a GL extract anyway.

---

## 10. Daily loop

```
dd                                  → open migration.duckdb with config
.tables                             → confirm data is there
.maxrows 40 / .timer on             → guards
<run query>                         → iterate freely, all local
COPY (...) TO '...' (FORMAT csv...) → export when happy
.quit                               → release the lock
```

GUI when you want one: `C:\duckdb\duckdb.exe -ui C:\data\migration.duckdb` (close the CLI first).
