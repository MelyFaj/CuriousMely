---
layout: post
title: "Natas Level 4"
slug: natas4
categories: [overthewire, natas]
tags: [overthewire, natas, http-headers]
date: 2026-11-18
description: "The page only lets you in when you come from natas5."
---
## Goal

The page only lets you in when you come from natas5.

## Solution

```bash
# in dev tools > Network, edit and resend the request with this header:
Referer: http://natas5.natas.labs.overthewire.org/
# or with curl:
curl -u natas4:<password> -H 'Referer: http://natas5.natas.labs.overthewire.org/' http://natas4.natas.labs.overthewire.org/
```

## What it teaches

The `Referer` header comes from the client, so anyone can set it.
