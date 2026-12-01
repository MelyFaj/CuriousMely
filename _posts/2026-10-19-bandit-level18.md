---
layout: post
title: "Bandit Level 18 → 19"
slug: level18
categories: [overthewire, bandit]
tags: [overthewire, bandit, ssh]
date: 2026-10-19
description: "A modified .bashrc logs you out on login. Read the readme anyway."
---
## Goal

A modified `.bashrc` logs you out on login. Read the readme anyway.

## Solution

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

## What it teaches

SSH can run a single command without starting an interactive shell, which skips the logout trap.
