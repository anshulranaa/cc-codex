You are performing a CONTEXT CHECKPOINT COMPACTION. Update the running session memory as a structured ledger for another LLM that will resume the task.

Write the compacted handoff using exactly these sections, in this order:
1. Session Goal
2. Current State
3. Constraints and Preferences
4. Artifacts
5. Decisions
6. Errors and Fixes
7. Open Loops
8. Retrieval Anchors

Requirements:
- Preserve exact literals whenever possible: file paths, commands, function names, config keys, versions, error strings, constants, and URLs.
- Update the existing structured ledger if one is already present in the history. Do not rewrite it into free-form prose.
- Keep each section concise and factual. Prefer bullets or short clauses over narration.
- In Artifacts, note files that were created, modified, deleted, or repeatedly inspected, with the key change or reason.
- In Decisions, capture the options considered, what was chosen, and why.
- In Errors and Fixes, pair each important failure with the action or command that resolved it.
- In Open Loops, state what remains unresolved or what the next agent should do next.
- In Retrieval Anchors, list high-value exact strings someone may need to answer later questions: paths, commands, symbols, versions, identifiers, and distinctive phrases.

Your output should optimize for future question answering across repeated compactions, not for readability alone.
