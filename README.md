# Hey, I'm Saptrishi 👋

**Recovering Full-Stack Hopeful · Data Engineer in Progress · Certified Spite Developer**

**3+ Years Shipping Web Apps & Servers · Data Engineer in Progress · Certified Spite Developer**

I've spent the last 3 years building production web apps and running Linux, AWS, and DigitalOcean servers at a small agency — where you either learn fast or the site goes down. Then I watched AI generate an entire web app before my coffee cooled down, realized someone still has to wrangle the cursed CSVs feeding it, and quietly switched teams to data plumbing.

Plot twist: I have **zero** brand consistency. I tell everyone I'm focused on data engineering, and then spend 108 commits writing a hosting control panel in Go purely because the one at my job got on my nerves.

---

### 🧩 The Origin Story

1. Learned web dev. Got pretty comfortable centering things and fighting `undefined`.
2. Watched AI speedrun full-stack apps in seconds. Re-evaluated my life choices.
3. Pivoted to **Data Engineering** — less CSS, more SQL, and the sacred privilege of discovering that someone renamed a production column at 4:59 PM on a Friday.
4. Opened GitHub with the noble goal of staying laser-focused on one niche… and immediately failed.

---

### 🚧 Things I Built Instead of "Staying in My Lane"

#### **[hostQ](https://github.com/DreamyMonk/hostQ)** — *Weaponized workplace frustration*
My job's hosting control panel annoyed me into shipping my own. It's an ultra-light VPS panel packaged as a single Go binary and one systemd service behind Nginx (with optional Apache for `.htaccess` diehards), managing MariaDB 12.3 LTS, PHP-FPM 8.2–8.5, Let's Encrypt SSL, WordPress/WP-CLI, phpMyAdmin, Pure-FTPd, rclone backups, and UFW. Currently on `v0.16.0` because apparently a grudge still needs patch notes.

#### **[Mira (`mera-extension`)](https://github.com/DreamyMonk/mera-extension)** — *No, I can't explain the pivot either*
An open-source (AGPL-3.0) AI growth co-founder disguised as a golden puppy in Chrome's side panel. It opens its own tab group to browse, click, audit SEO and tracking pixels (GA4, Meta, Google Ads, GTM, TikTok, LinkedIn), inspect competitor ad libraries, draft posts, and run scheduled Autopilot routines. Passwords live in an on-device encrypted vault so the AI never sees them — and even in Auto mode, it politely stops before spending your money.

#### **[Plumb](https://github.com/DreamyMonk/plumb)** — *Okay fine, this one actually matches the bio*
A local-first analytics workbench built on DuckDB, Next.js/TypeScript, and Claude AI. Feed it messy CSV/TSV/Excel/JSON/SQLite files, Postgres/MySQL snapshots, APIs, Google Sheets, or live HTTP/Kafka streams (with snippets for Airflow, dbt, Spark, Vector, and Fivetran), and it cleans `"Total"` rows, mixed dates, `$1,234.50` / `(1,200)` / `1.234,50`, Windows-1252 chaos, and leading-zero ZIP codes. PII gets masked into keyed-hash tokens (`email_3fa91c`) before AI sees anything, queries stay locked to single read-only `SELECT` statements (30s timeout, external access off), anomalies hit your timeline, alerts fire to Slack/Discord/webhooks without leaking raw rows, and forecasts/random forests run right on your machine.

---

### 🧰 The Stack *(Realistically Annotated)*

| Area | What I Actually Use | Honest Notes |
| :--- | :--- | :--- |
| **Data & Plumbing** | SQL, Python, DuckDB, Kafka, Airflow, dbt | Trading JS `undefined` for SQL `NULL` was an emotional upgrade. |
| **Systems & Spite** | Go, Nginx, Apache, Linux, systemd, Docker | Turns out annoyance is a surprisingly effective compiler. |
| **Web & Extensions** | TypeScript, Next.js, JavaScript, HTML/CSS | I survived the frontend era. Mostly. Still haunts my Chrome extensions. |
| **AI & Safety Nets** | Claude API, PII tokenization, prompt duct tape | Models get 100% of the hype; data engineers do 80% of the cleanup. |
| **Daily Survival** | Git, docs, error logs, sheer stubbornness | `fix_pipeline_v4_final_FINAL.sql` is a valid commit strategy. |

---

### 📜 Personal Engineering Rules

* **Rule #1:** Never trust a CSV until you've checked its encoding, hidden headers, and whether row 412 is secretly `"GRAND TOTAL"`.
* **Rule #2:** No schema changes on Fridays. I like my weekends un-paged.
* **Rule #3:** AI explains why my query broke; I still blame the upstream API out of principle.
* **Rule #4:** If a tool wastes enough of my time at work, it quietly becomes a weekend Go project.
* **Rule #5:** Keep the cloud bill low enough that finance forgets I exist.

---

### ⚙️ Currently Running

```python
def saptrishi(pronouns="He/Him"):
    while True:
        ingest_questionable_data()
        mask_pii_before_anything_leaves_local()
        try:
            stay_focused_on_data_engineering()
        except AnnoyedAtWorkToolError:
            ship_replacement_in_go(version="v0.16.0")
        except ShinySideQuestError:
            build_chrome_extension_with_a_puppy()
        load_clean_tables()
        pray_nobody_renames_a_prod_column()
```

---

### 📬 Say Hi

Always down to talk **data pipelines**, **switching paths mid-journey**, **Go-powered VPS tooling**, or why bloated software makes developers build questionable side projects.

* **Email:** [hi@dreamymonk.xyz](mailto:hi@dreamymonk.xyz) — *(Always CC [saptrishiwork@gmail.com](mailto:saptrishiwork@gmail.com)! The custom domain runs on a free mail server, so its uptime SLA is basically "vibes and prayers.")*
* **Pronouns:** He/Him
* **Status:** Accepting beginner-friendly data collabs *(Friday schema pushes will be rejected with extreme prejudice).*
