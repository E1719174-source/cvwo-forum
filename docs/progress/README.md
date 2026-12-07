# Daily progress on GitHub

Create one dated Markdown file per study day, for example 2026-12-08.md. Record actual work, including incomplete attempts. A planning entry is not evidence that a feature works.

Use this template:

```markdown
# YYYY-MM-DD
## Goal
## What I learned
## What I built or changed
## Verification and evidence
## Problems and how I investigated them
## AI assistance and what I verified myself
## Interview practice
Question:
My explanation:
## Next session
```

Commit meaningful work after reviewing the diff. Suggested messages: `docs: record HTTP learning`, `feat: list topics from database`, `fix: enforce comment ownership`.

Once the project has its own repository and an origin remote, the usual workflow from the project directory is:

```sh
git status
git diff
git add <specific-files-you-reviewed>
git diff --cached
git commit -m "docs: record today's learning"
git push
```

Replace the placeholder with real paths. Do not run the commands blindly from the parent workspace: it contains unrelated projects. Never commit passwords, tokens, real .env files, or your matriculation number to a public repository. Publishing a log requires committing and pushing it; creating a local file alone does not publish it to GitHub.
