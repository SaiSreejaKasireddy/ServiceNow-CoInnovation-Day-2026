# Student Support Coordination System

A student-centred support coordination platform designed to connect students with committee members through informal guidance conversations and structured formal support cases.

---

## Contribution Guidelines

We use a **fork-based contribution workflow**. All contributions must go through Pull Requests targeting the `development` branch.

### Workflow

1. **Fork the repository** to your own GitHub account.

2. **Clone your fork** to your local machine.

   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_FORK.git
   cd YOUR_FORK
   ```

3. **Create a new branch** for your changes. Do not work directly on `main` or `development`.

   ```bash
   git checkout -b feature/your-feature-name
   ```

4. Make your changes and commit them with clear commit messages.

   ```bash
   git add .
   git commit -m "Describe your changes"
   ```

5. **Push your branch** to your fork.

   ```bash
   git push -u origin feature/your-feature-name
   ```

6. **Open a Pull Request** from your fork to the original repository.

   **IMPORTANT: Set the base branch to `development`, NOT `main`.**

   - **Base repository:** Original Campus Care repository
   - **Base branch:** `development`
   - **Head repository:** Your fork
   - **Compare branch:** Your feature branch

   **Pull Requests targeting `main` will be automatically rejected.**

7. Wait for review and address any requested changes before your PR is merged.

### Important Rules

- Never push directly to the original repository's `main` or `development` branches.
- Never make changes directly on your fork's `main` or `development` branches.
- Always create a separate branch for each feature, bug fix, or documentation change.
- All contributions must target `development` through Pull Requests.
- Keep Pull Requests focused and avoid combining unrelated changes.
- The `main` branch is reserved for stable, tested code and is updated by the maintainers only.

---

## Project Overview

A student-centred support coordination platform with two separate channels:

### 1. Guidance Desk

Informal conversations between students and real committee members.

- Students can ask general questions and seek guidance.
- Students can get help choosing appropriate case categories.
- Desk conversations are not formal cases.
- Guidance Desk conversations are never automatically converted into formal cases.

### 2. Formal Support Cases

Structured support requests submitted by students and managed by committee members.

- Students submit formal support requests.
- Requests enter a committee queue.
- A case becomes chat-enabled only after a committee member accepts it.
- Students and committee members can exchange messages and supporting files after acceptance.
- Either party can resolve a case.

---

## Project Layout

```text
project-root/
│
├── backend/
│   └── Reserved for custom server code if needed
│
├── frontend/
│   └── Feature-organized React + TypeScript application
│       ├── Student features
│       └── Committee features
│
├── docs/
│   ├── Project scope and requirements
│   ├── Detailed workflow
│   └── Database and Supabase documentation
│
└── README.md
```

- **backend/** — Reserved for custom server code if needed; Supabase currently provides the backend services.
- **frontend/** — Feature-organized React + TypeScript application with separate student and committee feature areas. Case workflows are still preview-only.
- **docs/** — Project scope, workflow, and technical documentation.

---

## Roles and Access

The system has exactly two roles:

### Student
- Access the student interface.
- Use the Guidance Desk.
- Submit formal support cases.
- Track active cases.
- Communicate through accepted case chats.
- Resolve their own cases.
- View case history and download case archives.

### Committee Member
- Access the committee interface.
- View incoming support requests.
- Accept and handle formal cases.
- Communicate with students.
- Exchange supporting files.
- Resolve handled cases.
- View previously handled cases.

### Authentication and Authorization

The frontend starts authentication through Google and Supabase Auth.

The Supabase Auth hooks documented in [Database and Supabase Operations](https://github.com/Bhargav-24/SOP/blob/main/docs/database.md) enforce the preloaded email roster after they are applied and enabled.

**Current implementation boundaries:**
- Role-based interface routing still needs implementation.
- Authorization for real student data still needs implementation.

---

## Student Workflow

Students can access two independent support channels.

### Guidance Desk
- Use the Guidance Desk for general questions and guidance.
- Get assistance choosing appropriate formal case categories.
- Conversations remain informal and separate from formal cases.

### Formal Case Submission
Students can submit a formal support request containing:

- A short description.
- Relevant tags.
- An Emergency Yes/No answer.

Supporting files can be attached after a committee member accepts the case and opens its chat.

### Case Management
- A student can have at most **two active cases**.
- Students can resolve their own cases at any time.
- Past cases are available through their case history.
- Case chat is unavailable until a committee member accepts the request.
- An advisory reminder encourages students to respond within **36 hours**.

The 36-hour reminder must not trigger automated inactivity tracking or status changes.

---

## Committee Workflow

The committee dashboard displays:

- Incoming support request queue.
- The case currently being handled.
- Previously handled cases.

### Case Prioritization

- Emergency cases appear first.
- Within each priority group, cases are ordered oldest first.
- A committee member can handle at most **one active case at a time**.

### After Case Acceptance

Once a committee member accepts a case:

1. The committee member introduces themselves.
2. The committee member communicates with the student.
3. Both parties can exchange supporting files.
4. The committee member can resolve the case.
5. Either the student or committee member can resolve the case.

---

## Case History and Archives

### Case Identification

Each case receives:

- A sequential, human-readable case number.
- A unique identifier.

### Retention Policy

- Resolved cases appear in both the student's and handling committee member's history.
- Cases are retained for **one year from resolution**.
- Both parties can download the case archive before deletion.

### Case Archive Contents

The downloadable ZIP archive contains:

- PDF case report.
- Original supporting attachments.

Resolved cases must remain downloadable throughout the one-year retention period and must be deleted after that period.

### Committee Recognition Milestones

Committee recognition milestones are based on the number of students helped.

| Milestone | Students Helped |
|---|---:|
| Level 1 | 10 |
| Level 2 | 25 |
| Level 3 | 50 |
| Level 4 | 100 |

---

## Planned Technology

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript or JavaScript |
| Frontend Deployment | Vercel |
| Database | Supabase PostgreSQL |
| Authentication | Supabase Auth |
| Backend Services | Supabase Edge Functions |
| Live Messaging | Supabase Realtime |
| File Uploads | Supabase Storage |
| Version Control | Git and GitHub |

---

## Prototype Boundaries

The prototype must follow the defined project scope.

The following features must **NOT** be introduced:

- Anonymous case submissions.
- User sign-up.
- Chatbot-based guidance.
- Automatic conversion of Guidance Desk conversations into formal cases.
- Case chat before committee acceptance.
- Automatic 36-hour case expiry.
- Workload-limit bypasses.

### Important Constraints

- Students can have at most two active cases.
- Committee members can handle at most one active case at a time.
- Emergency cases receive higher queue priority.
- Resolved cases must remain downloadable during the one-year retention period.
- Resolved cases must be deleted after the retention period.

---

## Source Documents

The following documents provide the detailed project requirements, workflows, and technical specifications.

1. [Implementation Scope and Feature Requirements](https://github.com/Bhargav-24/SOP/blob/main/docs/student_support_coordination_scope.pdf)

2. [Detailed Workflow](https://github.com/Bhargav-24/SOP/blob/main/docs/detailed_workflow.pdf)


---

## Project Status

The application is organized into student and committee feature areas.

Supabase currently provides backend services, while formal case workflows remain preview-only.

Implementation of role-based interface routing and authorization for real student data is still required.

---

## Team Collaboration

This project follows a collaborative development approach. Contributors are expected to follow the fork-based workflow and submit changes through Pull Requests targeting the `development` branch.

All contributions should follow the documented project scope and implementation requirements.

---

**Student Support Coordination System**  
*Building a more accessible and organized student support experience.*
