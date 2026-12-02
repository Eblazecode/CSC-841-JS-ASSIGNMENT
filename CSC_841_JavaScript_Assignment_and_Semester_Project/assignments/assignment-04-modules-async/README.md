# Assignment 4 — ES Modules and Asynchronous JavaScript

**Weight:** 10 marks  
**Mode:** Individual  
**Concepts:** Modules, callbacks, call stack, event loop, tasks, microtasks, Promises, async/await and concurrency.

## Scenario

A student dashboard needs to load profile information, course registration information and announcements. These operations are asynchronous and should not freeze the interface.

## Tasks

### Task A — ES modules (10 marks)
Split your code into at least four modules. Use named exports/imports and at least one default export. Explain the responsibility of each module.

### Task B — Event loop investigation (15 marks)
Create at least three examples mixing synchronous logs, `setTimeout`, Promise callbacks and async functions. Predict the output before running each example, then explain the observed order.

### Task C — Promises (20 marks)
Create a Promise-based mock service that:
- Resolves student profile data after a delay.
- Can reject to simulate a service failure.
- Supports `.then()`, `.catch()` and `.finally()`.

### Task D — async/await (20 marks)
Rewrite the service usage with async/await and handle failures using try/catch/finally. Show loading and completion states in the browser interface.

### Task E — Concurrency and race conditions (20 marks)
- Load profile, courses and announcements concurrently using `Promise.all`.
- Explain when `Promise.allSettled` is more suitable.
- Simulate two search requests completing out of order.
- Prevent stale results from overwriting newer results using AbortController or a request identifier.

### Task F — Documentation and GitHub (15 marks)
Include output observations, run instructions and a clear Git history.

## Required deliverables

```text
assignment-04-modules-async/
├── README.md
├── index.html
├── src/
│   ├── main.js
│   ├── services/
│   │   └── mock-api.js
│   ├── features/
│   │   ├── profile.js
│   │   ├── courses.js
│   │   └── announcements.js
│   └── examples/
│       ├── event-loop-01.js
│       ├── event-loop-02.js
│       └── race-condition.js
└── EXPLANATION.md
```

## Extension challenge
Add retry with a limited number of attempts and exponential backoff. Explain why retries should not be applied blindly to every HTTP method or error.
