---
name: verify
description: Check a change in this repo actually works before calling it done
---

Try to break the change, don't just confirm it.

## Steps

1. `python3 -m http.server 8000` from the repo root.
2. open it in a browser, click through the changed feature, check the console for errors and a phone-width layout.
3. check every local link and image path you touched loads.

## Report

- what you ran and what it printed
- what you could not test: real phones and the deployed copy
