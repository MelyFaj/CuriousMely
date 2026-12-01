---
layout: post
title: "Bandit Level 19 → 20"
slug: level19
categories: [overthewire, bandit]
tags: [overthewire, bandit, privilege]
date: 2026-10-20
description: "Use a setuid binary to read the next password as another user."
---
## Goal

Use a setuid binary to read the next password as another user.

## Solution

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

## What it teaches

A setuid binary runs with its owner's rights, so anything it launches inherits them.
