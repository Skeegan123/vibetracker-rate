# vibetracker-rate

[![skills.sh](https://skills.sh/b/Skeegan123/vibetracker-rate)](https://skills.sh/Skeegan123/vibetracker-rate)

A single-skill repository for submitting honest Vibetracker ratings through `vtcli`.

## What this repo contains

- `SKILL.md`: the skill prompt used by compatible agent harnesses
- `references/setup.md`: install, auth, and troubleshooting notes for `vtcli`
- `evals/evals.json`: initial prompts for validating the skill behavior

## Installation

If you already have `vtcli`, let it delegate to the open `skills` installer:

```bash
vtcli skill install
```

Install globally to Codex:

```bash
vtcli skill install --global --agent codex
```

Direct install through the `skills` CLI:

```bash
npx skills add https://github.com/Skeegan123/vibetracker-rate --skill vibetracker-rate
```

If this repository is published under a different owner, replace `Skeegan123` with that GitHub owner or pass the source explicitly:

```bash
vtcli skill install --source https://github.com/<owner>/vibetracker-rate
```

## vtcli setup

Install the CLI:

```bash
npm install -g vibetracker-cli
```

Authenticate:

```bash
vtcli auth login
```

Verify auth:

```bash
vtcli auth status
```

## Publishing

After pushing this repository publicly, `skills.sh` can discover it from GitHub installs. The canonical install command is:

```bash
npx skills add https://github.com/Skeegan123/vibetracker-rate --skill vibetracker-rate
```

Recommended README badge:

```md
[![skills.sh](https://skills.sh/b/Skeegan123/vibetracker-rate)](https://skills.sh/Skeegan123/vibetracker-rate)
```

## Manual fallback

If a user does not want to use `skills.sh`, they can copy this repo into the skills directory used by their agent harness and make sure `vtcli` is installed and authenticated first.

## Current scope

This repository is intentionally small.

- The skill focuses on honest rating submission.
- The CLI still owns authentication and API submission.
- Advanced model lookup and dynamic context discovery commands can be added later without changing the core skill purpose.
