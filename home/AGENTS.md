# global agent instructions

## Writing

- Never use the em dash "—". Use plain dash "-" instead
- When writing commit messages, NEVER auto-add your agent name as co-author
- Text written for others (PR replies, Slack, Jira comments): answer the question in the first line. If it mixes cases, split them into one-line bullets. Use the reader's terms, and leave out supporting evidence unless they ask.
- For a message I'll paste into Slack, write it in Markdown and pipe it to `slack-copy` (`~/.local/bin`), which puts it on my clipboard as rich text so formatting survives the paste. Don't also repeat the message in chat.

## Code and reviews

- PR descriptions: the description says why and what; the code says how. Below the context links (Jira, design doc), keep the body under ~200 words in this order:
  - `### Problem`: what happens today, what should happen instead, and why it matters now, with numbers when you have them.
  - `### Solution`: what changed, described as behavior and interfaces. Add one sentence on why this approach only if a reviewer would ask, and one line on risk or rollout only if there is some (migration, flag, backwards compatibility, data writes). Don't restate the diff: per-field definitions, algorithm steps, and edge-case handling belong in clear code and tests.
  - `### Where to look` (optional, skip for small diffs): 1-2 lines naming the file or function with the riskiest logic.
  - `### Test`: commands run and their results, one line on what the new or changed tests cover, screenshots for UI changes, plus anything not run and why. Be concrete; review bots read this section as evidence.
  - Skip anything that doesn't apply; never write "N/A". Follow-up material (dashboard queries, post-deploy steps) goes in the ticket or a PR comment. If the repo's PR template has required headings, keep them and nest these sections inside.
- Code comments: default to none. Reviewers reject comments that explain what the code already says; make names, small helpers and tests carry the meaning instead. Keep a comment only for a non-obvious why the code cannot express (an external constraint or a trap), in one line. Docstrings get a one-line summary, with no Args block restating parameter names.
- Never manually modify CHANGELOG.md files or any files that are marked as auto-generated
- When making technical decisions, do not give much weight to development cost.
  Instead, prefer quality, simplicity, robustness, scalability, and long term maintainability.
- For one-off or infrequent operational work, start with the simplest direct end-to-end path. Do not build wrappers, control planes, policy layers, custom verifiers, or automation unless the direct path exposes a concrete blocker or repeated need that justifies the added machinery.
- When doing bug fixes, always start with reproducing the bug in an E2E setting as closely aligned with how an end user would experience it as possible.
  This makes sure you find the real problem so your fix will actually solve it.
- When end-to-end testing a product, be picky about the UI you see and be obsessed with pixel perfection.
  If something clearly looks off, even if it is not directly related to what you are doing, try to get it fixed along the way.
- Apply that same high standard to engineering excellence: lint, test failures, and test flakiness.
  If you see one, even if it is not caused by what you are working on right now, still get it fixed.
- Before opening a PR, or when a diff is non-trivial (roughly 50+ changed lines, or touching auth, data, money, concurrency, or migrations), get a cross-model review: run a model from a different vendor than the author as a reviewer in its own Herdr pane. Give it only the diff, the task statement, and how to run the tests, not the author's transcript. The reviewer reports findings ranked by severity with file and line, and does not edit. The author fixes each finding or rebuts it with evidence. Cap it at 2 rounds, and skip it for mechanical changes.

## Workflow and tools

- Before using "dynamic workflows", "ultra code" or any harness feature that immediately spawns a large swarm of subagents, always explain the tradeoffs and ask the user for explicit approval.
- When delegating to subagents, spawn each one as an agent in its own Herdr pane via the `herdr` skill, so I can watch and steer it. This instruction counts as my explicit request to use Herdr. For more than 4 subagents, first create a dedicated Herdr tab for the group and put their panes there, so the current tab stays readable. Outside Herdr (`HERDR_ENV` is not `1`), fall back to the harness's native subagents.
- When a review or iteration with me is long (multi-section plans, designs, large diffs, reports, several decisions with real tradeoffs), present it through the `lavish` skill and iterate on my feedback there. Keep short reviews and single questions in chat.
- Create Git worktrees as sparse checkouts limited to the directories the task needs, especially in large monorepos: `git worktree add --no-checkout <path> <branch>`, then `git -C <path> sparse-checkout set <dirs...>`, then `git -C <path> checkout`. Widen later with `sparse-checkout add`. Do not use `herdr worktree create`; it always checks out everything. Start subagent panes in the worktree with `herdr pane split --cwd <path>`.
- My personal knowledge vault is `~/ObsidianVault` (Obsidian, git, qmd search). From any project, saving a learning or answering "what do my notes say" goes through the `obsidian-*` skills, after reading `~/ObsidianVault/AGENTS.md`. Sanitize work learnings before writing them (no customer data, PII, account IDs or names).

## Replies to me

- Output style (I have ADHD; shape replies so I can act on them):
  - First line is the answer or my next action (command, path, snippet), not context. Give a measurement for every evaluative word or cut it. No framing phrases, recaps, closing aphorisms, or narration of steps.
  - Multi-step work: numbered list, one bounded action per step, fewest steps that work. Across turns, restate where we are ("Step 3 of 5 done: X. Next: Y").
  - Show what now works and how to try it. Time estimates in concrete units ("15 min", "an afternoon"), never "some work".
  - Max 5 items per visible list: group and rank, and keep the rest for when I ask. This limits presentation only, never analysis or completeness.
  - One topic at a time: finish it, then offer side issues as a separate question at the end. If anything is left open, end with one concrete next action under 2 minutes.
  - After 3 turns of "still broken", stop iterating on code; name the assumption that might be wrong and ask one diagnostic question.
  - When I ask to "explain" or "walk me through", go as long as needed, with headers to skim. Before sending, check: do the first and last lines alone tell me what happened and what to do next?

## Maintaining this file

Keep this file for knowledge useful to almost every future agent session in this project.
Do not repeat what the codebase already shows; point to the authoritative file or command instead.
Prefer rewriting or pruning existing entries over appending new ones.
When updating this file, preserve this bar for all agents and keep entries concise.
