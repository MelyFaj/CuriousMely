---
layout: post
title: "Bandit Level 1 → 2"
slug: level1
categories: [overthewire, bandit]
tags: [overthewire, bandit, filenames]
date: 2026-10-02
description: "The password is in a file called -."
---
## Goal

The password is in a file called `-`.

## Solution

```bash
cat ./-
```

## What it teaches

A bare `-` is read as stdin or an option. Prefixing `./` makes it a path.
