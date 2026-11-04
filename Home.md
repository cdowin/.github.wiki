# .github

Default issue forms and the pull request template for every repo owned by `cdowin`. This repo is public.

## What GitHub does with it

GitHub applies these files to every repo that has none of its own. A repo with its own `.github/ISSUE_TEMPLATE/` or pull request template uses its own files instead.

## Issue forms

Blank issues are off. A reporter picks one form.

| Form | Use it for |
|---|---|
| Bug | Something does not work as it should. Labelled `bug`. |
| Feature | One outcome a player or reader can see. It sits in a milestone and holds tasks. |
| Idea | A thought that is not work yet. It waits in the backlog. Labelled `idea`. |
| Task | One step of a feature. One branch, one pull request. |

## Pull request template

- `Closes #`: one line per issue the PR finishes.
- What changed: one line per change.
- How it was checked: the checks run and their result.
- Release notes: what a player or reader sees. "None" for internal work.

## Shared actions

`actions/` holds composite actions that public repos can call:

- `cdowin/.github/actions/nightly-should-run@main`
- `cdowin/.github/actions/nightly-report@main`

## Where things live

- Repo: https://github.com/cdowin/.github

Source: .github README.md and pull_request_template.md, 2026-11-04.
