# Agentic Upgrades: Final Design Report (Fall 2026)

**GE Appliances, a Haier Company** | University of Cincinnati senior capstone | Report date: 2026-12-03 | Git tag: `cs5001-final`

This README is the design report. Every document it summarizes is one click away from the section that mentions it.

## Table of Contents

1. [Team Names and Project Abstract](#1-team-names-and-project-abstract)
2. [Project Description](#2-project-description)
3. [User Stories and Design Diagrams](#3-user-stories-and-design-diagrams)
   - [3.1 User stories and use cases](#31-user-stories-and-use-cases)
   - [3.2 Design diagrams and conventions](#32-design-diagrams-and-conventions)
   - [3.3 Components and their purpose](#33-components-and-their-purpose)
   - [3.4 Requirements, specification, and test plan](#34-requirements-specification-and-test-plan)
   - [3.5 Traceability matrix](#35-traceability-matrix)
   - [3.6 Reverse checks: no orphans](#36-reverse-checks-no-orphans)
4. [Project Tasks and Timeline](#4-project-tasks-and-timeline)
   - [4.5 Readiness for spring](#45-readiness-for-spring)
5. [ABET Concerns Essay](#5-abet-concerns-essay)
6. [PPT Slideshow](#6-ppt-slideshow)
7. [Self-Assessment Essays](#7-self-assessment-essays)
8. [Professional Biographies](#8-professional-biographies)
9. [Budget](#9-budget)
10. [Appendix](#10-appendix)

---

## 1. Team Names and Project Abstract

**Team:** GE Appliances, a Haier Company (project title: Agentic Upgrades)

| Member           | Program               | Email                |
| ---------------- | --------------------- | -------------------- |
| Dan Nassirharand | B.S. Computer Science | nassirdl@mail.uc.edu |
| Maxwell Blevins  | B.S. Computer Science | blevinmw@mail.uc.edu |

**Advisor:** Akshansh Gupta

**Abstract** (399 ASCII characters):

> Agentic Upgrades uses AI agents to boost developer productivity at GE Appliances. A pull request review agent comments within 5 minutes of each push, citing a knowledge base article or marking a finding Low or Medium. A recipe audit agent scores recipes 0 to 100, flags low ones, and deletes only those an engineer confirms, logging who confirmed. It runs on AWS and is validated by pilot engineers.

---

## 2. Project Description

**Goal:** use AI agents to boost developer productivity, so the organization can deliver user features of higher quality and quantity.

**Two problems, one project.** Both remove repetitive work from the same cloud engineers, share the same glue (authentication, logging, configuration, notifications), and are validated with the same pilot engineers.

| Problem                          | Agents                                          | What the engineer gets                                                                                                                                    |
| -------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Slow pull request review (UC-01) | C1 PR Review Agent, C2 Knowledge Base Index     | Inline review comments within 5 minutes of the latest push, each citing a knowledge base article or, when no article applies, marked Low or Medium |
| Low-quality recipe data (UC-02)  | C3 Recipe Audit Agent, C4 Recipe Quality Scorer | Recipes scored 0 to 100, low scorers flagged with the failing field, and only engineer-confirmed recipes deleted, with a removal log naming who confirmed |

Full text: [Project-Description.md](Project-Description.md). Scope and timeline are subject to change with business need, because this is an industry project.

---

## 3. User Stories and Design Diagrams

### 3.1 User stories and use cases

[User_Stories.md](User_Stories.md) ([PDF](User_Stories.pdf)) holds the stakeholder map, three user stories, two use cases, and four acceptance criteria.

| ID    | Stakeholder                             | Story (short)                                                                            |
| ----- | --------------------------------------- | ---------------------------------------------------------------------------------------- |
| US-01 | Software Engineer, cloud team (primary) | Increase my output so I can contribute to key projects faster                            |
| US-02 | SmartHQ consumer (secondary)            | Use smart features without interruption                                                  |
| US-03 | Call center operator (hidden)           | Fewer cloud failures in production so call volume stays regulated                        |
| UC-01 | Engineer                                | A pull request review cites a knowledge base article within 5 minutes (AC-01.1, AC-01.2) |
| UC-02 | Engineer                                | Audit recipes and delete the ones below standard after confirmation (AC-02.1, AC-02.2)   |

US-02 and US-03 are indirect goals by decision (Requirements OQ-04), so no requirement traces to them directly.

### 3.2 Design diagrams and conventions

| Diagram     | Document                                                           | What it shows                                                                                                                                          |
| ----------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| D0          | [D0_High_Level_Design.md](Design_Diagrams/D0_High_Level_Design.md) | Block diagram of C1 to C4 and the audit store, component responsibilities, interfaces I1 to I9, data flows A and B, architecture pattern, decision log |
| D1          | [D1_Detailed_Design.md](Design_Diagrams/D1_Detailed_Design.md)     | C3 data model (entity-relationship), scoring and review algorithms, build-versus-reuse, API contract, technology choices                               |
| D2          | [D2_Detailed_Design.md](Design_Diagrams/D2_Detailed_Design.md)     | F1 run lifecycle, F2 deletion flow, F3 ruleset model, F4 review pass, F5 glue, edge cases EC-01 to EC-39, design rationale R1 to R10                   |
| Peer review | [Peer_Review_Notes.md](Design_Diagrams/Peer_Review_Notes.md)       | Feedback from Teams 15 and 46 (2026-10-14), items PR-1 to PR-4, all closed                                                                             |

All three diagrams were reconciled with the specification on 2026-12-02 (see the status line at the top of each). Where they differ from [Technical_Specification.md](Technical_Specification.md), the specification governs.

**Conventions used in every figure and table**

- Solid boxes are components we build or configure. Dashed boxes are external systems or people.
- Arrows are labeled with an interface ID (I1 to I9) or a glue ID (G1 to G4).
- Every figure carries the project title and goal in its heading.
- Component names are used exactly as follows in every document: **C1 PR Review Agent**, **C2 Knowledge Base Index**, **C3 Recipe Audit Agent** (the **C3 service** and the **C3 command-line client**), **C4 Recipe Quality Scorer**, and glue **G1 Authentication**, **G2 Notifications**, **G3 Configuration**, **G4 Logging**.
- IDs are stable and never reused: `REQ-nn` functional, `NFR-nn` non-functional, `CON-nn` constraint, `W-nn` won't, `EC-nn` edge case, `TC-nnn` test case, `Tn` task, `Mn` milestone, `Rn` risk. Terms are defined once in the [Requirements glossary](Requirements_Document.md#4-glossary).

### 3.3 Components and their purpose

| Component                | Purpose                                                                                                                   | Owner   | Specified in                                       |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------- | ------- | -------------------------------------------------- |
| C1 PR Review Agent       | GitHub Copilot code review with custom instructions: reviews each pull request push and posts comments that cite articles | Dan     | D0 part 3; D2 2.4 (F4)                             |
| C2 Knowledge Base Index  | Selects the knowledge base articles relevant to the changed files; stores no index                                        | Dan     | D0 part 3; D2 2.5                                  |
| C3 service               | Spring Boot service on ECS Fargate: runs audit runs, flags recipes, deletes confirmed recipes, keeps the removal log      | Maxwell | D1 parts 2, 3, 5; D2 2.1 (F1, F2); spec 3.2 to 3.8 |
| C3 command-line client   | `audit` commands (start, status, resume, except, delete) with the typed `yes` confirmation                                | Dan     | D2 2.2; spec 3.2                                   |
| C4 Recipe Quality Scorer | Scores one recipe 0 to 100 against a versioned ruleset; no model call                                                     | Maxwell | D1 part 3; D2 2.3 (F3)                             |
| G1 Authentication        | IAM (SigV4) at API Gateway; verified caller identity passed to C3                                                         | Maxwell | D2 2.6; spec 3.6                                   |
| G2 Notifications         | Manual review label and author mention (C1); `HALTED` status with reason and resume point (C3)                            | Dan     | D2 2.6                                             |
| G3 Configuration         | Version-controlled ruleset, settings, and C1 instructions, validated at start                                             | Dan     | D2 2.6                                             |
| G4 Logging               | Structured, allowlisted log entries, including `confirmed_by` and `article_ids`                                           | Dan     | D2 2.6; spec 3.1                                   |
| Audit store              | DynamoDB tables `AUDIT_RUN`, `ACTIVE_RUN_LOCK`, `FLAGGED_RECIPE`, `KEEP_EXCEPTION`, `REMOVAL_LOG`                         | Maxwell | D1 part 2; spec 3.4                                |
| Terraform stacks         | Non-production and production infrastructure as code                                                                      | Maxwell | D1 part 6; task T2                                 |

### 3.4 Requirements, specification, and test plan

| Document                                                 | Version          | What it is                                                                                                                                                             |
| -------------------------------------------------------- | ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Requirements_Document.md](Requirements_Document.md)     | 1.4 (2026-10-29) | 24 requirements (13 REQ, 11 NFR), glossary, MoSCoW (9 Must, 11 Should, 4 Could), Won't list W-01 to W-11, constraints CON-01 to CON-05, assumptions and open questions |
| [Technical_Specification.md](Technical_Specification.md) | 1.8 (2026-12-02) | Interfaces and payloads, endpoints, database schema, active-run lock, deletion claims, technology stack, constraints, advisor review record                            |
| [Test_Plan.md](Test_Plan.md)                             | 1.1 (2026-11-11) | 49 test cases (TC-001 to TC-049), success metrics, environment, pass and fail criteria, schedule, definition of done                                                   |

Versions trace to each other: the specification and the test plan both trace to Requirements v1.4, and the test plan traces to specification v1.7 and later (v1.8 changed no test case).

### 3.5 Traceability matrix

Rebuilt on 2026-12-02 from the reconciled documents. Every `REQ`, `NFR`, and `CON` ID maps to a design element and at least one test case. Test IDs are those of [Test_Plan.md](Test_Plan.md) part 4. The same matrix, without the priority column, is in [Technical_Specification.md part 6](Technical_Specification.md#6-traceability-matrix).

**Status:** Designed (in D0 to D2 or the specification) or Planned (a process or release-time element). Nothing is built yet; build starts in January 2027.

| ID     | Priority | Requirement                                                                             | Design element (names as in D0 to D2 and the specification)                                                                                    | Status   | Test cases                     |
| ------ | -------- | --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------------------ |
| REQ-01 | Must     | Retrieve relevant knowledge base articles for the changed files                         | C2; D0 I2, I3; D1 `select_articles`; D2 2.5; G4 `ARTICLES_SELECTED` (spec 3.1)                                                                 | Designed | TC-001, TC-030, TC-031         |
| REQ-02 | Must     | Cited inline comments; uncited findings marked Low or Medium                            | C1; D0 I4, I5; D1 review pass; D2 F4                                                                                                           | Designed | TC-002, TC-032, TC-033         |
| REQ-03 | Should   | Re-review each push on the latest `head_sha`; approve when clean                        | C1; D0 I1 (`synchronize`), decision 5; D2 F4, EC-02                                                                                            | Designed | TC-003                         |
| REQ-04 | Could    | Dismiss an informational comment with a one-line justification                          | C1; D0 I5; D1 UC-01 A2 (GitHub native resolve)                                                                                                 | Designed | TC-004                         |
| REQ-05 | Should   | Manual review label and author mention when the knowledge base is unreachable           | C1; G2; D0 I2; D2 F4 fallback, EC-05, EC-09                                                                                                    | Designed | TC-005                         |
| REQ-06 | Could    | Recorded outcome with citations on the pull request                                     | C1; D0 I5 (`status`); D2 part 4 (cycle time is organization-measured)                                                                          | Designed | TC-006                         |
| REQ-07 | Must     | Start an audit run; score the recipe database in batches                                | C3 service, C4; D0 I6 to I8; D1 `POST /v1/audit-runs`, `AUDIT_RUN`; D2 F1, 2.2; spec 3.5 active-run lock, 3.7 checkpoint                       | Designed | TC-007, TC-034, TC-035         |
| REQ-08 | Must     | Flag recipes strictly below the threshold with field-level defects                      | C4; D0 I8; D1 `FLAGGED_RECIPE`, scoring algorithm; D2 2.3 (F3), EC-20                                                                          | Designed | TC-008, TC-036, TC-037         |
| REQ-09 | Must     | Show flagged recipes with defects, paged, before deletion                               | C3 service and command-line client; D0 I6; D1 `GET /v1/audit-runs/{run_id}`; D2 2.2; spec 3.7 committed rows only                              | Designed | TC-009, TC-038, TC-039         |
| REQ-10 | Must     | Delete only confirmed IDs; report the count                                             | C3 service and command-line client; D1 `POST .../deletions`; D2 F2, 2.2 `audit delete`, EC-14; spec 3.8 deletion claims and conditional delete | Designed | TC-010, TC-040, TC-041         |
| REQ-11 | Should   | Skip keep exceptions in later runs                                                      | C3 service; D1 `KEEP_EXCEPTION`, `POST .../exceptions`; D2 EC-14                                                                               | Designed | TC-011                         |
| REQ-12 | Should   | Halt on timeout or failure; keep the checkpoint; show the resume point                  | C3 service; D0 I7; D1 `last_cursor`; D2 F1, `halt_reason`, `resume_point`, EC-17                                                               | Designed | TC-012                         |
| REQ-13 | Must     | Removal log entry before each delete                                                    | C3 service; D1 `REMOVAL_LOG`; D2 F2, EC-18; spec 3.8 claim and log in one transaction                                                          | Designed | TC-013, TC-042, TC-043         |
| NFR-01 | Must     | Comments within 5 minutes of the triggering event (latest `head_sha` only)              | C1; D0 Flow A timing; D2 F4, EC-02, EC-03, G4                                                                                                  | Designed | TC-014, TC-044, TC-045         |
| NFR-02 | Should   | Author notified within 10 minutes of the triggering event when the knowledge base fails | C1; G2; D2 F4 fallback, EC-29                                                                                                                  | Designed | TC-015                         |
| NFR-03 | Should   | No batch read longer than 30 seconds                                                    | C3 service; D0 I7; D2 F1, G3 timeout setting, EC-17                                                                                            | Designed | TC-016                         |
| NFR-04 | Must     | Authorized requests only; no unconfirmed deletion                                       | G1; API Gateway IAM; C3 task role; D2 F2, 2.2 confirmation prompt, EC-26; spec 3.6                                                             | Designed | TC-017, TC-046, TC-047, TC-049 |
| NFR-05 | Should   | All testing in the sandbox                                                              | Terraform stacks (D1 part 6, task T2); sandbox repository and non-production account (Requirements A-02)                                       | Planned  | TC-018                         |
| NFR-06 | Could    | No model call per recipe; article cap                                                   | D0 decisions 2 and 3; D2 G3 article cap, EC-06                                                                                                 | Designed | TC-019                         |
| NFR-07 | Should   | Repeatable scores; ruleset version stored                                               | C4; D1 `ruleset_version`; D2 F3 `RULESET`, EC-21                                                                                               | Designed | TC-020                         |
| NFR-08 | Should   | Deletions attributable to a confirmer and a run                                         | `REMOVAL_LOG.confirmed_by`; G4 `correlation_id`, `confirmed_by`, `recipe_id` (spec 3.1, 3.6); per-recipe claim and reconciliation (spec 3.8)   | Designed | TC-021, TC-048                 |
| NFR-09 | Could    | 100 times the volume without gateway timeout or oversized pages                         | C3 service; D1 part 3 complexity; cursor, checkpoint, paged status (D2 part 4)                                                                 | Designed | TC-022 (2,000,000 recipes; the 20,000,000 target by Analysis only) |
| NFR-10 | Should   | A first-time Engineer completes the audit task in 10 minutes                            | C3 command-line client; D2 2.2 command group and `--help`; five eligible pilot engineers (Requirements A-03)                                   | Planned  | TC-023                         |
| NFR-11 | Should   | Crash recovery with the same flagged set over the same data; list matches count         | C3 service; D1 checkpoint; D2 F1, EC-13; spec 3.5 restart recovery and fencing, 3.7 replay                                                     | Designed | TC-024                         |
| CON-01 | n/a      | Security best practices                                                                 | G1; D0 part 6 minimal permissions; D2 F2; spec 3.6                                                                                             | Designed | TC-025                         |
| CON-02 | n/a      | Substantive code reviews                                                                | Delivery process: [Plan.md](Planning/Plan.md) R3 and section 4 (no D0 to D2 element)                                                           | Planned  | TC-026                         |
| CON-03 | n/a      | Isolated testing environments                                                           | Terraform non-production stack (D1 part 6; task T2); sandbox repository                                                                        | Planned  | TC-027                         |
| CON-04 | n/a      | Minimize token and subscription cost                                                    | D0 decisions 2 and 3; D1 part 6 Copilot and on-demand billing; D2 G3 article cap                                                               | Designed | TC-028                         |
| CON-05 | n/a      | Benefit developers and consumers                                                        | D0 part 1 goal; pilot validation, tasks T11 and T12 (no D0 to D2 element)                                                                      | Planned  | TC-029                         |

**Known limits of the matrix.** REQ-04 (TC-004) is written but deferred, because GitHub's native resolve is not our code. NFR-09 targets about 20,000,000 recipes (100 times today's 200,000), but TC-022 tests only 2,000,000 and an Analysis extrapolates the rest, so NFR-09 is not verified by test at full scale. Both are recorded in [Test_Plan.md part 1](Test_Plan.md#1-scope).

### 3.6 Reverse checks: no orphans

**Test case to requirement.** All 49 test cases, TC-001 to TC-049, appear in the matrix above, each under the requirement it verifies. No test case lacks a requirement, and no requirement lacks a test case.

| Group                                                                  | Test cases                                                                 |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Pull request review (REQ-01 to REQ-06, NFR-01, NFR-02, NFR-06)         | TC-001 to TC-006, TC-014, TC-015, TC-019, TC-030 to TC-033, TC-044, TC-045 |
| Recipe audit (REQ-07 to REQ-13, NFR-03, NFR-07 to NFR-11)              | TC-007 to TC-013, TC-016, TC-020 to TC-024, TC-034 to TC-043, TC-048       |
| Security, environments, and process (NFR-04, NFR-05, CON-01 to CON-05) | TC-017, TC-018, TC-025 to TC-029, TC-046, TC-047, TC-049                   |

**Design element to requirement.** Every component and entity serves at least one requirement. This is the check from [D2 part 4](Design_Diagrams/D2_Detailed_Design.md#4-requirements-traceability-table), extended to the specification's entities.

| Design element                     | Requirements                                                       |
| ---------------------------------- | ------------------------------------------------------------------ |
| C1 PR Review Agent                 | REQ-02 to REQ-06, NFR-01, NFR-02                                   |
| C2 Knowledge Base Index            | REQ-01, NFR-06                                                     |
| C3 service                         | REQ-07 to REQ-09, REQ-11 to REQ-13, NFR-03, NFR-08, NFR-09, NFR-11 |
| C3 command-line client             | REQ-09, REQ-10, NFR-04, NFR-10                                     |
| C4 Recipe Quality Scorer           | REQ-08, NFR-07                                                     |
| G1 Authentication                  | NFR-04, CON-01                                                     |
| G2 Notifications                   | REQ-05, NFR-02                                                     |
| G3 Configuration                   | NFR-03, NFR-06, NFR-07                                             |
| G4 Logging                         | REQ-01, NFR-01, NFR-08                                             |
| `AUDIT_RUN`, `ACTIVE_RUN_LOCK`     | REQ-07, REQ-12, NFR-07, NFR-11 (one run at a time, W-08)           |
| `FLAGGED_RECIPE`, `KEEP_EXCEPTION` | REQ-08, REQ-09, REQ-11                                             |
| `REMOVAL_LOG`                      | REQ-13, NFR-08                                                     |
| `RULESET`, `RULE`                  | REQ-08, NFR-07                                                     |
| Terraform stacks                   | NFR-05, CON-03                                                     |

**Won't items (W-01 to W-11)** have no design element by decision; the test plan checks only the refusals (TC-019, TC-035, TC-040, TC-046).

---

## 4. Project Tasks and Timeline

Source documents: [Tasklist.md](Tasklist.md) (12 tasks) and [Plan.md](Planning/Plan.md) (milestones, timeline, effort matrix, work breakdown, risk register R1 to R7).

### 4.1 Tasks

| ID  | Task                                                            | Owner   | Planned          | Hours (Dan / Maxwell) | Status on 2026-12-02                                                         |
| --- | --------------------------------------------------------------- | ------- | ---------------- | --------------------- | ---------------------------------------------------------------------------- |
| T1  | Investigate Copilot review pass time against the 5-minute limit | Dan     | Nov 2 to Nov 9   | 8 / 2                 | Reported done in the Nov 16 deck; the T1 report is not yet in the repository |
| T2  | Terraform stack for C3 in a non-production AWS account          | Maxwell | Nov 2 to Nov 10  | 3 / 12                | Reported done in the Nov 16 deck; apply output not yet in the repository     |
| T3  | C2 article selection and C1 custom instructions                 | Dan     | Nov 18 to Nov 25 | 10 / 3                | In progress on Nov 16; completion not recorded                               |
| T4  | C4 Recipe Quality Scorer and ruleset, with boundary tests       | Maxwell | Nov 18 to Nov 25 | 2 / 9                 | In progress on Nov 16; completion not recorded                               |
| T5  | C1 review pass, sandbox tested                                  | Dan     | Jan 11 to Jan 27 | 23 / 5                | Planned                                                                      |
| T6  | C3 audit loop, checkpoint, halt and resume                      | Maxwell | Jan 11 to Jan 27 | 5 / 21                | Planned                                                                      |
| T7  | G3 Configuration loader and G4 Logging                          | Dan     | Jan 28 to Feb 12 | 11 / 3                | Planned                                                                      |
| T8  | C3 REST API, removal log, keep exceptions                       | Maxwell | Jan 28 to Feb 12 | 4 / 16                | Planned                                                                      |
| T9  | C3 command-line client                                          | Dan     | Jan 28 to Feb 12 | 9 / 3                 | Planned                                                                      |
| T10 | C3 and C4 end-to-end tests                                      | Maxwell | Feb 15 to Feb 26 | 3 / 14                | Planned                                                                      |
| T11 | C1 and C2 pilot validation                                      | Dan     | Feb 15 to Feb 26 | 13 / 4                | Planned                                                                      |
| T12 | C3 and C4 pilot validation                                      | Maxwell | Mar 8 to Mar 30  | 3 / 9                 | Planned                                                                      |

Planned effort: 195 hours in total (Dan 94, Maxwell 101), each member planning 10 to 12 hours per week. Critical path: T6, T8, T10, T12.

### 4.2 Milestones

| Milestone                                                                                                                   | Date             | Status                                                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| M1 to M7: A1 biography through A7 D2 and peer review                                                                        | Sep 2 to Oct 14  | Complete                                                                                                                         |
| M8: A8 Task list and plan                                                                                                   | Oct 28           | Complete ([Plan.md](Planning/Plan.md), PR #7)                                                                                    |
| M9: A9 Requirements and specification                                                                                       | Oct 30           | Complete ([Requirements_Document.md](Requirements_Document.md), [Technical_Specification.md](Technical_Specification.md), PR #8) |
| M10: A10 Test plan                                                                                                          | Nov 4            | Complete ([Test_Plan.md](Test_Plan.md), PR #9)                                                                                   |
| M11: Feasibility (T1, T2)                                                                                                   | Nov 10           | Reported done in the deck; evidence not yet committed (see 4.5)                                                                  |
| M12: A11 Ethics and responsible-use statement                                                                               | Nov 11           | Complete ([Ethics_Statement.md](Ethics_Statement.md))                                                                            |
| M13: A12 and A13 Presentation, video, peer reviews                                                                          | Nov 18           | Complete ([Presentation](Presentation), PR #11)                                                                                  |
| M14: Scorer and article selection working (T3, T4)                                                                          | Nov 25           | Completion not recorded                                                                                                          |
| M15: A14 Design report, notebook, self assessment                                                                           | Dec 2            | This submission                                                                                                                  |
| M16: A15 Project advisor assessment                                                                                         | Dec 8            | Requested; the advisor submits                                                                                                   |
| M17 to M25: spring build, beta go/no-go (Mar 5), pilot results (Apr 6), final presentation (Apr 22), spring report (Apr 30) | Jan 12 to Apr 30 | Planned                                                                                                                          |

### 4.3 Timeline

```mermaid
---
title: "Agentic Upgrades (Goal: boost developer productivity with AI agents) - Fall 2026 to Spring 2027 timeline"
---
gantt
  dateFormat YYYY-MM-DD
  axisFormat %b %d
  section Fall deliverables
  Biography to D2 and peer review (M1-M7) :done, 2026-08-31, 2026-10-14
  Plan, requirements, test plan (M8-M10)  :done, 2026-10-15, 2026-11-04
  Ethics and presentation (M12, M13)      :done, 2026-11-05, 2026-11-18
  Design report and notebooks (M15)       :active, 2026-11-30, 2026-12-02
  section Fall feasibility and early build
  T1 and T2 feasibility                   :2026-11-02, 2026-11-10
  T3 and T4 early components              :2026-11-18, 2026-11-25
  section Spring build and validation
  T5 and T6 review pass and audit loop    :2027-01-11, 2027-01-27
  T7, T8, T9 glue, API, client            :2027-01-28, 2027-02-12
  T10 and T11 test and C1 pilot           :2027-02-15, 2027-02-26
  T12 C3 and C4 pilot                     :2027-03-08, 2027-03-30
  Final presentation and report           :milestone, 2027-04-22, 2027-04-30
```

### 4.4 Risks

The seven risks R1 to R7 (Copilot review time, batch read time, co-op hours, fall workload, environment access, winter-break context loss, and pilot engineer availability) are in [Plan.md section 6](Planning/Plan.md), each with likelihood, impact, mitigation, owner, and trigger.

### 4.5 Readiness for spring

**Least certain design element: whether the Copilot reviewer reliably calls C2 and finishes within 5 minutes (NFR-01, Plan R1, Requirements OQ-01, D2 Q1).** C1 and C2 are configuration on GitHub, not a service of ours, so we control neither the model nor its timing. Every other element runs on infrastructure we define and can measure.

Plan to resolve it:

1. Commit the T1 report: 60 first passes (3 trials on 20 seeded sandbox pull requests) and 10 timed pushes, against 300 seconds ([Test_Plan.md part 2](Test_Plan.md#2-verification-and-validation-strategy)). Owner: Dan. Due before M14 is reported.
2. Decision rule: a median pass over 4 minutes is the R1 trigger. The response is to lower the article cap (G3), then rely on the manual review label (REQ-05), and to ask the Advisor whether NFR-01 stays Must.
3. Re-test at M21 (March 5) on the pilot stack, where one measurement over 300 seconds fails the case.

**Second most uncertain: the deletion claim protocol** ([specification 3.8](Technical_Specification.md#38-deletion-claims)). It is the most complex part of the design and is the part that protects against wrong or unattributed deletions (NFR-04, NFR-08, REQ-13). It is specified and has cases TC-043 and TC-048, but no code exists yet. Plan: build it first in T8 with the `fault-injection` profile hooks, and run TC-043 and TC-048 before any other T10 case.

**Open items at this submission** (none is hidden by this report):

| Item                                                                                                      | Owner        | Due                                  |
| --------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------------ |
| Commit the T1 report and the T2 `terraform apply` output (M11 evidence)                                   | Dan, Maxwell | Before M14 is reported               |
| Record whether T3 and T4 finished (M14)                                                                   | Dan, Maxwell | Dec 8                                |
| Advisor written confirmation of the MoSCoW split, numeric targets, and matrix (spec part 7)               | Dan          | Dec 8, with the advisor assessment   |
| Name five eligible pilot engineers and one backup (A-03, R7)                                              | Dan          | Jan 27 (M18)                         |
| OQ-02: GE technical liaison accepts the scoring rules and threshold                                       | Maxwell      | Nov 25 (passed; status not recorded) |
| Backup slides 11 to 16 of the deck show the Oct 2026 D1 and D2 figures; the current ones are in section 3 | Maxwell      | Before the Apr 22 presentation       |
| Backup slide 17 says 600 seconds (300 each); correct it to the 300-second run sheet plan                  | Maxwell      | Before the Apr 22 presentation       |

---

## 5. ABET Concerns Essay

[Constraints_Essay.md](Constraints_Essay.md) (Week 3) names three constraint areas. They became CON-01 to CON-05 in the [Requirements Document part 8](Requirements_Document.md#8-inherited-constraints), and the [specification part 5](Technical_Specification.md#5-known-constraints) says what each rules out and forces.

| Area         | Concern                                                                                                                                    | How the design answers it                                                                                                                                |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Security     | Agents widen the attack surface, and an exploited vulnerability could harm the company socially, economically, legally, and professionally | IAM (SigV4) at the gateway, a least-privilege task role, typed confirmation before any deletion, sandbox-only testing (CON-01 to CON-03, NFR-04, NFR-05) |
| Professional | Token and subscription costs                                                                                                               | Fixed-rule scoring with no model call per recipe, an article cap per review, per-request billing (CON-04, NFR-06)                                        |
| Social       | Better developer and consumer experience, offsetting the other tradeoffs                                                                   | Validation with pilot engineers against stated targets (CON-05, tasks T11 and T12)                                                                       |

Related: [Ethics_Statement.md](Ethics_Statement.md) (privacy, security, licensing, attribution, and AI-use disclosure) and [NOTICE](NOTICE) (third-party attribution and the project license statement).

---

## 6. PPT Slideshow

- Deck: [GE_Appliances_Presentation_Final.pptx](Presentation/GE_Appliances_Presentation_Final.pptx) and [PDF](Presentation/GE_Appliances_Presentation_Final.pdf) (10 slides plus backup slides, 2026-11-16)
- Speaker plan, anticipated questions, and rehearsal log: [Run_Sheet.md](Presentation/Run_Sheet.md) ([PDF](Presentation/Run_Sheet.pdf))
- Advisor review of the deck: [Advisor_Feedback.md](Presentation/Advisor_Feedback.md) ([PDF](Presentation/Advisor_Feedback.pdf))

The deck's backup slides 11 to 16 reproduce the D1 data model and the D2 figures F1 to F5 as of October. The current versions are in [section 3.2](#32-design-diagrams-and-conventions); the specification governs. Backup slide 17 gives a 600-second total (300 per speaker); the governing plan is the 300-second total in the run sheet, which the Nov 16 rehearsal was timed against.

---

## 7. Self-Assessment Essays

Each member submits an individual team and self assessment as a PDF on Canvas. They are not committed to this repository because they contain peer ratings.

| Part | Content                                                                                                                                                                                    |
| ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| A    | A rating of 1 to 5 for each teammate on contribution, communication, reliability, and quality of work, with one comment citing an example                                                  |
| B    | Two paragraphs: what worked in how we divided work and made decisions, and what we would change                                                                                            |
| C    | Two to three paragraphs: growth this semester, one decision we are proud of, one we would make differently, and the least certain part of the design (see [4.5](#45-readiness-for-spring)) |

The Project Advisor Assessment is a separate PDF that the advisor signs and submits (milestone M16, December 8).

---

## 8. Professional Biographies

- [Dan Nassirharand](dan-professional-biography.md)
- [Maxwell Blevins](maxBio.md)

---

## 9. Budget

**Expenses to date:** none. The team has bought nothing for the project, and no purchase appears in the repository, the plan, or the effort matrix.

**Donated items.** Each is provided to the team at no charge. GE has not stated a dollar value, so the values below are the team's estimates for Aug 24 to Dec 2, 2026, from public list prices; they are not invoices.

| Item                                             | Source                                                                           | Use                              | Estimated value to date | Basis of the estimate                                                                                                   |
| ------------------------------------------------ | -------------------------------------------------------------------------------- | -------------------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| GitHub Copilot code review and its model         | GitHub, under GE's organization plan (CON-04)                                    | C1 review passes                 | $152                    | Copilot Business list price, $19 per user per month, for 2 members over 4 months (Sep to Dec)                           |
| Non-production AWS account                       | GE, provided through the Advisor (Requirements A-02)                             | C3 and Terraform stacks, testing | $20                     | One small Fargate task, API Gateway, and on-demand DynamoDB during feasibility (T2), at AWS on-demand list prices        |
| Sandbox repository and knowledge base repository | GE, provided through the Advisor (A-01, A-02)                                    | C1 and C2 testing                | $0                      | Included in GE's existing GitHub organization plan; no added seats or storage                                           |
| Recipe data for validation                       | GE, provided through the Advisor; the public repository holds only synthetic recipes | C3 and C4 validation             | $0                      | Existing internal data, with no market price; access only                                                               |
| Advisor time                                     | Akshansh Gupta, GE Appliances                                                    | Daily scrum, reviews             | $2,625                  | 35 hours (30 minutes, 5 times a week, for 14 weeks) at an assumed $75 per hour                                          |
| Pilot engineer time                              | GE Appliances                                                                    | Pilot sessions (T11, T12)        | $0                      | No pilot session has been held yet; pilot sessions start in spring 2027                                                 |
| **Total**                                        |                                                                                  |                                  | **$2,797**              | Estimate                                                                                                                |

Expected recurring costs (Copilot usage, Fargate, DynamoDB per-request billing) are small and are billed to the donor accounts. Measuring them is covered by TC-028.

---

## 10. Appendix

### A. References

- [Requirements glossary](Requirements_Document.md#4-glossary) for every defined term
- [Plan.md](Planning/Plan.md) planning assumptions, effort matrix, and risk register
- [NOTICE](NOTICE) for third-party components and licenses (Spring Boot, picocli, AWS SDK for Java v2, Jackson, JUnit 5, Terraform)
- Course deliverable sequence A1 to A15 as listed in [Plan.md section 2](Planning/Plan.md)

### B. Repository links

| Area                    | Files                                                                                                                                                                                                                                                                                                                                                     |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Team                    | [Project-Description.md](Project-Description.md), [Team contract (PDF)](Team_Contract_GE_Appliances_AI_Agents%282%29-1.pdf), [Dan's biography](dan-professional-biography.md), [Max's biography](maxBio.md)                                                                                                                                               |
| Requirements and design | [User_Stories.md](User_Stories.md), [Requirements_Document.md](Requirements_Document.md), [Technical_Specification.md](Technical_Specification.md), [D0](Design_Diagrams/D0_High_Level_Design.md), [D1](Design_Diagrams/D1_Detailed_Design.md), [D2](Design_Diagrams/D2_Detailed_Design.md), [Peer_Review_Notes.md](Design_Diagrams/Peer_Review_Notes.md) |
| Verification            | [Test_Plan.md](Test_Plan.md)                                                                                                                                                                                                                                                                                                                              |
| Planning                | [Tasklist.md](Tasklist.md), [Plan.md](Planning/Plan.md)                                                                                                                                                                                                                                                                                                   |
| Essays and ethics       | [Constraints_Essay.md](Constraints_Essay.md), [Ethics_Statement.md](Ethics_Statement.md), [NOTICE](NOTICE)                                                                                                                                                                                                                                                |
| Presentation            | [Deck (PPTX)](Presentation/GE_Appliances_Presentation_Final.pptx), [Deck (PDF)](Presentation/GE_Appliances_Presentation_Final.pdf), [Run_Sheet.md](Presentation/Run_Sheet.md), [Advisor_Feedback.md](Presentation/Advisor_Feedback.md)                                                                                                                    |
| Notebooks               | [Dan's notebook](notebooks/nassirharand_notebook.md), [Maxwell's notebook](notebooks/blevins_notebook.md), [template](design-notebook/template.md)                                                                                                                                                                                                        |

Remote: `https://github.com/Dan-Nassirharand/capstone` (pull requests #1 to #11 hold the review history of each deliverable).

### C. Meeting notes

We met the advisor in a 30-minute daily scrum, 5 times a week, and worked together on every deliverable. Per-meeting minutes were not kept, because the project involves proprietary company work. The notes below are **reconstructed on 2026-12-03** from the dated commits, pull requests, version logs, and both notebooks; they record the decision-making meetings of each week, not every scrum.

| Date (2026) | Meeting and attendees                                          | Topics                                                                     | Decisions and outcomes                                                                                                                                      | Record                                                                                                         |
| ----------- | -------------------------------------------------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| Aug 24      | Dan with the faculty advisor candidate                         | Project ideation                                                           | Keep every deliverable as markdown, one branch and pull request per assignment                                                                              | Week 1 notes (commit `eba33cd`), PR #1, #2                                                                     |
| Sep 8       | Dan, Maxwell                                                   | Team formation and topic                                                   | Form the team; AI agents to boost developer productivity at GE Appliances, a backend and cloud project                                                      | [Project-Description.md](Project-Description.md)                                                               |
| Sep 16      | Dan, Maxwell, Akshansh Gupta (advisor)                         | Team contract, constraints essay                                           | Advisor approved the contract; constraints framed as security, professional, social, with security weighted highest                                        | PR #3, #4; [Constraints_Essay.md](Constraints_Essay.md)                                                        |
| Sep 23      | Dan, Maxwell                                                   | Stakeholders and user stories                                              | Engineer primary, SmartHQ consumer secondary, call center operator hidden; only US-01 gets requirements                                                     | [User_Stories.md](User_Stories.md)                                                                             |
| Sep 28      | Dan, Maxwell, advisor (daily scrum)                            | Use cases, acceptance criteria, D0                                         | The five D0 decisions: confirmed deletion, fixed-rule scoring, article cap, two agents, re-review on each push                                              | PR #5, #6; [D0](Design_Diagrams/D0_High_Level_Design.md)                                                       |
| Oct 6       | Dan, Maxwell                                                   | D1 technology choices                                                      | DynamoDB, Java and Spring Boot with picocli, ECS Fargate behind API Gateway with IAM; C1 and C2 as GitHub configuration                                     | [D1](Design_Diagrams/D1_Detailed_Design.md) part 6                                                             |
| Oct 14      | Dan, Maxwell, Teams 15 and 46                                  | Peer design review of D0 to D2                                             | Items PR-1 to PR-4 accepted; plain-language overview added; concurrent passes covered by EC-02                                                              | [Peer_Review_Notes.md](Design_Diagrams/Peer_Review_Notes.md)                                                   |
| Oct 20      | Dan, Maxwell                                                   | Task list and work split                                                   | Split by component (Dan: C1, C2, G2 to G4, CLI; Maxwell: C3, C4, G1, Terraform); each reviews the other's tasks                                             | [Tasklist.md](Tasklist.md), [Plan.md](Planning/Plan.md)                                                        |
| Oct 27      | Dan, Maxwell, advisor (daily scrum)                            | Plan, requirements, specification                                          | MoSCoW re-prioritization (9 of 24 Must); active-run lock and per-recipe deletion claim added                                                                | PR #7, #8; specification v1.2 to v1.4 version log                                                              |
| Nov 3       | Dan, Maxwell                                                   | Test plan and PR #9 review                                                 | Three cases per Must requirement; Copilot trials are never re-run until they pass; C2 logs selected articles                                                | PR #9; [Test_Plan.md](Test_Plan.md) v1.0, v1.1                                                                 |
| Nov 10      | Dan, Maxwell                                                   | Ethics statement and security review                                       | API throttle 5 per second, burst 10; 30-day logs; 1-hour sessions; no personal data in `--reason`                                                           | PR #10; [Ethics_Statement.md](Ethics_Statement.md); specification v1.6, v1.7                                   |
| Nov 16      | Dan, Maxwell; deck shown to the advisor in the daily scrum     | Presentation rehearsal and advisor review of the deck                      | Rehearsal ran 5:30 against a 5:00 plan; advisor requested no changes; alternate slides, synthetic data only                                                 | [Run_Sheet.md](Presentation/Run_Sheet.md), [Advisor_Feedback.md](Presentation/Advisor_Feedback.md), PR #11     |
| Nov 24      | Dan, Maxwell                                                   | T3 and T4 progress before Thanksgiving                                     | No decision recorded; completion of T3 and T4 not recorded (see 4.5)                                                                                        | [Plan.md](Planning/Plan.md)                                                                                    |
| Dec 1 to 3  | Dan, Maxwell                                                   | Final report assembly and PR #12 review                                    | Reconcile D0 to D2 with specification v1.8 first; open items listed, not claimed done; review fixes to D2 F2 and the NFR-05 row                             | PR #12                                                                                                         |

### D. Evidence of 45 hours of effort per member

Each member's weekly entries are in their notebook: [Dan](notebooks/nassirharand_notebook.md) and [Maxwell](notebooks/blevins_notebook.md). The notebooks were written after the fact, and detailed time logs could not be kept because of the proprietary nature of the project; hours are reconstructed estimates and are labeled as such.

**We worked together every week on every deliverable in this repository, so one member's commits understate the other's effort.** One of us usually made the commit, and the other reviewed, drafted, or pair-worked. Commit counts below are therefore a lower bound for each member, not a measure of share.

| Week      | Dates (2026)               | Deliverable evidence in the repository                                       | Dan commits  | Maxwell commits | Dan hours (est.) | Maxwell hours |
| --------- | -------------------------- | ---------------------------------------------------------------------------- | ------------ | --------------- | ---------------- | ------------- |
| 1         | Aug 31 (notes from Aug 24) | A1 biography, Week 1 notes (PR #1, #2)                                       | 10           | 0               | 4                | 3             |
| 2         | Sep 7                      | A2 team and project description                                              | 3            | 3               | 3                | 4             |
| 3         | Sep 14                     | A3 constraints essay, team contract (PR #3, #4)                              | 1            | 1               | 4                | 3             |
| 4         | Sep 21                     | User stories draft                                                           | 2            | 0               | 5                | 4             |
| 5         | Sep 28                     | A4 use cases and acceptance criteria, D0 (PR #5, #6)                         | 2            | 2               | 7                | 7             |
| 6         | Oct 5                      | D1                                                                           | 1            | 1               | 6                | 5             |
| 7         | Oct 12                     | D2, peer review notes                                                        | 1            | 1               | 6                | 6             |
| 8         | Oct 19                     | No commits; review of D2 and planning of the task list                       | 0            | 0               | 3                | 3             |
| 9         | Oct 26                     | A8 plan, A9 requirements and specification (PR #7, #8)                       | 4            | 7               | 9                | 10            |
| 10        | Nov 2                      | A10 test plan, PR #9 review fixes                                            | 3            | 0               | 8                | 7             |
| 11        | Nov 9                      | A11 ethics statement, specification v1.6 and v1.7, task owner notes (PR #10) | 1            | 1               | 7                | 6             |
| 12        | Nov 16                     | A12 and A13 deck, run sheet, rehearsal (PR #11)                              | 0            | 2               | 6                | 7             |
| 13        | Nov 23                     | T3 and T4 early components (Thanksgiving Nov 26 to 29)                       | 0            | 0               | 3                | 4             |
| 14        | Nov 30                     | A14 design report, reconciliation of D0 to D2, notebooks                     | final commit | final commit    | 6                | 8             |
| **Total** |                            |                                                                              |              |                 | **77**           | **77**        |

Dan's estimated total is 77 hours and Maxwell's is 77, both above the 45-hour requirement. All hours are reconstructed estimates, and each member has reviewed and confirmed their own hours in their notebook. Cross-checks: the dates in the table match the commit dates (`git log`), the pull request merge dates (#1 to #11), the Plan milestone dates, and the version logs in the specification and test plan.

### E. Document versions at the `cs5001-final` tag

| Document                   | Version                                      |
| -------------------------- | -------------------------------------------- |
| README (this report)       | 2026-12-03                                   |
| Requirements_Document.md   | 1.4 (2026-10-29)                             |
| Technical_Specification.md | 1.8 (2026-12-02)                             |
| Test_Plan.md               | 1.1 (2026-11-11)                             |
| D0, D1, D2                 | reconciled 2026-12-02; D2 review fixes 2026-12-03 |
| Plan.md, Tasklist.md       | 2026-10-28 plan, statuses updated 2026-12-02 |

### F. Winter-break setup and handoff notes

No task is scheduled from Dec 13 to Jan 10 (Plan R6). Build tasks T5 and T6 start Jan 11 after an environment check.

**Reading order for a new reader:** [section 2](#2-project-description), then [D0](Design_Diagrams/D0_High_Level_Design.md), then the [traceability matrix](#35-traceability-matrix), then [Technical_Specification.md](Technical_Specification.md) (it governs), then [Test_Plan.md](Test_Plan.md).

**Environment check on Jan 11 (before any build work):**

1. Maxwell: `terraform apply` of the C3 stack in the non-production AWS account succeeds.
2. Dan: a Copilot review runs on a sandbox pull request and returns comments.
3. Both: the sandbox repository, the knowledge base repository, and recipe data are reachable (Requirements A-01, A-02).

If any check fails, R6 applies and the plan is refreshed at M17 (Jan 12).

**First actions in January:** commit the T1 report and the T2 apply output; record the status of T3 and T4; name five eligible pilot engineers and one backup by M18 (Jan 27); build the deletion claim protocol (spec 3.8) first in T8.

**Owners:** Dan, C1, C2, G2, G3, G4, the command-line client, the test plan, and T11. Maxwell, C3 service, C4, G1, the Terraform stacks, and T10 and T12. Each reviews the other's tasks before they close (CON-02).
