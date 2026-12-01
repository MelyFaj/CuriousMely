---
layout: post
title: "Bandit Level 31 → 32"
slug: level31
categories: [overthewire, bandit]
tags: [overthewire, bandit, git]
date: 2026-11-01
description: "Push a file named key.txt with the given content to the master branch."
---
## Goal

Push a file named `key.txt` with the given content to the `master` branch.

## Solution

```bash
echo 'May I come in?' > key.txt
git add -f key.txt
git commit -m "add key"
git push origin HEAD:master
```

## What it teaches

A `.gitignore` rule blocks `git add` unless you force it. `HEAD:master` pushes your current commit to the remote branch.
