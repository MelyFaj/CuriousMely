---
layout: post
title: "Bandit Level 22 → 23"
slug: level22
categories: [overthewire, bandit]
tags: [overthewire, bandit, cron]
date: 2026-10-23
description: "Another cron job writes the password to a file whose name is computed."
---
## Goal

Another cron job writes the password to a file whose name is computed.

## Solution

```bash
cat /usr/bin/cronjob_bandit23.sh
echo I am user bandit23 | md5sum | cut -d ' ' -f 1
cat /tmp/<that hash>
```

## What it teaches

A predictable file name is guessable. Run the same expression the script runs.
