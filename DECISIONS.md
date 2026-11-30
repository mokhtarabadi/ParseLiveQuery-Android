# Decisions

## 2026-11-29 - Fork-local governance and working-tree review

- **Status:** Accepted
- **Context:** Manager requested fork-local governance audit/update and review of existing working tree changes before any release/close action.
- **Decision:** Keep task tracking in fork-local `tasks/` Kanban lanes, preserve dirty working tree changes, and drive QA/review through brain_turn to PO_REVIEW_PENDING without commit/push.
- **Consequences:** Governance docs may be updated in the same working tree as pre-existing build changes; review evidence must distinguish pre-existing scope from governance edits.
- **Rollback:** Revert governance/documentation edits in the working tree if Manager rejects; no commits created.
