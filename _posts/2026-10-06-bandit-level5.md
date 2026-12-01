---
layout: post
title: "Bandit Level 5 → 6"
slug: level5
categories: [overthewire, bandit]
tags: [overthewire, bandit, find]
date: 2026-10-06
description: "A human-readable, 1033-byte, non-executable file is somewhere under inhere."
---
## Goal

A human-readable, 1033-byte, non-executable file is somewhere under `inhere`.

## Solution

```bash
find inhere/ -size 1033c -exec file {} +
```

## What it teaches

`find` filters on size (`c` means bytes) and can run a command on each match. The right file is the readable, non-executable one.
