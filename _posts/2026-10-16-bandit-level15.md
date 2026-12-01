---
layout: post
title: "Bandit Level 15 → 16"
slug: level15
categories: [overthewire, bandit]
tags: [overthewire, bandit, networking]
date: 2026-10-16
description: "Send the current password to port 30001 on localhost using TLS."
---
## Goal

Send the current password to port 30001 on localhost using TLS.

## Solution

```bash
cat /etc/bandit_pass/bandit15 | openssl s_client -connect localhost:30001 -quiet
```

## What it teaches

`openssl s_client` is netcat with TLS.
