---
layout: post
title: "Bandit Level 29 → 30"
slug: level29
categories: [overthewire, bandit]
tags: [overthewire, bandit, git]
date: 2026-10-30
description: "The password is not in the main branch."
---
## Goal

The password is not in the main branch.

## Solution

```bash
git log --all -p
```

## What it teaches

`--all` includes every branch, not only the current one.
