---
layout: post
title: "Bandit Level 2 → 3"
slug: level2
categories: [overthewire, bandit]
tags: [overthewire, bandit, filenames]
date: 2026-10-03
description: "The password is in a file whose name contains spaces."
---
## Goal

The password is in a file whose name contains spaces.

## Solution

```bash
cat ./'--spaces in this filename--'
```

## What it teaches

Quote names with spaces, or the shell splits them into separate arguments.
