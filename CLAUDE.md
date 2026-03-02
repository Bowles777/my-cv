# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a single-file HTML CV/resume (`luke-bowles-cv.html`). There is no build system, package manager, or dependencies — open the file directly in a browser.

## Architecture

Everything lives in one file:
- **CSS** (inline `<style>`) — CSS custom properties (`:root` vars) define the design tokens. Print styles via `@media print`.
- **HTML** — Structured as `.cv-page > .cv-header`, then `.cv-section` blocks for Employment, Skills, Education, and Extra-Curricular.
- **JavaScript** (inline `<script>`) — Two features:
  1. **Konami code detector** — listens for `↑↑↓↓←→←→BA`, lights up `.pip` indicators, then opens the easter egg overlay.
  2. **Snake game** — canvas-based (`#gc`, 480×288px), food items are tech keywords, triggered by the konami code. Hidden in print via `@media print`.

## Design Tokens

| Variable | Value | Usage |
|---|---|---|
| `--accent` | `#c8873a` | Section titles, bullet markers, tags hover |
| `--accent-dark` | `#a06b28` | Company names, contact links |
| `--green-bright` | `#4afa7b` | Snake game / easter egg theme |
| `--mono` | JetBrains Mono | Primary font throughout |
| `--bg` | `#f7f4ef` | Page background (warm off-white) |

## Content Sections

- **Header**: Name, role, contacts (Perth, phone, email, LinkedIn, GitHub)
- **Employment**: FinClear (Aug 2025–Present), DDC Manchester (Oct 2023–May 2025), FinClear Graduate (Nov 2021–May 2023)
- **Skills**: Languages, Frameworks, Testing, Tools & DevOps, Management/Design
- **Education**: BSc CS & Data Science — UWA (2020–2023), ATAR — Hale School (2014–2019)
- **Extra-Curricular**: Rugby, Water Polo, Travelling
