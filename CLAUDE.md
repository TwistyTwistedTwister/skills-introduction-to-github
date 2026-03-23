# CLAUDE.md — AI Assistant Guide

## Repository Overview

This is a **GitHub Skills** interactive course repository: "Introduction to GitHub". It is a template-based, self-paced course that teaches learners the GitHub fundamentals (branching, committing, pull requests, merging) through guided hands-on activities. There is no application code — the repository is a course framework driven entirely by GitHub Actions workflows.

## Repository Structure

```
.
├── README.md                        # Main course instructions shown to learners (step-aware)
├── LICENSE                          # MIT License
├── .gitignore                       # Standard gitignore
├── images/                          # Screenshot images embedded in README and step docs
│   ├── code-tab.png
│   ├── create-branch-button.png
│   ├── main-branch-dropdown.png
│   ├── pull-request-branches.png
│   ├── compare-and-pull-request.png
│   ├── commit-full-screen.png
│   ├── create-new-file.png
│   ├── create-new-repository.png
│   ├── delete-branch.png
│   ├── Green-merge-pull-request.png
│   ├── my-profile-file.png
│   ├── profile-readme-example.png
│   └── Pull-request-description.png
└── .github/
    ├── dependabot.yml               # Monthly auto-updates for GitHub Actions
    ├── steps/                       # Markdown content injected into README per step
    │   ├── -step.txt                # Current step number (0–4 or X)
    │   ├── 0-welcome.md
    │   ├── 1-create-a-branch.md
    │   ├── 2-commit-a-file.md
    │   ├── 3-open-a-pull-request.md
    │   ├── 4-merge-your-pull-request.md
    │   └── X-finish.md
    └── workflows/                   # GitHub Actions — one per course step
        ├── 0-welcome.yml
        ├── 1-create-a-branch.yml
        ├── 2-commit-a-file.yml
        ├── 3-open-a-pull-request.yml
        └── 4-merge-your-pull-request.yml
```

## How the Course Works

### Step Tracking

The file `.github/steps/-step.txt` contains a single integer (0, 1, 2, 3, 4, or `X`) that tracks which step the learner is currently on. Workflows read this file to determine whether to execute.

### Step Progression

Each workflow uses `skills/action-update-step@v2` to advance the course. This action:
1. Updates `-step.txt` to the next step number
2. Rewrites `README.md` by splicing in the corresponding `.github/steps/<N>-<name>.md` content

Current step: **1** (as of last commit — learner needs to create branch `my-first-branch`)

### Workflow Trigger Matrix

| Workflow | Trigger Event | Required Step | Required Condition |
|----------|--------------|---------------|-------------------|
| `0-welcome.yml` | `push` to `main` | `0` | Not template repo |
| `1-create-a-branch.yml` | `create` (branch/tag) | `1` | Branch name == `my-first-branch` |
| `2-commit-a-file.yml` | `push` to `my-first-branch` | `2` | Not template repo |
| `3-open-a-pull-request.yml` | `pull_request` opened/reopened | `3` | Head branch == `my-first-branch` |
| `4-merge-your-pull-request.yml` | `push` to `main` | `4` | Not template repo |

All workflows also support manual `workflow_dispatch` triggering.

### The Learner Journey (4 Steps)

1. **Create a branch** — Create `my-first-branch` from `main`
2. **Commit a file** — Add any file to `my-first-branch`
3. **Open a pull request** — Open a PR from `my-first-branch` → `main`
4. **Merge the pull request** — Merge the PR; course completes

## Key Conventions

### Workflow Structure Pattern

Every workflow follows the same two-job pattern:
```yaml
jobs:
  get_current_step:       # Job 1: reads -step.txt, outputs current_step
  on_<step_name>:         # Job 2: runs only if step matches; calls action-update-step
    needs: get_current_step
    if: >-
      ${{ !github.event.repository.is_template
          && needs.get_current_step.outputs.current_step == <N> }}
```

The `!github.event.repository.is_template` guard prevents workflows from running on the template repository itself — only on learner forks.

### Step Content Files

Files in `.github/steps/` are pure Markdown fragments (no frontmatter). They are injected into `README.md` between `<header>` and `<footer>` tags by `action-update-step`.

### README.md Structure

```html
<header>
<!-- course title/intro -->
</header>

<!-- Step content injected here -->

<footer>
<!-- support links, license -->
</footer>
```

Do not edit the `<header>` or `<footer>` sections. Step content is managed automatically.

### Permissions

All workflows use minimal permissions:
```yaml
permissions:
  contents: write   # Required to update README and -step.txt
```

### Dependabot

GitHub Actions dependencies are updated monthly via Dependabot (see `.github/dependabot.yml`).

## Development Guidelines for AI Assistants

### What to modify safely
- `.github/steps/*.md` — Step instruction content
- `images/` — Course screenshots
- `README.md` header/footer sections
- `CLAUDE.md` — This file

### What to modify carefully
- `.github/workflows/*.yml` — Changing trigger conditions or step numbers breaks the course flow
- `.github/steps/-step.txt` — Manually editing this resets/advances learner progress

### What NOT to change
- The two-job workflow pattern (step gating logic)
- The `my-first-branch` branch name references — hardcoded across all workflows and step docs
- The `skills/action-update-step@v2` action call signatures

### Branch Strategy
- `main` — Stable course content; workflows gate on pushes here
- `my-first-branch` — The learner's working branch (created by learner action, not pre-existing)
- `claude/` prefix branches — AI assistant development branches (e.g., `claude/add-claude-documentation-GtdFl`)

### No Build/Test System

This repository has no package managers, build tools, linters, or test suites. There is nothing to install or run locally. All automation runs via GitHub Actions on push/PR events.
