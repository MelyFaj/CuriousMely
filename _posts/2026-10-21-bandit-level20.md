---
layout: post
title: "Bandit Level 20 → 21"
slug: level20
categories: [overthewire, bandit]
tags: [overthewire, bandit, networking]
date: 2026-10-21
description: "A setuid program connects to a port you choose and returns the next password if it receives the current one."
---
## Goal

A setuid program connects to a port you choose and returns the next password if it receives the current one.

## Solution

```bash
# terminal 1
nc -l -p 22200
# type the current password when the connection arrives
# terminal 2
./suconnect 22200
```

## What it teaches

You can play the server side with `nc -l`. Two terminals let you see both ends.
