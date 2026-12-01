---
layout: post
title: "Natas Level 5"
slug: natas5
categories: [overthewire, natas]
tags: [overthewire, natas, cookies]
date: 2026-11-20
description: "The page says you are not logged in."
---
## Goal

The page says you are not logged in.

## Solution

```bash
# dev tools > Storage > Cookies
# change loggedin from 0 to 1, then reload
```

## What it teaches

A cookie is user-controlled, so it cannot be the only proof of login.
