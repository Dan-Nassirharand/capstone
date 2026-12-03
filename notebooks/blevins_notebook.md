# Design Notebook: Maxwell Blevins

- **Project:** GE Appliances, a Haier Company: Agentic Upgrades
- **Author:** Maxwell Blevins (blevinmw@mail.uc.edu)
- **Covers:** Course weeks 1 to 14, Fall 2026 (week 1 begins Monday Aug 31; week 14 begins Monday Nov 30)
- **Submitted:** 2026-12-03, with the design report ([README.md](../README.md)). Drafted with Dan from the repository on 2026-12-02; reviewed, corrected, and confirmed by me on 2026-12-03.

## How this notebook was written

**This notebook was written after the fact, on 2026-12-02, and was not kept week by week.** Detailed time logs could not be kept because of the proprietary nature of the project. Every entry below is therefore **reconstructed**, from the git history (commit and pull request dates), the milestone dates in [Plan.md](../Planning/Plan.md), and the version logs of the specification and test plan.

- **Hours are estimates**, not measurements. They are my best reconstruction of time spent, including reading, discussion, and review that left no commit.
- **Dan and I worked together every week on every deliverable.** One of us usually made the commit, so the "worked on" lines describe our joint work, and commit counts understate both of us.
- Entries say "none on record" where the repository does not show an outcome. I have not filled those gaps with guesses.
- AI use disclosure: GitHub Copilot reviewed our pull requests (commits titled "copilot review" and "review changes" record the fixes I made). All AI suggestions were checked against the documents before use.

---

## Week 1 (Aug 31) (reconstructed)

**What I worked on.** A1 professional biography (milestone M1, Sep 2). My biography is [maxBio.md](../maxBio.md), committed Sep 8. I made no commits this week.

**Decisions made.** None on record. My biography states the project I wanted: backend, API, and cloud work, not embedded.

**Hours.** 3 (estimate).

**Blocking.** None on record.

## Week 2 (Sep 7) (reconstructed)

**What I worked on.** I joined the team. Commits Sep 8: my biography, an update of the team member information in the project description, and a commit directly to main. Evidence: [maxBio.md](../maxBio.md), [Project-Description.md](../Project-Description.md). A2 team formation and project description.

**Decisions made.** Joined the team and agreed the topic area with Dan: AI agents to boost developer productivity, a backend and cloud project at GE Appliances, which matched the project I wanted. My commit straight to main skipped our pull request review step, and I did not repeat it.

**Hours.** 4 (estimate).

**Blocking.** The topic area was broad; two concrete problems still had to be chosen.

## Week 3 (Sep 14) (reconstructed)

**What I worked on.** I uploaded the team contract (commit Sep 16, PR #4). Evidence: the Team Contract PDF at the repository root. Joint work with Dan on the A3 constraints essay and advisor selection.

**Decisions made.** Agreed the contract wording and the constraint framing (security, professional, social), which became CON-01 to CON-05.

**Hours.** 3 (estimate).

**Blocking.** None on record.

## Week 4 (Sep 21) (reconstructed)

**What I worked on.** Joint work with Dan on the user stories draft (stakeholder map, US-01 to US-03); Dan made the Sep 23 commits. I made no commits this week. I prepared the use cases and acceptance criteria that I committed the next week.

**Decisions made.** Agreed that only the cloud-engineer story (US-01) would get requirements, and that US-02 and US-03 stay indirect.

**Hours.** 4 (estimate).

**Blocking.** US-01 had no testable measure of "increased output" (later OQ-03).

## Week 5 (Sep 28) (reconstructed)

**What I worked on.** Use cases and acceptance criteria (commit Sep 28, PR #5). First draft of D0 (commit Oct 2, PR #6).

**Decisions made.** The D0 decision log, made jointly with Dan: engineers confirm every deletion, recipes are scored by fixed rules and not by a model, only relevant articles go to the model, two separate agents, and C1 re-runs on every push.

**Hours.** 7 (estimate).

**Blocking.** Whether the Copilot reviewer could finish within 5 minutes was unknown (later D2 Q1 and Plan R1).

## Week 6 (Oct 5) (reconstructed)

**What I worked on.** D1 (commit Oct 8, "p good"): the C3 data model, the scoring and batch algorithms, the API contract, and technology choices.

**Decisions made.** With Dan: DynamoDB for the audit tables, Java with Spring Boot for C3, and ECS Fargate behind API Gateway with IAM authorization. The reasons are in D1 part 6. My Java, Spring Boot, and DynamoDB co-op experience was the team-skill argument.

**Hours.** 5 (estimate).

**Blocking.** None on record.

## Week 7 (Oct 12) (reconstructed)

**What I worked on.** D2 and the peer review notes (commit Oct 14, "peer review notes"). Evidence: [Peer_Review_Notes.md](../Design_Diagrams/Peer_Review_Notes.md). I took the action items PR-1 (concurrent passes on a push) and PR-3 (a plain-language overview).

**Decisions made.** Treated both peer review clarity items as must-fix. Confirmed that EC-02 already covers the older pass being discarded.

**Hours.** 6 (estimate).

**Blocking.** Both reviewing teams found the overview hard to follow.

## Week 8 (Oct 19) (reconstructed)

**What I worked on.** Dan and I made no commits this week. Joint review of D2 and preparation of the task list and plan.

**Decisions made.** None on record.

**Hours.** 3 (estimate).

**Blocking.** None on record.

## Week 9 (Oct 26) (reconstructed)

**What I worked on.** First draft (commit Oct 27) and seven commits through Oct 30: review changes, Copilot review fixes, "final cleanup", and final changes, on the A8 plan and the A9 requirements and specification (PR #7, PR #8).

**Decisions made.** With Dan: re-prioritized the requirements with MoSCoW (9 of 24 Must), and fixed the deletion path in specification v1.2 to v1.4 (the active-run lock and the per-recipe deletion claim). The detail is in the specification version log and Dan's notebook.

**Hours.** 10 (estimate).

**Blocking.** A compressed week: seven commits in four days, with review fixes still arriving on Oct 30. The Copilot reviews kept finding gaps in the deletion path.

## Week 10 (Nov 2) (reconstructed)

**What I worked on.** I made no commits. The test plan (PR #9) names me as author of the C3, C4, G1, and Terraform cases. Planned start of the T2 Terraform stack (Nov 2).

**Decisions made.** Each Must requirement gets three test cases, including an edge or failure case (Test_Plan.md part 4).

**Hours.** 7 (estimate).

**Blocking.** None on record.

## Week 11 (Nov 9) (reconstructed)

**What I worked on.** My own task notes (commit Nov 11, "max todos", PR #10) and the specification v1.7 items from the ethics security review. Feasibility task T2 (Terraform stack in a non-production AWS account) was planned for Nov 2 to Nov 10; the Nov 16 deck reports it as done, but the repository holds no apply output.

**Decisions made.** The v1.7 items: the pilot image refuses the `local` and `fault-injection` profiles, a 1-hour session duration, and 30-day log retention, all set in Terraform.

**Hours.** 6 (estimate).

**Blocking.** None on record. The T2 apply output is not in the repository.

## Week 12 (Nov 16) (reconstructed)

**What I worked on.** The deck and run sheet (commits Nov 18, "first draft" and "powerpoint and pdf", PR #11). Timekeeper in the Nov 16 rehearsal. Presenter of slides 2, 4, 6, 8, and 10. Posted the deck and video links.

**Decisions made.** Split the presentation by slide between Dan and me, with me as timekeeper. Prepared short answers to ten anticipated questions, including how deletions are protected.

**Hours.** 7 (estimate).

**Blocking.** The first rehearsal ran 5:30 against a 5:00 plan, with slide 5 the longest.

## Week 13 (Nov 23) (reconstructed)

**What I worked on.** Planned work was T4 (C4 scorer and ruleset, due Nov 25). The repository does not record the outcome.

**Decisions made.** None on record.

**Hours.** 4 (estimate).

**Blocking.** Thanksgiving (Nov 26 to 29) left only Nov 23 to 25 for T4.

## Week 14 (Nov 30) (reconstructed)

**What I worked on.** Final report, notebooks, and the self assessment, due Dec 2. I reviewed the reconciled D0 to D2 and the specification v1.8 against the C3 components I own. On Dec 3 I addressed the two Copilot review comments on PR #12 (the uncertain-delete guard in D2 F2 and the NFR-05 sandbox row), added estimated values for the donated items (README section 9), rebuilt the meeting notes (README appendix C), and confirmed this notebook.

**Decisions made.** Reconcile the design documents with the specification before assembling the report, so no stale diagram is linked. Value donated items from public list prices and label them as estimates, because GE has not stated values. Leave the T1 and T2 evidence as open items instead of claiming them done.

**Hours.** 8 (estimate).

**Blocking.** The Dec 2 deadline; the T1 and T2 evidence is still missing from the repository.

---

**Total hours: 77 (estimated; Weeks 1 to 14: 3 + 4 + 3 + 4 + 7 + 5 + 6 + 3 + 10 + 7 + 6 + 7 + 4 + 8).**

## Summary

Over 14 weeks I joined the team in Week 2, drafted the use cases, acceptance criteria, D0, D1, and the peer review notes with Dan, and carried most of the Week 9 push on the plan, requirements, and specification, including the deletion-path fixes. I own the C3 service, C4, G1, and the Terraform stacks (101 of the planned 195 hours), and the build tasks for them start in January. I also kept time for the presentation. My main lesson from the record is that review fixes arrived on due dates (Oct 26 to Oct 30), so next term we need an internal review date two days earlier. The open evidence gaps are the T2 apply output and whether T4 finished. These hours are estimates reconstructed from the repository, which is why this notebook is weaker evidence than one kept weekly, and why it labels each entry.
