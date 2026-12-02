# GitHub Submission Guide

## 1. Create your repository

Create a new GitHub repository. Recommended naming format:

`CSC841-JavaScript-2026-YourSurname-YourMatricNumber`

Example only:

`CSC841-JavaScript-2026-Ade-VER-CSC-001`

Set repository visibility to **Public** unless the lecturer gives a different instruction. Do not upload private information or credentials.

## 2. Clone or initialise

For a new local project folder:

```bash
git init
git branch -M main
git add .
git commit -m "chore: initialise CSC 841 JavaScript coursework"
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

If you created the repository with a README and cloned it:

```bash
git add .
git commit -m "chore: add coursework structure"
git push
```

Do not run `git init` in a repository you have already cloned.

## 3. Commit progressively

Use meaningful commits that describe actual work. Examples:

```bash
git add assignments/assignment-01
git commit -m "feat: complete JavaScript foundations assignment"

git add assignments/assignment-02
git commit -m "feat: implement functions and student data processing"

git add semester-project
git commit -m "feat: implement student registration workflow"

git add .
git commit -m "docs: complete project documentation and test evidence"
git push
```

Do not create misleading commits or rewrite history to make work appear older.

## 4. Required repository structure

Your GitHub repository must contain:

```text
CSC841-JavaScript-YourName/
├── README.md
├── REFERENCES.md
├── .gitignore
├── assignments/
│   ├── assignment-01-foundations/
│   ├── assignment-02-functions-data/
│   ├── assignment-03-dom-data-collection/
│   ├── assignment-04-modules-async/
│   └── assignment-05-api-security/
├── semester-project/
│   ├── README.md
│   ├── proposal/
│   ├── source/
│   ├── tests/
│   ├── screenshots/
│   └── documentation/
└── evidence/
    ├── commit-history/
    └── demonstration/
```

You may use a different internal application architecture if it is documented and meets the requirements.

## 5. Final submission

Submit **one GitHub repository URL** using the lecturer's designated submission channel. Include:
- Student full name and matric number in the repository README (do not expose other students' information).
- Course code and assignment/project title.
- Link to the live deployment, if deployment is required and available.
- A short note identifying the semester project.
- Confirmation that the lecturer has access to the repository.

Do not submit only a ZIP file, screenshots, or source code pasted into a document. GitHub is the required source-of-truth submission.

## 6. Final checks

```bash
git status
git log --oneline --decorate -10
git remote -v
```

Check that:
- The repository opens without requesting private access.
- No `node_modules`, `.env`, credentials or build artefacts are committed.
- README instructions are sufficient to run the application.
- All required files are committed and pushed.
- The latest commit appears on GitHub.
