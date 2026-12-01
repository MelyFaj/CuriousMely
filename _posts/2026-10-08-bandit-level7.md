---
layout: post
title: "Bandit Level 7 → 8"
slug: level7
categories: [overthewire, bandit]
tags: [overthewire, bandit, text-processing]
date: 2026-10-08
description: "The password is next to the word millionth in data.txt."
---
## Goal

The password is next to the word `millionth` in `data.txt`.

## Solution

```bash
grep millionth data.txt
```

## What it teaches

`grep` searches big files so you do not have to read them.
