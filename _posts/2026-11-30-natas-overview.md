---
layout: post
title: "OverTheWire Natas: overview"
slug: overview
categories: [overthewire, natas]
tags: [overthewire, natas, overview]
date: 2026-11-30
description: "The first nine Natas levels all make one point: whatever the browser receives, the visitor controls."
---
Natas teaches web security one server-side mistake at a time. I am still working through it. Each level so far has its own page, and passwords and flags stay out of every one.

## What the early levels have in common

- **Whatever the browser receives is public.** Comments, image paths and linked scripts are all visible.
- **`robots.txt` is a map, not a lock.** It lists exactly where the owner would rather you did not look.
- **Headers and cookies belong to the client.** A visitor can set `Referer` or change `loggedin=0` to `1`.
- **Files under the web root are served.** An include file holding a secret is just another page.
- **A parameter that picks a file must be allow-listed.** Otherwise it can point at any file the server can read.
- **Encoding is not protection.** A chain of base64, reverse and hex is undone by reading the source.

Start with [Natas Level 0]({{ '/posts/overthewire/natas/natas0/' | relative_url }}) or browse the [natas tag]({{ '/tags/' | relative_url }}#natas).
