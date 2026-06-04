# Activity 1 — Interview Explanation Guide

## How to Use This Document

This document is your personal cheat-sheet for explaining each answer during the interview. For every question, it covers:

- **What was asked** (in plain English)
- **How I thought about it** (the reasoning / mental model)
- **Step-by-step how I solved it** (what I actually did with the data)
- **Why I chose this approach over alternatives** (shows depth of thinking)
- **What to say if the interviewer pushes back** (counter-arguments ready)
- **Sample talking points** (short phrases you can say out loud)

**Supporting Materials:** The report (`Activity_1_Project_Metrics_Report.md`) is accompanied by a spreadsheet (`Activity_1_Candidate_Breakdown.xlsx`) with 5 tabs: **Writers** (88 pure writers), **Reviewers** (30 reviewers), **Dual Role** (28 dual-role candidates), **Benchmark & Flags** (18 flagged candidates with color-coded severity), and **Raw Data** (9,188 deduplicated rows). Reference the spreadsheet when the interviewer asks for specific candidate details.

---

## Before You Start: Understanding the Raw Data

Before diving into the questions, the interviewer will want to know you understood the data. Here is what you should say:

> "The CSV contains 9,193 rows of activity logs. Each row represents one action — either a candidate submitting a task, a reviewer approving it, or a reviewer rejecting it. There are 118 unique candidates — 88 pure writers, 2 pure reviewers, and 28 who do both. There are 5,349 unique tasks, and the data spans 71 days from mid-September to end of November 2025."

**Key thing to emphasize:** The same task can appear multiple times. A task gets submitted, might get rejected, resubmitted, and then approved. So the 9,193 rows do NOT mean 9,193 tasks — there are only 5,349 unique tasks. This distinction is critical to the entire analysis.

---

## Question 1: Determine the AHT Per Task for Each Candidate

### What Was Asked

Calculate the Average Handling Time (AHT) per task for every candidate in the data.

### How I Thought About It

The brief defined AHT as:

```
AHT = Total Time Spent / Tasks Completed
```

But I had to make three important decisions before I could apply this formula:

**Decision 1: What counts as "Total Time Spent"?**

The data has three activity types: `task_submitted`, `task_reviewed_approved`, and `task_reviewed_rejected`. I only used `task_submitted` records for the time calculation because:

- AHT should measure the *candidate's* work time, not reviewer time
- Reviewer time is a separate metric (review throughput)
- Including reviewer time would mix two different work types into one number

> **How to explain this:** "I focused exclusively on submission activity records because AHT is meant to capture how long a candidate takes to complete a task. Review time is the reviewer's workload, not the candidate's."

**Decision 1b: Segment by role — Writers vs. Reviewers vs. Dual Role**

I classified the 118 profiles into three groups: Pure Writers (88), Pure Reviewers (2), and Dual Role (28 — they both write and review). For dual-role candidates, I computed writing AHT and reviewing AHT separately because these are fundamentally different activities. A person's review speed should not be mixed into their writing speed.

> **How to explain this:** "I split candidates into writers, reviewers, and dual-role because writing and reviewing are different activities with different expected time profiles. A dual-role candidate might be a fast reviewer but a slow writer — lumping those together would mask the real issue."

**Decision 2: How to handle the double-counting problem?**

The brief explicitly warned: "do not doubly count tasks." Here is the core problem:

Imagine Candidate X works on Task #100:
- First submission: 20 minutes
- Reviewer rejects it
- Second submission (fixes): 10 minutes
- Reviewer approves it

**Wrong approach:** Count this as 2 tasks, each with their own time → AHT = (20+10)/2 = 15 min. This is wrong because it was really one task that took 30 minutes total.

**My approach:** Count this as 1 task, with total time 30 minutes → AHT = 30/1 = 30 min. This is correct because the candidate genuinely spent 30 minutes getting this task through.

I did this technically by grouping all `task_submitted` records by `(profile_id, task_id)` — so if the same candidate submitted the same task 3 times, I summed all the time but counted it as 1 unique task.

> **How to explain this:** "I grouped by candidate and task ID, summed the time across all submissions of the same task, and counted each unique task only once. This avoids inflating the task count while capturing the true total effort per task."

**Decision 3: What counts as "Tasks Completed"?**

I used **all unique tasks submitted** by the candidate as the denominator (not just approved tasks). Why?

- A task that was submitted but not yet reviewed is still a task the candidate spent time on
- Using only approved tasks as the denominator would punish candidates whose tasks are stuck in the review backlog (45% of tasks were never reviewed)
- The AHT should measure "how long does a candidate take to produce output", not "how long per approved output"

> **How to explain this:** "I used total unique tasks submitted as the denominator rather than only approved tasks, because nearly half the tasks were never reviewed. Using approved tasks would unfairly inflate AHT for candidates whose work is just sitting in a backlog."

### Step-by-Step What I Did

1. **Cleaned the data:** Removed 5 exact duplicate rows (9,193 → 9,188 rows). These were 3 distinct submission records that got logged multiple times (likely a platform bug). Specifically: task `cc329b63` by candidate `1eec6ece` (2 extra copies), task `e6b427f9` by `bc4c08f9` (2 extra copies), and task `d7da6f1a` by `a06ab727` (1 extra copy). I confirmed they are duplicates (not resubmissions) because all 8 columns — including the timestamp — are identical.
2. **Filtered to submissions only:** Kept only rows where `activity_type = 'task_submitted'` (5,710 rows)
3. **Grouped by (candidate, task):** For each unique combination of `profile_id` and `task_id`, I summed `time_worked_in_seconds` and counted how many submissions there were
4. **Aggregated per candidate:** For each `profile_id`, I counted unique tasks and summed total time
5. **Calculated AHT:** Divided total time by unique task count for each candidate
6. **Sorted by task volume:** Presented candidates with the most tasks first (more statistically reliable)

### The Result

- **118 unique candidates** total (116 submitters + 2 pure reviewers), each with individual AHT values
- Overall project AHT: **20.57 minutes**
- I highlighted 77 candidates with 10+ tasks as "statistically significant" and put the remaining 39 submitters in an appendix

### If the Interviewer Asks...

**"Why not use only completed/approved tasks in the denominator?"**
> "Because 45% of tasks were never reviewed. If I only counted approved tasks, a candidate who submitted 100 tasks but only had 30 reviewed would appear to have an AHT based on 30 tasks, even though they worked on 100. That would massively overstate their AHT and be unfair."

**"Why not include reviewer time?"**
> "AHT for a candidate should measure their productivity, not the reviewer's. If we mixed in review time, a candidate with a slow reviewer would appear to have a higher AHT even though they personally did the same amount of work."

**"Did you account for resubmissions?"**
> "Yes. When the same candidate submits the same task multiple times (after a rejection), I sum the total time across all attempts but count it as one task. So the AHT properly captures the total effort, without inflating the task count."

---

## Question 2: Establish the Ideal / Recommended AHT

### What Was Asked

Define what the ideal or recommended AHT should be for the project as a whole.

### How I Thought About It

There is no "correct" answer here from a textbook. The interviewer wants to see that you can derive a defensible benchmark from the data itself, rather than picking a random number.

My reasoning process was:

1. **I can't just use the overall average (20.57 min)** — because the average is pulled up by extreme outliers (one person has 146 min AHT). The mean is not robust to outliers.

2. **I can't just use the fastest person's AHT** — because the fastest people (9 min) might be rushing and producing poor quality work.

3. **I need a range that is both achievable AND maintains quality.** This means I need to look at candidates who are fast AND have good approval rates.

### Step-by-Step What I Did

**Step 1: Use the IQR method on PURE WRITERS only (clean baseline)**

I used only the 88 pure writers (not dual-role candidates) to avoid contamination from role-switching effects. This gives a cleaner baseline:

| Metric | Value | What It Means |
|--------|-------|---------------|
| P25 (25th percentile) | 15.8 min (~947s) | 25% of writers are faster than this |
| P50 (Median) | 19.3 min (~1,158s) | The "typical" writer's AHT |
| P75 (75th percentile) | 28.1 min (~1,686s) | 75% of writers are faster than this |
| IQR (P75 - P25) | 12.3 min (~738s) | Spread of the middle 50% |
| Upper Fence (P75 + 1.5 × IQR) | 46.5 min (~2,793s) | Statistical outlier threshold |

> **Why pure writers only?** Dual-role candidates split their time between writing and reviewing, which could affect their writing AHT. Using pure writers gives an uncontaminated baseline of what writing performance looks like.

> **Why IQR?** The IQR method is a standard statistical technique used in operations management and Six Sigma to define performance bands and flag outliers. It is resistant to extreme values (unlike the mean/standard deviation method), making it ideal for this skewed dataset.

**Step 2: Cross-validate with quality data**

I checked whether candidates in the 15-20 min range actually produce good work:

- `a06ab727`: 16.63 min AHT, **80.9% approval** — fast AND high quality
- `8ef4b610`: 16.62 min AHT, **83.1% approval** — fast AND high quality
- `bf986aea`: 17.48 min AHT, **87.0% approval** — fast AND high quality
- `e1935d2e`: 15.00 min AHT, **78.2% approval** — fast AND high quality

This proves 15-20 minutes is not too fast for quality work. These are real candidates achieving it.

**Step 3: Cross-validate with the task structure**

The task has 5 phases: seed prompt → LLM rewrite (2 versions) → image generation → evaluation → comparison. At 15-20 minutes, that is roughly 3-4 minutes per phase — reasonable for someone who has learned the workflow.

**Step 4: Define the bands**

| Band | AHT Range | Label |
|------|-----------|-------|
| Ideal | 16–20 min | Target for all writers |
| Acceptable | 20–28 min | Within P50–P75 — functional, room for improvement |
| Flagging | 28–46 min | Above P75, needs investigation |
| Outlier | > 46.5 min | Beyond upper fence, immediate attention |

> **Why I also flag candidates BELOW P25 (~16 min):** "Candidates consistently under 16 minutes should be audited for quality — speed may come at the cost of thoroughness. For example, `07b0a7b6` works at 9.8 min AHT but has only 4% approval."

### The Key Insight to Emphasize

> "I didn't just pick a number. I used three converging lines of evidence: (1) statistical distribution of actual performance, (2) cross-validation that candidates at this speed maintain high quality, and (3) reasonableness check against the task structure. All three point to 15-20 minutes."

### If the Interviewer Asks...

**"Why not just use the median (19.52 min) as the target?"**
> "The median tells us where the typical candidate IS, not where they SHOULD be. By using the P25-P50 range (15-20 min), I'm setting a target that the top 50% already achieve, which makes it both aspirational and realistic. If I set it at the median, half the team has no improvement goal."

**"Isn't 15 minutes too aggressive?"**
> "No, and I can prove it. I identified multiple candidates who work at 15-17 minutes AND maintain 80%+ approval rates. If they can do it consistently over 50+ tasks with high quality, it's clearly achievable. The target isn't theoretical — it's empirically validated."

**"Why use percentiles instead of mean + standard deviation?"**
> "Because the data is heavily right-skewed — a few extreme outliers (146 min, 119 min) inflate the mean and standard deviation. Percentiles and IQR are robust to these outliers, which is exactly what we need for setting benchmarks."

**"How does this compare to industry standards?"**
> "In data annotation and labeling operations, a 15-20 minute task AHT is typical for moderately complex tasks like prompt evaluation. The fact that 49% of our candidates already hit this benchmark further confirms it's reasonable."

---

## Question 3: Identify Underperforming Candidates

### What Was Asked

Find the underperformers, justify why you flagged them, and recommend next steps.

### How I Thought About It

The interviewer specifically said they want to assess if you can "balance efficiency with quality." This is a signal: don't just look at speed. You need a **two-dimensional analysis** — speed AND quality.

I created a mental 2×2 matrix:

```
                    FAST (AHT ≤ 20 min)      SLOW (AHT > 30 min)
                   ┌─────────────────────┬─────────────────────┐
HIGH QUALITY       │  IDEAL              │  COACH ON SPEED     │
(Approval > 60%)   │  (leave them alone)  │  (good work, just   │
                   │                     │   too slow)          │
                   ├─────────────────────┼─────────────────────┤
LOW QUALITY        │  RUSHING / CARELESS │  WORST CASE         │
(Approval < 20%)   │  (fast but useless   │  (slow AND useless   │
                   │   output)           │   output)           │
                   └─────────────────────┴─────────────────────┘
```

This framework allows me to prescribe **different actions** for different types of underperformance, which is what a project lead actually needs.

### Step-by-Step What I Did

**Step 1: Define "underperforming" thresholds**

I used two thresholds derived from the data:
- **Speed threshold:** AHT > upper fence (~46.5 min) — the standard IQR outlier boundary
- **Quality threshold:** Rejection rate > 15% with at least 5 reviewed tasks

**Critical distinction: I use REJECTION RATE, not raw approval rate.**
- Rejection rate = rejections / total reviewed tasks
- Raw approval rate = approvals / total submitted tasks

Why this matters: 45% of tasks were never reviewed. Using approvals/submissions punishes candidates whose work is simply sitting in a backlog. Using rejections/reviewed-tasks only looks at tasks that actually went through review, giving a fairer picture.

> **How to explain this:** "I use rejection rate rather than approval rate because nearly half the tasks were never reviewed. If I used approvals divided by total submissions, a candidate with 50 tasks where only 10 were reviewed and 8 were approved would show 16% approval — but their actual quality is 80%. Rejection rate avoids this distortion."

**Step 2: Filter candidates with enough data (10+ tasks)**

I excluded candidates with fewer than 10 tasks because:
- 3-5 tasks is not enough to establish a pattern
- A single bad task on a 5-task record looks like 20% failure but could be random
- The interviewer expects statistical rigor, not noise

**Step 3: Categorize into three groups**

| Category | Criteria | Count | Severity |
|----------|----------|-------|----------|
| **A: Critically Slow** | AHT > 46.5 min (upper fence) | 6 | Investigate timer bugs first, then coach or reassign |
| **B: High Rejection Rate** | Rejection rate > 15% (5+ reviewed tasks) | 12 | Retrain, mentor pairing, or reassign |
| **C: Dual Problem** | Flagged on BOTH speed and quality | 4 | Highest priority — these waste the most resources |
| | **Total unique flagged (A + B, no overlap)** | **18** | |

**Step 4: Assign specific, differentiated actions**

For each group, I gave concrete, actionable recommendations with role labels:

- **Investigate Timer Issues First:** 3 candidates (`ad8ffd41`, `1d3b582d`, `af7a0d1b`) — their extreme AHTs drop to normal after excluding buggy entries. Compute adjusted AHTs before taking action.
- **Retrain + Mentor Pairing:** 5 candidates with 25-50% rejection rates — pair with a mentor or add mandatory pre-submission checklist. For one (`4ed706f2`), conduct a 1:1 calibration session with their most common reviewer.
- **Speed Coaching:** 3 candidates (good quality but slow) — they know the work, just need efficiency help
- **Dual-Problem Priority Review:** 4 candidates flagged on both axes — immediate performance review
- **Consider Role Split:** Dual-role candidates flagged on writing AHT — is splitting time between writing and reviewing hurting their efficiency?
- **Audit for Quality:** 2 suspiciously fast candidates (AHT < 10 min) — verify not rushing
- **Monitor:** 3 high-volume borderline candidates — rejection rates may normalize with reviewer calibration

### The Key Insight to Emphasize

> "I didn't just rank everyone by AHT and flag the bottom 10%. Instead, I looked at speed and quality together, because the right intervention depends on WHY someone is underperforming. A slow-but-accurate person needs speed coaching. A fast-but-inaccurate person needs quality training. A slow-and-inaccurate person might need to be removed entirely. The project lead needs different actions for different problems."

### If the Interviewer Asks...

**"Why did you set the approval threshold at 20% and not 50%?"**
> "Because 45% of tasks were never reviewed due to the review backlog. Many candidates appear to have low approval rates simply because their work hasn't been looked at yet. A 50% threshold would flag too many people who might actually be doing fine. 20% is a clear signal that even accounting for the review backlog, very little of their output is usable."

**"What about candidate `af7a0d1b` who has 54 min AHT but 83.6% approval?"**
> "Great catch — that's exactly why I separated speed and quality. This person does excellent work but is slow. The recommendation isn't to remove them, it's to provide speed coaching. They clearly understand the task well; they just need help with time management. Additionally, their AHT is inflated by two timer bug entries at 32 and 31 hours."

**"Aren't you being harsh on the candidates with 0% approval?"**
> "Candidate `7d382bfc` submitted 18 tasks and had zero approved. `ac03dad2` submitted 15 with zero approved. These aren't small samples where bad luck could explain it. Zero out of 18 is a clear pattern. Even if half their tasks are just unreviewed, the ones that WERE reviewed still weren't approved. The project cannot afford to keep assigning work to people who produce nothing usable."

**"How would you handle this if you were the project lead?"**
> "I'd prioritize in this order: (1) Remove the 6 zero/near-zero quality candidates immediately — they're the biggest resource drain. (2) Set up a retraining session for the 7 borderline candidates within the week. (3) Schedule 1-on-1 coaching for the 4 slow-but-good candidates. (4) Investigate the timer bugs for 2 candidates and recalculate their AHT. Total impact: we immediately stop wasting ~200+ hours of project time going to non-productive candidates."

---

## Question 4: Document Edge Cases & Process-Driven Issues

### What Was Asked

Identify performance issues that are NOT the candidate's fault — things caused by the process, system, or environment.

### How I Thought About It

This question tests whether you have **good judgment** — can you tell the difference between "this person is bad at their job" vs. "this person is getting screwed by the system"? The interviewer will respect you more if you show nuance rather than blaming everything on candidates.

I found **five distinct edge cases**, each with different root causes:

### Edge Case 1: Timer / Time-Tracking Bugs

**What I found:** Three candidates have impossibly high AHT values:

- `ad8ffd41` — AHT 146 min — has 7 tasks on Nov 25, each logged at exactly 10 hrs 3 min, all submitted within a 29-minute window. You can't work 70 hours in 29 minutes. The timer clearly ran across all tasks simultaneously.
- `1d3b582d` — AHT 119 min — one task at 17 hours, the other 9 tasks average ~20 min. That 17-hour entry is someone forgetting to stop the timer.
- `af7a0d1b` — AHT 54 min — two tasks at 32 hours and 31 hours, despite having 83.6% approval on 134 tasks. They're a strong performer whose numbers look bad because of timer glitches.

**Why this matters:** If you flag these candidates as underperformers without catching the timer issue, you'd be making a wrong call. The data is misleading, not the person.

**Key differentiator — I computed ADJUSTED AHTs:**
- `ad8ffd41`: Raw 146.75 min → **Adjusted ~11.3 min** (after excluding 8 bugged tasks with >10,000s; 27 clean tasks remain)
- `1d3b582d`: Raw 119.22 min → **Adjusted ~18.0 min** (after excluding the 17-hr entry; 9 clean tasks remain)
- `af7a0d1b`: Raw 54.12 min → **Adjusted ~26.2 min** (after excluding 2 entries >100,000s; 132 clean tasks remain)

All three are actually within or near the acceptable range after correction. This is the difference between saying "these people are bad" and "these people have bad data."

> **How to explain this:** "I didn't just flag the outliers — I computed what their AHT would be after excluding the anomalous entries. `ad8ffd41` drops from 147 minutes to 11.3 minutes — actually a strong performer. That tells us this is a data quality issue, not a performance issue. The recommendation is to fix the timer, not fire the person."

### Edge Case 2: Review Pipeline Bottleneck (Most Important Edge Case)

**What I found:** 2,483 out of 5,492 tasks (45.2%) were **never reviewed**.

**Why this matters for the entire analysis:** Every approval rate in this report is potentially understated. When I say a candidate has a 40% approval rate, that could mean:

- Scenario A: 100 tasks submitted → 40 approved → 60 rejected → true quality: 40%
- Scenario B: 100 tasks submitted → 40 approved → 10 rejected → 50 still in queue → true quality: 80%

We can't tell which scenario is true from the data alone. This means **many candidates flagged as low-quality might actually be fine — their work just hasn't been reviewed yet.**

> **How to explain this:** "The biggest caveat to my entire analysis is the review bottleneck. Almost half the submitted tasks were never reviewed. This means approval rates are calculated against total submissions, not total reviewed tasks. A candidate who appears to have 40% approval might actually have 80% if their unreviewed tasks would have been approved. I flagged this to be transparent about the limitation."

### Edge Case 3: Reviewer Inconsistency

**What I found:** The approval rate varies wildly across reviewers:

- Three reviewers approve 100% of everything (one in only 1.58 min per review — clearly rubber-stamping)
- One reviewer (`470e308e`) rejects 57.7% of tasks

**Why this matters:** A candidate's "quality" depends heavily on which reviewer they were assigned to. Getting a lenient reviewer = high approval rate. Getting the strict reviewer = low approval rate. Same work, different outcomes.

> **How to explain this:** "I noticed reviewer `470e308e` rejects 58% of tasks while three other reviewers approve 100%. That's a 58 percentage point gap. A candidate's apparent quality score depends more on which reviewer they got than on the actual quality of their work. This needs calibration before we can trust the approval rates."

### Edge Case 4: Zero-Time Resubmissions

**What I found:** 13 submissions with zero seconds worked — all follow a rejection event. This suggests the platform may auto-resubmit tasks after rejection, or candidates are resubmitting without making changes.

**Why this matters:** If auto-resubmits, they inflate the task count denominator and make AHT look lower. If manual resubmits without rework, they waste reviewer time on unchanged tasks.

> **How to explain this:** "I traced the 13 zero-time submissions and found they all followed a rejection. Either the platform auto-resubmits, or candidates are resubmitting without doing any work. Both are process problems: the first needs a platform fix, the second needs a minimum time-on-task gate."

### Edge Case 5: 111 Stuck Tasks (Rejected, Never Resubmitted)

**What I found:** 111 tasks were rejected by reviewers but never resubmitted or completed. These represent wasted reviewer effort and incomplete work sitting in limbo.

**Why this matters:** Reviewers spent time evaluating these tasks with zero productive output. The tasks remain permanently incomplete unless someone intervenes.

> **How to explain this:** "I found 111 tasks that were rejected but never resubmitted. That's wasted reviewer capacity — they spent time reviewing work that produced no final output. I'd recommend an SLA for resubmission (e.g., 48 hours) and auto-escalation of stale rejected tasks to the project lead for reassignment."

### Edge Case 6: Small-Sample Candidates

**What I found:** 39 candidates have fewer than 10 tasks. Their AHT numbers are unreliable. One candidate has a single task at 240 min — that could be anything (a test, a mistake, a new joiner struggling on their first task).

> **How to explain this:** "I deliberately separated candidates with fewer than 10 tasks into an appendix because their numbers aren't statistically meaningful. One bad task out of 3 looks like 33% failure, but it could just be bad luck. I didn't want to flag people as underperformers based on inadequate sample sizes."

### If the Interviewer Asks...

**"If the review bottleneck is such a big problem, does your whole analysis fall apart?"**
> "Not entirely. The AHT calculations (Question 1) are unaffected because they're based on submission time, not review outcomes. The ideal AHT recommendation (Question 2) also holds because it's based on the distribution of candidate speeds. What IS affected is the quality assessment in Question 3 — the approval rates should be treated as lower bounds, not exact measurements. I flagged this transparently rather than pretending the data is perfect."

**"What would you recommend to fix the process issues?"**
> "Three things: (1) Implement timer safeguards — auto-pause after inactivity and a maximum cap per session. (2) Clear the review backlog and increase reviewer capacity so approval rates become meaningful. (3) Run a reviewer calibration exercise where all reviewers grade the same 20 tasks to align standards."

**"Which edge case is most important?"**
> "The review bottleneck, by far. It affects the reliability of every quality metric in the report. Timer bugs affect only 3 candidates, but the review bottleneck potentially affects the interpretation of all 116 candidates' approval rates."

---

## General Interview Tips for This Activity

### What They're Really Testing

From the brief: *"We want to assess how well you: (1) use quantitative analysis, (2) balance efficiency with quality, (3) distinguish individual underperformance from process issues, (4) communicate clearly."*

So make sure you:
- Show your **math** clearly (don't just give final numbers — show the formula)
- Always mention **both speed and quality** (never evaluate on one dimension alone)
- Call out **system/process problems** (don't blame everything on candidates)
- Keep explanations **concise** (they said "avoid unnecessary verbosity")

### Power Phrases to Use

- "I approached this by first cleaning the data and then..."
- "The key decision I had to make was how to handle double-counting..."
- "I validated this number by cross-checking against..."
- "This candidate looks like an underperformer, but when I dug deeper, I found it's actually a timer bug..."
- "The approval rate here should be taken with a grain of salt because of the review bottleneck..."
- "I used the IQR method rather than simple mean/standard deviation because the data is right-skewed..."
- "I categorized underperformers into three groups because different problems need different solutions..."

### Potential Curveball Questions and Answers

**"If you had more time, what else would you analyze?"**
> "I'd calculate AHT trends over time to see if candidates are getting faster (learning curve). I'd also look at reviewer-candidate pairings to see if certain reviewers are systematically harsher on specific candidates. And I'd build a proper funnel analysis: submitted → reviewed → approved, to measure the conversion rate at each stage."

**"How confident are you in these numbers?"**
> "The AHT numbers are solid — they're based on direct time measurements. The approval rates are the weakest metric because of the review backlog. I'd estimate the approval rates have a margin of error of 10-20 percentage points for candidates with many unreviewed tasks. The recommendations account for this uncertainty — I only flagged candidates as 'remove' when their approval rate was below 6.5%, which is bad even with generous assumptions."

**"Would you change anything about how the data is collected?"**
> "Three changes: (1) Add a separate status field for 'pending review' so we can distinguish unreviewed from rejected tasks. (2) Add timer guardrails to prevent the 30-hour entries. (3) Track which reviewer reviews which candidate's work so we can control for reviewer bias in quality assessments."

---

*End of Guide — Good luck with the interview!*
