# Local Shop One-Page HTML Starter

**A free, single-file one-page website for cafés, bakeries and small local shops.**
No build tools. No framework. No monthly fee. Open `index.html`, change a few lines, publish it free.

[![Live demo](https://img.shields.io/badge/▶_Live_demo-GitHub_Pages-2ea44f?style=for-the-badge)](https://big140730.github.io/local-shop-onepage-html-starter/)
[![Full 4-in-1 kit](https://img.shields.io/badge/Full_4--in--1_kit-$19-b4673a?style=for-the-badge)](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit)

![Maple & Crumb starter — desktop preview](screenshots/starter-desktop.jpg)

> **Live demo:** https://big140730.github.io/local-shop-onepage-html-starter/

---

## What's in this free starter

| File | What it is |
|---|---|
| `index.html` | The whole site in one file — layout, styles and a tiny bit of JS are inline |
| `assets/hero.webp`, `latte.webp`, `pastry.webp` | Fictional sample photos (AI-generated) — swap in your own with the same file names |
| `screenshots/` | Desktop + mobile previews of the starter, plus previews of the paid kit |

**Included in the free starter**

- Warm cream-and-caramel café/bakery design with a serif display headline (Fraunces + Inter via Google Fonts, with system-font fallbacks)
- Sticky header with a mobile hamburger menu (no library, ~15 lines of vanilla JS)
- Hero with call-to-action buttons and a floating "out of the oven" badge
- Three feature cards, a simple menu list with prices, and a dark "Visit us" card with opening hours
- Click-to-call phone link and Google Maps directions link
- Responsive at **390 px, 768 px and 1440 px** — zero horizontal overflow, zero console errors
- Semantic HTML and reduced-motion support

**Not included (that's in the paid kit)** — `config.json` editing, menu tabs, live "Open now" status, reviews, FAQ, photo lightbox, sticky mobile call bar, JSON-LD structured data and the other three templates.

---

## Quick start (3 steps, ~5 minutes)

1. **Get the files** — click **Code → Download ZIP**, or clone:
   ```bash
   git clone https://github.com/big140730/local-shop-onepage-html-starter.git my-shop
   ```
2. **Edit `index.html`** — open it in any text editor and search for `EDIT:`. Those are the only lines to change: shop name, tagline, menu items, hours, address, phone and links.
3. **Publish for free** — either drag the folder to [Netlify Drop](https://app.netlify.com/drop), or push it to GitHub and turn on **Settings → Pages → Deploy from branch → `main` / root**.

No coding needed. Double-click `index.html` to preview your changes locally before publishing.

### Where to edit

| What | Where |
|---|---|
| Shop name & tagline | `<header>` → `.brand` and the `<h1>` in `.hero` |
| Menu items & prices | `<!-- EDIT: your dishes, prices -->` → `.menu-list` |
| Address, phone, email, map link | `<!-- EDIT: address, phone, hours -->` → `.visit-info` (the map link appears twice: hero + visit) |
| Opening hours | `.hours-list` inside `.hours-box` |
| Colours | CSS variables at the top of `<style>` (`--cream`, `--caramel`, `--ink`, …) |
| Photos | replace the files in `assets/` (keep the same names) |

---

## Want all four templates?

The free starter is one lightweight café page. The full kit is a **4-in-1 one-page HTML kit** for local businesses and celebrations — every template is a single HTML file driven by a simple `config.json`, so you edit plain text instead of HTML.

### 👉 **[Get the 4-in-1 kit on Gumroad — $19](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit)**

| # | Template | Best for |
|---|---|---|
| 01 | **Café / Bakery** | cafés, bakeries, brunch spots, coffee bars |
| 02 | **Studio** | pilates, yoga, hair, nails, barber, small fitness studios |
| 03 | **Academy** | music, art, language, dance, tutoring, kids' classes |
| 04 | **Mobile Invitation** | wedding invitations + event invite preset (birthday, shower, anniversary) |

![Café template from the paid kit](screenshots/kit-preview-01-cafe.jpg)
![Studio template from the paid kit](screenshots/kit-preview-02-studio.jpg)
![Academy template from the paid kit](screenshots/kit-preview-03-academy.jpg)
![Mobile invitation template from the paid kit](screenshots/kit-preview-04-invitation.jpg)

**Free starter vs. Full 4-in-1 kit ($19)**

| | Free starter | Full 4-in-1 kit |
|---|:---:|:---:|
| Templates | 1 (café) | 4 (café, studio, academy, mobile invitation + event preset) |
| Edit via `config.json` (no HTML) | — | ✅ |
| Menu tabs, live "Open now" status, reviews, FAQ, lightbox | — | ✅ |
| Sticky mobile call / directions bar | — | ✅ |
| Invitation extras: envelope cover, countdown, RSVP, `.ics`, registry | — | ✅ |
| JSON-LD structured data (SEO) | — | ✅ |
| Written guides + printable quick-start PDF | — | ✅ `GUIDE.md` (EN), `GUIDE_KO.md` (KO), PDF |
| License | Free starter license | Commercial license, unlimited client projects |
| Price | Free | **$19** one-time |

**In the $19 kit:** 4 templates · sample `config.json`s · AI-generated sample photos · `GUIDE.md` (English, 22 KB) · `GUIDE_KO.md` (한국어) · 2-page `Quick-Start-Guide.pdf` · license · instant ZIP download (2.1 MB). Checked at 390 / 768 / 1440 px, no frameworks, no build step, free hosting on GitHub Pages or Netlify.

---

## More free starters

- **Beauty shop starter** — nail, lash & beauty studio one-pager with a service price list, booking form and map placeholder: [github.com/big140730/beauty-shop-onepage-starter](https://github.com/big140730/beauty-shop-onepage-starter) · [live demo](https://big140730.github.io/beauty-shop-onepage-starter/)
- **Fitness studio starter** — pilates & strength studio one-pager with a weekly timetable, membership pricing and free trial form: [github.com/big140730/fitness-studio-onepage-starter](https://github.com/big140730/fitness-studio-onepage-starter) · [live demo](https://big140730.github.io/fitness-studio-onepage-starter/)
- **Mobile invitation starter** — wedding / party / shop-opening invite with a live D-day countdown, timeline, gallery, address & gift copy buttons and RSVP form: [github.com/big140730/mobile-invite-onepage-starter](https://github.com/big140730/mobile-invite-onepage-starter) · [live demo](https://big140730.github.io/mobile-invite-onepage-starter/)
- **Café & bakery starter (this repo)** — [github.com/big140730/local-shop-onepage-html-starter](https://github.com/big140730/local-shop-onepage-html-starter) · [live demo](https://big140730.github.io/local-shop-onepage-html-starter/)

---

## Topics

`html-template` · `one-page-website` · `landing-page` · `small-business` · `mobile-invitation` · `cafe-website` · `responsive-template` · `static-site` · `github-pages` · `vanilla-js`

Browse more: [html-template](https://github.com/topics/html-template) · [one-page-website](https://github.com/topics/one-page-website) · [landing-page](https://github.com/topics/landing-page) · [small-business](https://github.com/topics/small-business) · [mobile-invitation](https://github.com/topics/mobile-invitation)

---

## License

The free starter (`index.html` and the files in this repository) is free for personal and commercial use, including client projects — modify it freely. Please don't resell or redistribute it as a template or starter kit. See [LICENSE](LICENSE).

All shop names, people, addresses, phone numbers, emails and prices in the demo are fictional. Sample photos were generated with AI for this project.

Fonts are loaded from Google Fonts under the SIL Open Font License 1.1 (Fraunces, Inter). An offline fallback stack is built in.

---

Made by [Hanjang Studio](https://bigdreamer52.gumroad.com/) · [Get the full 4-in-1 kit — $19](https://bigdreamer52.gumroad.com/l/local-shop-invite-html-kit) · [Beauty shop free starter](https://github.com/big140730/beauty-shop-onepage-starter) · [Fitness studio free starter](https://github.com/big140730/fitness-studio-onepage-starter) · [Mobile invitation free starter](https://github.com/big140730/mobile-invite-onepage-starter)
