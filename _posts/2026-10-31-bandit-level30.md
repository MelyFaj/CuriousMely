---
layout: post
title: "Bandit Level 30 → 31"
slug: level30
categories: [overthewire, bandit]
tags: [overthewire, bandit, git]
date: 2026-10-31
description: "The repository looks empty, but git stores more than commits."
---
## Goal

The repository looks empty, but git stores more than commits.

## Solution

```bash
git log --all -p
git tag
git show <tag name>
```

## What it teaches

Tags and other refs can hold data that a branch history never shows.
