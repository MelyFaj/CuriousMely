---
layout: post
title: "Natas Level 2"
slug: natas2
categories: [overthewire, natas]
tags: [overthewire, natas, directory-listing]
date: 2026-11-14
description: "There is nothing on the page, but it loads an image."
---
## Goal

There is nothing on the page, but it loads an image.

## Solution

```bash
# the source references files/pixel.png, so open /files/
# a users.txt file is listed there
```

## What it teaches

Image paths reveal directories, and directory listings reveal files.
