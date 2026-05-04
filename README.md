<img width="1920" height="1080" alt="Screenshot (192)" src="https://github.com/user-attachments/assets/9a684206-0fe7-45e0-9513-7e9186eab6d0" />
<img width="1920" height="1080" alt="Screenshot (190)" src="https://github.com/user-attachments/assets/6115fd85-5ad7-4c22-b654-d05342385a62" />
# Cursor Landing Page — HTML/CSS Recreation

A pixel-faithful desktop-only recreation of the [Cursor](https://cursor.com/) developer tool landing page, built with pure HTML and CSS.

## Sections Recreated

| # | Section | Status 

**Top Navigation Bar** — Logo, nav links, Download CTA, dark bg | ✅ |
**Hero Section** — Headline, description, CTA buttons, editor mockup | ✅ |
**Trusted By / Logos** — Row of company name logos | ✅ |
**Feature Sections (3 blocks)** — Tab, Agent, ⌘K with two-column layouts alternating | ✅ |
**Feature Cards Grid** — 6-card grid with icons | ✅ |
**Testimonials** — 4 quote cards with author names and roles | ✅ |
**Use Cases / Stories** — 3 cards with icon, label, short text | ✅ |
**Changelog / Updates** — 5 dated update entries | ✅ |
**Team / About** — Logo image + description + CTA buttons | ✅ |
**Final CTA** — Big heading + single download button | ✅ |
**Footer** — Brand, 4-column links, social icons, copyright | ✅ |

## Fonts Used

- **Geist** (sans-serif) — Vercel's open-source font, used on cursor.com for all UI text, headings, and body copy. Loaded from Google Fonts.
- **Geist Mono** — Used for code snippets, terminal output, keyboard shortcuts, and monospaced UI elements.

Fallbacks: `-apple-system, BlinkMacSystemFont, sans-serif` / `Fira Code, monospace`

## Colors Used

 Role | Hex | Name |
 Primary accent | `#F54E00` | International Orange (brand color) |
 Background | `#0a0a0a` | Near-black |
 Surface 1 | `#111111` | Dark surface |
 Surface 2 | `#1a1a1a` | Dark card |
 Surface 3 | `#26251E` | Rangitoto (brand color) |
 Text | `#e5e5e5` | Primary text |
 Muted text | `#888888` | Secondary text |
 Code bg | `#141414` | Editor background |
 Syntax: keywords | `#ff7b72` | Red |
 Syntax: functions | `#d2a8ff` | Purple |
 Syntax: strings | `#a5d6ff` | Light blue |
 Syntax: numbers | `#79c0ff` | Blue |
 Syntax: types | `#ffa657` | Orange |

Source: Brand colors verified at [brandfetch.com/cursor.com](https://brandfetch.com/cursor.com)

## Constraints Followed

- ✅ Pure HTML & CSS only
- ✅ No JavaScript
- ✅ No TailwindCSS
- ✅ No animations or tra<img width="1920" height="1080" alt="Screenshot (196)" src="https://github.com/user-attachments/assets/e064fff6-298c-4b06-9c08-f89f496602e3" />
<img width="1920" height="1080" alt="Screenshot (195)" src="https://github.com/user-attachments/assets/2dd166ad-8173-4659-b197-732f725da95b" />
<img width="1920" height="1080" alt="Screenshot (194)" src="https://github.com/user-attachments/assets/a8cbac86-2a94-4121-827d-66d3e51083e7" />
<img width="1920" height="1080" alt="Screenshot (193)" src="https://github.com/user-attachments/assets/e5805b49-28c4-4aeb-821b-de43bc7f6acc" />
nsitions beyond simple hover states
- ✅ Desktop-only layout (no responsive breakpoints)
- ✅ Semantic HTML5 elements 
- ✅ SVG icons inline (no external icon libraries)
- ✅ Editor mockup built entirely in HTML/CSS

## File Structure

```
cursor-landing/
├── index.html    # Full page structure
├── style.css     # All styles
└── README.md     # This file
```

## How to Run

Simply open `index.html` in any modern browser. No build step required.

```bash
open index.html
# or
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Design Notes

- The hero **editor mockup** is a pure CSS/HTML recreation showing a code editor with file tree, syntax-highlighted code, and an AI chat panel
- Feature section mockups show Tab autocomplete, Agent task tracking, and ⌘K inline editing
- All layouts use CSS Grid for precise two-column alignment
- The color system uses CSS custom properties (variables) for consistency
