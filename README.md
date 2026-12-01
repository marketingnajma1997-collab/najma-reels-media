# najma-reels-media

Public media host for [Najma Consultancy](https://www.najmaconsultancy.com) Instagram / Facebook / X Reels.

This repository contains only the Instagram-safe upload encodes (H.264 High L4.0, yuv420p, AAC-LC 44.1 kHz, typically 2–6 MB). It has no secrets, credentials, captions, or brand-kit source files.

Videos are grouped by schedule date (`media/YYYY-MM-DD/`). Buffer (and similar schedulers) should use a direct HTTPS URL that returns HTTP 200, a correct byte size, and a video-readable Content-Type.

Preferred URL forms to try, in order, after each push:

1. GitHub Pages: `https://marketingnajma1997-collab.github.io/najma-reels-media/media/YYYY-MM-DD/<file>.mp4`
2. raw.githubusercontent.com: `https://raw.githubusercontent.com/marketingnajma1997-collab/najma-reels-media/main/media/YYYY-MM-DD/<file>.mp4`
3. jsDelivr: `https://cdn.jsdelivr.net/gh/marketingnajma1997-collab/najma-reels-media@main/media/YYYY-MM-DD/<file>.mp4`
4. A GitHub Release asset URL, if a release is cut for that day

The form Buffer actually accepts is recorded in `/workspace/reels/ops/github-url-form.txt` on the ops box after a successful draft test.
