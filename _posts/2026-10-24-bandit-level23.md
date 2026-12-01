---
layout: post
title: "Bandit Level 23 → 24"
slug: level23
categories: [overthewire, bandit]
tags: [overthewire, bandit, cron]
date: 2026-10-24
description: "A cron job runs every script in a spool directory as bandit24, then deletes it."
---
## Goal

A cron job runs every script in a spool directory as `bandit24`, then deletes it.

## Solution

```bash
# write a script that copies /etc/bandit_pass/bandit24 to a file you can read
# make the script and the output location accessible to others
cp a.sh /var/spool/bandit24/foo/
# wait for cron, then read the output file
```

## What it teaches

A job that executes files from a directory you can write to hands you its privileges.
