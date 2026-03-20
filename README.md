# Sahyog Foundation — NGO Website
## Complete Project Documentation

---

## 📁 Folder Structure

```
ngo-website/
│
├── index.html                  ← MAIN FILE (open this in browser)
│
├── css/
│   └── style.css               ← All styles (variables, layout, components, responsive)
│
├── sections/                   ← Modular HTML partials (reference copies)
│   ├── navbar.html             ← Sticky navigation with logo & hamburger
│   ├── hero.html               ← Full-width hero, tagline, CTA, stats
│   ├── about.html              ← About + Impact Ribbon
│   ├── projects.html           ← 6 project cards with progress bars
│   ├── gallery.html            ← Masonry image gallery with hover effects
│   ├── donate.html             ← Donation tiers + impact card
│   ├── testimonials.html       ← 3 testimonial cards
│   ├── contact.html            ← Contact info + form
│   └── footer.html             ← Footer with newsletter
│
└── README.md                   ← This file
```

---

## 🚀 How to Run

### Option 1 — Just open the file (simplest)
1. Download / unzip the folder
2. Double-click `index.html`
3. It opens directly in your browser — no server needed

### Option 2 — Live Server (recommended for development)
If you have VS Code:
1. Install the **Live Server** extension
2. Right-click `index.html` → **Open with Live Server**
3. Auto-reloads on every save

---

## 🎨 Design System

### Color Palette
| Token            | Hex       | Usage                          |
|------------------|-----------|--------------------------------|
| `--saffron`      | `#E8600A` | Primary accent, CTAs           |
| `--saffron-light`| `#F5873A` | Hero highlights                |
| `--saffron-pale` | `#FDF0E6` | Testimonials background        |
| `--green`        | `#1A7A4A` | Secondary accent, project tags |
| `--green-mid`    | `#2E9D63` | Progress bars, hover states    |
| `--green-light`  | `#E6F5EE` | Card backgrounds               |
| `--gold`         | `#C9A84C` | Stars, decorative elements     |
| `--deep`         | `#1A1A2E` | Footer, dark backgrounds       |
| `--charcoal`     | `#2D3142` | Body text                      |
| `--slate`        | `#5C6378` | Muted body text                |

### Typography
| Font                  | Weight         | Usage                  |
|-----------------------|----------------|------------------------|
| Playfair Display      | 400/600/700/900| Headings, section titles|
| DM Sans               | 300/400/500/600| Body, UI elements      |
| Tiro Devanagari Hindi | 400            | Hindi tagline in hero  |

---

## 📄 Sections Overview

| # | Section          | File                    | Description                                     |
|---|------------------|-------------------------|-------------------------------------------------|
| 1 | Navbar           | `sections/navbar.html`  | Sticky, transparent → white on scroll, mobile hamburger |
| 2 | Hero             | `sections/hero.html`    | Full-screen bg image, animated title, CTA, 3 stats |
| 3 | Impact Ribbon    | (in about.html)         | Dark band with 4 key metrics                   |
| 4 | About Us         | `sections/about.html`   | Image stack, Mission/Vision cards, value chips |
| 5 | Projects         | `sections/projects.html`| 6 cards with funding progress bars             |
| 6 | Gallery          | `sections/gallery.html` | CSS Grid masonry, hover overlays               |
| 7 | Donation         | `sections/donate.html`  | Tier selector + impact breakdown card          |
| 8 | Testimonials     | `sections/testimonials.html` | 3 cards with photos and star ratings      |
| 9 | Contact          | `sections/contact.html` | Info + form with validation feedback           |
| 10| Footer           | `sections/footer.html`  | 4-column layout, newsletter, trust badges      |

---

## ⚙️ JavaScript Features (inline in index.html)

1. **Navbar scroll effect** — transparent on hero, white + shadow when scrolled
2. **Mobile hamburger** — animated open/close with slide-in panel
3. **Scroll fade-in** — IntersectionObserver reveals `.fade-in` elements
4. **Donation tier picker** — active state + dynamic card amount update
5. **Contact form feedback** — submit success state with reset
6. **Active nav link** — highlights current section as you scroll

---

## 📱 Responsive Breakpoints

| Breakpoint | Layout changes                                        |
|------------|-------------------------------------------------------|
| `≤1024px`  | Projects → 2 cols, Footer → 2 cols, Gallery → 3 cols |
| `≤768px`   | All grids → 1 col, mobile nav panel, stacked hero stats |
| `≤480px`   | Gallery → 1 col, reduced font sizes, tighter padding |

---

## 🖼️ Images Used (Unsplash — Royalty Free)

All images are loaded directly from Unsplash CDN URLs. No local image files needed.

| Section          | Image Description                    |
|------------------|--------------------------------------|
| Hero background  | Children / community scene           |
| About main       | Children in classroom                |
| About secondary  | Community health worker              |
| Projects × 6     | Education, healthcare, women, trees, food, tech |
| Gallery × 8      | Mix of above                         |
| Testimonials × 3 | Portrait photos                      |

---

## ♿ Accessibility Features

- Semantic HTML5 (`<nav>`, `<section>`, `<article>`, `<footer>`, `<main>`)
- `aria-label` on all interactive elements
- `alt` text on every image
- `role="menubar"` / `role="menuitem"` on navigation
- `aria-expanded` on hamburger toggle
- `role="progressbar"` with `aria-valuenow` on project cards
- `role="img"` + `aria-label` on gallery items
- Keyboard-focusable gallery items (`tabindex="0"`)
- Form labels linked to inputs via `for`/`id`
- Color contrast ratios meet WCAG AA standards

---

## 🔧 Customization Guide

### Change NGO name
Search and replace `Sahyog Foundation` in `index.html`

### Change colors
Edit CSS variables in `css/style.css` (`:root` block at top)

### Add a new project
Copy any `<article class="project-card">` block in `index.html` and update content

### Replace images
Swap the Unsplash URLs with your own images or different Unsplash photos

### Add Google Analytics
Paste GA script before `</head>` in `index.html`

---

## 🏛️ NGO Details Used

- **Name:** Sahyog Foundation (सहयोग फाउंडेशन)
- **Address:** Plot No. 14, Nath Nagar, Paithan – 431 107, Aurangabad, Maharashtra
- **Phone:** +91 98765 43210
- **Email:** info@sahyogfoundation.org
- **Founded:** 2012
- **Reg. No:** MH/2012/0045678
- **Certifications:** 80G, 12A, FCRA

---

*Built with pure HTML5 + CSS3 — no frameworks, no dependencies.*
*© 2024 Sahyog Foundation. All rights reserved.*