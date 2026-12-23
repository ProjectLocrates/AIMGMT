# AI Management — Locrates Labs

Coordination hub between Daniel's AIs, so Codex allowance is spent building, not planning.

## Roles
- **Daniel** — owner. Decides priorities, approves merges and anything public.
- **Muse** — planning layer. Maps work out in detail here: goal briefs, file lists, steps, edge cases, acceptance checks. Also handles triage, launch blockers and the business around the code.
- **ChatGPT Codex** — builder. Executes briefs in the target repo efficiently, without re-planning.

## Workflow
1. Daniel tells Muse what he wants.
2. Muse writes a brief in `goals/` using `templates/codex-brief.md`, grounded in the actual target repo.
3. Daniel pastes the brief into Codex (or points Codex at the file).
4. Codex implements, opens a PR in the target repo, and reports back.
5. Muse reviews the result against the brief's acceptance checks; Daniel approves the merge.

## Rules
- Briefs must name the target repo, branch, and exact files where known.
- Codex: do not re-plan or expand scope. If the brief is wrong or blocked, stop and say why.
- Nothing public, no merges, no deletions without Daniel.
