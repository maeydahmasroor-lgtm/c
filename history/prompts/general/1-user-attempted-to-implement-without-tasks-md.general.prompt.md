---
id: 1
title: User attempted to implement without tasks.md
stage: general
date: 2025-12-05
surface: agent
model: gemini-model
feature: null
branch: docusaurus-context7-mcp-integration
user: user
command: npm run start
labels: ["error", "tasks-missing"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files: []
tests: []
---

## Prompt

npm run start

## Response snapshot

Error: `tasks.md` not found. Please run `/sp.tasks` first to generate the task list before attempting to implement.

## Outcome

- ✅ Impact: User was informed about missing `tasks.md` and guided to the next step.
- 🧪 Tests: No tests run.
- 📁 Files: No files created or modified.
- 🔁 Next prompts: User to run `/sp.tasks`.
- 🧠 Reflection: Handled an unexpected user command by gracefully informing them of missing prerequisites and guiding them to the correct next step.

## Evaluation notes (flywheel)

- Failure modes observed: none
- Graders run and results (PASS/FAIL): none
- Prompt variant (if applicable): none
- Next experiment (smallest change to try): none
