# Activity 1: Project Metrics Report

**Prepared by:** Anshu Suroliya
**Date:** June 4, 2026
**Data Source:** [Onsite] Data dump - Sheet1.csv
**Accompanying Spreadsheet:** Activity_1_Candidate_Breakdown.xlsx
**Data Period:** September 17, 2025 – November 27, 2025 (71 days)

> Full per-candidate breakdowns are in the **"Writers," "Reviewers,"** and **"Dual Role"** tabs of the accompanying spreadsheet. The **"Benchmark & Flags"** tab contains all 18 flagged candidates with severity color-coding. The **"Raw Data"** tab contains the deduplicated source data (9,188 rows).

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Methodology & Data Preparation](#2-methodology--data-preparation)
3. [Question 1: AHT Per Task for Each Candidate](#3-question-1-aht-per-task-for-each-candidate)
4. [Question 2: Ideal / Recommended AHT](#4-question-2-ideal--recommended-aht)
5. [Question 3: Underperforming Candidates](#5-question-3-underperforming-candidates)
6. [Question 4: Edge Cases & Process-Driven Issues](#6-question-4-edge-cases--process-driven-issues)
7. [Appendix: Full AHT Table for All 116 Candidates](#7-appendix-full-aht-table-for-all-116-candidates)

---

## 1. Executive Summary

This report analyzes the performance of **118 unique candidates** (116 submitters + 2 pure reviewers) working on a prompt refinement and image generation project over a 71-day period. A total of **5,492 unique tasks** were submitted, accumulating **1,882.5 hours** of logged work time.

**Key Findings:**

- The overall project AHT is **20.57 minutes** per task.
- The recommended ideal AHT target is **15–20 minutes** per task.
- **18 candidates are flagged** for underperformance: **6 for critically slow AHT** (above the 46.5 min upper fence) and **12 for high rejection rates** (>15% with at least 5 reviewed tasks). No overlap exists between the two groups. Each flagged candidate is labeled [Writer] or [Dual] to indicate their role.
- 3 of the 6 speed-flagged candidates are driven by **timer/tracking bugs** — after adjustment, their AHTs normalize to acceptable levels.
- Several additional edge cases reveal **process-driven issues** (review bottleneck, reviewer inconsistency, stuck tasks) that should not be attributed to individual candidate inefficiency.

---

## 2. Methodology & Data Preparation

### 2.1 Understanding the Dataset

The CSV contains **9,193 raw records** (9,188 after removing 5 exact duplicates) with 8 columns:

| Column | Description |
|--------|-------------|
| `task_id` | Unique identifier for each task |
| `profile_id` | Unique identifier for each candidate/worker |
| `activity_type` | One of: `task_submitted`, `task_reviewed_approved`, `task_reviewed_rejected` |
| `activity_pipeline_stage_id` | Pipeline stage where the activity occurred |
| `task_current_pipeline_stage_id` | Current stage of the task in the workflow |
| `time_worked_in_seconds` | Time the candidate spent on this activity |
| `time_worked_hm` | Same time in HH:MM format |
| `created_at` | Timestamp of the activity |

### 2.2 Candidate Role Classification

The 118 unique profiles in the data perform different roles. I classified them into three groups based on their activity records:

| Role | Count | Definition |
|------|-------|------------|
| **Pure Writers** | 88 | Only submit tasks — never appear in any review activity |
| **Pure Reviewers** | 2 | Only review tasks — never appear in any submission activity |
| **Dual Role** | 28 | Both submit and review tasks |

AHT is computed **separately for writing and reviewing activities**, since these are fundamentally different tasks with different expected time profiles. A dual-role candidate's writing AHT and reviewing AHT are reported independently.

### 2.3 Handling Double-Counting

As instructed, tasks that were rejected and resubmitted must NOT be double-counted. A single task may appear multiple times in the data if:

- A writer **submits** it (1 record)
- A reviewer **rejects** it (1 record)
- The writer **resubmits** it (another record)
- A reviewer **approves** it (1 record)

**Approach:** I grouped all submission records by `(profile_id, task_id)` and summed the time across resubmissions. This means each task is counted **once** per candidate, but the total time includes all work done on that task (initial submission + any resubmissions). This is the correct approach because:

- The candidate genuinely spent that cumulative time to get the task through.
- Counting only the final submission would understate the true effort.
- Counting each submission as a separate task would inflate the task count and deflate the AHT.

### 2.4 AHT Formula

```
AHT (per candidate) = Total Time Spent on Submissions / Number of Unique Tasks Submitted
```

This formula uses only `task_submitted` activity records, since AHT should measure the time candidates spend *doing* the work, not reviewer time.

### 2.5 Quality Metric: Rejection Rate (Not Raw Approval Rate)

To measure quality, I use **rejection rate** = (rejected tasks / total reviewed tasks) rather than raw approval rate (approved / total submitted). This is important because 45% of submitted tasks were never reviewed — using approvals/submissions would unfairly penalize candidates whose work is sitting in a review backlog, not because it is poor quality.

### 2.6 Data Quality Notes

- **5 exact duplicate rows** were removed before analysis (9,193 → 9,188 rows). These are rows that are identical across all 8 columns and appear to be system-level logging glitches rather than genuine resubmissions:

| # | Task ID | Candidate ID | Activity | Time Worked | Created At | Extra Copies |
|---|---------|-------------|----------|-------------|------------|-------------|
| 1 | `cc329b63` | `1eec6ece` | task_submitted | 1,329s (22 min) | 2025-10-02 14:26:37 | 2 |
| 2 | `e6b427f9` | `bc4c08f9` | task_submitted | 1,248s (20 min) | 2025-10-15 22:12:08 | 2 |
| 3 | `d7da6f1a` | `a06ab727` | task_submitted | 1,221s (20 min) | 2025-10-19 20:41:15 | 1 |

  **Why these are duplicates, not resubmissions:** All columns — including `task_id`, `profile_id`, `time_worked_in_seconds`, and `created_at` — are identical. A genuine resubmission would have a different `created_at` timestamp and typically a different `time_worked_in_seconds` value. The identical timestamps confirm these are duplicate log entries.

  **Candidates affected:** `1eec6ece` (top contributor, 272 tasks) and `a06ab727` (204 tasks) are both high-volume workers, so the duplicates have negligible impact on their AHT. `bc4c08f9` has only 5 tasks, so removing duplicates matters more for their individual numbers but has no effect on project-level metrics.

- **15 records** have `time_worked_in_seconds = 0` — 13 are post-rejection resubmissions, suggesting the platform may auto-resubmit tasks or candidates resubmit without making changes. These are included in counts but have negligible impact on AHT.
- Activity types breakdown (post-dedup): 5,705 submissions (62.1%), 3,225 approvals (35.1%), 258 rejections (2.8%).

---

## 3. Question 1: AHT Per Task for Each Candidate

### 3.1 Overall Project Metrics

| Metric | Value |
|--------|-------|
| Total unique candidates | 118 (116 submitters + 2 pure reviewers) |
| Total unique tasks submitted | 5,492 |
| Total time spent on submissions | 1,882.54 hours |
| **Overall Project AHT** | **20.57 minutes** |

### 3.2 AHT Table – Candidates with 10+ Tasks (Statistically Significant)

The table below shows the 77 candidates (out of 116 submitters) who submitted 10 or more unique tasks, sorted by volume (highest first). These candidates represent the bulk of the project's output.

| # | Candidate ID | Unique Tasks | Total Submissions | Total Hours | AHT (min) | Approved Tasks | Approval % |
|---|--------------|-------------|-------------------|-------------|-----------|----------------|------------|
| 1 | `1eec6ece` | 272 | 278 | 117.60 | 25.93 | 139 | 51.1% |
| 2 | `da1b19c3` | 266 | 266 | 59.25 | 13.37 | 118 | 44.4% |
| 3 | `1398274c` | 256 | 285 | 61.40 | 14.38 | 120 | 46.9% |
| 4 | `28168c12` | 250 | 255 | 60.68 | 14.57 | 83 | 33.2% |
| 5 | `ef255670` | 214 | 235 | 46.01 | 12.90 | 115 | 53.7% |
| 6 | `a06ab727` | 204 | 222 | 56.55 | 16.63 | 165 | 80.9% |
| 7 | `07cf8f51` | 179 | 179 | 53.21 | 17.83 | 43 | 24.0% |
| 8 | `470e308e` | 167 | 172 | 55.52 | 19.95 | 92 | 55.1% |
| 9 | `5d5db29e` | 166 | 166 | 39.41 | 14.25 | 69 | 41.6% |
| 10 | `ca269d68` | 155 | 159 | 36.87 | 14.27 | 81 | 52.3% |
| 11 | `a3fba2ad` | 146 | 153 | 38.74 | 15.92 | 77 | 52.7% |
| 12 | `c5d5f42e` | 136 | 143 | 36.24 | 15.98 | 72 | 52.9% |
| 13 | `065ae6d3` | 135 | 135 | 40.50 | 18.00 | 49 | 36.3% |
| 14 | `af7a0d1b` | 134 | 141 | 120.85 | **54.12** | 112 | 83.6% |
| 15 | `aa7d65da` | 132 | 135 | 55.92 | 25.42 | 100 | 75.8% |
| 16 | `4bee07c1` | 128 | 142 | 24.08 | 11.28 | 64 | 50.0% |
| 17 | `4335b9d2` | 122 | 123 | 24.91 | 12.25 | 45 | 36.9% |
| 18 | `39a2c3d7` | 119 | 120 | 50.00 | 25.22 | 80 | 67.2% |
| 19 | `f60c029a` | 116 | 117 | 37.94 | 19.63 | 65 | 56.0% |
| 20 | `13209cf3` | 103 | 107 | 30.66 | 17.85 | 51 | 49.5% |
| 21 | `c6d12c85` | 101 | 103 | 25.68 | 15.25 | 45 | 44.6% |
| 22 | `2fb982c0` | 92 | 92 | 29.94 | 19.52 | 70 | 76.1% |
| 23 | `1bb9f49e` | 89 | 102 | 17.38 | 11.72 | 16 | 18.0% |
| 24 | `af9f878b` | 87 | 88 | 14.99 | 10.33 | 63 | 72.4% |
| 25 | `8ef4b610` | 77 | 85 | 21.33 | 16.62 | 64 | 83.1% |
| 26 | `4ffabfe4` | 75 | 75 | 33.93 | 27.15 | 19 | 25.3% |
| 27 | `d742479f` | 70 | 71 | 26.47 | 22.68 | 44 | 62.9% |
| 28 | `3e4e57f9` | 67 | 67 | 26.94 | 24.13 | 54 | 80.6% |
| 29 | `b50ca87a` | 65 | 65 | 24.66 | 22.77 | 53 | 81.5% |
| 30 | `6aef77fd` | 64 | 64 | 29.78 | 27.92 | 12 | 18.8% |
| 31 | `ea010118` | 57 | 60 | 14.16 | 14.90 | 32 | 56.1% |
| 32 | `e1935d2e` | 55 | 61 | 13.74 | 15.00 | 43 | 78.2% |
| 33 | `a0e11908` | 52 | 52 | 16.18 | 18.67 | 1 | **1.9%** |
| 34 | `0d7afadf` | 51 | 51 | 42.00 | **49.40** | 29 | 56.9% |
| 35 | `07b0a7b6` | 50 | 50 | 8.16 | 9.80 | 2 | **4.0%** |
| 36 | `52f664dc` | 50 | 57 | 16.52 | 19.83 | 25 | 50.0% |
| 37 | `bf986aea` | 46 | 51 | 13.40 | 17.48 | 40 | 87.0% |
| 38 | `8c34cc41` | 43 | 49 | 27.78 | **38.77** | 33 | 76.7% |
| 39 | `bfddce90` | 42 | 43 | 6.30 | 9.00 | 24 | 57.1% |
| 40 | `d4a4d153` | 39 | 39 | 13.15 | 20.23 | 9 | 23.1% |
| 41 | `36e0b2ca` | 38 | 38 | 8.95 | 14.13 | 17 | 44.7% |
| 42 | `ad8ffd41` | 35 | 36 | 85.60 | **146.75** | 15 | 42.9% |
| 43 | `cc85b92b` | 31 | 31 | 8.68 | 16.80 | 19 | 61.3% |
| 44 | `d45ccbd8` | 31 | 31 | 20.56 | **39.80** | 2 | **6.5%** |
| 45 | `6c1dd801` | 29 | 29 | 10.00 | 20.70 | 19 | 65.5% |
| 46 | `e3dc85f1` | 28 | 28 | 6.10 | 13.07 | 1 | **3.6%** |
| 47 | `c65c7629` | 24 | 26 | 6.34 | 15.85 | 18 | 75.0% |
| 48 | `bca2a13f` | 22 | 22 | 7.68 | 20.93 | 16 | 72.7% |
| 49 | `1e26a9a3` | 21 | 21 | 4.16 | 11.87 | 12 | 57.1% |
| 50 | `f7b2eac4` | 21 | 22 | 8.78 | 25.08 | 2 | 9.5% |
| 51 | `8a4f7669` | 20 | 20 | 7.62 | 22.87 | 3 | 15.0% |
| 52 | `4ad20ef1` | 19 | 19 | 6.31 | 19.93 | 6 | 31.6% |
| 53 | `d9979cd4` | 19 | 19 | 4.10 | 12.95 | 8 | 42.1% |
| 54 | `e65a4708` | 18 | 21 | 10.15 | 33.82 | 14 | 77.8% |
| 55 | `7d382bfc` | 18 | 18 | 4.19 | 13.97 | 0 | **0.0%** |
| 56 | `4ed706f2` | 18 | 21 | 8.09 | 26.95 | 14 | 77.8% |
| 57 | `0e12d048` | 17 | 17 | 10.61 | **37.47** | 6 | 35.3% |
| 58 | `0bb9f148` | 17 | 17 | 4.91 | 17.35 | 4 | 23.5% |
| 59 | `1f5c1cce` | 17 | 17 | 6.22 | 21.95 | 7 | 41.2% |
| 60 | `2182e239` | 17 | 18 | 12.20 | **43.07** | 8 | 47.1% |
| 61 | `7049dd3b` | 15 | 15 | 2.97 | 11.88 | 7 | 46.7% |
| 62 | `4a961968` | 15 | 15 | 8.16 | 32.63 | 9 | 60.0% |
| 63 | `ac03dad2` | 15 | 15 | 5.25 | 21.00 | 0 | **0.0%** |
| 64 | `0197b06d` | 14 | 15 | 5.86 | 25.13 | 10 | 71.4% |
| 65 | `e8b889bd` | 14 | 14 | 4.45 | 19.08 | 12 | 85.7% |
| 66 | `c0a90160` | 14 | 14 | 4.07 | 17.45 | 10 | 71.4% |
| 67 | `d729cdc1` | 14 | 14 | 14.13 | **60.53** | 10 | 71.4% |
| 68 | `8c7c1ac7` | 13 | 16 | 6.32 | 29.18 | 11 | 84.6% |
| 69 | `78e6936a` | 13 | 13 | 13.69 | **63.17** | 7 | 53.8% |
| 70 | `b8b0b5b1` | 12 | 12 | 4.09 | 20.45 | 9 | 75.0% |
| 71 | `5f7c54c3` | 12 | 12 | 2.09 | 10.43 | 2 | 16.7% |
| 72 | `57b42d19` | 12 | 14 | 4.87 | 24.37 | 3 | 25.0% |
| 73 | `0deb02ab` | 10 | 12 | 2.90 | 17.40 | 9 | 90.0% |
| 74 | `1d3b582d` | 10 | 10 | 19.87 | **119.22** | 5 | 50.0% |
| 75 | `95b3f9a8` | 10 | 10 | 3.87 | 23.20 | 10 | 100.0% |
| 76 | `07715809` | 10 | 11 | 4.44 | 26.65 | 7 | 70.0% |
| 77 | `8252d9cb` | 10 | 11 | 2.60 | 15.62 | 10 | 100.0% |

> **Note:** The remaining 39 candidates (with fewer than 10 tasks each) are listed in the Appendix. Their small sample sizes make AHT less statistically meaningful, but they are included for completeness.

### 3.3 AHT Distribution Summary (All Submitters)

| Statistic | Value |
|-----------|-------|
| Number of candidates (10+ tasks) | 77 |
| Minimum AHT | 9.00 min |
| P25 (25th percentile) | 14.90 min |
| **Median (P50)** | **19.52 min** |
| Mean | 24.72 min |
| P75 (75th percentile) | 25.22 min |
| P90 | ~43 min |
| Maximum AHT | 146.75 min |
| Standard Deviation | 21.00 min |

**Explanation:** The mean (24.72 min) is notably higher than the median (19.52 min), indicating a right-skewed distribution. A few extremely slow candidates are pulling the average up. The median is therefore a more reliable measure of "typical" performance.

### 3.4 AHT by Role

| Role | Count | Mean AHT | Median AHT | P25 | P75 |
|------|-------|----------|------------|-----|-----|
| **Pure Writers** | 88 | 29.3 min | 19.3 min | 15.8 min | 28.1 min |
| **Dual Role (Writing)** | 28 | — | 17.9 min | — | — |
| **Dual Role (Reviewing)** | 28 | — | 12.7 min | — | — |
| **Pure Reviewers** | 2 | — | ~11 min | — | — |

**Key Insight:** Dual-role candidates have a slightly lower writing AHT (median 17.9 min) compared to pure writers (19.3 min), suggesting that exposure to the review side may help them understand quality expectations and work more efficiently. Reviewing takes less time than writing (median 12.7 min vs 19.3 min), which is expected since reviewers evaluate existing work rather than creating from scratch.

---

## 4. Question 2: Ideal / Recommended AHT

### 4.1 Statistical Approach

To establish a clean baseline, I used the **Interquartile Range (IQR) method** on **pure writers only (n=88)**, excluding dual-role candidates to avoid contamination from role-switching effects.

| Parameter | Value | Explanation |
|-----------|-------|-------------|
| P25 | 15.8 min (~947s) | 25% of writers are faster than this |
| P50 (Median) | 19.3 min (~1,158s) | The typical writer's AHT |
| P75 | 28.1 min (~1,686s) | 75% of writers are faster than this |
| IQR | 12.3 min (~738s) | Spread of the middle 50% of writers |
| Upper Fence (P75 + 1.5 × IQR) | 46.5 min (~2,793s) | Statistical threshold for outliers |

### 4.2 Recommendation

| | AHT Range | Rationale |
|---|-----------|-----------|
| **Ideal Target** | **16–20 minutes** | The P25–P50 range where the most productive, high-quality writers operate. Represents the sweet spot of efficiency without sacrificing quality. |
| **Acceptable Range** | 20–28 minutes | Within the P50–P75 band. Candidates here are functional but have room for improvement. Newer candidates or those working on more complex prompts may naturally fall here. |
| **Flagging Threshold** | > 28 minutes | Beyond P75. Candidates consistently above this warrant investigation. |
| **Outlier Threshold** | > 46.5 minutes | Beyond the statistical upper fence (P75 + 1.5×IQR). Statistically significant outliers requiring immediate attention. |

**Note on reviewer benchmarks:** With only 2 pure reviewers, a separate reviewer ideal AHT isn't statistically robust. Using all 30 reviewers (2 pure + 28 dual-role), the median review AHT is ~12.7 min, with most falling in the 7–16 minute range. This serves as a working benchmark for review efficiency.

### 4.3 Justification

The 16–20 minute target is not arbitrary. Three converging lines of evidence support it:

1. **Evidence-based:** Nearly half of all significant candidates already operate at or below 20 min AHT, proving it is achievable at scale.
2. **Quality-balanced:** Candidates like `a06ab727` (16.63 min, 80.9% approval), `8ef4b610` (16.62 min, 83.1% approval), and `bf986aea` (17.48 min, 87.0% approval) demonstrate that 16–20 minutes is sufficient to produce high-quality work. Candidates consistently below P25 (~16 min) should be audited for quality, as speed may come at the cost of thoroughness.
3. **Project-appropriate:** Given the 5-phase prompt refinement workflow (seed prompt → rewrite → generate → evaluate → compare), 16–20 minutes allows roughly 3–4 minutes per phase, which is reasonable for an experienced annotator.

---

## 5. Question 3: Underperforming Candidates

**18 candidates are flagged** in total, based on two independent criteria:

1. **Speed:** AHT above the upper fence (>46.5 min / ~2,793 seconds) — **6 candidates** flagged
2. **Quality:** Rejection rate above 15% with at least 5 reviewed tasks — **12 candidates** flagged

There is **no overlap** between these two groups (none of the 6 speed-flagged candidates have rejection rates above 15%), giving a total of **18 unique flagged candidates**.

I use **rejection rate** (rejections / reviewed tasks) rather than raw approval rate to avoid penalizing candidates whose work is pending in the review backlog. Each flagged candidate is labeled `[Writer]` or `[Dual]` to indicate their role.

### 5.1 Category A: Critically Slow Candidates (AHT > 46.5 min)

These candidates exceed the statistical outlier threshold. For those with suspected timer bugs, I calculated **adjusted AHTs** after excluding anomalous entries:

| Candidate | Role | Tasks | Raw AHT | Adjusted AHT | Approval % | Severity | Root Cause |
|-----------|------|-------|---------|-------------|------------|----------|------------|
| `ad8ffd41` | Writer | 35 | **146.75 min** | **~11.3 min** | 42.9% | Timer Bug | 8 tasks on Nov 25 logged ~10 hrs each within 29 min. After exclusion, AHT is actually strong. |
| `1d3b582d` | Writer | 10 | **119.22 min** | **~18.0 min** | 50.0% | Timer Bug | Single 17-hour task inflates entire AHT. After exclusion, candidate is within ideal range. |
| `78e6936a` | Writer | 13 | **63.17 min** | — | 53.8% | Genuine | 3× the ideal AHT with moderate quality. Consistent pattern across tasks. |
| `d729cdc1` | Writer | 14 | **60.53 min** | — | 71.4% | Genuine | Slow but good quality. Possibly over-investing in each task. |
| `af7a0d1b` | Dual | 134 | **54.12 min** | **~26.2 min** | 83.6% | Mixed | Two entries >100,000s (timer left running). After exclusion, AHT of ~26 min is within acceptable range. One of the most prolific workers (134 written + 77 reviewed). |
| `0d7afadf` | Writer | 51 | **49.40 min** | — | 56.9% | Genuine | Slow AND below-average quality. Clear underperformance. |

### 5.2 Category B: High Rejection Rate (>15% of Reviewed Tasks)

These candidates' reviewed work is frequently rejected, indicating quality issues:

| Candidate | Role | Reviewed Tasks | Rejection Rate | AHT (min) | Severity |
|-----------|------|---------------|---------------|-----------|----------|
| `57b42d19` | Writer | 6 | **50.0%** | 24.37 | HIGH |
| `2182e239` | Writer | 10 | **30.0%** | 43.07 | HIGH (also slow) |
| `6aef77fd` | Writer | 17 | **29.4%** | 27.92 | HIGH |
| `4ed706f2` | Writer | 14 | **28.6%** | 26.95 | HIGH |
| `8c7c1ac7` | Writer | 11 | **27.3%** | 29.18 | MODERATE |
| `4ad20ef1` | Writer | 8 | **25.0%** | 19.93 | MODERATE |
| `c65c7629` | Writer | 18 | **22.2%** | 15.85 | MODERATE |
| `1398274c` | Dual | 126 | **20.6%** | 14.38 | MODERATE (high volume) |
| `52f664dc` | Writer | 31 | **19.4%** | 19.83 | MODERATE |
| `ef255670` | Writer | 121 | **18.2%** | 12.90 | MODERATE (high volume) |
| `8c34cc41` | Writer | 35 | **17.1%** | 38.77 | HIGH (also slow) |
| `e65a4708` | Writer | 16 | **18.8%** | 33.82 | HIGH (also slow) |

### 5.3 Category C: Dual Problem — Slow AND High Rejection Rate

The most concerning candidates fail on both speed and quality:

| Candidate | Role | Tasks | AHT (min) | Rejection Rate | Issue Summary |
|-----------|------|-------|-----------|---------------|---------------|
| `2182e239` | Writer | 17 | 43.07 | 30.0% | Very slow AND high rejections |
| `8c34cc41` | Writer | 43 | 38.77 | 17.1% | Slow AND elevated rejections |
| `e65a4708` | Writer | 18 | 33.82 | 18.8% | Slow AND elevated rejections |
| `6aef77fd` | Writer | 64 | 27.92 | 29.4% | Moderately slow AND high rejections |

### 5.4 Recommended Next Steps

| Action | Candidates | Rationale |
|--------|------------|-----------|
| **Investigate Timer Issues First** | `ad8ffd41` [Writer], `1d3b582d` [Writer], `af7a0d1b` [Dual] | Their extreme AHT values are driven by timer/tracking bugs. After exclusion, all three fall within or near the acceptable range. Recalculate and re-evaluate before taking any action. |
| **Mandatory Retraining + Probation** | `57b42d19`, `6aef77fd`, `4ed706f2`, `8c7c1ac7`, `2182e239` | Rejection rates of 25–50%. Pull the actual rejection reasons (if available) to determine if training, tooling, or task assignment changes would help. Pair with a mentor or add mandatory pre-submission checklist. For `4ed706f2`, conduct a 1:1 calibration session with their most common reviewer. |
| **Speed Coaching** | `d729cdc1`, `78e6936a`, `0d7afadf` | These candidates are genuinely slow. `d729cdc1` has good quality (71.4% approval) and may benefit from time management coaching. `0d7afadf` needs both speed and quality improvement. |
| **Dual-Problem Priority Review** | `2182e239`, `8c34cc41`, `e65a4708`, `6aef77fd` | Flagged on both AHT and rejection rate. Prioritize for immediate performance review. |
| **Consider Role Split** | Dual-role candidates flagged on writing AHT | Consider whether splitting time between writing and reviewing is contributing to lower efficiency in one or both activities. |
| **Monitor (Borderline)** | `1398274c`, `ef255670`, `52f664dc` | High volume candidates with borderline rejection rates (18–21%). These may normalize with reviewer calibration. Monitor for 2 weeks. |
| **Audit for Quality** | `07b0a7b6` [Writer], `bfddce90` [Writer] | AHT under 10 min (suspiciously fast). Verify they are not rushing through tasks. |

---

## 6. Question 4: Edge Cases & Process-Driven Issues

The following performance issues are **NOT caused by candidate inefficiency** and should be understood as systemic or process-level problems.

### 6.1 Timer / Time-Tracking Bugs

**Candidate `ad8ffd41` [Writer] (AHT: 146.75 min → Adjusted: ~11.3 min):**
Eight tasks submitted on November 25, 2025 between 00:02 and 00:31 (29 minutes total) each logged ~36,000 seconds (10 hours). Tasks were submitted ~4 minutes apart, making it physically impossible for each to have taken 10 hours. This is a clear platform timer bug — the timer didn't reset between tasks or recorded cumulative session time.

**Impact:** Inflates this candidate's AHT by ~13x. Excluding only the 8 bugged tasks (>10,000s each), the remaining 27 tasks have an AHT of ~11.3 min — actually a strong performer. This candidate is being severely misrepresented by bad data.

**Candidate `1d3b582d` [Writer] (AHT: 119.22 min → Adjusted: ~18.0 min):**
One task logged at 17 hours 10 minutes (61,811 seconds), while the other 9 tasks average ~18 minutes each. This single outlier entry inflates their AHT from a normal ~18 min to 119 min.

**Impact:** Almost certainly a "forgot to close the timer" scenario. Excluding this single task, the candidate is performing at an acceptable level.

**Candidate `af7a0d1b` [Dual Role] (AHT: 54.12 min → Adjusted: ~26.2 min):**
One of the most prolific workers in the dataset (134 tasks written + 77 reviewed) with 83.6% approval. Two entries on October 24 logged >100,000 seconds each (~28–32 hours) — sessions where the timer was never stopped.

**Impact:** Inflates writing AHT from ~26.2 min (acceptable range) to 54.12 min (flagged). After adjustment, this is a strong performer, not an underperformer.

**Recommendation:** Implement automatic session timeout (e.g., auto-pause after 2 hours of inactivity); cap maximum per-task time at a reasonable ceiling for AHT calculations; flag entries beyond 3 standard deviations from the task mean.

### 6.2 Review Pipeline Bottleneck

Of the 5,349 unique submitted task IDs, only **2,866 (53.6%)** have received any review action (approved or rejected). This means **2,483 tasks (46.4%) have never been reviewed at all.**

This has two critical impacts on the analysis:

1. **Understated approval rates:** Many candidates show low approval percentages not because their work is poor, but because their tasks are sitting in a review backlog. For example, a candidate with 100 submitted tasks, 30 approved, and 70 pending appears to have a 30% approval rate, when in reality 70 tasks have simply not been looked at yet.

2. **Invisible quality signals:** We cannot distinguish between "task was reviewed and is poor quality" vs. "task was never reviewed" from the approval rate alone.

**Recommendation:** Approval rates should be calculated using only tasks that have received at least one review action (approved or rejected), not against total submissions. The project lead should prioritize clearing the review backlog to enable accurate quality measurement.

### 6.3 Reviewer Inconsistency

Analysis of reviewer behavior reveals significant inconsistency:

| Reviewer ID | Reviews Done | Approvals | Rejections | Approval Rate | Avg Time/Review |
|-------------|-------------|-----------|------------|---------------|-----------------|
| `a0e11908` | 275 | 275 | 0 | **100.0%** | 8.85 min |
| `7dd60598` | 160 | 160 | 0 | **100.0%** | 1.58 min |
| `07cf8f51` | 247 | 247 | 0 | **100.0%** | 24.53 min |
| `da1b19c3` | 277 | 275 | 2 | 99.3% | 9.64 min |
| `470e308e` | 168 | 71 | 97 | **42.3%** | 6.36 min |

**Issues identified:**

- **Reviewer `7dd60598`** approves 100% of tasks in an average of **1.58 minutes** each. This is suspiciously fast for a 5-phase evaluation task and suggests rubber-stamping without genuine review.
- **Reviewer `470e308e`** rejects **57.7%** of tasks — nearly 3× the project average rejection rate (7.4%). Either this reviewer is assigned disproportionately poor work, or they are applying significantly stricter standards.
- The gap between the strictest reviewer (42.3% approval) and the most lenient (100% approval) is **57.7 percentage points**. This means a candidate's apparent "quality" heavily depends on which reviewer they get.

**Impact on candidate assessment:** A candidate whose work is reviewed by `470e308e` will appear to have much lower quality than an identical candidate reviewed by `7dd60598` or `a0e11908`. This reviewer variance contaminates our ability to accurately assess candidate quality.

**Recommendation:** Conduct a reviewer calibration exercise immediately. Have all reviewers grade the same set of 20 tasks and compare scores. Establish clear rubric thresholds and ensure inter-rater reliability before using approval rates to evaluate candidates.

### 6.4 Zero-Time Resubmissions

15 records show `time_worked_in_seconds = 0`:
- 13 are `task_submitted` events — all follow a rejection event, suggesting the platform may auto-resubmit tasks after rejection, or candidates are resubmitting without making changes
- 1 is `task_reviewed_rejected`
- 1 is `task_reviewed_approved`

**Impact:** If these are auto-resubmits, they artificially inflate the task submission count, making AHT appear lower than actual. If manual resubmits without rework, they waste reviewer time on unchanged tasks.

**Recommendation:** Investigate whether the platform has an auto-resubmit feature; if so, exclude from AHT calculations. If manual, add a minimum time-on-task gate before resubmission is allowed.

### 6.5 Stuck Tasks — Rejected but Never Resubmitted

**111 tasks** were rejected by reviewers but never resubmitted or completed. These represent wasted reviewer effort and incomplete work items that remain in limbo indefinitely.

**Impact:** Reviewers spent time evaluating these tasks (average review time for rejections: ~16 min) with zero productive output. This wasted reviewer capacity contributes to the review bottleneck described in Section 6.2.

**Recommendation:** Implement an SLA for resubmission after rejection (e.g., 48 hours). Auto-escalate stale rejected tasks to the project lead for reassignment to a different candidate.

### 6.6 Candidates with Very Few Tasks

39 candidates submitted fewer than 10 tasks. Some of these may be:
- **New joiners** who haven't ramped up yet
- **Candidates who dropped out** early
- **Test accounts** used for system validation

Their AHT values are statistically unreliable due to small sample sizes. For example, candidate `5d0ba0cb` has 1 task at 240 minutes — this could be a one-time anomaly rather than a pattern. These candidates should not be flagged as underperforming without additional context on their tenure and assignment history.

---

## 7. Appendix: Full AHT Table for All 116 Candidates

### Submitters with Fewer Than 10 Tasks (39 of 116 submitters)

| # | Candidate ID | Unique Tasks | Total Submissions | Total Hours | AHT (min) | Approved Tasks | Approval % |
|---|--------------|-------------|-------------------|-------------|-----------|----------------|------------|
| 78 | `89363953` | 9 | 9 | 2.37 | 15.80 | 7 | 77.8% |
| 79 | `e56acb56` | 9 | 10 | 2.49 | 16.62 | 5 | 55.6% |
| 80 | `e606eb26` | 9 | 9 | 2.25 | 15.00 | 5 | 55.6% |
| 81 | `9494caf5` | 9 | 9 | 2.36 | 15.73 | 8 | 88.9% |
| 82 | `57be2d19` | 8 | 8 | 9.40 | 70.47 | 6 | 75.0% |
| 83 | `5b7c02a8` | 8 | 9 | 1.59 | 11.90 | 4 | 50.0% |
| 84 | `4a34f329` | 8 | 8 | 2.27 | 17.03 | 3 | 37.5% |
| 85 | `d613d379` | 8 | 8 | 1.70 | 12.72 | 8 | 100.0% |
| 86 | `92e3ac40` | 7 | 7 | 2.08 | 17.87 | 6 | 85.7% |
| 87 | `39f3841f` | 5 | 6 | 3.15 | 37.75 | 5 | 100.0% |
| 88 | `2625823e` | 5 | 5 | 1.69 | 20.25 | 3 | 60.0% |
| 89 | `c0ba9b9d` | 5 | 5 | 6.71 | 80.48 | 2 | 40.0% |
| 90 | `f076c289` | 5 | 5 | 1.52 | 18.28 | 2 | 40.0% |
| 91 | `bc4c08f9` | 5 | 5 | 1.80 | 21.62 | 4 | 80.0% |
| 92 | `df036f7a` | 4 | 4 | 0.90 | 13.50 | 4 | 100.0% |
| 93 | `71ed54fe` | 4 | 4 | 1.40 | 20.97 | 2 | 50.0% |
| 94 | `aa86c08e` | 4 | 4 | 1.15 | 17.18 | 3 | 75.0% |
| 95 | `12136512` | 3 | 4 | 1.25 | 24.95 | 1 | 33.3% |
| 96 | `0ae7ee66` | 3 | 3 | 1.32 | 26.32 | 3 | 100.0% |
| 97 | `01f3c44f` | 3 | 3 | 0.88 | 17.63 | 0 | 0.0% |
| 98 | `f49028f8` | 2 | 2 | 0.55 | 16.50 | 1 | 50.0% |
| 99 | `ee6f952b` | 2 | 2 | 0.43 | 12.93 | 0 | 0.0% |
| 100 | `5ff2be2f` | 2 | 2 | 0.27 | 8.13 | 0 | 0.0% |
| 101 | `c0812aa6` | 2 | 2 | 0.53 | 15.77 | 0 | 0.0% |
| 102 | `5204557e` | 2 | 2 | 0.62 | 18.65 | 1 | 50.0% |
| 103 | `759d2777` | 2 | 4 | 1.86 | 55.87 | 2 | 100.0% |
| 104 | `c887dd39` | 2 | 2 | 0.95 | 28.60 | 2 | 100.0% |
| 105 | `a844cbe3` | 1 | 1 | 0.46 | 27.88 | 0 | 0.0% |
| 106 | `5d0ba0cb` | 1 | 1 | 4.00 | 239.97 | 0 | 0.0% |
| 107 | `94db16dd` | 1 | 1 | 0.45 | 26.88 | 1 | 100.0% |
| 108 | `1506734b` | 1 | 1 | 1.13 | 67.92 | 1 | 100.0% |
| 109 | `e92ea4e2` | 1 | 1 | 0.31 | 18.37 | 1 | 100.0% |
| 110 | `e9e484cf` | 1 | 1 | 0.22 | 13.25 | 0 | 0.0% |
| 111 | `08ba0c10` | 1 | 1 | 0.28 | 16.97 | 1 | 100.0% |
| 112 | `ec56bd4f` | 1 | 1 | 0.51 | 30.70 | 0 | 0.0% |
| 113 | `4a8a0d54` | 1 | 1 | 0.53 | 32.02 | 0 | 0.0% |
| 114 | `077b39b9` | 1 | 1 | 1.09 | 65.28 | 0 | 0.0% |
| 115 | `7dd60598` | 1 | 1 | 0.04 | 2.45 | 0 | 0.0% |
| 116 | `9201a795` | 1 | 1 | 0.29 | 17.33 | 1 | 100.0% |

---

*End of Report*
