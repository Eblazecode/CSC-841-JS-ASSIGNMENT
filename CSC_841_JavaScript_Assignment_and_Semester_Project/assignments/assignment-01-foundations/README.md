# Assignment 1 — JavaScript Foundations, Types and Control Flow

**Weight:** 10 marks  
**Mode:** Individual  
**Concepts:** Syntax, console, variables, data types, conversion, operators, conditions and loops.

## Scenario

The department needs a small command-line result processor to demonstrate basic programming logic before students move to browser applications.

## Tasks

### Task A — Student profile (10 marks)
Create a `student` object with:
- Full name
- Matriculation number
- Department
- Level
- Registration status
- Five course scores

Print a readable report using template literals.

### Task B — Data types and conversion (15 marks)
1. Declare examples of string, number, Boolean, undefined and null.
2. Create an array and an object.
3. Use `typeof` and `Array.isArray()` to inspect values.
4. Convert a numeric string to a number.
5. Demonstrate and explain `NaN`.
6. Demonstrate the difference between `==` and `===`.

### Task C — Result classification (20 marks)
Write a function or program that:
- Accepts a score from 0 to 100.
- Rejects values outside the range and non-numeric values.
- Classifies the score using a grading scale you clearly state.
- Prints a meaningful result.

Use this grading scale unless your lecturer specifies another:
- 70–100: A
- 60–69: B
- 50–59: C
- 45–49: D
- 0–44: F

### Task D — Loops and aggregation (25 marks)
Given an array of at least ten scores:
- Print every score.
- Calculate total and average.
- Count passes (50 and above) and failures (below 50).
- Find the highest and lowest score.
- Print all even numbers from 2 to 50 using a loop.

### Task E — Explanation (10 marks)
In `EXPLANATION.md`, explain:
1. Difference between `let` and `const`.
2. Primitive versus reference values.
3. Why strict equality is recommended.
4. Difference between `for`, `while` and `for...of`.
5. How your input validation works.

### Task F — Code quality and GitHub (20 marks)
- Organise code into logical files.
- Use meaningful names and comments where useful.
- Include a README with run instructions.
- Commit work progressively to GitHub.

## Required deliverables

```text
assignment-01-foundations/
├── README.md
├── src/
│   ├── student-profile.js
│   ├── data-types.js
│   ├── grade-classifier.js
│   └── score-analysis.js
└── EXPLANATION.md
```

## Acceptance criteria
- Code runs with Node.js 20+.
- Invalid scores are handled without crashing.
- Calculations are correct.
- The explanation is written in the student's own words.
- GitHub repository contains the source and meaningful commit history.

## Extension challenge
Support multiple students and print a class summary showing class average, highest-performing student and number of students passing.
