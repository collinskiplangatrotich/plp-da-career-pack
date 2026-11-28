# Data Analytics Interview Preparation — Collins Rotich

## Part 1: Five Technical Questions

### 1. Explain a `LEFT JOIN` vs. an `INNER JOIN` with a practical example.
* **Answer:** An `INNER JOIN` returns only rows that have matching keys in both tables, whereas a `LEFT JOIN` returns all rows from the left table and appends matching columns from the right table (filling unmatched right-table columns with `NULL`).
* **Project Example:** When evaluating PesaPap acquisition channels, I used a `LEFT JOIN` from `users` to `transactions` (`FROM users u LEFT JOIN transactions t ON u.user_id = t.user_id`). Using an `INNER JOIN` would have excluded the `582` registered users (`13.32%`) with zero transactions, artificially inflating our user activation rate (`86.68%`) and ARPU (`KES 3,093.66`).

### 2. How do you handle missing data and outliers during data cleaning?
* **Answer:** I diagnose why values are missing or extreme and apply a documented rule tailored to business impact:
  * **Missing Data:** If a primary/foreign key or critical grouping dimension (`county`, `acquisition_channel`) is missing and cannot be reliably imputed, I remove the record and log the exact count. For optional attributes or zero-activity left joins, I impute explicit labels (`'Unknown'`) or `0` (`COALESCE(SUM(amount), 0)`).
  * **Outliers:** I inspect distribution percentiles (`P95`, `P99`, `P99.5`) and domain bounds. Invalid values (`amount <= 0`) are dropped, while extreme positive spikes (`KES 85,000,000` in raw PesaPap transactions) are winsorised at the `99.5th` percentile (`KES 9,131.35`) and flagged (`is_amount_capped = 1`) so mean GTV is not distorted.

### 3. When should you report the median instead of the mean?
* **Answer:** Report the **median** whenever a distribution is heavily skewed or contains extreme outliers, because the median (50th percentile) is resistant to tail values while the arithmetic mean gets pulled toward the tail.
* **Project Example:** In PesaPap's completed transactions (`skewness = 2.67`), the **median ticket size is KES 894.50** (with an IQR of `KES 1,145.00`), whereas the **mean is KES 1,319.00** (`47.5%` higher) due to large merchant and bill payments. Reporting the median accurately represents a typical customer transaction, while the mean remains essential for computing total revenue (`Mean × Transaction Count = Total GTV`).

### 4. What does a p-value mean in hypothesis testing, and what does it *not* mean?
* **Answer:** A **p-value** is the probability of observing a test statistic at least as extreme as the one calculated from your sample, assuming the null hypothesis ($H_0$) is true. If $p < \alpha$ (typically `0.05`), the result is statistically unlikely under $H_0$, so we reject $H_0$.
* **What it does NOT mean:** It is **not** the probability that the null hypothesis is true, nor does it measure practical business importance—a tiny, commercially useless difference can yield $p < 0.001$ if the sample size is huge, so I always pair p-values with **effect sizes and 95% confidence intervals** (e.g., `+4.08 pp` lift, 95% CI `[2.07 pp, 6.09 pp]`).

### 5. How would you investigate a sudden 25% drop in daily transaction volume?
* **Answer:** I follow a structured funnel from data integrity to segmentation:
  1. **Verify Data Pipeline & Cutoffs:** Check ETL freshness, duplicate/dropped rows, partial-day reporting cutoffs (such as our `July 15` cutoff), or schema changes before assuming a business drop.
  2. **Decompose the Metric:** Break `Volume = Active Users × Transactions per User × Average Ticket Size` and check `Transaction Completion Rate` (`Completed` vs. `Failed`/`Pending`) to see whether users stopped initiating payments or payments started failing.
  3. **Segment by Dimension:** Slice the drop across `product` (`Send Money`, `Airtime`, `Bill Pay`, `Merchant Pay`), `county`, `acquisition_channel`, `kyc_tier`, and `experiment_group` to isolate whether the issue is localized (e.g., one biller API failing) or platform-wide.

---

## Part 2: Two Behavioural Stories (STAR Method)

### Story 1: Diagnosing Hidden Data Integrity & Temporal Anomalies (Attention to Detail & Problem Solving)
* **Situation:** While building the analytics pipeline for the PesaPap mobile-money dataset (`18,000` transactions and `4,500` users), initial summary queries showed implausibly high total payment volume (`> KES 1.5 billion`) and suspiciously early activity for newly registered users.
* **Task:** Audit the raw extracts across all six data-quality dimensions and design a reproducible cleaning module (`src/cleaning.py`) that preserved valid business activity without distorting KPIs.
* **Action:** I wrote automated diagnostic checks in Python and uncovered `18` extreme amount spikes (`KES 85,000,000`), `60` duplicate `txn_id`s, `533` orphan transactions referencing non-existent `user_id`s, `95` inconsistent product strings (`"send_money"`), and `6,130` transactions dated before the user's `signup_date`. Rather than silently deleting pre-signup records, I engineered an `is_pre_signup` audit flag, capped extreme amounts at the 99.5th percentile (`KES 9,131.35`), and pseudonymised contact tokens using salted SHA-256 hashing.
* **Result:** Reduced raw errors to zero verified post-cleaning anomalies, established a clean baseline of **KES 13.52M** in post-signup completed GTV across **4,371** users, and documented an 11-step cleaning log in SQLite so every metric in the executive report was 100% auditable.

### Story 2: Translating A/B Experiment Data into Channel-Specific Growth Recommendations (Communication & Business Impact)
* **Situation:** Product stakeholders wanted to decide whether to roll out a simplified onboarding flow (`Variant B`) to 100% of new PesaPap signups or keep the legacy multi-step onboarding flow (`Control A`), while also deciding how to allocate Q3 marketing spend across four acquisition channels.
* **Task:** Evaluate the onboarding experiment (`n = 4,357` validated users) for overall statistical significance and channel-level conversion differences, then translate those statistical results into clear commercial recommendations for non-technical leadership.
* **Action:** Using Python (`scipy.stats`) and SQLite, I conducted a two-proportion Z-test and Chi-Square independence test, proving that Variant B increased overall conversion from `11.19%` to `15.27%` (`+4.08 percentage points`, 95% CI `[2.07 pp, 6.09 pp]`, $z = 3.97, p = 7.23 \times 10^{-5}$). I then segmented the experiment by `acquisition_channel` and discovered the strongest conversion lifts in **Agent** (`+5.48 pp`) and **Referral** (`+4.36 pp`) signups, compared to **Search** (`+2.21 pp`). I synthesized these findings into a one-page executive decision brief (`reports/executive_summary.pdf`), a visual presentation deck (`reports/slides.pdf`), and a formula-driven Excel workbook (`reports/stakeholder_summary.xlsx`).
* **Result:** Equipped stakeholders with a quantified decision roadmap recommending immediate 100% rollout of Variant B (projected to generate **~178 incremental converted users per 4,350 signups**), reallocation of **15%–20%** of Search spend toward high-ARPU **Agent** (`KES 3,215.36`) and **Referral** (`KES 3,106.45`) channels, and a targeted UX audit of Search onboarding screens.
