---
layout: post
title: "Bandit Level 9 → 10"
slug: level9
categories: [overthewire, bandit]
tags: [overthewire, bandit, text-processing]
date: 2026-10-10
description: "The password is a human-readable string in data.txt, preceded by several = characters."
---
## Goal

The password is a human-readable string in `data.txt`, preceded by several `=` characters.

## Solution

```bash
strings data.txt | grep =
```

## What it teaches

`strings` pulls readable text out of binary data.
