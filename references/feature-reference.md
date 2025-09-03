# Reference: Features in Software Development

---

## 1. What is a Feature?

A **feature** is a distinct piece of functionality that a user can interact with to gain value. It is a single, self-contained "thing your application can do." Features are the primary building blocks of any software application.

*   **E-commerce Example:** "Searching for a product" is a feature. "Adding an item to the shopping cart" is another feature.
*   **Portfolio Example:** A "contact form" is a feature. A "project filtering system" is a feature.

---

## 2. The Features List and Project Scope

#### The Features List
The **features list** is a document that itemizes all the features to be included in the project. It is a direct output of the initial planning and brainstorming phase.

#### Defining Scope
**Scope** defines the boundaries of a project—the sum total of all work that will be done. The features list is the primary tool used to define the scope. The process works as follows:

1.  **Brainstorm (Feature Definition):** List all features you ideally *want* the project to have.
2.  **Prioritize (Scope Definition):** From the brainstormed list, select the features that are essential for the first version of the project, given your time, budget, and resources. This approved list defines the project's scope.

This process is crucial for preventing **scope creep**, which is the uncontrolled growth of a project's requirements.

---

## 3. Documenting a Feature

To properly define a feature for development, it should be documented in a clear, unambiguous format. The best practice is to create a dedicated Markdown file for each significant feature.

#### 3.1. User Stories
A **User Story** describes the feature from the end-user's perspective. It captures the "who," "what," and "why" of the feature in a simple sentence.

*   **Template:** `As a [type of user], I want [to perform some action] so that [I can achieve some goal].`
*   **Example:** "As a **recruiter**, I want to **download a resume PDF** so that **I can review it offline.**"

#### 3.2. Acceptance Criteria
**Acceptance Criteria** are a checklist of conditions that must be met for the feature to be considered complete. They eliminate ambiguity and form a simple contract for developers.

*   **Example (for the User Story above):**
    *   `[ ]` A "Download Resume" button is present on the page.
    *   `[ ]` Clicking the button initiates a file download.
    *   `[ ]` The downloaded file is named `YourName_Resume.pdf`.
    *   `[ ]` The feature works on Chrome, Firefox, and Safari.

---

## 4. Where to Store Feature Documentation

Following the "Docs as Code" principle, feature documentation should live within the project repository. The recommended location is a dedicated sub-directory within the architecture documentation.

*   **Location:** `docs/architecture/features/`

Inside this directory, each feature gets its own Markdown file (e.g., `contact-form.md`). This file should contain the User Story and Acceptance Criteria. For highly complex features, it can be expanded into a full **Technical Design Document** with implementation notes, database diagrams, and security considerations.

---

## 5. Building Out a Feature

"Building out a feature" is the hands-on development work of turning the feature document into a working piece of software. This end-to-end process involves:

1.  **Frontend Development:** Building the user interface (e.g., the form, the buttons).
2.  **Backend Development:** Writing the server-side logic that makes the feature work (e.g., processing the form data, sending an email).
3.  **Integration:** Connecting the frontend and backend so they can communicate.
4.  **Testing:** Writing unit and integration tests to ensure the feature works correctly and doesn't break anything else.
