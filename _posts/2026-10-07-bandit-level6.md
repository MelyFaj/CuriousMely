---
layout: post
title: "Bandit Level 6 → 7"
slug: level6
categories: [overthewire, bandit]
tags: [overthewire, bandit, find]
date: 2026-10-07
description: "A 33-byte file owned by user bandit7 and group bandit6 is somewhere on the server."
---
## Goal

A 33-byte file owned by user `bandit7` and group `bandit6` is somewhere on the server.

## Solution

```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

## What it teaches

Redirecting stderr to `/dev/null` hides the permission errors from folders you cannot read.
