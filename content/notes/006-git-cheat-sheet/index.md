---
title: "Git Cheat Sheet"
date: 2026-12-19
lastmod: 2026-12-19
summary: "Some basic and useful git commands."
tags:
  - field-notes

content:
  format: "note"
  status: "draft"
  original_date: null

editorial:
  proposition:
    - "cool-code"
  series: null
  issue: null
  featured: false

visual:
  accent: "quiet"
  headline_scale: "small"
  opening_alignment: "left"
  hero: ""
  hero_alt: ""
  hero_treatment: "raw"
  invert_opening: false

archive:
  start_year: null
  end_year: null
  locations: []
  people: []

seo:
  description: ""
  image: ""
  canonical: ""
---

## Track Remote Branches

```bash
git fetch origin
git switch --track origin/branch-to-track
```

A different local branch name can be set.
```bash
git switch -c local-branch --track origin/branch-to-track
```

### Sanity Check

```bash
git branch -vv
```

## Delete Branches

### Local

```bash
git switch main
git branch -d local-branch
```

Force deletion to discard changes

```bash
git branch -D local-branch
```

### Remote
```bash
git push origin --delete remote-branch
```

Verify the deletion

```bash
git branch -a
```

If any stale remote references remain, prune.
```bash
git fetch origin --prune
```

## Diffs

To see all differences between current and previous commit.

```bash
git diff HEAD~1 HEAD
```

Show only the files that changed.

```bash
git diff --name-only HEAD~1 HEAD
```

Summary of changes per file.

```bash
git diff --stat HEAD~1 HEAD
```

Show changes for a specific file.

```bash
git diff HEAD~1 HEAD -- path/to/file
```
