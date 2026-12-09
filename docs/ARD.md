# NodeRL Agent Requirement Document

**Decision in one line:** Turn an agent's recorded failures into inspectable rewards, regressions and repair drafts without rewarding an answer that only looks right.

**Evidence and status:** Code and repository evidence at [source baseline](https://github.com/HomenShum/NodeRL/tree/5eae332f4ea9c38ded14db868def0a71056b013c). This is a design and verification document, not release acceptance or approval. Items under proposed gates are not outcomes.

## 1. Business problem, current workflow and alternatives

An agent can return a correct-looking number while skipping working or citing unrelated sources. Manual review finds these, but evidence is often discarded. A small fixed unit suite is simpler when its expected behavior is known. NodeRL adds value when evidence travels among hosts, graders and later regressions. Maintain a measured cost/quality baseline before training or promoting anything.

## 2. Scope, triggers and platform

The package workspace joins recorded trace slices, computes rewards or explicit unscored reasons, compiles memory/failure records, generates a repair prompt and exports training-shaped data. Keyless replay consumes existing records; separate live capture requires approved provider and browser. The packages are infrastructure rather than a standalone model, training service or production write executor.

### System context (current)

```mermaid
flowchart LR
  A["Existing agent host"] --> T["Trace and receipts"]
  T --> R["NodeRL packages"]
  R --> S["Score and evidence"]
  R --> F["Failure memory, repair draft, dataset export"]
  F --> H["Reviewer or downstream approved host"]
```

### Execution flow (current)

```mermaid
flowchart TD
  I["Read saved run slices"] --> M["Merge trajectory"]
  M --> E["Evaluate measured signals and failed assertions"]
  E --> R["Compute earned reward and unknowns"]
  R --> F["Record failure context"]
  F --> G["Generate repair draft and regression"]
  G --> X["Review before using exported data"]
```

## 3. Guardrails, human review and governance

A missing signal contributes no earned reward; failed UI checks and needs-review citations stay visible. File references do not imply independent artifact review. External capture, model spend, repair execution and model training require a separate human decision. Keep trace data and dataset export content scoped and reviewed.

```mermaid
flowchart LR
  S["Benchmark result"] --> C["Suite execution and receipt completeness"]
  S --> A["Separate external semantic score"]
  C --> D["Do not infer a perfect semantic pass"]
  A --> O["Report measured score with provenance"]
```

## 4. Evaluation and acceptance

| Gate | Expected observable evidence |
| --- | --- |
| Keyless repeat | Run deterministic replay twice; preserve failed assertions and produce stable repair evidence. |
| Negative controls | Wrong methodology, unsupported source or absent receipt never gets an earned floor; use one correct positive control. |
| Suite proof | Exact task membership and per-task live receipts require verification; keep product completion separate from semantic score. |

Local replay/checks for reviewers (run in isolation):

```sh
npm test
npm run typecheck
npm run demo
```

**Evidence limitations:** The live-suite gate tests logic over supplied outcomes; NodeRoom hosted the underlying runs and NodeRL does not ship their receipts. The keyless replay does not run the agent, reopen the actual workbook or train a model.

## 5. Ownership, rollout, risks and timeline

Evaluator owns scoring rules and labels; host owns artifacts, permissions and trace collection; maintainer owns deterministic transforms. Start with keyless fixtures, use holdouts to detect overfitting, and require independent outputs before training or promoting a repair. Rollback is to stop export without deleting historic assessment evidence.

## 6. Evidence map

- [Workspace commands](../package.json)
- [Public package interface](../packages/nodetrace/src/index.ts)
- [Merge implementation](../packages/nodetrace/src/merged.ts)
- [Live suite gate](../packages/nodeeval/src/bankerToolBenchLiveSuiteGate.ts)
- [Anti-cheat boundaries](../spec/anti-cheat-doctrine.md)
- [Demo walkthrough](START_HERE.md)
- [Developer handoff](../HANDOFF.md)

Method reference: [Anthropic's agent delivery playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), adapted to the repository's actual role and evidence.
