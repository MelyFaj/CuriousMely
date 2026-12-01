---
layout: post
title: "Natas Level 3"
slug: natas3
categories: [overthewire, natas]
tags: [overthewire, natas, robots-txt]
date: 2026-11-16
description: "There is nothing on the page, and the hint says not even search engines will find it."
---
## Goal

There is nothing on the page, and the hint says not even search engines will find it.

## Solution

```bash
# open /robots.txt
# it disallows /s3cr3t/ - open that directory and read users.txt
```

## What it teaches

`robots.txt` lists the paths the owner does not want crawled, which makes it a map.
