# Docusaurus Book Generation Research

## Decision: Use Docusaurus for Book Generation

-   **Rationale**: Docusaurus is a modern static site generator that is perfect for creating documentation and books from Markdown files. It provides features like navigation, search, and a clean UI out of the box. The user explicitly requested it.
-   **Alternatives considered**: A simple script to concatenate markdown files was considered but rejected as it would not provide the desired navigation, styling, and "production-ready" book format.

## Content and Structure

### Source Files

The following Markdown files will be used as chapters for the book:

1.  `GEMINI.md`
2.  `.specify/memory/constitution.md`
3.  `specs/001-ai-k12-efficiency-paper/spec.md`
4.  `specs/001-ai-k12-efficiency-paper/checklists/requirements.md`
5.  `specs/001-ai-k12-efficiency-paper/plan.md`
6.  `history/prompts/constitution/1-update-project-constitution-with-paper-writing-principles.constitution.prompt.md`
7.  `history/prompts/ai-k12-efficiency-paper/1-specify-ai-k12-efficiency-paper.spec.prompt.md`

### Chapter Order

The chapters will be ordered as follows in the sidebar:

1.  **Introduction**: From `GEMINI.md`
2.  **Constitution**: From `.specify/memory/constitution.md`
3.  **Feature Specification**: From `specs/001-ai-k12-efficiency-paper/spec.md`
4.  **Requirements Checklist**: From `specs/001-ai-k12-efficiency-paper/checklists/requirements.md`
5.  **Implementation Plan**: From `specs/001-ai-k12-efficiency-paper/plan.md`
6.  **PHR: Constitution Update**: From `history/prompts/constitution/1-update-project-constitution-with-paper-writing-principles.constitution.prompt.md`
7.  **PHR: Spec Generation**: From `history/prompts/ai-k12-efficiency-paper/1-specify-ai-k12-efficiency-paper.spec.prompt.md`

## Docusaurus Setup and Configuration

### Setup Process

1.  A new Docusaurus site will be scaffolded using the command `npx create-docusaurus@latest docs classic --typescript`. This will create a `docs/` directory with the Docusaurus project.
2.  The source `.md` files will be copied into the `docs/docs/` directory (the default content location for Docusaurus). Each file will be renamed appropriately (e.g., `introduction.md`, `constitution.md`).
3.  Frontmatter (metadata) will be added to each markdown file to set the `id` and `title`.

### Configuration

1.  **`docs/docusaurus.config.ts`**:
    -   The `title` and `tagline` will be updated.
    -   A new `navbar` item will be added under `themeConfig.navbar.items` with the label "Book" and pointing to the first chapter.
2.  **`docs/sidebars.ts`**:
    -   A sidebar will be created to define the precise order of the chapters as specified above.
