# Suggested Data Model

## Student
- `id`: unique string
- `matricNumber`: unique string
- `fullName`: string
- `email`: string (sample only)
- `department`: string
- `level`: number

## Course
- `id`: unique string
- `courseCode`: unique string
- `title`: string
- `creditUnit`: positive integer
- `department`: string
- `semester`: string

## Registration
- `id`: unique string
- `studentId`: reference to Student
- `courseId`: reference to Course
- `registeredAt`: ISO date string

Enforce uniqueness for the pair `(studentId, courseId)` in the application. A production backend should enforce this rule at the database level too.

## Announcement
- `id`: unique string
- `title`: string
- `content`: string
- `category`: string
- `publishedAt`: ISO date string

## Relationships
- One student can have many registrations.
- One course can appear in many registrations.
- Each registration belongs to one student and one course.
