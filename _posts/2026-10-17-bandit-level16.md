---
layout: post
title: "Bandit Level 16 → 17"
slug: level16
categories: [overthewire, bandit]
tags: [overthewire, bandit, networking]
date: 2026-10-17
description: "Find which port between 31000 and 32000 speaks TLS and returns credentials."
---
## Goal

Find which port between 31000 and 32000 speaks TLS and returns credentials.

## Solution

```bash
nmap -p 31000-32000 localhost
cat /etc/bandit_pass/bandit16 | openssl s_client -connect localhost:<port> -quiet
```

## What it teaches

Scan to find open ports, then test each. The reply is a private key, so save it and `chmod 400` it.
