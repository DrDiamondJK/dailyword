# Daily Word for Kids

A kid-friendly, 4-letter daily word guessing game built as a single-file static web app.

**Play online:** https://drdiamondjk.github.io/dailyword/

## Features

- **Daily Word Mode:** One new 4-letter word every day (deterministic local-date schedule), with progress and streak saved in `localStorage`.
- **Practice Mode:** Unlimited random 4-letter words for extra play without affecting the daily streak.
- **Kid-Friendly Design:** 101 curated 4-letter words, large readable tiles, color feedback (Green = right spot, Yellow = wrong spot, Gray = not in word), and gentle guardrails for eliminated letters.
- **Desktop & Mobile Friendly:** Works with both the on-screen keyboard and physical keyboards (`A–Z`, `Backspace`, `Enter`).

## Files

- `index.html` — Main self-contained game (HTML, CSS, JS).
- `dailyword.html` — Redirects to `index.html` to preserve legacy bookmarks.
