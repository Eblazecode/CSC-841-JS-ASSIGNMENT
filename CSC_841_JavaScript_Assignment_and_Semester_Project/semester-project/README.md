# Semester Project — Student Services Management Portal

**Project type:** Individual, semester-long implementation  
**Submission:** GitHub repository URL  
**Suggested weight:** 40% of course assessment  
**Core technology:** HTML, CSS and modern JavaScript (ES modules). A backend/API integration may be used as an extension or where required by the lecturer.

## 1. Project scenario

A university department wants a lightweight Student Services Management Portal that demonstrates modern JavaScript engineering. The application should allow a user to manage a sample student directory, explore courses, register for courses and view announcements.

This is an academic prototype. Use fictional records only. Do not use real student personal information.

## 2. Project objectives

By completing the project, students should demonstrate that they can:
- Design a multi-feature browser application.
- Use variables, types, operators, conditions, loops, functions and data structures correctly.
- Organise code into ES modules.
- Manipulate the DOM and respond to events.
- Validate and process form data.
- Manage application state and browser storage appropriately.
- Communicate with APIs using Fetch and asynchronous JavaScript.
- Handle loading, success, empty and error states.
- Apply basic security, accessibility, testing and performance practices.
- Use Git and GitHub for incremental development and professional submission.

## 3. User roles

For the base project, implement one general application user. Students may add role-based views as an extension:
- Student
- Department administrator

Do not claim production-grade authentication if the project only uses a client-side role selector. Real authentication must be enforced by a trusted backend.

## 4. Functional requirements

### FR-01 — Dashboard
Display:
- Total sample students.
- Total courses.
- Number of course registrations.
- Recent announcements or activity.

Dashboard values must be derived from application data, not hard-coded totals.

### FR-02 — Student management
Implement:
- Create a student.
- List students.
- Search by name or matric number.
- Filter by department and level.
- View student details.
- Update a student.
- Delete a student with confirmation.

Each student must have a unique internal ID and matric number.

### FR-03 — Course catalogue
Each course should include:
- Course code.
- Course title.
- Credit unit.
- Department or programme.
- Semester or session field.

Implement course listing and search/filter behaviour.

### FR-04 — Course registration
Allow a sample student to register for available courses. Prevent duplicate registration for the same student/course combination. Show a registration summary.

### FR-05 — Announcements
Display a list of announcements with title, date, category and content. Include an empty state when no announcements exist.

### FR-06 — Validation
Validate required fields, email format where used, numeric ranges and duplicate identifiers. Show understandable feedback. Client-side validation is for usability; explain what server-side validation would be required in a production system.

### FR-07 — Persistence
The base version may use localStorage for non-sensitive demo data. On application start, load stored data safely and handle malformed JSON. Include a reset-demo-data option.

### FR-08 — API integration
Integrate at least one asynchronous data source. Options:
- A public sample API for non-sensitive demonstration data.
- A lecturer-provided mock API.
- A self-developed backend API, such as Django REST Framework, as an advanced extension.

Implement loading, success, empty and error states. Check HTTP response status. Do not expose secrets in frontend source.

### FR-09 — Responsive and accessible interface
Provide semantic HTML, associated labels, keyboard access, visible focus, readable contrast and status announcements for dynamic changes. The layout should work on mobile and desktop.

### FR-10 — Documentation and testing
Provide setup instructions, architecture explanation, test cases, screenshots and known limitations.

## 5. Non-functional requirements

- Readable and modular source code.
- Consistent naming and formatting.
- No uncaught errors during normal use.
- Safe rendering of user-provided text.
- No secrets or private credentials committed.
- No unnecessary dependencies.
- Clear Git commit history.
- Application must be reproducible from the repository instructions.

## 6. Suggested technical architecture

```text
student-services-portal/
├── index.html
├── README.md
├── REFERENCES.md
├── package.json
├── .gitignore
├── styles/
│   ├── main.css
│   └── responsive.css
├── src/
│   ├── main.js
│   ├── config/
│   │   └── constants.js
│   ├── state/
│   │   └── store.js
│   ├── data/
│   │   ├── seed-data.js
│   │   └── storage.js
│   ├── services/
│   │   └── api-client.js
│   ├── features/
│   │   ├── dashboard.js
│   │   ├── students.js
│   │   ├── courses.js
│   │   ├── registration.js
│   │   └── announcements.js
│   ├── utils/
│   │   ├── validation.js
│   │   ├── formatting.js
│   │   ├── debounce.js
│   │   └── safe-dom.js
│   └── components/
│       ├── navigation.js
│       └── status-message.js
├── tests/
├── screenshots/
└── documentation/
    ├── proposal.md
    ├── architecture.md
    ├── test-report.md
    └── user-guide.md
```

This is a suggested structure, not a requirement to create empty files. Adapt it to your implementation and explain your decisions.

## 7. Project milestones and GitHub evidence

### Milestone 1 — Proposal and design (10% of project mark)
Submit:
- Problem statement and objectives.
- Scope and exclusions.
- Functional and non-functional requirements.
- User stories or use cases.
- Wireframes.
- Data model.
- Initial architecture diagram.
- Initial GitHub repository and proposal commit.

### Milestone 2 — JavaScript foundations and data model (15%)
Implement:
- Seed data.
- Student and course data structures.
- Core functions and validation.
- Dashboard calculations.
- Tests for data operations.

### Milestone 3 — DOM and core workflows (25%)
Implement:
- Navigation or view switching.
- Student CRUD.
- Course catalogue.
- Registration workflow.
- Form validation and accessible feedback.

### Milestone 4 — Async/API and persistence (20%)
Implement:
- Fetch integration.
- Loading/error/empty states.
- Promise/async-await handling.
- Storage and safe parsing.
- Request cancellation or stale-request protection where relevant.

### Milestone 5 — Quality, security and usability (15%)
Complete:
- Responsive layout.
- Accessibility checks.
- Safe DOM rendering.
- Automated tests.
- Security review.
- Performance improvement such as debounce.

### Milestone 6 — Final release and defence (15%)
Submit:
- Completed GitHub repository.
- Final documentation.
- Test report.
- Screenshots or demo video.
- Release tag such as `v1.0.0`.
- Live demonstration and oral defence.

## 8. Minimum acceptance tests

The following must work:
1. Application starts using the documented instructions.
2. Dashboard totals match the current data.
3. A student can be created with valid input.
4. Invalid student data is rejected with feedback.
5. Duplicate matric numbers are rejected.
6. Student records can be searched and filtered.
7. Student details can be updated.
8. Student records can be deleted.
9. Course catalogue can be searched.
10. Duplicate course registration is prevented.
11. Data persists after refresh if localStorage is implemented.
12. Malformed stored data does not crash the application.
13. API loading and failure states are visible.
14. User-entered text is rendered safely.
15. Keyboard users can access the primary workflows.

## 9. Final project documentation

Your project README must contain:
- Project title and student/course details.
- Problem statement and objectives.
- Feature list.
- Technology stack.
- Installation and run instructions.
- Application screenshots.
- Architecture overview.
- Test instructions and test results.
- Limitations and future improvements.
- GitHub repository URL and live deployment URL if available.

`documentation/architecture.md` must explain module responsibilities and data flow.

`documentation/test-report.md` must list test cases, expected results, actual results and pass/fail status.

`documentation/user-guide.md` must explain how to use the main workflows.

`REFERENCES.md` must disclose learning resources, libraries and AI assistance.

## 10. Oral defence

Each student should be prepared to:
- Explain the architecture and module boundaries.
- Demonstrate student CRUD and course registration.
- Explain how event listeners and DOM updates work.
- Explain one closure or higher-order function in their code.
- Explain the event loop and one asynchronous workflow.
- Explain how Fetch errors are handled.
- Explain how duplicate registration is prevented.
- Identify a security weakness and how it was mitigated.
- Make a small code change live.

The lecturer may select any source file for explanation. Students must understand their own code.

## 11. Scope boundaries

The base project is not expected to be a production university information system. Payment processing, real identity verification, official student records, sensitive personal data and production authentication are out of scope unless separately approved and securely designed.
