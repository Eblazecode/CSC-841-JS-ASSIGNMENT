# Assignment 3 — DOM, Events and Student Data Collection

**Weight:** 10 marks  
**Mode:** Individual  
**Environment:** Modern browser

## Scenario

The department needs a browser-based student data collection interface. It should collect information, validate it and display records clearly.

## Required fields
- Full name
- Matriculation number
- Email address
- Gender
- Department
- Level
- Phone number

Use sample data only. Do not collect real sensitive student information.

## Tasks

### Task A — Form and semantic HTML (15 marks)
Build a responsive HTML page with:
- A clearly labelled form.
- Suitable input types.
- Required-field constraints.
- A submit button.
- A record display area.
- A status message using an accessible live region.

### Task B — DOM selection and events (15 marks)
Use `querySelector`, `addEventListener`, `createElement`, `append`, `textContent` and appropriate DOM methods. Do not use inline event handler attributes.

### Task C — Form processing and validation (25 marks)
Use `FormData` to collect values. Trim whitespace and validate:
- Required values.
- Email format.
- Matric number format (define and document your chosen rule).
- Phone number length/format (define and document your chosen rule).

Display field-level or clear summary errors.

### Task D — CRUD and event delegation (20 marks)
- Add multiple student records.
- Display records.
- Remove a record.
- Add an update/edit feature.
- Use event delegation for actions in the record list.

### Task E — Security and accessibility (10 marks)
- Use `textContent` for user-entered plain text.
- Explain why untrusted `innerHTML` is dangerous.
- Use labels and keyboard-accessible controls.
- Announce submission feedback accessibly.

### Task F — Documentation and GitHub (15 marks)
Document how to run the application and include screenshots.

## Required deliverables

```text
assignment-03-dom-data-collection/
├── README.md
├── index.html
├── css/
│   └── styles.css
├── js/
│   ├── app.js
│   ├── validation.js
│   └── student-store.js
├── screenshots/
└── EXPLANATION.md
```

## Acceptance criteria
- The application works in a modern browser.
- Multiple records can be created and displayed.
- Invalid data is rejected with understandable feedback.
- Edit and delete actions work.
- User text is rendered safely.
- Layout and controls are usable on desktop and mobile.

## Extension challenge
Persist records using localStorage, add search and department filters, and export the dataset as JSON. Explain why localStorage is not a secure database.
