---
layout: post
title: "Bandit Level 0 → 1"
slug: level0
categories: [overthewire, bandit]
tags: [overthewire, bandit, ssh]
date: 2026-10-01
description: "Log in over SSH on port 2220 as bandit0 and read the file in the home directory."
---
## Goal

Log in over SSH on port 2220 as `bandit0` and read the file in the home directory.

## Solution

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
cat readme
```

## What it teaches

SSH takes a port flag, and `cat` prints a file.
