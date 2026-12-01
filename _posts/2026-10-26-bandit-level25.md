---
layout: post
title: "Bandit Level 25 → 26"
slug: level25
categories: [overthewire, bandit]
tags: [overthewire, bandit, shell-escape]
date: 2026-10-26
description: "Log in as bandit26, whose login shell is not bash."
---
## Goal

Log in as `bandit26`, whose login shell is not bash.

## Solution

```bash
ssh -i bandit26.sshkey bandit26@bandit.labs.overthewire.org -p 2220
# make the terminal window very small so the text pages in `more`
# press v to open vim, then:
:e /etc/bandit_pass/bandit26
```

## What it teaches

`more` only pages when the text is longer than the screen. Its `v` key opens an editor, and an editor can read files.
