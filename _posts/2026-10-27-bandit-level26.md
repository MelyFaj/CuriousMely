---
layout: post
title: "Bandit Level 26 → 27"
slug: level26
categories: [overthewire, bandit]
tags: [overthewire, bandit, shell-escape]
date: 2026-10-27
description: "From the same vim session, get a shell and use the setuid bandit27-do binary."
---
## Goal

From the same vim session, get a shell and use the setuid `bandit27-do` binary.

## Solution

```bash
:set shell=/bin/bash
:shell
./bandit27-do cat /etc/bandit_pass/bandit27
```

## What it teaches

Vim can run a shell, and `:set shell=` chooses which one.
