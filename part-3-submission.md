# Part 3 — Written leadership

## 3.1 — Your first 90 days of engineering standards

### Days 1–30: listen, co-design, and establish the baseline

I will not mandate rules; I will co-author them to build ownership.

- **Week 1 (observation).** I will shadow the engineers. I won't criticise the lack of tests; I will listen to their frustrations about bugs or shifting verbal deadlines.
- **Weeks 2–3 (the pull request habit).** I will introduce a lightweight code review process. To get adoption, I will position it as a safety net: "Let's protect each other from breaking production." We will use a basic template in GitHub/GitLab requiring one peer approval. I will personally review code to model constructive, empathetic feedback.
- **Week 4 (securing the timeline).** To address verbal dates, I will create a shared, visible kanban board. When business owners ask for features verbally, I will gently redirect: "Let's put it on the board so the team can size it accurately."

### Days 31–60: deep dive, automation, and stability

- **Weeks 5–6 (the testing minimum).** Asking for 100% test coverage fails. Instead, during a retrospective, I will propose a "zero regression" rule. We will write exactly one integration test for the most critical user flow (e.g. login or primary form submission) using a framework like Jest or Cypress.
- **Weeks 7–8 (guardrails).** I will automate standard enforcement. I will pair with a Developer II to set up Prettier, ESLint, and a pre-commit hook (Husky). This removes human friction; the machine becomes the bad guy enforcing formatting, not the lead.

### Days 61–90: predictability and continuous delivery

- **Month 3 (formalising estimation).** With peer reviews and basic linting running smoothly, we will tackle delivery. I will introduce simple t-shirt sizing (S, M, L) for board items.
- **Alignment with business.** I will present the kanban velocity to business owners: "Our data shows we safely ship 3 medium features per sprint. Which 3 are your top priority?" This changes the conversation from a negotiation to a data-driven choice, cementing engineering rigour as a tool for business predictability.

---

## 3.2 — Reporting pipeline

### 1. Incremental load and safety

We will use an idempotent upsert (merge) approach driven by a sliding window. Because data can arrive up to 3 days late, our daily incremental batch must look back at the last 4 days of data from `stg_delivery_ticket` based on `ingested_at`. The load is safe to re-run because it overwrites existing target records for a given `(site_code, product_code, ticket_date)` combination rather than blindly appending.

### 2. Duplicates and late corrections

- **Duplicates.** We deduplicate the staging data using a window function over `ticket_id`, ordering by `recorded_at DESC, ingested_at DESC` to ensure the latest corrected operator weight (`gross_kg`) is chosen.
- **Late corrections.** The daily aggregate calculation is re-run for any historical date impacted by the 4-day ingestion window. The `MERGE` statement will naturally overwrite historical aggregates with the corrected figures.

### 3. SQL sketch

```sql
-- Step 1: Deduplicate staging data within our lookback window
WITH deduped_staging AS (
  SELECT
    site_code,
    product_code,
    CAST(recorded_at AS DATE) AS ticket_date,
    (gross_kg - tare_kg) / 1000.0 AS net_tonnage,
    ROW_NUMBER() OVER (
      PARTITION BY ticket_id
      ORDER BY recorded_at DESC, ingested_at DESC
    ) AS rnk
  FROM stg_delivery_ticket
  WHERE ingested_at >= DATEADD(day, -4, GETDATE())
),

-- Step 2: Aggregate the clean data
daily_aggregates AS (
  SELECT
    site_code,
    product_code,
    ticket_date,
    SUM(net_tonnage) AS total_net_tonnage,
    COUNT(*)         AS ticket_count
  FROM deduped_staging
  WHERE rnk = 1
  GROUP BY site_code, product_code, ticket_date
)

-- Step 3: Idempotently upsert into the reporting table
MERGE INTO fact_daily_delivery_reporting AS target
USING daily_aggregates AS source
  ON  target.site_code    = source.site_code
  AND target.product_code = source.product_code
  AND target.ticket_date  = source.ticket_date
WHEN MATCHED THEN
  UPDATE SET
    target.net_tonnage  = source.total_net_tonnage,
    target.ticket_count = source.ticket_count
WHEN NOT MATCHED THEN
  INSERT (site_code, product_code, ticket_date, net_tonnage, ticket_count)
  VALUES (source.site_code, source.product_code, source.ticket_date,
          source.total_net_tonnage, source.ticket_count);
```

### 4. Indexing and bottlenecks at 10x scale

- **What to index.** On staging, a composite index on `(ingested_at, ticket_id)`. On the reporting table, a unique clustered index on the composite key `(ticket_date, site_code, product_code)`.
- **What breaks first at 10x (3M rows/day).** The `MERGE` statement will cause massive lock contention and slowdowns as the lookback window scans millions of rows. At that scale, we must pivot from a relational database to a distributed data lake architecture (e.g. Databricks/Delta Lake using `OPTIMIZE` and `Z-ORDER` on date columns), or use a temporary table partition-swap strategy.

---

## 3.3 — The slip

**Subjek:** Update: Rilis [Nama Fitur] mundur 2 minggu

Halo [Nama Business Owner],

Peluncuran [Nama Fitur] terpaksa mundur dua minggu dari target akhir bulan ini. Ada dua penyebabnya: partner eksternal kita terlambat memberikan bagian mereka, dan satu anggota tim inti kami mendadak sakit minggu ini.

Saya tahu ini kabar buruk, apalagi Anda sudah telanjur janji ke tim Anda. Saya minta maaf karena tidak menyiapkan waktu cadangan untuk masalah mendadak seperti ini. Ini murni tanggung jawab saya.

Agar tim Anda tidak terlalu kecewa, ini yang bisa kita tawarkan ke mereka:

- **Bisa lihat aplikasinya duluan:** Di tanggal rilis awal, Anda dan tim tetap bisa mencoba aplikasinya untuk melihat tampilannya, walaupun data aslinya belum masuk.
- **Persiapan internal maksimal:** Kami tetap menguji semua tombol dan fitur di belakang layar sekarang. Jadi, begitu partner kita selesai, kita bisa langsung rilis hari itu juga.

Kalau Anda butuh saya ikut rapat untuk menjelaskan ini ke tim Anda, tolong kabari. Mari kita ngobrol sebentar besok pagi supaya kita sepaham.

Terima kasih,

Stella Nurina Susanto
Digital Apps Development Lead
