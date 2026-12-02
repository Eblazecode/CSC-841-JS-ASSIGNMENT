# Assignment 5 — APIs, Error Handling, Storage, Security and Performance

**Weight:** 10 marks  
**Mode:** Individual

## Scenario

Extend a student application so it can communicate with a web API, handle failures, persist non-sensitive preferences and remain responsive.

## Tasks

### Task A — HTTP and Fetch (20 marks)
Use a public test API or a lecturer-provided mock API. Implement:
- GET a collection.
- GET one item.
- POST a JSON object to a test endpoint.
- Check `response.ok` and handle non-2xx responses.
- Display loading, empty, success and error states.

Do not use confidential keys or real personal data.

### Task B — Cancellation and request handling (10 marks)
Use AbortController to cancel a request when a new search begins or the user leaves the relevant view. Explain AbortError handling.

### Task C — JSON and storage (15 marks)
- Convert objects to JSON and parse JSON.
- Store a non-sensitive user preference in localStorage.
- Handle malformed stored JSON.
- Explain the difference between localStorage, sessionStorage and IndexedDB.

### Task D — Error handling and tests (15 marks)
Create meaningful error handling and automated tests for validation or data transformation. Test success, invalid input and failure cases.

### Task E — Security analysis (20 marks)
Write a short security review covering:
- XSS and safe DOM rendering.
- Why frontend secrets cannot be kept confidential.
- Why client-side validation is not sufficient.
- CORS and the role of server response headers.
- Why localStorage should not hold passwords or sensitive tokens.
- Server-side authentication and authorisation.

### Task F — Performance (10 marks)
Implement debounce for a search field and explain how it reduces unnecessary requests. Implement or explain throttle and identify a suitable use case.

### Task G — Documentation and GitHub (10 marks)
Document test commands, limitations and references.

## Required deliverables

```text
assignment-05-api-security/
├── README.md
├── src/
│   ├── api-client.js
│   ├── storage.js
│   ├── debounce.js
│   └── safe-render.js
├── tests/
├── security-review.md
└── screenshots/
```

## Extension challenge
Compare polling, long polling and WebSockets. Recommend an approach for a live notification feature and justify your choice.
