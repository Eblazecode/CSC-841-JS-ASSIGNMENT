# Assignment 2 — Functions, Scope, Closures, Arrays and Objects

**Weight:** 10 marks  
**Mode:** Individual

## Scenario

Build a reusable student records processing library. The library should accept student records and provide functions for searching, analysis and reporting.

## Data model

Each student should have:
`id`, `fullName`, `matricNumber`, `department`, `level`, and `scores` (an array of numbers).

Create at least 12 sample student records across at least three departments.

## Tasks

### Task A — Functions and parameters (15 marks)
Implement:
- `calculateAverage(scores)`
- `getGrade(average)`
- `formatStudent(student)`
- `isValidStudent(student)`

Use clear parameters, return values and appropriate validation.

### Task B — Array processing (25 marks)
Implement functions that:
- Return all students in a selected department.
- Find a student by matric number.
- Return students with average score of at least 60.
- Sort students by average score without unexpectedly mutating the original data.
- Calculate the class average.
- Count students per department.

Use `map`, `filter`, `find`, `reduce`, `sort` and other suitable methods. Explain the method choice.

### Task C — Objects and destructuring (10 marks)
Demonstrate:
- Dot and bracket property access.
- Object destructuring.
- Array destructuring.
- Spread syntax to create an updated student object.
- A nested object and the implications of shallow copying.

### Task D — Scope and closures (15 marks)
Implement a closure-based ID generator or counter. Explain why its internal state is not directly accessible from outside.

### Task E — Callbacks and `this` (15 marks)
Create a function that accepts a callback to process or display a student. Include an object method that uses `this` correctly. Explain what can happen if the method is detached from its object.

### Task F — Documentation and GitHub (20 marks)
Provide examples, explanation, run instructions and meaningful Git commits.

## Required deliverables

```text
assignment-02-functions-data/
├── README.md
├── src/
│   ├── student-service.js
│   ├── array-analysis.js
│   ├── closure-demo.js
│   └── callback-demo.js
├── tests/
│   └── student-service.test.js
└── EXPLANATION.md
```

## Extension challenge
Implement a small in-memory repository with `addStudent`, `getStudent`, `updateStudent` and `deleteStudent`. Prevent duplicate matric numbers.
