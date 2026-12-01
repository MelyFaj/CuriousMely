---
layout: post
title: "Bandit Level 4 → 5"
slug: level4
categories: [overthewire, bandit]
tags: [overthewire, bandit, filenames]
date: 2026-10-05
description: "Only one file in inhere is human-readable."
---
## Goal

Only one file in `inhere` is human-readable.

## Solution

```bash
file inhere/*
cat ./inhere/-file07
```

## What it teaches

`file` identifies content by its bytes, not its name.
