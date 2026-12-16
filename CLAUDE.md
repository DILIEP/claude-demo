# CLAUDE.md

Guidance for Claude when working in this repository.

## Project overview

`claude-demo` is a small demo repository. It currently holds a static web page:

- `index.html` – a single page that shows a greeting heading.
- `README.md` – short project description.

There is no build step, package manager or test suite yet. Open `index.html` in a browser to view it.

## Branches

- `main` is the stable branch. Never commit or push to `main` directly.
- Do work on a feature branch and merge it into `main` through a pull request.
- The current development branch is `dsr-development`.
- Name new branches in lowercase with hyphens, for example `dsr-<short-topic>` or `feature/<short-topic>`.

## Commits

- Keep each commit focused on one change.
- Write the subject line in the imperative mood, under about 60 characters, with no trailing period.
  - Good: `Add Hello World index.html`, `Update greeting text`
  - Avoid: `updated stuff`, `fixes.`
- Add a body after a blank line when the reason for the change isn't obvious.

## Pull requests

- Open PRs against `main`.
- Give the PR a clear title and a one- or two-line description of what changed and why.
- Push follow-up commits to the same branch to update an open PR, rather than opening a new one.

## HTML and code style

- Use HTML5 with `<!DOCTYPE html>`, `lang="en"`, a UTF-8 charset and a viewport meta tag.
- Indent with 2 spaces.
- Keep pages self-contained unless a change clearly calls for separate CSS or JS files.
- Use lowercase file names with hyphens, such as `about-page.html`.

## Working rules for Claude

- Read the relevant files before changing them, and keep changes small and limited to what was asked.
- Don't delete branches, rewrite history or force-push without explicit approval.
- Don't commit secrets, API keys or credentials.
- Update this file when the project's structure or conventions change.
