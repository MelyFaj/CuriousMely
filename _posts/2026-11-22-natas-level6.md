---
layout: post
title: "Natas Level 6"
slug: natas6
categories: [overthewire, natas]
tags: [overthewire, natas, source-code]
date: 2026-11-22
description: "A form asks for a secret, and the page source is linked."
---
## Goal

A form asks for a secret, and the page source is linked.

## Solution

```bash
# the source includes includes/secret.inc
# open /includes/secret.inc and read the secret
# submit it in the form
```

## What it teaches

Files under the web root are served like any other page, even when they hold secrets.
