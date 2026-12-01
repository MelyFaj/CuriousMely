---
layout: post
title: "Natas Level 8"
slug: natas8
categories: [overthewire, natas]
tags: [overthewire, natas, encoding]
date: 2026-11-26
description: "The secret is stored encoded, and the encoding function is in the source."
---
## Goal

The secret is stored encoded, and the encoding function is in the source.

## Solution

```bash
# source: bin2hex(strrev(base64_encode($secret)))
# undo each step in reverse order:
echo <encoded value> | xxd -r -p | rev | base64 -d
# submit the result
```

## What it teaches

To undo a chain of encodings, apply the inverse steps in reverse order.
