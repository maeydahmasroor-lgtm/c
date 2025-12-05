---
id: 1
title: Update Project Constitution with Paper Writing Principles
stage: constitution
date: 2025-12-05
surface: agent
model: gemini
feature: none
branch: master
user: {{USER}}
command: /sp.constitution
labels: [constitution]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- .specify/memory/constitution.md
- .specify/templates/plan-template.md
tests:

---

## Prompt

/sp.constitution CONSTITUTION (applies to ALL papers):
  ✅ "All papers must cite primary sources"
  ✅ "All claims must be verified against sources"
  ✅ "APA citation format required"
  ✅ "Zero plagiarism tolerance"

SPECIFICATION (applies only to THIS paper):
  ✅ "Thesis: AI-native development requires spec-first thinking"
  ✅ "Target length: 500 words"
  ✅ "Minimum 12 peer-reviewed sources"
  ✅ "Due date: December 15"

## Response snapshot

Updated the project constitution and supporting templates.

- Updated `.specify/memory/constitution.md` with the new paper-writing principles.
- Updated `.specify/templates/plan-template.md` to include checks for the new constitutional principles.

## Outcome

- ✅ Impact: {{OUTCOME_IMPACT}}
- 🧪 Tests: {{TESTS_SUMMARY}}
- 📁 Files: {{FILES_SUMMARY}}
- 🔁 Next prompts: {{NEXT_PROMPTS}}
- 🧠 Reflection: {{REFLECTION_NOTE}}

## Evaluation notes (flywheel)

- Failure modes observed: {{FAILURE_MODES}}
- Graders run and results (PASS/FAIL): {{GRADER_RESULTS}}
- Prompt variant (if applicable): {{PROMPT_VARIANT_ID}}
- Next experiment (smallest change to try): {{NEXT_EXPERIMENT}}
