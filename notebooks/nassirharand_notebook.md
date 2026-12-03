# Design Notebook: Dan Nassirharand

- **Project:** GE Appliances, a Haier Company: Agentic Upgrades
- **Author:** Dan Nassirharand (nassirdl@mail.uc.edu)
- **Covers:** Course weeks 1 to 14, Fall 2026 (week 1 begins Monday Aug 31; week 14 begins Monday Nov 30)
- **Submitted:** 2026-12-02, with the design report ([README.md](../README.md))

## How this notebook was written

**This notebook was written after the fact, on 2026-12-02, and was not kept week by week.** Detailed time logs could not be kept because of the proprietary nature of the project. Every entry below is therefore **reconstructed**, from the git history (commit and pull request dates), the milestone dates in [Plan.md](../Planning/Plan.md), the version logs of the specification and test plan, and the Week 1 notes recovered from the git history (commit `eba33cd`).

- **Hours are estimates**, not measurements. They are my best reconstruction of time spent, including reading, discussion, and review that left no commit.
- **Maxwell and I worked together every week on every deliverable.** One of us usually made the commit, so the "worked on" lines describe our joint work, and commit counts understate both of us.
- Entries say "no record" where the repository does not show an outcome. I have not filled those gaps with guesses.
- AI use disclosure: GitHub Copilot reviewed our pull requests (commits titled "copilot review" and "address copilot comment" record the fixes); ChatGPT was used in Week 1 to research ESP-32 SDKs for an idea we later dropped. All AI suggestions were checked against the documents before use.

---

## Week 1 (Aug 31; includes Aug 24 to Aug 30) (reconstructed)

**What I worked on.** A1 professional biography (commits Aug 26 to Aug 29, merged as PR #1). The Aug 24 meeting with Professor Hawkins, who agreed in principle to advise me, and my first project ideation: a desk device ("Buddy Box") on an ESP-32 to connect users with well-being practices. The Week 1 notes with sketches (PR #2). A notebook template.

**Decisions made.** Keep every deliverable as markdown in the repository, one branch and pull request per assignment. Treat the ESP-32 idea as a candidate only, because the scope was not yet defined and I was working alone at that point.

**Hours.** 4 (estimate).

**Blocking.** No team yet and no settled project. The advisor asked for a healthy scope that matched my bandwidth, and I could not define one alone.

## Week 2 (Sep 7) (reconstructed)

**What I worked on.** A2 team formation and project description (commits Sep 7, "make room for max"; Maxwell added his biography and team details on Sep 8). Agreed the team's topic area with Maxwell: AI agents to boost developer productivity.

**Decisions made.** Join forces with Maxwell and choose a project at GE Appliances instead of continuing the ESP-32 idea. We both work on GE Appliances co-ops, and Maxwell wanted a backend and cloud project. My biography's "Project Sought" section described an embedded idea, so it no longer matched the team's project and needed revisiting.

**Hours.** 3 (estimate).

**Blocking.** The topic area was broad; two concrete problems still had to be chosen.

## Week 3 (Sep 14) (reconstructed)

**What I worked on.** A3 constraints essay (commit Sep 15, PR #3), the team contract (uploaded by Maxwell on Sep 16, PR #4), and advisor selection. Our advisor for the project is Akshansh Gupta.

**Decisions made.** Frame the constraints as security, professional, and social, and treat security as the one that needs the most attention, because an exploited agent vulnerability could harm the company in several ways. These became CON-01 to CON-05 later.

**Hours.** 4 (estimate).

**Blocking.** Nothing recorded beyond agreeing the contract wording.

## Week 4 (Sep 21) (reconstructed)

**What I worked on.** User stories draft: the stakeholder map, US-01 to US-03, and INVEST notes (commits Sep 23, "week04" and "adding todo").

**Decisions made.** Choose three stakeholders: the cloud-team engineer as primary, the SmartHQ consumer as secondary, and the call center operator as hidden. Only US-01 would get requirements; US-02 and US-03 stay indirect (this became OQ-04 in Requirements v1.1).

**Hours.** 5 (estimate).

**Blocking.** US-01 had no testable measure of "increased output". We defined it later as review cycle time per pull request (OQ-03).

## Week 5 (Sep 28) (reconstructed)

**What I worked on.** A4 use cases and acceptance criteria (UC-01, UC-02, AC-01.1 to AC-02.2; PR #5, Sep 28) and the D0 block diagram, interfaces, and decision log (PR #6, Oct 2).

**Decisions made.** The five D0 decisions: engineers must confirm every deletion; recipes are scored by fixed rules, not by a model; only relevant knowledge base articles go to the model; two separate agents; and C1 re-runs on every push until it approves. The reasons are in the D0 decision log.

**Hours.** 7 (estimate).

**Blocking.** We did not know whether the Copilot reviewer could finish within 5 minutes or would call our knowledge base tool. This stayed open as D2 Q1 and Plan R1.

## Week 6 (Oct 5) (reconstructed)

**What I worked on.** D1: the C3 data model, the scoring and review algorithms, the API contract, and technology choices (commits Oct 8).

**Decisions made.** DynamoDB over PostgreSQL (every access is a key lookup and the recipe database already uses it). Java and Spring Boot with a picocli client. ECS Fargate behind API Gateway with IAM authorization, instead of Lambda, because audit duration was unmeasured. C1 and C2 as GitHub configuration, not a service we host.

**Hours.** 6 (estimate).

**Blocking.** Audit duration and Copilot review time were both unmeasured, so several choices were made to tolerate either answer.

## Week 7 (Oct 12) (reconstructed)

**What I worked on.** D2: the run lifecycle, command-line client, scorer ruleset, review pass, glue components, edge cases, and rationale (commit Oct 13). Peer review by Teams 15 and 46 on Oct 14, and the peer review notes (Maxwell's commit Oct 14).

**Decisions made.** Status-based halt notices instead of a push channel (R9). Keep exceptions persist across runs (R6). A separate removal record that blocks deletion if it cannot be written (R7). The scorer receives only the fields it scores (R8).

**Hours.** 6 (estimate).

**Blocking.** Both reviewing teams found the overview hard to follow, so PR-3 and PR-4 asked for a plain-language overview. I closed those items in the final reconciliation (Week 14), later than the Oct 21 due dates.

## Week 8 (Oct 19) (reconstructed)

**What I worked on.** No commits this week. Reviewed the peer feedback and discussed with Maxwell how to split the work into tasks before the plan was drafted.

**Decisions made.** Split work by component: I take C1, C2, G3, G4, G2, and the command-line client; Maxwell takes C3, C4, G1, and the Terraform stacks. Each of us reviews the other's tasks before they close.

**Hours.** 3 (estimate).

**Blocking.** Fall course deliverables crowded out project time (Plan R4).

## Week 9 (Oct 26) (reconstructed)

**What I worked on.** A8 task list and plan (PR #7, Oct 28). A9 requirements document and technical specification (PR #8, merged Nov 1). Responded to Copilot review comments on the pull requests (commits Oct 28 and Oct 29).

**Decisions made.**

- Re-prioritized with MoSCoW: D2 had 16 of 22 requirements as Must, and Requirements v1.0 has 9 of 24. Renamed FR to REQ.
- Measured NFR-01 and NFR-02 from the triggering event, not pull request creation (v1.2), because every push starts a new pass.
- Raised the pilot engineers to five, so NFR-10 (4 of 5 first-time users) can be measured.
- Specification v1.2 to v1.4: one active run at a time through a shared lock, worker fencing, replay of an interrupted batch, and per-recipe deletion claims, all found by reviewing our own design for races.
- Stopped tracking generated PDFs (commit Oct 28).

**Hours.** 9 (estimate).

**Blocking.** The review comments kept finding concurrency gaps in the deletion path. Each fix needed a version-log entry and a re-trace, so the specification changed four times in two days.

## Week 10 (Nov 2) (reconstructed)

**What I worked on.** A10 test plan: 49 cases with success metrics, environment, pass and fail criteria, and schedule (commit Nov 3, PR #9). Fixed the PR #9 review comments (commits Nov 4): G4 `article_ids`, TC-048, fixture resets, and version notes.

**Decisions made.** Every Must requirement gets three cases (normal, edge, failure). Copilot is not deterministic, so a C1 case is never passed by re-running until it passes; every trial counts. The cost target became a billing-mode check. C2's selected articles are logged so retrieval can be measured (spec v1.5).

**Hours.** 8 (estimate).

**Blocking.** REQ-01's retrieval rate could not be measured because no log showed which articles C2 returned. This was found in review and fixed in the specification.

## Week 11 (Nov 9) (reconstructed)

**What I worked on.** A11 ethics and responsible-use statement, the NOTICE file, and `.gitignore` (commit Nov 10). Specification v1.6 and v1.7 from the security review, and Test Plan v1.1 (TC-049). Maxwell's v1.7 items and his task notes (PR #10, Nov 11). Feasibility task T1 (Copilot review-time study) was planned for Nov 2 to Nov 9; the Nov 16 deck reports it as done, but I have not yet committed the report.

**Decisions made.** Throttle the API stage at 5 requests per second with a burst of 10. Warn in the `audit except` help not to enter personal data in `--reason`. Accept the missing TLS listener on the private hop and record the risk. Keep logs 30 days. Use 1-hour sessions.

**Hours.** 7 (estimate).

**Blocking.** Veterans Day (Nov 11) cut a work day. The T1 evidence is missing from the repository (see Week 14).

## Week 12 (Nov 16) (reconstructed)

**What I worked on.** A12 and A13: the deck, the run sheet, the Nov 16 timed rehearsal, the advisor review record, and peer reviews of other teams (PR #11, Nov 18; Maxwell made the deck and run sheet commits). I presented slides 1, 3, 5, 7, and 9.

**Decisions made.** Alternate slides between us. Dan demonstrates the pull request flow and Maxwell the recipe audit flow, with a pre-recorded 90-second capture as the fallback. Use synthetic data only, because the repository is public.

**Hours.** 6 (estimate).

**Blocking.** The first rehearsal ran 5:30 against a 5:00 plan, with slide 5 the longest. The run sheet says a total of 300 seconds while the deck's backup outline says 600; I have not reconciled this.

## Week 13 (Nov 23) (reconstructed)

**What I worked on.** Planned work was T3 (article selection and C1 instructions, due Nov 25). Thanksgiving break began Nov 26. The repository does not record the outcome of T3, so I do not claim one here.

**Decisions made.** None recorded.

**Hours.** 3 (estimate, time planned for T3).

**Blocking.** Holiday week and the final report coming due.

## Week 14 (Nov 30) (reconstructed)

**What I worked on.** The final design report. Reconciled D0, D1, and D2 with the specification (specification v1.8), rebuilt the traceability matrix, wrote the abstract, budget, and appendix, closed the peer review items, and wrote this notebook.

**Decisions made.** The specification governs where documents differ, and each reconciled document says so. IDs stay stable (FR became REQ with the same numbers). The report lists open items (T1 report, T3 and T4 status, advisor confirmation) instead of claiming them done. Self and peer assessments are not committed, because they hold peer ratings.

**Hours.** 6 (estimate).

**Blocking.** The T1 report, the T2 apply output, and the status of T3 and T4 are not in the repository. The advisor assessment depends on the advisor's schedule. Maxwell's hours are his to confirm.

---

**Total hours: 77 (estimated; Weeks 1 to 14: 4 + 3 + 4 + 5 + 7 + 6 + 6 + 3 + 9 + 8 + 7 + 6 + 3 + 6).**

## Summary

Over fourteen weeks Maxwell and I moved from separate project ideas to a two-agent design, with every deliverable written together and reviewed through a pull request. The design grew most in Weeks 9 to 11, when reviews of the plan, requirements, and test plan exposed races and measurement gaps in the deletion path, and we fixed them in the specification and traced them through the test plan. The weakest evidence is also the most important. We have not yet measured whether the Copilot reviewer finishes within 5 minutes (NFR-01), and the T1 report that would show it is not in the repository. Committing that report, recording the status of T3 and T4, and obtaining the advisor's written confirmation of the requirements are my first actions for the next two weeks. These hours are estimates reconstructed from the repository, which is why this notebook is weaker evidence than one kept weekly, and why it labels each entry.
