---
layout: post
title: "Bandit Level 11 → 12"
slug: level11
categories: [overthewire, bandit]
tags: [overthewire, bandit, encoding]
date: 2026-10-12
description: "The text is rotated by 13 letters (ROT13)."
---
## Goal

The text is rotated by 13 letters (ROT13).

## Solution

```bash
tr 'a-zA-Z' 'n-za-mN-ZA-M' < data.txt
```

## What it teaches

ROT13 is its own inverse, and `tr` maps one character set onto another.
