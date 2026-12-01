---
layout: post
title: "Bandit Level 32 → 33"
slug: level32
categories: [overthewire, bandit]
tags: [overthewire, bandit, shell-escape]
date: 2026-11-02
description: "Every command you type is turned into UPPERCASE."
---
## Goal

Every command you type is turned into UPPERCASE.

## Solution

```bash
$0
whoami
cat /etc/bandit_pass/bandit33
```

## What it teaches

`$0` expands to the name of the current shell, so it escapes the uppercase filter and gives you a real shell.
