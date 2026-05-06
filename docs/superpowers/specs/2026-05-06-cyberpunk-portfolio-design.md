# Cyberpunk Glitch Portfolio - Design Spec

**Date:** 2026-05-06  
**Status:** Approved

## Overview

A single-page cyberpunk-themed personal portfolio with glitch art aesthetics. Pure HTML/CSS/JS, zero dependencies, one file.

## Requirements

- Single full-viewport page, all content visible without scrolling
- Glitch text effect on main title (RGB channel split via CSS)
- CRT scanline overlay + subtle background grid
- Neon corner decorations (magenta/cyan alternating)
- Bottom status bar for immersive detail
- Two CTA buttons (Projects, Contact) with neon border glow
- Social icon links (GitHub, Twitter, Email)
- Hover interactions: glitch shake on title, glow intensify on buttons
- Lightweight Canvas particle background
- Entrance animation on page load

## Tech Stack

- HTML5 + CSS3 + vanilla JavaScript
- Single file: `index.html`
- No frameworks, no build tools, no external fonts (system font stack)
- Canvas API for particle background

## Visual Spec

| Element | Detail |
|---------|--------|
| Background | `#08080f` deep dark |
| Primary accent | `#ff00ff` (magenta neon) |
| Secondary accent | `#00ffff` (cyan neon) |
| Text primary | `#ffffff` |
| Text muted | `#888888` |
| Scanlines | `repeating-linear-gradient`, 2px spacing, 8% opacity black |
| Grid | 40px squares, 3% opacity magenta lines |
| Font stack | `'Courier New', monospace` for main title; system-ui for body |

## Structure

```
┌─────────────────────────────────┐
│  ⅃ corner   ··· status bar ··· ⅃  │
│                                   │
│        [glitch] HELLO, I'M        │
│        [glitch] YOUR NAME         │
│        ─── gradient line ───      │
│        CREATIVE DEVELOPER         │
│                                   │
│     [PROJECTS]    [CONTACT]       │
│                                   │
│         GH    TW    EM            │
│                                   │
│  ⅃ corner   ═══ status ═══ ⅃ corner │
└─────────────────────────────────┘
```

## Interactions

1. **Glitch title hover** — Random RGB offset + brief horizontal shake (CSS `@keyframes`)
2. **Button hover** — Border glow intensifies, box-shadow expands, subtle scale
3. **Particle canvas** — 50-80 particles, slow float, mouse repulsion, neon color palette
4. **Page load** — Elements fade-slide up in staggered sequence (CSS animation-delay)
5. **Status bar** — Static decorative text, subtle left-right gradient animation on the bar itself

## File Structure

```
cc_test1/
└── index.html   (HTML + embedded CSS + embedded JS)
```

## Constraints

- Must work on modern browsers (Chrome, Firefox, Edge latest 2 versions)
- No scrollbar on 1920x1080 and above
- Min responsive behavior: content scales down gracefully to 375px width
- Total file size target: < 20KB
