# 06. Behavioral Stories (STAR)

> **Goal:** prepare 6-8 real stories once, then reuse them for any behavioral question. Interviewers score *structure, ownership, and reflection*, not drama.

---

## 1. STAR in one picture

```mermaid
flowchart LR
    S["<b>S</b>ituation<br/>context, 1-2 sentences"] --> T["<b>T</b>ask<br/>your responsibility"] --> A["<b>A</b>ction<br/>what YOU did (60% of time)"] --> R["<b>R</b>esult<br/>number + lesson"]
```

| Part | Share of answer | Tip |
|---|---|---|
| Situation | 15% | set the scene fast: team, system, stakes |
| Task | 10% | what was *your* goal or problem |
| Action | 50-60% | "I" not "we"; decisions, trade-offs, steps |
| Result | 15-20% | metric, business impact, what you learned |

Total length: **2 minutes**. Practice with a timer.

---

## 2. Build your story bank

Write 6-8 stories, each tagged with the themes it can answer:

```mermaid
mindmap
  root((Story bank))
    Technical win
      performance fix
      hard bug
    Failure
      outage you caused
      wrong estimate
    Conflict
      design disagreement
      stakeholder pushback
    Leadership
      mentoring
      driving a migration
    Ambiguity
      unclear requirements
    Pressure
      tight deadline
```

| # | Story (fill in) | Themes it covers | Metric |
|---|---|---|---|
| 1 | Performance win (e.g. slow endpoint) | ownership, technical depth, impact | p95 from ___ to ___ |
| 2 | Production incident | pressure, accountability, learning | MTTR, users affected |
| 3 | Disagreement with teammate/lead | conflict, communication | decision + outcome |
| 4 | Mentored a junior | leadership, empathy | junior's growth/outcome |
| 5 | Ambiguous requirement | initiative, clarifying | shipped slice, feedback |
| 6 | Failure or mistake | humility, growth | what changed after |
| 7 | Tight deadline / trade-off | prioritization | scope cut, delivered on time |
| 8 | Led a refactor/migration | ownership, risk management | zero downtime, tests |

---

## 3. Full examples (scaffolds)

> Replace details with your own. They show the **level of specificity** expected.

### 3.1 Performance win

- **Situation:** Our orders API (FastAPI + Postgres) had p95 latency of 1.8 s, causing timeouts for a partner integration.
- **Task:** I owned the endpoint and was asked to bring it under 400 ms without a rewrite.
- **Action:** I profiled with SQL logs and found an N+1 pattern (one query per order line) plus a missing composite index. I replaced lazy loading with `selectinload`, added the index with a concurrent migration, and cached the static pricing lookup in Redis for 5 minutes. I added a load test to CI to catch regressions.
- **Result:** p95 dropped to 260 ms (86% faster), timeouts disappeared, and DB CPU fell by about a third. The load test later caught two similar regressions.

### 3.2 Production incident

- **Situation:** After a Friday deploy, error rate rose to 12% for checkout.
- **Task:** As on-call owner of the service I had to restore it quickly.
- **Action:** I rolled back first to stop the bleeding, then compared logs and found a new query holding locks during a migration backfill. I rewrote the backfill to run in small batches, added a staging test with production-sized data, and wrote a blameless postmortem with three action items (migration checklist, lock-timeout alert, deploy-time guard).
- **Result:** Recovery in 14 minutes; no repeat in the following quarters, and the checklist was adopted by other teams.

### 3.3 Disagreement

- **Situation:** A senior colleague wanted to split a module into a new microservice; I thought it was premature.
- **Task:** Reach a decision that served the team, not win the argument.
- **Action:** I wrote down goals (deploy independence, scale), listed costs (network failures, data consistency, ops), and proposed a modular monolith with clear boundaries and a trigger for splitting later. We reviewed it together with data on traffic and team size.
- **Result:** We agreed on the modular approach, shipped two sprints earlier, and later split the module once load justified it. Our working relationship improved.

### 3.4 Mentoring

- **Situation:** A junior developer struggled with async code and wrote blocking calls in endpoints.
- **Task:** Help them become independent.
- **Action:** Weekly pairing, a short written guide with examples, PR comments explaining *why*, and a small task to convert a blocking call to async with a test. I let them present the finding to the team.
- **Result:** Within two months their PRs needed far fewer review cycles and they handled an on-call rotation confidently.

### 3.5 Failure

- **Situation:** I estimated a data import feature at one week without testing real file sizes.
- **Task:** Deliver it and own the miss.
- **Action:** I told my manager as soon as I saw that files were 50x larger and loading them into memory failed. I proposed chunked streaming with a progress status, re-scoped with product, and updated the plan daily.
- **Result:** Delivered in two and a half weeks with a more robust design. Since then I run a small spike with realistic data before estimating.

---

## 4. Question -> story mapping

| Question | Use story |
|---|---|
| Tell me about a time you improved performance | 3.1 |
| Describe a time you handled a crisis | 3.2 |
| Disagreement with a colleague/manager | 3.3 |
| Tell me about a time you led or mentored | 3.4 |
| Biggest mistake / failure | 3.5 |
| Working with unclear requirements | story 5 in your bank |
| Meeting a tight deadline | story 7 |
| Taking initiative beyond your role | story 8 or 1 |
| Why are you leaving / why us? | see section 6 |

---

## 5. Question bank by theme

**Ownership:** biggest accomplishment; a time you went beyond your job; something you drove without being asked.
**Failure / learning:** mistake that hurt; feedback you disagreed with; something you would do differently.
**Conflict:** teammate disagreement; difficult stakeholder; pushing back on a deadline.
**Collaboration:** working with product/QA/DevOps; cross-team dependency; explaining technical details to non-technical people.
**Ambiguity / prioritization:** conflicting priorities; unclear requirements; trade-off between speed and quality.
**Growth:** how you learn new tech; recent thing you learned; career goals.

---

## 6. Standard prompts

<details>
<summary><b>Why are you looking to change?</b></summary>

Positive and forward-looking: "I've grown a lot on <area>; I want broader scale/ownership/different problems like <X>, which this role offers." Never badmouth the current employer.
</details>

<details>
<summary><b>Why this company?</b></summary>

Research the product, tech stack and engineering blog; link your experience to their problems in one or two sentences.
</details>

<details>
<summary><b>What are your strengths and weaknesses?</b></summary>

Strength with proof (e.g. debugging production issues calmly, with an example). Weakness that is real but being worked on (e.g. delegating, estimating) with the steps you take.
</details>

<details>
<summary><b>Where do you see yourself in 3-5 years?</b></summary>

Growing technical depth and impact (senior/staff or lead), mentoring others, owning bigger systems. Keep it aligned with the role.
</details>

<details>
<summary><b>Salary expectations?</b></summary>

Research ranges, answer with a range based on market and role, stay flexible on total compensation, and avoid giving a number first if you can ask for the band.
</details>

---

## 7. Delivery checklist

| Do | Avoid |
|---|---|
| Use "I" for your actions, "we" for team results | taking all credit or none |
| Include a number in the result | vague "it went well" |
| Show what you learned | ending without reflection |
| Keep it under 2 minutes | long backstory |
| Be honest in failure stories | blaming others |
| Pause and think before answering | rushing into a random story |

---

## Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Story has no conflict or stake | pick one with a real obstacle |
| Result missing | always end with a metric or concrete outcome |
| Same story for everything | prepare at least 6 different ones |
| Over-polished, robotic | practice aloud with bullet points, not a script |
| Negativity about past employers | keep neutral, focus on lessons |

---

## Interview Questions (practice)

<details>
<summary><b>Q1.</b> Tell me about a time you had to learn something quickly.</summary>

Pick a real case (new framework, cloud service, domain). Show a learning plan (docs, small prototype, asking an expert), how fast you shipped, and the result.
</details>

<details>
<summary><b>Q2.</b> Describe a time you received tough feedback.</summary>

State the feedback, your first reaction honestly, what you changed, and the improvement observed afterward.
</details>

<details>
<summary><b>Q3.</b> Tell me about a time you disagreed with a decision and still had to execute it.</summary>

Explain how you voiced concerns with data, accepted the decision, executed fully, and what the outcome taught you.
</details>

<details>
<summary><b>Q4.</b> How do you prioritize when everything is urgent?</summary>

Clarify impact and deadlines with stakeholders, rank by user/business impact and effort, communicate trade-offs, and make the plan visible.
</details>

<details>
<summary><b>Q5.</b> Tell me about a time you improved a process.</summary>

Name the pain (flaky CI, slow reviews, manual deploys), your change (automation, template, checklist), and measured gain (time saved, fewer incidents).
</details>

---

**Previous:** [05. Experience-Based Questions](05-experience-based-questions.md) | **Next:** [07. Final Revision Cheatsheets](07-final-revision-cheatsheets.md)