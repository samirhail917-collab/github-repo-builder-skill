---
name: github-repo-builder-skill
description: Create polished GitHub repositories. Use for repo naming, README, licence, topics, .gitignore, structure, issues, CI and releases.
license: MIT
---

# GitHub Repo Builder Skill

## Workflow
1. Clarify purpose, audience, visibility (public/private) and licence (MIT default for open skills/tools).
2. Name: short, lowercase, hyphenated, searchable; description under 120 characters; add homepage if any.
3. Structure: README.md, LICENSE, .gitignore, src/ or docs/, examples/, tests/ as fitting; no secrets or large binaries.
4. README: title, one-line value, features, install, quick-start example, usage, configuration, contributing, licence; badges only if real.
5. Topics: 5-10 lowercase hyphenated tags; enable issues/discussions only if maintained.
6. Quality: CI workflow, issue/PR templates, code of conduct for community projects, semantic version tags and release notes.
7. Verify: clone-and-run test, links work, README renders, licence detected, repo visibility correct.

## Output format
Repo plan (name/description/topics), file tree, full file contents, then verification checklist.

## Rules
Never commit tokens/keys; respect rate limits when creating many repos; do not add fake stars, badges or claims.
