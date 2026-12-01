---
layout: post
title: "Natas Level 0"
slug: natas0
categories: [overthewire, natas]
tags: [overthewire, natas, page-source]
date: 2026-11-10
description: "The password is somewhere on this page."
---
## Goal

The password is somewhere on this page.

## Solution

```bash
curl http://natas0.natas.labs.overthewire.org/ -u natas0:<password>
# or view the page source in the browser
```

## What it teaches

HTML comments are sent to every visitor.
