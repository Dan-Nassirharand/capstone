# D2 Detailed Design

**Team:** GE Appliances, a Haier Company
**Team members:** Dan Nassirharand, Maxwell Blevins

**Status:** reconciled 2026-12-02 with [Technical_Specification.md](../Technical_Specification.md) v1.8 (which governs) and [Requirements_Document.md](../Requirements_Document.md) v1.4. Requirement IDs are REQ-nn and NFR-nn (the original FR-nn IDs were renamed in Requirements v1.0, same numbers). Figures F1, F2, and F5, the glue table, edge cases EC-12 and EC-13, and the traceability table (part 4) are updated for the specification changes of v1.2 to v1.7. Peer review items are closed in parts 5 and 6. Review fixes on 2026-12-03 (PR #12): the uncertain-delete guard in F2, the 2.1 interface summary, and the NFR-05 and REQ-09 rows of part 4.

---

## 1. Header, Conventions, and D2 Overview

**Project title:** GE Appliances, a Haier Company: Agentic Upgrades

**Goal statement:** Use AI agents to boost developer productivity, enabling the organization to deliver user features of higher quality and quantity.

**Figure conventions** (every figure carries the title and goal in its heading):

| Figure | Type                | Boxes mean                                      | Lines mean                                                                              |
| ------ | ------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------- |
| F1     | State diagram       | A state of a C3 audit run.                      | A transition, labeled `event [condition]`. Transitions to `HALTED` are the error paths. |
| F2     | Flowchart           | A step (rectangle) or a decision (diamond).     | Order of steps. Red-labeled exits are error paths and name the returned error code.     |
| F3     | Entity-relationship | An entity with `type name` attributes.          | A relationship; `\|\|` exactly one, `o{` zero or many, `\|{` one or many (crow's foot). |
| F4     | Flowchart           | A step or a decision in the C1 review pass.     | Order of steps. Exits labeled `fallback` are error paths.                               |
| F5     | Flowchart           | Solid: we build or configure. Dashed: external. | Cross-cutting use of a glue component, labeled with its ID (G1 to G4).                  |

**Overview for a reviewer with no context.** The system is two AI agents for a cloud engineering team, built for one goal: boost developer productivity. They solve two different problems. **Problem 1, slow pull request review:** C1 and C2 add knowledge-base-backed comments to pull requests on GitHub, so engineers get a cited review within 5 minutes instead of waiting for a teammate. **Problem 2, low-quality recipe data:** C3 and C4 audit a recipe database, flag low-quality recipes, and delete only the ones an engineer confirms, so nobody cleans the data by hand. They are one project because both remove repetitive work from the same engineers, share the same glue (authentication, logging, configuration, notifications), and are validated with the same pilot engineers. Background terms (knowledge base, audit run, flagged recipe, and so on) are defined in the [Requirements glossary](../Requirements_Document.md#4-glossary). D0 gave the block diagram, interfaces, and decision log. D1 gave the C3 data model, the scoring and review algorithms, the C3 API, and technology choices. D2 finishes what D1 left open: the C3 run lifecycle, the command-line client, the scorer's ruleset, the C1 review pass, and the glue. It also adds edge cases, a traceability table, a design rationale, and the peer review notes.

**Known gaps and open questions**

| ID  | Gap or question                                                                                     | Plan                                                                                                                                                                                               |
| --- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Q1  | Whether the Copilot reviewer reliably calls C2 and finishes within 5 minutes is unmeasured.         | Task T1 (Requirements OQ-01). The Nov 16 deck reports the review-time study as done, but the T1 report is not yet in the repository; it is listed as an open item in the README readiness section. |
| Q2  | There is no way to remove a keep exception once added (UC-02 A2 only adds one).                     | Out of scope; no requirement behind it.                                                                                                                                                            |
| Q3  | C3 has no push notification; a halted run is seen on the next status call.                          | Accepted (rationale R9); revisit if the engineers ask.                                                                                                                                             |
| Q4  | Recipes added to the database after the cursor has passed are scored on the next run, not this one. | Accepted; the audit is a point-in-time sweep.                                                                                                                                                      |
| Q5  | Where C1's "ignored event" log entries live depends on how GitHub starts C1.                        | Decide when the C1 trigger is built.                                                                                                                                                               |
| Q6  | D1's status response omitted the halt reason and resume point that UC-02 E1 requires.               | Closed in part 2 (additive change).                                                                                                                                                                |
| Q7  | Peer review has not been held; parts 3 to 5 may change after it.                                    | Closed: the review was held 2026-10-14; see part 6 and Peer_Review_Notes.md.                                                                                                                       |
| Q8  | All thresholds, caps, limits, and defaults are examples and subject to change.                      | Held in configuration (G3), not code.                                                                                                                                                              |

---

## 2. Finished Components, the D2 Diagrams

### 2.1 C3 Recipe Audit Agent: run lifecycle

**Data model.** The D1 data model (D1 part 2) is unchanged, with one added attribute: `AUDIT_RUN.halt_reason` (string, empty unless `HALTED`): `BATCH_TIMEOUT`, `DB_ERROR`, `STORE_ERROR`, `ACCESS_DENIED`, `CONFIG`, or `RESTART`.

**Behavior: state machine.**

```mermaid
---
title: "Agentic Upgrades (Goal: boost developer productivity with AI agents) - D2 F1: C3 audit run lifecycle"
---
stateDiagram-v2
  [*] --> RUNNING : start [no active run, valid threshold]
  RUNNING --> RUNNING : batch scored, checkpoint written
  RUNNING --> AWAITING_CONFIRMATION : cursor empty (set by the final checkpoint)
  RUNNING --> HALTED : batch timeout or DB error [halt_reason set]
  RUNNING --> HALTED : checkpoint or flag write fails
  RUNNING --> HALTED : access denied or ruleset invalid
  RUNNING --> HALTED : C3 restarts [halt_reason RESTART]
  HALTED --> RUNNING : resume [from last_cursor, worker_epoch raised, uncommitted flag rows removed]
  AWAITING_CONFIRMATION --> AWAITING_CONFIRMATION : deletions or exceptions processed [open_count above 0]
  AWAITING_CONFIRMATION --> COMPLETE : open_count is 0 [lock released]
  COMPLETE --> [*]
```

**Behavior: confirmation step list.** Deletion is the destructive path and is shown with its error exits. This is the summary of [Technical Specification 3.8](../Technical_Specification.md#38-deletion-claims), which holds every rule and failure path. A request has a 20-second budget and starts an ID only if at least 5 seconds remain; IDs not started are reported as `NOT_ATTEMPTED`.

```mermaid
---
title: "Agentic Upgrades (Goal: boost developer productivity with AI agents) - D2 F2: C3 confirm deletion, with error paths"
---
flowchart TD
  A["POST deletions"] --> B{"Run AWAITING_CONFIRMATION?"}
  B -- "no: 409 RUN_NOT_AWAITING_CONFIRMATION" --> X1["Reject, nothing changed"]
  B -- yes --> C{"Every ID flagged in this run and not excepted?"}
  C -- "no: 422 RECIPE_NOT_DELETABLE" --> X1
  C -- yes --> D["Next ID (time left?): re-check exceptions, read and re-score"]
  D -- "budget ending: NOT_ATTEMPTED" --> I
  D --> E{"Recipe present and still below threshold?"}
  E -- "no: mark RESOLVED, skip" --> D
  E -- yes --> F["Claim: row DELETING and removal log row, one transaction"]
  F -- "held by another request: CLAIMED_ELSEWHERE, skip" --> D
  F -- "rejected or outcome unknown: stop, LOG_WRITE_FAILED or OUTCOME_UNKNOWN" --> X2["503 if nothing deleted, else 200 partial"]
  F -- ok --> G["Delete recipe, conditional on the scored steps and ingredients"]
  G -- "recipe changed, no earlier uncertain attempt: release claim, skip" --> D
  G -- "recipe absent, no earlier uncertain attempt: release claim, RECIPE_ABSENT" --> D
  G -- "definitive failure, no earlier uncertain attempt: release claim, DELETE_FAILED" --> D
  G -- "outcome unknown, or changed or failed after an uncertain attempt: keep claim and log row, OUTCOME_UNKNOWN, go on to next ID" --> D
  G -- "ok, or absent after an uncertain attempt" --> H["Mark DELETED"]
  H --> D
  D -- "no IDs left" --> I["200 deleted_ids and not_deleted"]
```

**Interface.** This is a partial summary of the changes to the D1 endpoints (D1 part 5), which already carry the 200-distinct-ID limit after de-duplication and the per-ID `not_deleted` reasons. The full contract is [Technical Specification 3.2](../Technical_Specification.md).

| Change                                 | Detail                                                                                                                                                                                       |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /v1/audit-runs/{run_id}` response | Adds `halt_reason`: string or null, and `resume_point`: string or null (the checkpoint cursor, shown only when `HALTED`).                                                                    |
| `GET /v1/audit-runs/{run_id}` errors   | Adds 503 `STORE_UNAVAILABLE`.                                                                                                                                                                |
| `POST .../deletions` partial failure   | A failed or unresolved claim and log write stops the loop. An unknown delete outcome does not: that ID keeps its claim and log row and is reported as `OUTCOME_UNKNOWN`, and each later ID still needs its own claim and conditional delete (spec 3.8). 200 with `deleted_ids` and a `not_deleted` list (each ID with a reason); 503 `LOG_WRITE_FAILED` or `OUTCOME_UNKNOWN` only if none were deleted. |
| All endpoints, errors                  | Adds 403 `FORBIDDEN` when the request carries no verified caller identity; nothing is changed (spec 3.6). |

### 2.2 C3 command-line client

**Data model:** no persistent data. The service URL comes from configuration (G3) and credentials from the standard AWS credential chain (G1).

**Behavior: step list.** Every command validates arguments, signs and sends one request, and prints the result.

| Command                                      | Steps                                                                                                                                                                                                         |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `audit start [--threshold N]`                | Validate the threshold; call start; print `run_id`.                                                                                                                                                           |
| `audit status RUN_ID`                        | Call status; follow page tokens until the list ends; print counts, flagged recipes with defects, and, if halted, the reason and resume point.                                                                 |
| `audit resume RUN_ID`                        | Call resume; print the new status.                                                                                                                                                                            |
| `audit except RUN_ID --ids ... --reason ...` | Split IDs into groups of at most 200; call exceptions per group; print excepted IDs.                                                                                                                          |
| `audit delete RUN_ID --ids ...`              | Print the count and ask the engineer to type `yes`; on anything else abort with no call. Split into groups of 200; call deletions per group; print the count deleted and each ID not deleted with its reason. |

**Interface (revises D0 I6).** One command group `audit` with the verbs above. Page tokens and request groups are hidden from the engineer.

| Exit code | Meaning                                                                            |
| --------- | ---------------------------------------------------------------------------------- |
| 0         | Success.                                                                           |
| 2         | Invalid arguments; nothing sent.                                                   |
| 3         | Rejected by C3 (4xx); the error code and message are printed.                      |
| 4         | Service or authentication failure (403, 5xx, no response); no changes are assumed. |

### 2.3 C4 Recipe Quality Scorer

**Data model.** The scorer's only data is the version-controlled ruleset file, with no stored records.

```mermaid
---
title: "Agentic Upgrades (Goal: boost developer productivity with AI agents) - D2 F3: C4 ruleset file model"
---
erDiagram
  RULESET ||--|{ RULE : "contains"

  RULESET {
    string version PK
    int default_threshold "0 to 100"
  }

  RULE {
    string rule_id PK
    string field "steps or ingredients"
    string check "named check, in code"
    int penalty "points subtracted"
  }
```

**Behavior: step list.** (1) Load and validate the ruleset at startup. (2) For a recipe, select the ruleset matching `ruleset_version`. (3) Run each rule's check against its field and collect a defect for each failure. (4) Score is 100 minus the sum of penalties, clamped to 0 to 100. (5) A missing or wrong-typed field yields score 0 with defect `UNPARSEABLE`.

**Interface (revises D0 I8).** `score(recipeId, steps, ingredients, ruleset_version)` returns {`score`, `defects`: {`rule_id`, `field`, `reason`}[]}. Error: `UNKNOWN_RULESET` if the version is not loaded; C3 halts the run with `halt_reason` `CONFIG`.

### 2.4 C1 PR Review Agent

**Data model:** no persistent data (D1 part 2). Review state lives on the pull request.

**Behavior: review pass.**

```mermaid
---
title: "Agentic Upgrades (Goal: boost developer productivity with AI agents) - D2 F4: C1 review pass, with fallbacks"
---
flowchart TD
  A["PR event"] --> B{"opened or synchronize?"}
  B -- "no: ignore and log" --> Z["End"]
  B -- yes --> C["Ask C2 for articles"]
  C -- "fallback: KB unavailable" --> L["Add manual review label, notify author"]
  C -- ok --> D["Model reviews diff with articles"]
  D -- "fallback: timeout, retry once, fails again" --> L
  D -- ok --> E{"Newer head_sha exists?"}
  E -- "yes: discard this pass" --> Z
  E -- no --> F["Post comments and verdict"]
  F -- "fallback: post fails, retry fails" --> L
  F -- ok --> Z
  L --> Z
```

**Interface:** I1, I2, and I5 are unchanged from D1 part 5.

### 2.5 C2 Knowledge Base Index

**Data model:** no persistent data (D1 part 2).

**Behavior: step list.** (1) Take the changed file list. (2) Select candidate articles by path or tag, keyword, and similarity. (3) Merge, remove duplicates, and keep the most relevant up to a configured cap. (4) Return `id` and `text` per article. An empty list is a valid result.

**Interface:** `select_articles(changed_files)` as in D1 part 5. Errors: `KB_UNAVAILABLE`, handled by C1 (F4).

**Limit (peer review PR-2).** Articles cover documented conventions only. Architecture that is not in the knowledge base cannot be reviewed against an article; such a pull request gets uncited findings marked Low or Medium, or the manual review label, and a wider review is out of scope (Requirements W-06).

### 2.6 Glue components

```mermaid
---
title: "Agentic Upgrades (Goal: boost developer productivity with AI agents) - D2 F5: cross-cutting glue"
---
flowchart LR
  CLI("C3 command-line client"):::built
  C3("C3 service"):::built
  C1("C1 and C2 (GitHub configuration)"):::built
  IAM["AWS IAM, API Gateway"]:::external
  GH["GitHub"]:::external
  CW["Log service"]:::external
  CFG["Version-controlled configuration files"]:::built

  CLI -->|"G1 signed request"| IAM
  IAM -->|"G1 authorized request"| C3
  C3 -->|"G2 HALTED status"| CLI
  C1 -->|"G2 label and comment"| GH
  CFG -->|"G3 load at start"| C3
  CFG -->|"G3 instructions"| C1
  C3 -->|"G4 log entry"| CW
  C1 -->|"G4 log entry, where available"| GH

  classDef built fill:#e8f1ff,stroke:#1f4fa3,stroke-width:2px,color:#000;
  classDef external fill:#fff,stroke:#666,stroke-width:2px,stroke-dasharray:6 4,color:#000;
```

| Glue              | Data model                                                                                                                                                                                                                                                                                                                | Behavior                                                                                                                                                                                                                                                                           | Interface and errors                                                                                                                                                                                        |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| G1 Authentication | No persistent data. Credentials come from the standard AWS credential chain.                                                                                                                                                                                                                                              | (1) CLI signs each request. (2) API Gateway verifies it and checks the caller's IAM permission. (3) C3 runs under its own task role limited to the recipe and audit tables. (4) C1 and C2 use GitHub-managed permissions: read code and knowledge base, write comments and labels. | 403 `FORBIDDEN` from the gateway; the request never reaches C3. A DynamoDB access-denied error halts the run (`ACCESS_DENIED`).                                                                             |
| G2 Notifications  | No persistent data. State lives on the pull request (C1) and in `AUDIT_RUN` (C3).                                                                                                                                                                                                                                         | C1: apply the manual review label and post a comment mentioning the author within 10 minutes. C3: set `HALTED` with `halt_reason`; the CLI shows it on the next status call.                                                                                                       | Label text "knowledge base unavailable - manual review required". Status fields `halt_reason` and `resume_point`. Failure to post: retry, then log.                                                         |
| G3 Configuration  | Files in the repository: the ruleset (F3), service settings (threshold default, batch size, timeout, article cap, service URL), and C1 custom instructions.                                                                                                                                                               | Loaded and validated at start. Invalid configuration stops the start; the previous healthy deployment keeps running. A ruleset is pinned to a run at start.                                                                                                                        | `CONFIG_INVALID` at startup names the key. No runtime interface.                                                                                                                                            |
| G4 Logging        | A structured entry: `timestamp`, `component`, `level`, `event`, `correlation_id` (`run_id` or `pr_number`), `error_code`. Deletion events also carry `confirmed_by` and `recipe_id`; C2's `ARTICLES_SELECTED` event carries `article_ids` (Technical Specification 3.1). No recipe content, article text, or credentials. | Each component writes one entry per notable event and error. Distinct from `REMOVAL_LOG`, which is the business record and blocks deletion if it cannot be written.                                                                                                                | `log(event, level, correlation_id, error_code, confirmed_by, recipe_id, article_ids)`. The last three are null except on deletion and `ARTICLES_SELECTED` events. A logging failure never fails the caller. |

### 2.7 Revisions to D0 interfaces

| D0 interface        | Problem                                                                        | D2 revision                                                                                                                                                                                                                                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| I6 Engineer ↔ C3    | Grew to five endpoints with paging tokens and request limits visible to users. | One `audit` command group with five verbs; paging and grouping hidden by the CLI (2.2).                                                                                                                                                                                                                                                  |
| I7 C3 ↔ Recipe DB   | `batch_size` passed on every call.                                             | Inputs are `cursor` and `delete_ids`; batch size and timeout come from configuration (G3). Output adds `next_cursor`.                                                                                                                                                                                                                    |
| I8 C3 ↔ C4          | D1 passed unscored fields (`title`, `domains`, `cooktime`) to the scorer.      | Inputs are `recipeId`, `steps`, `ingredients`, `ruleset_version` only (2.3).                                                                                                                                                                                                                                                             |
| I9 C3 ↔ Audit Store | Proposed in D1, unspecified.                                                   | Operations: start run and acquire the active-run lock (one transaction), resume (raises `worker_epoch`), write checkpoint, write flags, load exceptions, claim a recipe with its removal log (one transaction), finish or release a claim, complete a run. Errors surface as `STORE_ERROR` (Technical Specification 3.1 and 3.5 to 3.8). |

---

## 3. Edge Cases and Error Handling

Behavior key: **Retry**, **Degrade**, **Fall back**, **Surface** (report an error, take no action). Error paths are shown in F1, F2, and F4.

| ID    | Component  | Category  | Edge case                                                                  | Design decision                                                                                                                                                    | Handler                      | Recoverable                                    |
| ----- | ---------- | --------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------- | ---------------------------------------------- |
| EC-01 | C1         | Boundary  | Very large diff or many changed files.                                     | Degrade: review up to a configured limit, note the rest was not reviewed; no approval.                                                                             | C1 review pass               | Yes; author splits the PR.                     |
| EC-02 | C1         | Timing    | A new push arrives while a pass is running.                                | Fall back: discard the older pass; review the latest `head_sha` only.                                                                                              | C1 review pass               | Yes; automatic.                                |
| EC-03 | C1         | Timing    | The pass exceeds 5 minutes.                                                | Degrade: post late, and log the overrun.                                                                                                                           | C1 review pass, G4           | Yes; comments still arrive.                    |
| EC-04 | C1         | Bad input | Unsupported event type, or a PR of only unreviewable files.                | Surface: ignore and log the event; for unreviewable files, label for manual review.                                                                                | C1 event filter              | Yes; manual review.                            |
| EC-05 | C1         | External  | Knowledge base, model, or GitHub post fails, or the model is rate limited. | Fall back: retry once (post: retry), then the manual review label and author notice.                                                                               | C1 fallback (F4)             | Yes; the next push re-runs.                    |
| EC-06 | C2         | Boundary  | No article matches, or matches exceed the cap.                             | Degrade: none gives uncited findings only (D1); too many keeps the most relevant to the cap.                                                                       | C2 article selection         | Yes; automatic.                                |
| EC-07 | C2         | Timing    | An article is edited while a pass runs.                                    | Degrade: use the content read at pass start; the next pass sees the change.                                                                                        | C2 article selection         | Yes; automatic.                                |
| EC-08 | C2         | Bad input | Empty file list, or an article missing its ID or text.                     | Degrade: return no articles for an empty list; skip and log a malformed article.                                                                                   | C2 article selection, G4     | Yes; fix the article.                          |
| EC-09 | C2         | External  | Knowledge base repository unreachable or partly fetched.                   | Fall back: return `KB_UNAVAILABLE`; no partial results are used.                                                                                                   | C1 fallback (F4)             | Yes; the next push re-runs.                    |
| EC-10 | C3         | Boundary  | Threshold 0 or 100, or out of range; zero recipes; 100 times the volume.   | Surface out-of-range; 0 flags nothing; large runs use paged status.                                                                                                | C3 request validation        | Yes; correct the input.                        |
| EC-11 | C3         | Boundary  | More than 200 IDs to delete or except.                                     | Degrade: the CLI sends groups of 200; the API rejects larger requests.                                                                                             | CLI, C3 request validation   | Yes; automatic.                                |
| EC-12 | C3         | Timing    | Two start requests at once.                                                | Surface: one succeeds; the other is rejected with 409 `RUN_IN_PROGRESS`. Both writes (lock item and run item) are one transaction on a shared lock key (spec 3.5). | C3 active-run lock           | Yes; wait for the run.                         |
| EC-13 | C3         | Timing    | C3 restarts while a run is `RUNNING`.                                      | Fall back: startup sets it `HALTED` (`RESTART`); the engineer resumes. Worker fencing rejects any late write from the old worker (spec 3.5).                       | C3 startup recovery          | Yes; resume.                                   |
| EC-14 | C3         | Timing    | Recipe edited or an exception added between flagging and deletion.         | Fall back: re-check the exception list and re-score before each delete; skip if no longer eligible.                                                                | C3 deletion step (F2)        | Yes; skipped IDs can be re-flagged.            |
| EC-15 | C3         | Bad input | Unknown run or recipe ID, duplicates, or malformed request.                | Surface: reject the request; duplicates are removed; nothing is deleted on error.                                                                                  | C3 request validation        | Yes; correct the input.                        |
| EC-16 | C3         | Bad input | Engineer declines the CLI confirmation, or uses a wrong `RUN_ID`.          | Surface: the CLI aborts with no call; a wrong ID is rejected.                                                                                                      | CLI                          | Yes; re-run the command.                       |
| EC-17 | C3         | External  | Recipe database batch times out, is throttled, or fails.                   | Fall back: `HALTED` with the resume point; no further deletions (D1, AC-02.2).                                                                                     | C3 audit loop (F1)           | Yes; resume.                                   |
| EC-18 | C3         | External  | Audit store unavailable.                                                   | Fall back: halt a running audit (`STORE_ERROR`); refuse deletion.                                                                                                  | C3 audit loop, deletion step | Yes; resume or retry.                          |
| EC-19 | C3         | External  | CLI cannot reach C3 (gateway error, no response).                          | Retry: status calls twice with backoff; never auto-retry changes; exit 4 and the engineer re-runs.                                                                 | CLI error mapper             | Yes; calls are safe to repeat (D1).            |
| EC-20 | C4         | Boundary  | Penalties push the score below 0 or above 100, or equal the threshold.     | Degrade: clamp to 0 to 100; only strictly below the threshold is flagged (D1).                                                                                     | C4 scoring                   | Yes; automatic.                                |
| EC-21 | C4         | Timing    | The ruleset file changes during a run.                                     | Degrade: the version is pinned to the run; changes apply to the next run.                                                                                          | C4, G3                       | Yes; automatic.                                |
| EC-22 | C4         | Bad input | Missing or wrong-typed `steps` or `ingredients`.                           | Degrade: score 0 with `UNPARSEABLE`; the run continues (D1).                                                                                                       | C4 scoring                   | Yes; engineer reviews the flag.                |
| EC-23 | C4         | External  | Ruleset file missing or invalid; unknown version requested.                | Surface: no silent defaults; the run does not start, or halts with `CONFIG`.                                                                                       | C4 ruleset loader            | Yes; fix the file and redeploy.                |
| EC-24 | G1 Auth    | Boundary  | Credentials expire between signing and arrival.                            | Retry: the CLI re-signs with fresh credentials once, then exit 4.                                                                                                  | CLI error mapper             | Yes; refresh credentials.                      |
| EC-25 | G1 Auth    | Timing    | An engineer's credentials expire during a long run.                        | Degrade: the run uses C3's task role, so it continues; only new calls need credentials.                                                                            | C3 task role                 | Yes; no action.                                |
| EC-26 | G1 Auth    | Bad input | Unsigned, invalid, or unauthorized caller.                                 | Surface: 403 at the gateway; logged; never reaches C3.                                                                                                             | API Gateway                  | Yes; after access is granted.                  |
| EC-27 | G1 Auth    | External  | IAM or gateway outage; task role lacks a permission.                       | Surface: exit 4; a mid-run access error halts the run (`ACCESS_DENIED`); no retry on denial.                                                                       | CLI error mapper, audit loop | Yes; fix permission, then resume.              |
| EC-28 | G2 Notify  | Boundary  | The same PR falls back on many pushes.                                     | Degrade: apply the label once and one comment per `head_sha`.                                                                                                      | C1 fallback                  | Yes; automatic.                                |
| EC-29 | G2 Notify  | Timing    | A notice would pass 10 minutes, or a halted run is never checked.          | Degrade: the label or status stays the source of truth; log the fallback time.                                                                                     | C1 fallback, G4              | Yes; the state stays visible.                  |
| EC-30 | G2 Notify  | Bad input | Author cannot be mentioned (bot or removed account).                       | Fall back: label still applied; comment mentions a configured fallback team.                                                                                       | C1 fallback, G3              | Yes; automatic.                                |
| EC-31 | G2 Notify  | External  | GitHub rejects the label or comment.                                       | Retry: up to three times with backoff, then log an error; no other channel.                                                                                        | C1 fallback, G4              | Partly; found through logs.                    |
| EC-32 | G3 Config  | Boundary  | A setting is out of its allowed range (batch size 0, negative timeout).    | Surface: startup validation rejects it.                                                                                                                            | G3 loader                    | Yes; fix the file.                             |
| EC-33 | G3 Config  | Timing    | Configuration changes while a run is in progress.                          | Degrade: loaded at start; changes apply on the next start or run.                                                                                                  | G3 loader                    | Yes; automatic.                                |
| EC-34 | G3 Config  | Bad input | Malformed file, unknown key, or missing required key.                      | Fall back: stop the new start with `CONFIG_INVALID`; the healthy deployment keeps running.                                                                         | G3 loader                    | Yes; fix the file.                             |
| EC-35 | G3 Config  | External  | The C1 instructions file is missing from the repository.                   | Surface: a repository check fails the change; otherwise C1 gives uncited findings only (D1).                                                                       | Repository check             | Yes; restore the file.                         |
| EC-36 | G4 Logging | Boundary  | A field would be too long or contain recipe text.                          | Degrade: log IDs only; truncate fields.                                                                                                                            | G4 writer                    | Yes; automatic.                                |
| EC-37 | G4 Logging | Timing    | Repeated failures produce a flood of identical entries.                    | Degrade: log the first, then a periodic count.                                                                                                                     | G4 writer                    | Yes; automatic.                                |
| EC-38 | G4 Logging | Bad input | Missing correlation ID, or a credential in a message.                      | Degrade: allowlist of fields; anything else is dropped.                                                                                                            | G4 writer                    | Yes; automatic.                                |
| EC-39 | G4 Logging | External  | The log service is unavailable.                                            | Degrade: never block the caller; write to local output and move on. `REMOVAL_LOG` is unaffected.                                                                   | G4 writer                    | Partly; entries during the outage may be lost. |

---

## 4. Requirements Traceability Table

Priority: Must, Should, Could, as in [Requirements v1.4](../Requirements_Document.md#7-moscow-summary) (MoSCoW). IDs are REQ-nn (functional, tracing to UC-01 and UC-02) and NFR-nn (tracing to the acceptance criteria, the Week 3 constraints essay, and D1). The full matrix with test cases is in the [README section 3](../README.md#3-user-stories-and-design-diagrams) and [Technical Specification part 6](../Technical_Specification.md#6-traceability-matrix).

| ID and requirement                                                                                         | Priority | Design elements                                                                      | How satisfied                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| REQ-01: Retrieve the knowledge base articles relevant to the changed files.                                | Must     | `select_articles` (D1 part 5, I2); C2 step list (2.5)                                | Path, keyword, and similarity selection, capped and ranked.                                                                                              |
| REQ-02: Post inline comments, each citing its article.                                                     | Must     | `comments.article_id` (I5); F4                                                       | Each knowledge-base finding carries an article ID; uncited findings are marked Low or Medium (D1).                                                       |
| REQ-03: Re-review on each push and approve when no violations remain.                                      | Should   | `event_type` "synchronize" (I1); F4; EC-02                                           | Each push starts a pass on the latest `head_sha`; `status` "approved" is set when clean.                                                                 |
| REQ-04: Informational comments can be dismissed with a one-line justification.                             | Could    | GitHub review comment resolution (I5)                                                | Uses GitHub's native resolve; nothing of ours to build. Gap: none beyond this.                                                                           |
| REQ-05: When the knowledge base is unavailable, label the PR and notify the author.                        | Should   | F4 fallback; G2 label text; EC-05, EC-09                                             | Fallback path applies the label and mentions the author.                                                                                                 |
| REQ-06: Record a pass/fail outcome with citations, and review cycle time.                                  | Could    | `status` and comments on the PR (I5)                                                 | Outcome lives on the PR. Cycle time is derived by the organization's existing measurement, not by C1 (explained gap).                                    |
| REQ-07: Engineer starts an audit that scores recipes in batches.                                           | Must     | `POST /v1/audit-runs`; `AUDIT_RUN`; `audit start` (2.2); F1                          | Start creates a run; the audit loop reads and scores batches.                                                                                            |
| REQ-08: Flag recipes below the threshold with the specific field.                                          | Must     | `FLAGGED_RECIPE.defects`; `score()` (2.3)                                            | Each defect carries `rule_id`, `field`, and `reason`.                                                                                                    |
| REQ-09: Show every flagged recipe with its title, score, defects, and decision, at most 200 per page, before any deletion. | Must     | `GET /v1/audit-runs/{run_id}` (`limit` 1 to 200); `audit status` (2.2)               | Paged status lists each flagged recipe with `title`, `score`, `defects`, and `decision`, committed rows only (spec 3.7). |
| REQ-10: Confirm deletion; report the count removed.                                                        | Must     | `POST .../deletions`; `deleted_count`; F2; `audit delete` (2.2)                      | Only confirmed IDs are deleted; the count is returned. A per-recipe claim and a conditional delete keep each deletion attributable and exact (spec 3.8). |
| REQ-11: Recipes marked as keep exceptions are excluded from later runs.                                    | Should   | `KEEP_EXCEPTION`; `POST .../exceptions`; EC-14                                       | Exception list is loaded at each run start and re-checked before each delete. Gap: no removal (Q2).                                                      |
| REQ-12: On a database timeout or failure, halt, checkpoint, and tell the engineer the resume point.        | Should   | `AUDIT_RUN.last_cursor`, `halt_reason`, `resume_point`; F1; `POST .../resume`; EC-17 | Halt keeps the cursor; status shows the resume point; resume continues from it.                                                                          |
| REQ-13: Keep a log of removed record IDs and the reason for each.                                          | Must     | `REMOVAL_LOG`; F2                                                                    | Written before each delete, in the same transaction as the claim; the delete is skipped if the write fails.                                              |
| NFR-01: Comments posted within 5 minutes of the triggering event (AC-01.1; first pass: PR creation).       | Must     | F4; EC-03; G4                                                                        | Pass is bounded and the overrun is logged. Gap: the Copilot pass time is unmeasured (Q1).                                                                |
| NFR-02: Author notified within 10 minutes of the triggering event when the knowledge base fails (AC-01.2). | Should   | G2; EC-29                                                                            | The fallback runs inside the pass; the time is logged. Gap: GitHub notification delivery is not ours to control.                                         |
| NFR-03: Database batch query times out at 30 seconds (AC-02.2).                                            | Should   | I7 timeout setting (G3); F1; EC-17                                                   | Timeout is a configured setting that triggers the halt path.                                                                                             |
| NFR-04: Security: least privilege, authenticated access, human confirmation before deletion.               | Must     | G1; API Gateway IAM; C3 task role; `audit delete` prompt; F2                         | Callers are authenticated; C3 holds only the permissions it needs; deletion needs a confirmation at the CLI and at the API.                              |
| NFR-05: Sandbox-only testing: 0 test runs against the production recipe database or a production repository. | Should   | Terraform stacks (D1 part 6, task T2); sandbox repository and non-production AWS account (Requirements A-02); test-runner account check (Test Plan part 5) | Isolation is designed: all C1 and C3 testing targets the sandbox repository and the non-production account, verified by TC-018 (and TC-027). Gap: the T2 `terraform apply` output is not yet committed, so deployment evidence is still missing. |
| NFR-06: Cost: limit token and subscription spend.                                                          | Could    | Article cap (G3); fixed-rule scoring (D0 decision 2); on-demand storage              | Only relevant articles reach the model; no model call per recipe. Gap: costs are not yet measured.                                                       |
| NFR-07: Scores are repeatable for the same recipe.                                                         | Should   | `AUDIT_RUN.ruleset_version`; `RULESET` (F3); EC-21                                   | The ruleset version is pinned per run and stored.                                                                                                        |
| NFR-08: Destructive actions are traceable.                                                                 | Should   | `REMOVAL_LOG`; G4 entries with `run_id`                                              | Every delete has a log row and correlated log entries, each naming the confirmer (`confirmed_by`) and the run.                                           |
| NFR-09: Still works at 100 times the recipe volume (D1 part 3).                                            | Could    | Cursor, checkpoint, paged status                                                     | Batches and pages keep memory and response size bounded. Gap: not load tested.                                                                           |
| NFR-10: First-time Engineer completes the audit task in 10 minutes using only built-in help.               | Should   | C3 command-line client; `audit` command group and `--help` (2.2)                     | The five verbs and their help text are the whole interface. Gap: the usability session (TC-023) is designed but not yet run.                             |
| NFR-11: After a restart or crash, a resumed run gives the same flagged set as an uninterrupted run.        | Should   | `AUDIT_RUN.last_cursor`, `checkpoint_seq`, `worker_epoch`; F1; EC-13                 | Restart sets `HALTED`; resume removes uncommitted flag rows and re-scores at most one batch (spec 3.5, 3.7).                                             |

**Reverse check.** Each design element and the requirement behind it:

| Design element                         | Requirement                    | Result                                       |
| -------------------------------------- | ------------------------------ | -------------------------------------------- |
| CLI confirmation prompt                | NFR-04                         | Justified.                                   |
| CLI request grouping and status paging | REQ-09, REQ-10                 | Justified; required by the 200-ID API limit. |
| `halt_reason`, `resume_point`          | REQ-12                         | Justified.                                   |
| `RULESET` and `RULE` entities          | NFR-07, REQ-08                 | Justified.                                   |
| G1 Authentication, G2 Notifications    | NFR-04, REQ-05, NFR-02         | Justified.                                   |
| G3 Configuration                       | NFR-03, NFR-06, NFR-07         | Justified.                                   |
| G4 Logging                             | NFR-01, NFR-08                 | Justified.                                   |
| C1 PR Review Agent                     | REQ-02, REQ-03, REQ-05         | Justified.                                   |
| C2 Knowledge Base Index                | REQ-01                         | Justified.                                   |
| C3 Recipe Audit Agent                  | REQ-07 to REQ-13, NFR-11       | Justified.                                   |
| C4 Recipe Quality Scorer               | REQ-08, NFR-07                 | Justified.                                   |
| C3 command-line client                 | REQ-09, REQ-10, NFR-04, NFR-10 | Justified.                                   |

No component or element lacks a requirement; no scope creep found. Requirements with a gap are explained in the table above.

---

## 5. Design Rationale

D0 decisions 1 to 5 are in the [D0 decision log](D0_High_Level_Design.md) and are not repeated. "Changed by review" records what the peer review (part 6) and the later specification reviews changed. The peer review changed no D0 or D1 decision; D0 and D1 were reconciled with the specification on 2026-12-02 (status lines in each).

| ID  | Origin           | Changed by review                                                                                                                                                                          |
| --- | ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| R1  | D1               | None                                                                                                                                                                                       |
| R2  | D1               | None                                                                                                                                                                                       |
| R3  | D1               | Revised in Technical Specification v1.3 and v1.4: transactions are now used for the active-run lock, flag writes, and deletion claims; the checkpoint and replay stay (spec 3.5, 3.7, 3.8) |
| R4  | D1               | None                                                                                                                                                                                       |
| R5  | D1               | None                                                                                                                                                                                       |
| R6  | D1               | None                                                                                                                                                                                       |
| R7  | D2               | Extended in Technical Specification v1.3: the removal-log row is written in the claim transaction and is never overwritten (spec 3.8)                                                      |
| R8  | D2               | None                                                                                                                                                                                       |
| R9  | D2               | None                                                                                                                                                                                       |
| R10 | Peer review PR-2 | Added                                                                                                                                                                                      |

**R1.** We chose DynamoDB over PostgreSQL because every access is a key lookup and the Recipe Database already uses it. We accepted the trade-off of vendor lock-in because the access pattern has no joins and the team has used it.

**R2.** We chose a long-running container over a function service because audit duration is unmeasured. We accepted the trade-off of paying for reserved capacity while running because it avoids splitting a run across invocations.

**R3.** We chose keyed, repeatable writes with a checkpoint over a single all-at-once result write because a crash must not corrupt results. We accepted the trade-off of re-scoring one batch after a crash because the result is identical, and (from specification v1.3) of removing the uncommitted batch's flag rows before the re-score so the list matches the count. Transactions are used only where two items must change together: the active-run lock, flag writes, and deletion claims.

**R4.** We chose to run C1 and C2 as GitHub configuration over a self-hosted service because there is nothing of ours to host or secure. We accepted the trade-off of less control over timing and logging because the review behavior stays native.

**R5.** We chose a command-line client over a web page because the only user works in a terminal. We accepted the trade-off of a plainer review screen because it avoids a front-end build and sign-in.

**R6.** We chose keep exceptions that apply to every run over per-run exceptions because an engineer's decision should persist. We accepted the trade-off of no removal path today (Q2) because no requirement asks for one.

**R7.** We chose to log removals in a separate record over relying on general logs because the audit record must outlive the recipe. We accepted the trade-off of a blocked delete when the record cannot be written because a missing record is worse than a retry.

**R8.** We chose to narrow I8 to the scored fields over passing the whole recipe because the scorer should not depend on fields it ignores. We accepted the trade-off of C3 holding the rest of the record because C3 already needs it for display.

**R9.** We chose status-based halt notices over a push channel (email or chat) because it adds no new dependency or credentials. We accepted the trade-off that the engineer must check status because audits are started and watched by the same person.

**R10.** We chose to limit C1 to conventions documented in the knowledge base over reviewing architecture that no article describes because every finding must cite an article (peer review PR-2). We accepted the trade-off that undocumented architecture gets uncited Low or Medium findings or the manual review label, because uncited confident comments would erode engineer trust.

---

## 6. Peer Design Review Notes

The full action-item table is in [Peer_Review_Notes.md](Peer_Review_Notes.md). This section summarizes it. The review was held on 2026-10-14 by two teams.

| Item                                                    | Summary                                                                                                                                                                                                                       |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reviewing teams                                         | Team 15 (Isabella Read, Luis Ruiz) and Team 46 (Jack Keller, Andrew Ogrin-Cotarlan, Nathan Wiley, Duy Pham)                                                                                                                   |
| Criterion with the most feedback                        | Clarity (PR-3, PR-4): both teams found the overview hard to follow                                                                                                                                                            |
| Items that changed D2 (must-fix)                        | PR-1: EC-02 and F4 confirmed to discard the older pass. PR-3 and PR-4: the plain-language overview in part 1 now names the two problems and why they are one project. PR-2 (worth considering): the limit note in 2.5 and R10 |
| Items that changed D0 or D1 (errors only, noted in R-n) | None                                                                                                                                                                                                                          |
| Top issue we raised for other teams                     | Lay out API contracts more specifically                                                                                                                                                                                       |
| Second issue we raised for other teams                  | Name the specific technologies (for example FastAPI, not just Python)                                                                                                                                                         |
