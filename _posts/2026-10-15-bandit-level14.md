---
layout: post
title: "Bandit Level 14 → 15"
slug: level14
categories: [overthewire, bandit]
tags: [overthewire, bandit, networking]
date: 2026-10-15
description: "Send the current level's password to port 30000 on localhost."
---
## Goal

Send the current level's password to port 30000 on localhost.

## Solution

```bash
cat /etc/bandit_pass/bandit14 | nc localhost 30000
```

## What it teaches

`nc` (netcat) opens a raw TCP connection, and a pipe feeds it input.
