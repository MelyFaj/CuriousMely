---
layout: post
title: "Bandit Level 28 → 29"
slug: level28
categories: [overthewire, bandit]
tags: [overthewire, bandit, git]
date: 2026-10-29
description: "The README says the password was removed. Look at the history."
---
## Goal

The README says the password was removed. Look at the history.

## Solution

```bash
cat README.md
git log -p
```

## What it teaches

`git log -p` shows each commit's diff, including lines that were later deleted.
