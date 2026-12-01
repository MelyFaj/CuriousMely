---
layout: post
title: "Bandit Level 3 → 4"
slug: level3
categories: [overthewire, bandit]
tags: [overthewire, bandit, filenames]
date: 2026-10-04
description: "The password is in a hidden file inside inhere."
---
## Goal

The password is in a hidden file inside `inhere`.

## Solution

```bash
ls -a inhere
cat ./inhere/...Hiding-From-You
```

## What it teaches

Names that start with a dot are hidden from plain `ls`.
