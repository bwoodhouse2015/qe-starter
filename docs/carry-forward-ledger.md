<!-- GENERATED from the canonical Carry-Forward Ledger in the learner
     materials. Do not hand-edit: edit that file and re-run gen_docs.py. -->

# What this is

One page you update at the end of every week from Week 9 — the week you choose your System Under Test. It records what you now have, so the program accumulates visibly rather than feeling like a row of separate topics.

Two things make it worth taking seriously.

**It is how the exit gates are verified.** Your instructor walks this with you at the end of each week. An unticked box is not a failure — it is a known gap you carry forward deliberately rather than discover in Week 19.

**The trend table at the bottom becomes your capstone metrics report.** Fill it in weekly and you will have written your final deliverable without noticing. Leave it until Week 19 and you will have no trend to report, because the readings will not exist.

---

# Identification

| | |
|---|---|
| **Learner** | |
| **System Under Test** | |
| **Repository URL** | |
| **Language / stack** | |
| **Instructor** | |
| **Cohort start date** | |

> The System Under Test and the repository do not change from Week 9 to Week 20. If either changes, tell your instructor — it invalidates the trend.

---

# Week 9 — Make it testable

**Block produced:** a testable system with criteria and test designs.

| ☐ | Item | Record |
|---|---|---|
| ☐ | Repository on `main` | Commits: ______ |
| ☐ | Container builds and runs **(gate 2 — the blocking one)** | Build time: ______ |
| ☐ | `docs/acceptance-criteria.md` written | Criteria: ______ (F: ____ NF: ____) |
| ☐ | Test designs for three criteria, every oracle named | Partitions: ____ Boundaries: ____ |
| ☐ | One strict TDD cycle, three separate commits | Commit SHAs: ______________________ |
| ☐ | `docs/refactor-log.md` | Refactors: ______ |
| ☐ | Traceability template filled, gaps visible | Criteria with a design: ____ of ____ |
| ☐ | End-of-week quiz taken, every miss traced to its section | Score ____ / 10 |

**Carried into Week 10 (anything unticked, and why):**

`________________________________________________________________`

**Instructor verification** — date: `__________` initials: `______`

---

# Week 10 — The unit suite

**Block produced:** a base you would trust.

| ☐ | Item | Record |
|---|---|---|
| ☐ | Unit suite covering core logic, green | Tests: ______ Runtime: ______ s |
| ☐ | One seam, tested with a stub or fake | The port: ______________ |
| ☐ | One boundary table and one property test | |
| ☐ | **Coverage baseline recorded** | Line ______ % · branch ______ % |
| ☐ | **Mutation check on one module** | Killed ____ of ____ · survivor killed by: ______ |
| ☐ | Suite offline, in seconds, in random order | Runtime offline: ______ s |
| ☐ | The fake I trust least | ______________ |
| ☐ | End-of-week quiz taken, every miss traced to its section | Score ____ / 10 |

**Carried into Week 11:**

`________________________________________________________________`

**Instructor verification** — date: `__________` initials: `______`

---

# Week 11 — The integration suite

**Block produced:** the seams, proven against the real things.

| ☐ | Item | Record |
|---|---|---|
| ☐ | An integration test for each Week 10 seam | Count: ______ |
| ☐ | Two runs in a row pass, nothing left behind | Rows left: ______ |
| ☐ | One rule proven at the database | The rule: ______________ |
| ☐ | One service tested slow, failing and refusing | Timeout found missing? Yes / No |
| ☐ | The fake and the real adapter in one contract test | Did they disagree? Yes / No |
| ☐ | One command, a fresh database, reading `DB_URL` | The command: ______________ |
| ☐ | End-of-week quiz taken, every miss traced to its section | Score ____ / 10 |

**Carried into Week 12:**

`________________________________________________________________`

**Instructor verification** — date: `__________` initials: `______`

---

# Week 12 — Make it verifiable

**Block produced:** a pipeline that proves functional correctness.

| ☐ | Item | Record |
|---|---|---|
| ☐ | Framework layers in place | `base` `pages` `utils` `config` `tests` |
| ☐ | Unit and integration suites in the pipeline's Test stage | Both green in CI: ____ |
| ☐ | E2E tests derived from acceptance criteria | Count: ______ |
| ☐ | E2E suite passes **twice consecutively** | Run 1: ____ Run 2: ____ |
| ☐ | Static analysis connected | **Maintainability grade: ____** (gate A) |
| ☐ | CI pipeline green on push | Green runs: ______ |
| ☐ | **Coverage gate enforced at 80%** | ______ % |
| ☐ | Gate proven to work (a run that failed it) | Yes / No |
| ☐ | `docs/framework-architecture.md` | Committed |
| ☐ | **Gherkin decision recorded, with justification** | Adopt ☐ / Decline ☐ — audience named: ______________ |
| ☐ | End-of-week quiz taken, every miss traced to its section | Score ____ / 10 |

**Carried into Week 13:**

`________________________________________________________________`

`________________________________________________________________`

**Instructor verification** — date: `__________` initials: `______`

---

# Week 13 — Make it trustworthy

**Block produced:** enforced gates across every quality attribute.

| ☐ | Item | Record |
|---|---|---|
| ☐ | Load stage in pipeline, threshold enforced | **p95: ______ ms** (gate ≤ 500) |
| ☐ | Error rate under load | ______ % (gate < 1) |
| ☐ | Knee point identified | ______ virtual users |
| ☐ | Security stage, gate enforced | **Critical CVEs: ____ · High CVEs: ____** (gate 0 and 0) |
| ☐ | Findings triaged with reasoning | Total: ____ Real: ____ Accepted: ____ |
| ☐ | Accessibility stage, gate enforced | **Score: ____ · critical: ____ · serious: ____** (gate ≥ 95, 0, 0) |
| ☐ | Manual keyboard-only pass done | Issues found: ______ |
| ☐ | **Tuning experiment documented** | See below |
| ☐ | Dashboard showing p50/p95/p99 + throughput | Link: ______________ |
| ☐ | `docs/NFT-Strategy.md` | Committed |
| ☐ | End-of-week quiz taken, every miss traced to its section | Score ____ / 10 |

**The tuning experiment** — one variable only:

| | |
|---|---|
| What I changed | |
| p95 before | ______ ms |
| p95 after | ______ ms |
| Why it worked | |

**Carried into Week 14:**

`________________________________________________________________`

`________________________________________________________________`

**Instructor verification** — date: `__________` initials: `______`

---

# Weeks 14 to 18 — Widen it

One block per week. Each week's exit gate in its reader is the full list; record
the evidence here.

| ☐ | Week | The gate, in one line | Evidence |
|---|---|---|---|
| ☐ | **13** — Working in a Pipeline | Three small PRs, one red build diagnosed, dependencies locked, JUnit XML and an HTML report | Run: ______________ |
| ☐ | **14** — Wider Coverage | API suite, one consumer contract that has failed once, test data from builders, a journey on two phones | Contract run: ______ |
| ☐ | **15** — Testing on AWS | AWS adapter in the contract test, handler tested twice and badly, three template rule tests, OIDC trust policy tested | Emulator blind spots: ____ |
| ☐ | **16** — Visual, Security & Production | Three visual tests, access-control tests, a flag tested both ways, a scheduled synthetic check | Synthetic check: ______ |
| ☐ | **17** — Desktop Testing | Object map, driver interface, screen objects on a fake; three desktop tests with no sleeps | Tests: ______ |
| ☐ | **13–17** — End-of-week quizzes | Each taken, every miss traced to its section | Scores in *Quiz scores*, below |

**Carried into Week 19:**

`________________________________________________________________`

`________________________________________________________________`

**Instructor verification** — date: `__________` initials: `______`

---

# Week 19 — Assemble and defend

**Block produced:** evidence, and the ability to argue from it.

| ☐ | Item | Record |
|---|---|---|
| ☐ | `docs/gap-list.md` — ranked by risk | Items: ____ Closed: ____ Accepted: ____ |
| ☐ | Deploy stage added, pipeline-triggered | |
| ☐ | Smoke stage added, inside the pipeline's 5-minute timeout | Runtime: ______ s |
| ☐ | Smoke proven to catch a broken deployment | Yes / No |
| ☐ | **Full pipeline green from one commit** | All 8 stages · run: ______________ |
| ☐ | 100% of functional criteria covered | ____ of ____ |
| ☐ | `docs/metrics-report.md` with trend | |
| ☐ | At least one regression explained honestly | |
| ☐ | End-of-week quiz taken, every miss traced to its section | Score ____ / 10 |
| ☐ | **Cumulative test passed — 24 of 33 or better — before the defence** | Score ____ / 33 · attempt 1 ☐ 2 ☐ |
| ☐ | Defence delivered and questioned | Date: ______________ |

**Instructor verification** — date: `__________` initials: `______`

---

# The trend

**This table is your capstone metrics report.** Fill one column at the end of
each of these weeks.

| Metric | Week 10 | Week 11 | Week 12 | Week 13 | Week 18 | Week 19 | Gate |
|---|---|---|---|---|---|---|---|
| Line coverage % | | | | | | | ≥ 80 |
| **Branch coverage %** | | | | | | | **≥ 60** |
| Mutation score, one module | | — | | | | | — (reported, not gated) |
| Maintainability grade | — | — | | | | | A |
| Unit tests | | | | | | | — |
| Integration tests | — | | | | | | — |
| E2E tests | — | — | | | | | — |
| Unit suite runtime (s) | | | | | | | — |
| p95 latency (ms) | — | — | — | | | | ≤ 500 |
| Error rate under load % | — | — | — | | | | < 1 |
| Critical CVEs | — | — | — | | | | 0 |
| **High CVEs** | — | — | — | | | | **0** — this is the one `ci.yml` gates on |
| Accessibility score | — | — | — | | | | ≥ 95 |
| Criteria covered | ____/____ | ____/____ | ____/____ | ____/____ | ____/____ | ____/____ | 100% F |
| Pipeline stages green | — | — | ____/3 | ____/6 | ____/6 | ____/8 | 8 |
| End-of-week quiz, of 10 | | | | | | | — (taken and traced, not gated) |

---

# Quiz scores

Every week ends with a short quiz in its workbook. **The gate is that you took it and
traced every miss to its section — not the score.** The scores are here so that you,
and your instructor, can see a week that did not stick before Week 19 does. Weeks 1 to
8 come before this ledger starts; copy their scores in when you open it in Week 9.

| Week | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Score | /8 | /8 | /8 | /8 | /8 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 | /10 |
| Misses traced | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |

**Cumulative test, Weeks 7 to 18** — pass mark 24 of 33, before the defence.
Attempt 1: ____ / 33 · Attempt 2: ____ / 33 · The weeks most of my misses came from: ______________

---

# Closing reflection

Complete in Week 19, before your defence. These are the questions you will be asked.

**Which of your findings could only have been found by the layer that found it?**

`________________________________________________________________`

`________________________________________________________________`

**Which metric moved in the wrong direction, and why?**

`________________________________________________________________`

**What remains wrong with your system that you are choosing to accept?**

`________________________________________________________________`

**What would you do differently if you started again on Monday?**

`________________________________________________________________`

`________________________________________________________________`
