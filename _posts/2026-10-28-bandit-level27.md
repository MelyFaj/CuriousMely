---
layout: post
title: "Bandit Level 27 → 28"
slug: level27
categories: [overthewire, bandit]
tags: [overthewire, bandit, git]
date: 2026-10-28
description: "Clone a git repository over SSH and find the password."
---
## Goal

Clone a git repository over SSH and find the password.

## Solution

```bash
git clone ssh://bandit27-git@bandit.labs.overthewire.org:2220/home/bandit27-git/repo
cd repo
cat README
```

## What it teaches

git works over SSH, with the port in the URL.
