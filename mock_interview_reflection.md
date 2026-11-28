# Mock Interview Reflection — Collins Rotich

* **Interviewer:** [Peer / PLP Mentor Name & Role — fill in after your 20-minute session]
* **Date & Duration:** November 28, 2026 (20 minutes)
* **Format:** 10 minutes technical SQL/Python & metrics questioning + 10 minutes behavioural STAR questions and capstone walkthrough

---

## 1. What Went Well
* **Structured Business Framing:** When explaining the PesaPap capstone, I led with headline commercial outcomes (`KES 13.52M` GTV, `86.68%` activation, and `+4.08 pp` onboarding lift) before diving into Python and SQL implementation details.
* **Clear SQL & Statistical Explanations:** I accurately explained why a `LEFT JOIN` was necessary to capture dormant users (`13.32%`) and why median (`KES 894.50`) was preferred over mean (`KES 1,319.00`) for skewed transaction amounts.
* **Concrete STAR Evidence:** Using specific numbers from `src/cleaning.py` (such as flagging `6,130` pre-signup transactions rather than silently dropping them) made my problem-solving story credible and memorable.

## 2. What I Will Improve
* **Conciseness on Behavioural Answers:** My first STAR story ran slightly over three minutes because I spent too long describing the raw dataset schema during the *Situation* phase instead of moving quickly to *Action* and *Result*.
* **Thinking Aloud Before Writing SQL:** On a live window-function follow-up (`DENSE_RANK` vs. `ROW_NUMBER`), I started writing syntax immediately rather than stating the grain and tie-breaking logic out loud first.
* **Connecting Metrics to Revenue Impact:** When discussing cohort retention (`44%–48%` in `M+1`), I should immediately quantify what a `5%` retention improvement means in incremental monthly KES volume.

## 3. Concrete Two-Week Practice Plan
1. **Timed STAR Drills (Days 1–4):** Rehearse both STAR stories with a 2-minute timer (20s Situation, 15s Task, 55s Action, 30s Result) and record audio to eliminate filler words.
2. **Daily SQL Whiteboard Practice (Days 5–10):** Solve two medium-difficulty SQL problems daily (focusing on `LEFT JOIN`, `HAVING`, `LAG()`, and `DENSE_RANK()`) while speaking the query plan aloud before typing.
3. **Case-Study Metric Decomposition (Days 11–14):** Practice three 5-minute product-diagnostic prompts (e.g., sudden drop in mobile-money completion rate or regional ARPU dip) using a structured `Volume = Users × Frequency × Ticket Size` framework.
