# Contributing Guidelines

## Branches

| Branch     | Purpose                      |
|------------|------------------------------|
| `main`     | Stable, working code only    |
| `frontend` | Combined frontend work       |
| `backend`  | Combined backend work        |

Never push directly to these three branches. Work in your own branch and open a pull request (PR).

## Folders

- Frontend team: edit only `frontend/`
- Backend team: edit only `backend/`

## Workflow

Backend members: replace `frontend` with `backend` below.

1. Get the latest code and create your branch:
   ```
   git switch frontend
   git pull
   git switch -c frontend-login-page
   ```
2. Make your change and test it.
3. Check what changed, then commit only your files:
   ```
   git status
   git diff
   git add path/to/your-file
   git commit -m "feat: add login page"
   ```
4. Push:
   ```
   git push -u origin HEAD
   ```
5. On GitHub, open a PR and set **base** to `frontend` or `backend`, not `main`.
6. After one approval, merge it and delete your branch.

Start commit messages with `feat:`, `fix:` or `docs:`.

## Rules for using AI tools

You are responsible for all code you submit, including AI-generated code.

- Never paste passwords, API keys, or real faculty or student data into an AI tool.
- Ask for one small change at a time, not a whole module.
- Give the AI the existing code and tell it which files it may change.
- Read the diff before committing. Undo changes you did not ask for.
- Do not add a library just because the AI suggested it. Ask in the group before adding it.
- Run the code. "The AI said it works" is not testing.
- If you cannot explain the code, do not submit it.

## Checklist

- [ ] Code tested
- [ ] Tests added/updated where appropriate
- [ ] Documentation updated where necessary
- [ ] No unnecessary changes (debug prints, unrelated formatting, large files)
- [ ] No secrets, credentials or private data committed
- [ ] PR is focused and reviewable

## If something goes wrong

Do not use `git push --force` or `git reset --hard`. If you have a merge conflict or are unsure, ask the team members through the group.