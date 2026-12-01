---
layout: post
title: "Bandit Level 8 → 9"
slug: level8
categories: [overthewire, bandit]
tags: [overthewire, bandit, text-processing]
date: 2026-10-09
description: "The password is the only line in data.txt that appears exactly once."
---
## Goal

The password is the only line in `data.txt` that appears exactly once.

## Solution

```bash
sort data.txt | uniq -u
```

## What it teaches

`uniq` only compares adjacent lines, so sort first.
