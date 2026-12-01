---
layout: post
title: "Bandit Level 21 → 22"
slug: level21
categories: [overthewire, bandit]
tags: [overthewire, bandit, cron]
date: 2026-10-22
description: "A cron job runs as another user. Find out what it does."
---
## Goal

A cron job runs as another user. Find out what it does.

## Solution

```bash
ls /etc/cron.d/
cat /etc/cron.d/cronjob_bandit22
cat /usr/bin/cronjob_bandit22.sh
cat <the file the script writes in /tmp>
```

## What it teaches

Cron configs and scripts are readable, so read them to see what they write and where.
