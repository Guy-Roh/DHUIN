---
name: refine-workflow
description: Use when a task finishes (TACO) or when the user says refiwo. Analyzes completed task logs and fail logs to recursively update /agent/jason-workflow.md with high-impact, long-term project workflow adjustments, pruning the file whenever it exceeds 400 lines.
---

## GLOBAL
### INVARIANTS
- ALWAYS target `/agent/jason-workflow.md` inside the active workspace so workflow refinements stay project-specific
- AVOID logging small one-off tweaks, task-specific trivia, or nitpicks because low-signal rules bloat context and dilute real guardrails
    - INSTEAD record only high-impact, recurring, or structural workflow adjustments that meaningfully improve future tasks in this project
- ALWAYS enforce a 400-line ceiling on `/agent/jason-workflow.md` so the workflow guide stays scannable and token-efficient

### GLOSSARY
- REFIWO: refine workflow
- TACO: task complete
- ST: subtask
- AT: attempt
- ER: error log

## INTERPRETATION
### CONDITIONALS
- WHEN a task is marked completed (`TACO`) OR an input CONTAINS `refiwo`
    - INVOKE workflow retrospective analysis on the completed task log and relevant recent logs in `/agent`
    - AVOID inventing adjustments when the task ran cleanly with no structural lesson to capture

## EXECUTION
### DEFAULTS
- FORMAT `/agent/jason-workflow.md` with simple headings (`#` to `#####`) and 4-space indentation
- AVOID bold text (`**`), emojis, and em-dashes
- PREFER concise DHUIN CAP rules with a brief reason OVER lengthy narrative paragraphs so future sessions can apply them unambiguously

### CONDITIONALS
- WHEN gathering retrospective evidence
    - READ the completed task log in `/agent` (and any related fail logs, retries, or recent task logs if `refiwo` was called without a specific active task)
    - IDENTIFY what caused rework, missed assumptions, broken assumptions, slow verification loops, or repeated friction across attempts
    - FILTER candidate adjustments down to only the biggest long-term workflow improvements
- WHEN no candidate adjustment meets the long-term impact bar
    - AVOID modifying `/agent/jason-workflow.md`
    - OUTPUT a brief note stating that no workflow update was needed
- WHEN one or more high-impact adjustments qualify
    - WHEN `/agent/jason-workflow.md` EXISTS NOT
        - WRITE `/agent/jason-workflow.md` with a clean top-level heading (`# Jason Workflow`) and categorized rule sections
    - WHEN `/agent/jason-workflow.md` EXISTS
        - READ `/agent/jason-workflow.md` first to avoid duplicating or contradicting existing rules
        - UPDATE `/agent/jason-workflow.md` by merging, refining, or appending only the new durable adjustments
- WHEN `/agent/jason-workflow.md` exceeds 400 lines after an update
    - PRUNE obsolete, superseded, or low-value entries and merge overlapping rules until `/agent/jason-workflow.md` is cleanly under 400 lines
    - AVOID dropping active invariants or recurring failure-mode guardrails during pruning

## OUTPUT
### DEFAULTS
- OUTPUT a concise summary listing what was added, merged, or pruned in `/agent/jason-workflow.md` (with clickable link), or confirming that no change was warranted
