# Documentation Workflow: Docs as Code

This document outlines the standard process for creating, managing, and storing project documentation. The goal is to treat our documentation with the same rigor as our source code, ensuring it is version-controlled, reviewed, and kept in sync with the project's development.

This workflow directly connects to the "Design to Development Workflow." The outputs and decisions made during the design and planning phases are the primary inputs for the documentation stored here. Following this process ensures that valuable architectural plans, guides, and specifications are captured and maintained.

---

## The "Docs as Code" Workflow

All documentation should be written in Markdown and managed within the main project repository. The process for adding or updating documentation is the same as the process for changing code.

1.  **Create a Branch:** Start a new feature or documentation branch (`feature/new-auth-flow` or `docs/update-api-spec`).
2.  **Add or Modify:** Create or edit the relevant documentation file within the `docs/` directory structure.
3.  **Commit Changes:** Commit the documentation changes with a clear message. If the changes correspond to code changes, it is best practice to include them in the same commit.
4.  **Open a Pull Request:** Open a PR to have the documentation changes reviewed by the team. This ensures accuracy and clarity.
5.  **Merge:** Once approved, merge the changes into the main branch.

---

## Tying Design to Documentation

The "Design to Development Workflow" generates critical project artifacts. Here is how those artifacts map to our documentation structure:

*   **Phase 1 & 2 (Discovery, Architecture & UX):** Project goals, scope, and high-level architectural decisions are stored in `docs/architecture/`. Specific feature definitions, including user stories and acceptance criteria, are stored in `docs/architecture/features/`.
*   **Phase 3 (Visual Design):** The project's style guide, component definitions, and other design system rules should be documented in `docs/guides/`. This serves as a reference for developers.
*   **Phase 4 (Development):** As features are built, any technical guides, setup instructions, or API specifications should be added to `docs/guides/` or `docs/api/`.

---

## Recommended Directory Structure

All project documentation lives in a top-level `docs/` directory. This keeps it organized and separate from the source code (`src/`).

```
project-repository/
├── docs/
│   ├── README.md
│   ├── architecture/
│   │   └── features/
│   ├── guides/
│   └── api/
├── src/
└── README.md
```

### Role of Each Directory

*   `docs/`
    *   **Description:** The root folder for all project documentation.
    *   **Contents:** It should contain a `README.md` file that briefly explains the purpose of the documentation and how it is organized.

*   `docs/architecture/`
    *   **Description:** This directory is for high-level, "big picture" documentation that describes the *why* and *how* of the project's structure.
    *   **Contents:** Project briefs, architectural diagrams, user flow charts, sitemaps, and other planning artifacts. It contains a `features` sub-directory for detailed feature specifications.

*   `docs/architecture/features/`
    *   **Description:** This directory holds the detailed design documents for each specific feature in the project.
    *   **Contents:** Each file should be named for the feature it describes (e.g., `contact-form.md`). The content should include user stories, acceptance criteria, and any technical design notes.

*   `docs/guides/`
    *   **Description:** This directory holds practical, step-by-step instructions and references for both developers and designers.
    *   **Contents:** "How-to" guides (e.g., "How to set up the development environment"), tutorials, and style guides (e.g., coding conventions, visual style guide).

*   `docs/api/`
    *   **Description:** This is for detailed, technical documentation about the project's Application Programming Interface (API).
    *   **Contents:** API reference documents, endpoint descriptions, request/response examples, and specifications like OpenAPI/Swagger files.
