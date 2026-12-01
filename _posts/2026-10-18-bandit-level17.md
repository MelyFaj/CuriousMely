---
layout: post
title: "Bandit Level 17 → 18"
slug: level17
categories: [overthewire, bandit]
tags: [overthewire, bandit, text-processing]
date: 2026-10-18
description: "Two files, passwords.old and passwords.new. The password is the only line that changed."
---
## Goal

Two files, `passwords.old` and `passwords.new`. The password is the only line that changed.

## Solution

```bash
diff passwords.new passwords.old
```

## What it teaches

`diff` shows exactly what differs between two files.
