# CollegeFit

College planning made clear for newcomer students and families.
APAN 5175 Introduction to Programming Using Java, term project. Hanqing Wang (hw3146).

CollegeFit is a Java Swing desktop application that helps high school students who are new to the U.S. college
system explore colleges and narrow them to a short list they can explain. It uses public federal data on
2,989 colleges. "Not sure" is always a valid answer, and every unknown becomes a next step.
It does not predict admission, promise financial aid, rank academic quality, or ask about immigration status.

![Explore: colleges grouped by type and ordered by the student's priorities](UI_UX/v0.5_flow_4_explore.png)

*Explore page for a fictional student (Registered Nursing, New York; priorities: cost after grants, then admission).*

## Contents

1. [Quick start](#quick-start)
2. [What the app does](#what-the-app-does)
3. [Background and analytics problem](#background-and-analytics-problem)
4. [Data](#data)
5. [Design and Java capabilities](#design-and-java-capabilities)
6. [Testing](#testing)
7. [Project structure](#project-structure)
8. [Data limitations](#data-limitations)
9. [Conclusion and future recommendations](#conclusion-and-future-recommendations)
10. [Version history](#version-history)
11. [Sources and acknowledgments](#sources-and-acknowledgments)

## Quick start

Requires Java 11 or newer. No other libraries are needed.

**Run the packaged app.** Download `CollegeFit.jar` from the
[latest release](https://github.com/wang-hanqing/JAVA_CollegeFit/releases/latest). The data is packed inside the jar.

```bash
java -jar CollegeFit.jar
```

**Build and run from source.** From the repository root:

```bash
javac --release 11 -d out src/*.java
cp src/*.properties out/
java -cp out ScenarioTests                 # automated checks: 81 passed, 0 failed
java -cp out CollegeFitSwingApp            # all 2,989 colleges
java -cp out CollegeFitSwingApp --sample   # 30-college test sample
```

**Build the jar yourself:**

```bash
jar cfe CollegeFit.jar CollegeFitSwingApp -C out . \
    data/processed/colleges.csv data/processed/programs.csv data/processed/interest_links.csv
```

## What the app does

One window, six steps. Home keeps the student's answers; Start over clears them.

| Step | What the student does |
| --- | --- |
| 1. Get started | Picks one of four starting points: a subject or career, a place, two-year or four-year college, or "I'm not sure yet" |
| 2. Your direction | Chooses programs or whole fields, states, campus setting and size. Students who are not sure start from "What do you enjoy doing?" (six career interest types), which leads to related fields |
| 3. Priorities | Chooses up to 3 priorities, in order, or skips: college costs, graduation outcomes, admission accessibility, area of study, campus environment |
| 4. Explore | Sees colleges in three groups (community colleges, four-year public, private), ordered by her priorities; marks each Keep or Not for me, with an optional reason; opens details |
| 5. Compare and decide | Compares up to 3 kept colleges side by side and records her own reasons for keeping each |
| 6. Next steps | Gets a combined checklist and questions to ask, then exports her list and reasons to CSV for advising |

Screenshots of every step are in [`UI_UX/`](UI_UX/).

## Background and analytics problem

**Users.** High school juniors and seniors who arrived in the U.S. recently, as served by a nonprofit youth education
program for newcomer and refugee students; also their families and advisors.

**The gaps.** Information about colleges is abundant, but these students face three gaps:

- **Knowledge:** the U.S. system of degrees, costs and aid is unfamiliar ("Is a community college a real college?").
- **Navigation:** key facts such as test scores, budget or aid eligibility are often unknown, so it is hard to start.
- **Action:** finding colleges does not tell a student what to do next.

**Analytics question.** Which few colleges are worth exploring for this student, and what should she verify next,
using only what the data can support?

| Input | Analysis | Output |
| --- | --- | --- |
| Interests (or "not sure"), states, campus preferences, optional scores and costs, up to 3 priorities; public data on 2,989 colleges | Scope by degree path, state and program records; evaluate each college through Academic, Financial and Social lenses; order within 3 college groups by her priorities, with no overall score; compare only values measured the same way | About 3 kept colleges, reasons and trade-offs in plain English, a next-step checklist and questions, a CSV export |

**Out of scope:** admission prediction, aid promises, quality rankings, immigration questions.

## Data

### Sources

| Source | What it answers | Used in the app |
| --- | --- | --- |
| U.S. Department of Education, College Scorecard, institution file (released June 10, 2026) | Where can I go, what will it cost, who finishes? | 2,989 colleges, 37 fields: admission rate and test policy, cost and net price by income, completion and transfer rates, location, size |
| College Scorecard, field-of-study file | Does this college award degrees in my field? | 105,248 rows of college × program × degree level: awards in 2021–23, median earnings 1 year after |
| U.S. Department of Labor, O\*NET 31.0, and the NCES/BLS CIP 2020 to SOC 2018 crosswalk | I'm not sure what to study. Where do I start? | 1,548 links from six career interest types to careers to fields of study |

**Scope:** colleges that are operating, not online-only, public or private nonprofit, award an associate degree or
higher, and report undergraduates: 2,989 of 6,273 institutions. Groups: 808 community colleges, 782 four-year public
colleges, 1,399 private colleges (including 78 private two-year colleges). For-profit colleges are not included.

### Pipeline

```
data/raw/ (not in GitHub)  →  notebooks/ (Python)  →  data/processed/ (CSV)  →  CollegeDataLoader (Java)  →  College and Program objects
```

| Notebook | Purpose |
| --- | --- |
| `01_explore_institution.ipynb` | Explore the institution file and choose the scope |
| `02_explore_field_of_study.ipynb` | Explore program records and credential levels |
| `03_export.ipynb` | Filter colleges, keep the fields the app uses, write `colleges.csv` and `programs.csv` |
| `04_interests.ipynb` | Join O\*NET interest types and Job Zones with the CIP–SOC crosswalk, write `interest_links.csv` |

Data rules enforced in Java:

- Missing stays missing: NA and PS are written as empty cells and read as `null`, never as 0.
- Broken files fail clearly: a missing column throws an `IOException` that names the column.
- One loader, two sources: files on disk while developing, the copy inside `CollegeFit.jar` when shared.
- Optional data degrades gracefully: without `interest_links.csv`, the "not sure" path shows 8 common fields.

### Rebuilding the processed data

Raw files are not included because of their size.

1. Download the data from https://collegescorecard.ed.gov/data/ and put `Most-Recent-Cohorts-Institution.csv` and
   `Most-Recent-Cohorts-Field-of-Study.csv` in `data/raw/`.
2. Download the O\*NET database (Excel) from https://www.onetcenter.org/database.html and unzip it to
   `data/raw/db_31_0_excel/`. Download `CIP2020_SOC2018_Crosswalk.xlsx` from
   https://nces.ed.gov/ipeds/cipcode/resources.aspx?y=56 to `data/raw/`.
3. Run the notebooks in order: `01`, `02`, `03`, `04`.

## Design and Java capabilities

### Design principles

- **Start with uncertainty.** "Not sure" is a valid answer for scores, budget, aid eligibility, degree path and interests.
- **Learn through exploration.** Plain-English explanations of college types, admission and cost.
- **Turn unknowns into actions.** Every uncertain answer becomes a step on a checklist.
- **Guardrails.** No overall score. No admission prediction. Every sentence on screen comes from the data.
  The student makes the final call.

### Architecture

Three layers; each depends only on the one before it.

| Layer | Classes | Role |
| --- | --- | --- |
| Data | `CollegeDataLoader`, `College`, `Program`, `CipFamilies`, `StateNames`, `InterestLinks` | Read the CSVs (own parser that handles commas inside quotes) into objects |
| Decision | `StudentProfile`, `LensEvaluator` and its three implementations, `EvaluationResult`, `Fact`, `FitStatus`, `CollegeRecommendation`, `RecommendationEngine`, `Comparison`, `NextStepGenerator`, `Shortlist` | All rules. No Swing code, so the tests run without a window |
| Presentation | `CollegeFitSwingApp`, `Ui`, eight page panels, `OptionCard`, `PathwayExplainer`, `ExtraInfoPanel`, `ScrollablePanel`, `Messages` | Swing pages, custom-painted components, all screen text in `messages_en.properties` |

### How colleges are ordered, without an overall score

1. **Scope:** degree path, chosen states, and (if programs are chosen) recent awards in those programs.
2. **Evaluate:** the Academic, Financial and Social lenses each return a status, facts and a next step.
3. **Group:** community colleges, four-year public colleges, private colleges.
4. **Order inside each group:** program evidence, then priority #1, #2, #3, then name. No weights.

| Priority | Order by | Counts as a tie | Goes last |
| --- | --- | --- | --- |
| College costs | Average paid after grants (for her income if given), lowest first | Within $1,000 | Out-of-state public colleges; not reported |
| Graduation | Completion rate, highest first | Within 5 points | Private two-year colleges (different measure); not reported |
| Admission | Open admission first, then higher admission rate | Within 10 points | Not reported |
| My area of study | More of her programs offered, then degree level that fits her path | — | — |
| Campus | More of her campus preferences matched | — | — |

Close values tie so the next priority decides. Missing or not-comparable values never get an advantage.
The Academic and Financial lenses never return `MATCH`: school statistics describe past students, and a "match"
would read as "you will get in" or "you can afford it". They return neutral `INFO` or ask her to verify.

Compare marks a difference only when it is large and measured the same way: at least $2,000 in average cost after
grants, at least 5 points in completion rate (same 3-year or 6-year measure), at least 10 points in admission rate.
Associate and bachelor's colleges are labeled as different degree paths. The summary never says "better".

### Java capabilities and why they were chosen

| Java capability (course module) | Where in CollegeFit | Why |
| --- | --- | --- |
| Classes, objects, encapsulation (Module 4) | `College`, `Program`, `StudentProfile`: private fields; setters validate input, for example `setSatScores()` rejects scores outside 200–800 | Model real-world entities; invalid answers are stopped where they enter |
| Interface and polymorphism (Modules 5–6) | `LensEvaluator` interface implemented by `AcademicEvaluator`, `FinancialEvaluator`, `SocialEvaluator`; `RecommendationEngine` holds a `List<LensEvaluator>` | One interface, many behaviors: a new lens plugs in without changing the engine |
| Enums (Module 3) | 19 enums, such as `FitStatus`, `StudentProfile.Priority`, `Pathway`, `College.Type`; "Not sure" is a value, not `null` | Fixed choices are type-safe; `switch` on `Priority` selects each sort key |
| Control flow (Module 3) | Early returns in each evaluator; `switch` in `RecommendationEngine.sortKey()`; for-each over all colleges | Flat, readable rules instead of deeply nested if-else |
| Collections and generics (Module 3) | `List<College>`, `EnumMap` of college groups, `LinkedHashSet` of colleges to compare, `HashMap` of reasons | The right structure for each job: ordered, no duplicates, fast lookup |
| Comparator and lambdas | `Comparator.comparingInt(...).thenComparing(..., Comparator.nullsLast(...))` in `RecommendationEngine.comparator()` | The ordering rule reads like the design: ties, then missing values last |
| File I/O and exceptions (Module 6) | try-with-resources `BufferedReader` in `CollegeDataLoader`; `IOException` names a missing column; `NumberFormatException` becomes a missing value | Real data is messy: fail clearly on broken files, tolerate empty cells |
| Swing GUI and event-driven design (Module 7) | `JFrame` with `CardLayout` pages; `ActionListener` lambdas; `BorderLayout`, `GridLayout`, `GridBagLayout`, `FlowLayout`, `BoxLayout` | Part of the JDK, so one jar with no extra install; business logic stays outside the panels |
| `ResourceBundle` | `Messages` reads `messages_en.properties`, which holds all screen text | Change wording without touching code; ready for translation |

## Testing

```bash
java -cp out ScenarioTests     # run from the repository root; 81 passed, 0 failed
```

`ScenarioTests.java` runs 81 checks against `data/processed/colleges_sample.csv` and `programs_sample.csv`,
a 30-college sample picked so that every rule is exercised. It calls the decision layer directly, with no GUI.

| Area | Checks | Examples |
| --- | --- | --- |
| Lens results for 5 fictional profiles | 17 | Open admission is `INFO`, not a match; a highly selective college stays "check" even with strong SAT scores |
| Data loading and data quality | 13 | A negative net price is shown as reported, not as a refund; a 0% admission rate is flagged as not usable |
| Ordering by priorities | 12 | Lower cost after grants first in each group, missing values last; at most 3 priorities |
| Shortlist, export and guardrails | 11 | Export keeps commas inside quotes; Start over clears the list; the Financial lens never returns `MATCH` |
| "Not sure" interest path | 11 | Each of the six interest types reaches at least one field; Liberal Arts is shown separately |
| Program evidence and multi-select | 9 | Missing award counts mean "not confirmed", not "no program"; 11 programs can be chosen |
| Compare and trade-offs | 8 | Associate and bachelor's are flagged as different paths; completion is compared only on the same measure; never says "better" |

The number of checks grew with each version: 54 (v0.3), 64 (v0.4), 69 (v0.4.1), 70 (v0.4.3), 81 (v0.5).

Besides the automated checks:

- **Manual walkthroughs** for each release on two scripted paths: a student interested in nursing in New York, and a
  student who is "not sure" about everything. Layout problems on macOS (a squeezed SAT box, black areas between
  pages) were found this way and fixed in v0.3.1.
- **Design review** with colleagues in October 2026, first on screenshots and then on the running app.
  It found three strengths and three gaps; the top gap (students unsure of their interests) was fixed in v0.5.

## Project structure

```
src/              35 Java files (about 5,100 lines) and messages_en.properties
data/processed/   Cleaned data used by the app, plus 30-college samples for the tests
notebooks/        Python data exploration and export (01–04)
UI_UX/            Screenshots of the six-step journey
CHANGES.md        Version history
```

## Data limitations

CollegeFit describes colleges; it does not measure academic quality.

- Program records (degrees awarded) show that a college has a related program and how large it was. They do not show
  teaching quality, research opportunities or reputation.
- Costs, net prices and outcomes are historical, school-level averages, not a student's own price or result.
- Program earnings are medians for graduates who received federal aid and were working; many small programs are not reported.
- Completion and transfer rates describe past first-time, full-time students.
- About 69% of colleges in scope report no SAT range.
- Program accreditation (for example, for nursing) is not in the data and must be checked with the college.
- The CIP–SOC crosswalk is descriptive: a link means a program prepares for a career, not that graduates work in it.
- Program content, program-specific admission requirements and deadlines are not in the data.
  The app points students to what to check with each college instead.
- Belonging, community and student support are not covered, because no reliable comparable data is available.

| Data | Years |
| --- | --- |
| Program awards; program earnings | 2021–22 and 2022–23; graduates of 2018–20, measured 1 year later |
| Cost before aid and net price; tuition and fees | 2023–24; 2024–25 |
| Admission rates, test policies, enrollment, students per faculty | Fall 2024 |
| Completion and transfer rates | Students who started in 2018 (four-year) or 2021 (two-year) |

## Conclusion and future recommendations

**Expected benefits**

- Students get a manageable start: about 3 colleges with reasons, out of 2,989.
- "Not sure" becomes a next step instead of a dead end.
- Advisors start 1-on-1 sessions from the student's exported list and reasons.

**Key limitations:** historical, school-level data; degrees awarded are not program quality; English only;
not yet tested with real students.

**What success looks like**

- Now (met): fictional profiles return the expected statuses, facts and next steps; 81 of 81 checks pass.
- In a pilot: a student narrows to 3 colleges, names a reason and a trade-off for each, and knows her next step.
- At scale: staff use it without the designer present.

**Roadmap.** Every phase extends the same Java decision layer.

| Phase | Focus | Status |
| --- | --- | --- |
| 1. Java application (this course) | Swing app, three datasets, three lenses, priority ordering, Compare, next steps, export, 81 automated checks | Completed (v0.5) |
| 2. Usability pilot | Student sessions in a newcomer youth education program; refine plain English; check privacy on shared computers | Proposed, pending partner approval |
| 3. Extend in Java | More languages through `ResourceBundle`; program details from NCES program definitions; a school-specific verification checklist; evaluate JavaFX for a more modern interface | If the pilot succeeds |

Deprioritized: belonging and community factors. They matter, but the current data cannot assess them reliably.

Privacy and responsible use in every phase: no accounts or personal identifiers, no immigration questions,
answers stay on the computer only until Start over, and the app never replaces a counselor.

## Version history

See [`CHANGES.md`](CHANGES.md). Main steps: v0.1–0.2 three lenses and export; v0.3 guided journey and custom Swing
interface; v0.4 priorities, Keep / Not for me, Compare and Next steps; v0.4.1–0.4.4 program records and wording;
v0.5 "What do you enjoy doing?" for students who are not sure.

## Sources and acknowledgments

- U.S. Department of Education, College Scorecard: https://collegescorecard.ed.gov/data/
- U.S. Department of Labor, Employment and Training Administration, O\*NET 31.0 Database, used under the
  CC BY 4.0 license: https://www.onetcenter.org/database.html
- NCES and BLS, CIP 2020 to SOC 2018 crosswalk: https://nces.ed.gov/ipeds/cipcode/resources.aspx?y=56
- Course: APAN 5175 Introduction to Programming Using Java, Columbia University School of Professional Studies.
