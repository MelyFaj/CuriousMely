---
layout: post
title: "Bandit Level 10 → 11"
slug: level10
categories: [overthewire, bandit]
tags: [overthewire, bandit, encoding]
date: 2026-10-11
description: "The password is in data.txt as base64."
---
## Goal

The password is in `data.txt` as base64.

## Solution

```bash
base64 -d data.txt
```

## What it teaches

Base64 is an encoding, not encryption.
