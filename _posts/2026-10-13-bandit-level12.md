---
layout: post
title: "Bandit Level 12 → 13"
slug: level12
categories: [overthewire, bandit]
tags: [overthewire, bandit, encoding]
date: 2026-10-13
description: "data.txt is a hexdump of a file that was compressed many times."
---
## Goal

`data.txt` is a hexdump of a file that was compressed many times.

## Solution

```bash
xxd -r data.txt | gunzip -c | bunzip2 -c | gunzip -c | tar -xOf - | tar -xOf - | bunzip2 -c | tar -xOf - | gunzip -c
# add '| file -' after any step to see what comes next
```

## What it teaches

At every layer, run `file` to learn the format, then pick the matching tool.
