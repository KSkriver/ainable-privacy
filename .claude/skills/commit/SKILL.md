---
name: "commit"
description: "Commit pending changes in logical commits with Conventional Commits messages derived from git diff."
argument-hint: "Optional commit scope hint or message prefix (e.g. 'feat(wavelauncher)' or 'squash into one')"
compatibility: "Requires a git repository"
metadata:
  author: "local"
  source: "adapted from WaveLauncher commit skill"
user-invocable: true
disable-model-invocation: false
---

## User Input

```text
$ARGUMENTS
```

Consider user input before proceeding (if not empty). It may specify grouping strategy, scope prefix, or ask for a single squashed commit.

## Goal

Inspect all pending git changes, group them into logically cohesive commits, then stage and commit each group in sequence. Write commit messages in Conventional Commits style that match the project's existing commit history.

## Execution Steps

### 1. Gather context

Run these in parallel:

```sh
git status --short
git log --oneline -10
```

If there are no changes (clean working tree), report "Nothing to commit." and stop.

### 2. Diff each changed file

For every file listed by `git status --short`, read the diff:

```sh
git diff HEAD -- <file>          # for tracked modified files
git diff --cached -- <file>      # for already-staged files
```

For untracked new files, read the file directly with the Read tool. For binary files (PNG, WEBP), note size and path only.

Build a mental model of:
- **What changed** in each file (site home, product pages, legal pages, styles, images, config)
- **Which files logically belong together**

### 3. Group into logical commits

| Group trigger | Example files | Example commit type |
|---|---|---|
| Site home / shared layout | `index.html` | `feat(site)` / `fix(site)` |
| Shared stylesheet | `assets/style.css` | `style(site)` / `feat(site)` |
| Product page per app | `wavelauncher/index.html`, `wave-quick/index.html` | `feat(wavelauncher)` / `feat(wave-quick)` |
| Legal pages per app | `<app>/privacy/index.html`, `<app>/terms/index.html` | `docs(<app>)` / `docs(legal)` |
| Screenshots / images | `<app>/images/*.webp`, `*.png` | `chore(<app>)` / `feat(<app>)` |
| Hosting config | `CNAME`, `.nojekyll`, `404.html` | `chore(pages)` |
| Tooling / agent config | `CLAUDE.md`, `.claude/**`, `.gitignore` | `chore:` |

Rules:
- A change that spans both apps' legal pages with identical wording belongs in **one commit** (`docs(legal)`).
- A restructure that moves content (e.g. product page replaces old privacy page and privacy moves to `privacy/`) belongs in **one commit**, so no commit leaves a broken link.
- If `$ARGUMENTS` says "squash into one", put everything in a single commit.
- Never split a file across commits.

### 4. Determine commit message style

From the `git log` output in step 1, match the project's prefix pattern, subject length/casing and body usage. If history has no Conventional Commits, use plain Conventional Commits, lowercase subject, imperative mood.

### 5. Stage and commit each group

For each group, in sequence:

1. Stage only the files in this group: `git add -- <file1> <file2> ...` (include untracked files and deletions).
2. Write a commit message:
   - Subject line ≤ 72 chars, Conventional Commits type + scope
   - Body only when the "why" is non-obvious (e.g. a moved URL that must be updated in Play Console)
   - End with the `Co-Authored-By` trailer given in the current session's attribution instructions (the harness system reminder). If none is given, omit the trailer.
3. Commit using a heredoc:
   ```sh
   git commit -m "$(cat <<'EOF'
   <subject line>

   <optional body>

   <Co-Authored-By trailer>
   EOF
   )"
   ```
4. Verify with `git log --oneline -1`.

If a commit fails, stop and report the error — do not attempt subsequent commits.

### 6. Final report

Run `git log --oneline -<N>` where N equals the number of commits made, and display the result.

## Safety Rules

- **Never use `--no-verify`** unless the user explicitly requests it.
- **Never push, force-push** or rewrite history. Pushing is a separate, explicit user request — `main` is served live by GitHub Pages.
- **Warn before committing unreplaced placeholders**: grep staged files for `eksempel.dk`, `example.com` and `href="#play-store-link"`. List hits and ask whether to commit anyway.
- **Never commit secrets or local files**: `.claude/settings.local.json`, `.env`, `*.pem`, `*.key`. Warn and skip.
- **Never commit OS/editor junk**: `Thumbs.db`, `.DS_Store`, `desktop.ini`, `.vscode/` per-user files. Warn and skip.
- **Never `git add .` or `git add -A`** — always add specific file paths.

## Done When

- [ ] All pending changes committed in logical groups
- [ ] Commit messages match project style and Conventional Commits format
- [ ] Final `git log` output shown to user
