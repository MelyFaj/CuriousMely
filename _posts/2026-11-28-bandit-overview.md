---
layout: post
title: "OverTheWire Bandit: overview"
slug: overview
categories: [overthewire, bandit]
tags: [overthewire, bandit, overview]
date: 2026-11-28
description: "What the 34 Bandit levels teach, grouped by theme, with links to every level."
---
Bandit is a ladder of Linux challenges, and each level teaches one idea. I finished all of them. Each level has its own page with the commands I used and the concept behind them. Passwords are not published, because the point of the game is to find them yourself.

## Themes

- **Filenames that fight the shell** (levels 0–4): dashes, spaces and hidden files.
- **Finding things** (5–6): `find` with size, owner and group filters.
- **Text and encodings** (7–12, 16): `grep`, `sort | uniq`, `strings`, base64, ROT13 and layered compression.
- **Networking** (13–16, 19): SSH keys, `nc`, `openssl s_client` and `nmap`.
- **Privilege** (18–23): setuid binaries and cron jobs.
- **Brute force and shell escapes** (24–26, 32): a four-digit pin, `more` and vim.
- **Git** (27–31): history, branches, tags and forced adds.

## Habits that helped

Read the level goal twice, keep a command log, and write down *why* each command worked. The log you keep is the notes you will want later.

Browse the levels from the [All Posts]({{ '/posts/' | relative_url }}) page, or filter by the [bandit tag]({{ '/tags/' | relative_url }}#bandit).
