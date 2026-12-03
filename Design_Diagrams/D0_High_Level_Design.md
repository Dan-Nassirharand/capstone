# D0 High-Level Design

**Team:** GE Appliances, a Haier Company
**Team members:** Dan Nassirharand, Maxwell Blevins

**Status:** reconciled 2026-12-02 with [Technical_Specification.md](../Technical_Specification.md) v1.8 (which governs) and [Requirements_Document.md](../Requirements_Document.md) v1.4. Component names, interfaces I1 to I9, and timing are current. The decision log is unchanged from the original D0 (2026-10-02).

---

## 1. Title, Goal Statement, and Conventions

**Project title:** GE Appliances, a Haier Company: Agentic Upgrades

**Goal statement:** Use AI agents to boost developer productivity, enabling the organization to deliver user features of higher quality and quantity.

**Basic input:** A pull request opened on a protected branch, and an engineer's request to audit the recipe database.

**Basic output:** Review comments on the pull request that cite knowledge base articles, and a list of low-quality recipes that the engineer confirms for deletion.

**Conventions:** Solid boxes are components we build. Dashed boxes are external systems or people. Arrows show data flowing between them and are labeled with an interface ID (I1, I2, ...) from part 4.

---

## 2. Block Diagram (D0)

```mermaid
flowchart LR
  TITLE["<b>Agentic Upgrades</b><br/>Goal: use AI agents to boost developer productivity.<br/><br/><b>Legend</b><br/>Solid box = we build<br/>Dashed box = external<br/>Arrow Ix = interface"]:::title

  GH["GitHub"]:::external
  LLM["LLM Provider"]:::external
  DB[("Recipe Database")]:::external
  AS[("Audit Store")]:::built
  ENG["Software Engineer"]:::external

  C1("C1 PR Review Agent"):::built
  C2("C2 Knowledge Base Index"):::built
  C3("C3 Recipe Audit Agent"):::built
  C4("C4 Recipe Quality Scorer"):::built

  GH -->|"I1"| C1
  C1 -->|"I2"| C2
  C2 -->|"I3"| GH
  C1 -->|"I4"| LLM
  C1 -->|"I5"| GH
  ENG <-->|"I6"| C3
  C3 <-->|"I7"| DB
  C3 -->|"I8"| C4
  C3 <-->|"I9"| AS

  classDef built fill:#e8f1ff,stroke:#1f4fa3,stroke-width:2px,color:#000;
  classDef external fill:#fff,stroke:#666,stroke-width:2px,stroke-dasharray:6 4,color:#000;
  classDef title fill:#fff7d6,stroke:#b58900,color:#000;
```

---

## 3. Component Responsibility Table

| ID  | Component             | Responsibility                                                                  | Interfaces in | Interfaces out | Owner   |
| --- | --------------------- | ------------------------------------------------------------------------------- | ------------- | -------------- | ------- |
| C1  | PR Review Agent       | Posts review comments on a pull request, each citing a knowledge base article.  | I1, I2, I4    | I2, I4, I5     | Dan     |
| C2  | Knowledge Base Index  | Returns the knowledge base articles relevant to a pull request's changed files. | I2, I3        | I2             | Dan     |
| C3  | Recipe Audit Agent    | Flags low-scoring recipes and deletes the ones the engineer confirms.           | I6, I7, I8    | I6, I7, I8, I9 | Maxwell |
| C4  | Recipe Quality Scorer | Scores a recipe from 0 to 100 against the quality ruleset.                      | I8            | I8             | Maxwell |

C3 has two parts: the **C3 service** (Spring Boot, behind API Gateway) and the **C3 command-line client** (picocli, on the Engineer's machine). Four cross-cutting glue components, G1 Authentication, G2 Notifications, G3 Configuration, and G4 Logging, are specified in [D2 part 2.6](D2_Detailed_Design.md#26-glue-components).

---

## 4. Interface Specification Table

| ID  | From → To                           | Inputs                                                                                                                               | Outputs                                                                                                  | Format                             | Protocol                                        | On error (handler)                                                                                                                                                          |
| --- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- | ---------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| I1  | GitHub → C1                         | `pr_number`: int, `repo`: string, `head_sha`: string, `event_type`: "opened" \| "synchronize"                                        | none                                                                                                     | JSON                               | GitHub pull request configuration (no endpoint) | Other event types are ignored and logged; a newer `head_sha` discards the running pass (C1).                                                                                |
| I2  | C1 → C2                             | `changed_files`: string[]                                                                                                            | `articles`: {`id`: string, `text`: string}[]                                                             | JSON                               | Tool call inside the Copilot reviewer           | Knowledge base unavailable (`KB_UNAVAILABLE`): PR is labeled "knowledge base unavailable - manual review required" and the author is notified (C1). An empty list is valid. |
| I3  | C2 → knowledge base                 | `repo`: string                                                                                                                       | articles as markdown                                                                                     | Markdown                           | GitHub REST API                                 | Fetch fails or is partial: `KB_UNAVAILABLE`; no partial results are used (C2). No index is stored.                                                                          |
| I4  | C1 → model (GitHub Copilot)         | `diff`: string, `articles`: object[] (at most the configured cap)                                                                    | `findings`: {`file`: string, `line`: int, `text`: string, `article_id`: string or null, `impact` and `confidence`: "Low" \| "Medium" (set only when `article_id` is null)}[] | JSON                               | HTTPS inside GitHub                             | Timeout: retry once, then fall back to the manual review label (C1).                                                                                                        |
| I5  | C1 → GitHub                         | `comments`: {`file`: string, `line`: int, `body`: string}[], `label`: string, `status`: "approved" \| "changes_requested"            | `review_id`: int                                                                                         | JSON                               | GitHub REST API                                 | Post fails: retry, then add the manual review label (C1).                                                                                                                   |
| I6  | Engineer ↔ C3 (command-line client) | the `audit` command group: `start`, `status`, `resume`, `except`, `delete` (five REST operations, Technical Specification 3.2)       | flagged recipes: `recipeId`, `title`, `score`, `defects` {`rule_id`, `field`, `reason`}[], `decision`    | JSON over HTTPS REST, SigV4 signed | CLI                                             | Invalid input is rejected and nothing is deleted (C3); the client prints the error code and exits 2, 3, or 4.                                                               |
| I7  | C3 ↔ Recipe Database                | `cursor`: string; for a delete, `recipeId` with the scored `steps` and `ingredients`. Batch size and timeout come from configuration | `recipes`: {`recipeId`, `title`, `steps`, `ingredients`, `domains`, `cooktime`}[], `next_cursor`: string | JSON                               | AWS SDK for Java v2 (DynamoDB)                  | Read longer than 30 s or failed: halt, keep the last checkpoint, delete nothing more, and tell the engineer the resume point (C3).                                          |
| I8  | C3 → C4                             | `recipeId`, `steps`: string[], `ingredients`: string[], `ruleset_version`: string                                                    | `score`: int 0 to 100, `defects`: {`rule_id`, `field`, `reason`}[]                                       | JSON                               | Function call (in process)                      | Malformed recipe scores 0 with defect `UNPARSEABLE`; unknown ruleset halts the run with `CONFIG` (C4, C3).                                                                  |
| I9  | C3 ↔ audit store                    | run, flag, exception, lock, and removal-log operations (Technical Specification 3.4 to 3.8)                                          | the stored items                                                                                         | DynamoDB items                     | AWS SDK for Java v2                             | Store error: a running audit is halted (`STORE_ERROR`) and deletion is refused (C3).                                                                                        |

**Example payload (I4, LLM response):**

```json
{
  "findings": [
    {
      "file": "src/OrderService.java",
      "line": 42,
      "text": "Wrap this call in a retry per the team standard.",
      "article_id": "kb-retry-policy"
    }
  ]
}
```

**Example payload (I7, recipe batch, illustrative shape only):**

```json
{
  "recipes": [
    {
      "recipeId": "r-1024",
      "steps": ["<step 1>", "<step 2>", "..."],
      "ingredients": ["<ingredient>", "..."]
    }
  ]
}
```

---

## 5. Data-Flow Diagrams

### Flow A: Pull request review (UC-01)

```mermaid
flowchart LR
  T["<b>Agentic Upgrades</b><br/>Goal: use AI agents to boost developer productivity.<br/>Solid box = we build, dashed = external<br/>Arrow = data (form)"]:::title
  GH["GitHub"]:::external
  C1("C1 PR Review Agent"):::built
  C2("C2 Knowledge Base Index"):::built
  LLM["LLM Provider"]:::external

  GH -->|"PR opened/updated (raw webhook)"| C1
  C1 -->|"changed files (query)"| C2
  C2 -->|"relevant articles (text)"| C1
  C1 -->|"diff + articles (prompt)"| LLM
  LLM -->|"findings (cited comments)"| C1
  C1 -->|"inline comments + verdict (PR review)"| GH

  classDef built fill:#e8f1ff,stroke:#1f4fa3,stroke-width:2px,color:#000;
  classDef external fill:#fff,stroke:#666,stroke-width:2px,stroke-dasharray:6 4,color:#000;
  classDef title fill:#fff7d6,stroke:#b58900,color:#000;
```

**Loop:** Each new commit re-fires this flow as a `synchronize` event (I1) against the updated diff; it repeats until C1 posts an `approved` verdict (I5), matching the UC-01 postcondition.

**Timing:** Comments must be posted within 5 minutes of the triggering event (`opened` or `synchronize`). The first pass is therefore measured from pull request creation (AC-01.1, NFR-01).

### Flow B: Recipe audit (UC-02)

```mermaid
flowchart LR
  T["<b>Agentic Upgrades</b><br/>Goal: use AI agents to boost developer productivity.<br/>Solid box = we build, dashed = external<br/>Arrow = data (form)"]:::title
  ENG["Engineer"]:::external
  C3("C3 Recipe Audit Agent"):::built
  C4("C4 Recipe Quality Scorer"):::built
  DB[("Recipe Database")]:::external

  ENG -->|"start audit (command)"| C3
  DB -->|"recipe batch (raw records)"| C3
  C3 -->|"recipe (record)"| C4
  C4 -->|"score + defects (scored record)"| C3
  C3 -->|"flagged recipes under 70 (list)"| ENG
  ENG -->|"confirmed IDs (decision)"| C3
  C3 -->|"delete IDs (delete request)"| DB

  classDef built fill:#e8f1ff,stroke:#1f4fa3,stroke-width:2px,color:#000;
  classDef external fill:#fff,stroke:#666,stroke-width:2px,stroke-dasharray:6 4,color:#000;
  classDef title fill:#fff7d6,stroke:#b58900,color:#000;
```

**Timing:** Each batch query has a 30-second timeout (AC-02.2).

---

## 6. Architecture Pattern and Justification

**Pattern:** **Pipeline** governs the PR review flow (event → retrieve → LLM → post). **Client-server** governs the recipe audit, where the engineer is the client of the audit agent.

| Criterion              | Justification                                                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Fit to the problem     | PR review is a fixed sequence of stages. The audit is a request/response exchange with an engineer confirmation step. |
| Team skills            | Both members have built Java/Python backend services and AWS integrations.                                            |
| Performance and timing | Both patterns easily meet the 5-minute review and 30-second query limits.                                             |
| Scalability            | Load is one team's PRs plus occasional audits, so simple patterns are enough.                                         |
| Hardware constraints   | None; this is cloud software.                                                                                         |

This design also follows our Week 3 security constraint: agents get minimal permissions, and the engineer must confirm every deletion.

**Rejected:** **Microservices.** Too much deployment and operations overhead for a two-person team and this load.

---

## 7. Decision Log

| #   | Decision                                                                       | Alternatives                                                      | Why chosen                                                                                                                                                     |
| --- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Engineer must confirm recipe deletions                                         | Agent deletes automatically                                       | UC-02 requires confirmation, and deletion can't be undone.                                                                                                     |
| 2   | Recipe scoring uses fixed rules, not the LLM                                   | LLM scores each recipe                                            | The same recipe always gets the same score, it's testable, and it costs no tokens.                                                                             |
| 3   | Only relevant knowledge base articles are sent to the LLM                      | Send the whole knowledge base                                     | Lower token cost, and each comment can cite a specific article.                                                                                                |
| 4   | Two separate agents                                                            | One agent handles both use cases                                  | The tasks have different risks and permissions, and each owner can work independently.                                                                         |
| 5   | C1 re-runs automatically on every push (`synchronize` event) until it approves | Only review once at PR open; engineer requests re-review manually | UC-01's postcondition needs a final pass/fail outcome, and GitHub already distinguishes `opened` from `synchronize` events, so no extra engineering is needed. |
