---
layout: post
title: "Bandit Level 13 → 14"
slug: level13
categories: [overthewire, bandit]
tags: [overthewire, bandit, ssh]
date: 2026-10-14
description: "There is no password this time, only a private SSH key for bandit14."
---
## Goal

There is no password this time, only a private SSH key for `bandit14`.

## Solution

```bash
ssh -i sshkey.private bandit14@bandit.labs.overthewire.org -p 2220
```

## What it teaches

Public-key login uses a private key file. SSH refuses keys that other users can read, so run `chmod 400` on it.
