# ☕ Coffee Bean

A single-page landing site for a fictional coffee shop, built with plain HTML and CSS and no frameworks, build step or JavaScript.

Coffee Bean is a front-end practice project from the Kredo IT Abroad web development course. It recreates a classic coffee-house storefront: a hero banner, product grids, a promotional banner, a reservation form and a detailed footer.

---

## Preview

Open `coffee-bean.html` in any modern browser. There is nothing to install.

```bash
git clone https://github.com/ThomasDelamort/CoffeeBean.git
cd CoffeeBean
start coffee-bean.html      # Windows
open coffee-bean.html       # macOS
xdg-open coffee-bean.html   # Linux
```

You can also serve it locally, for example with the VS Code **Live Server** extension or `npx serve .`.

---

## Page Sections

| # | Section | Anchor | What it shows |
|---|---------|--------|---------------|
| 1 | **Navigation** | `#Home` | Logo and in-page links to each section |
| 2 | **Hero** | `#Hero` | Full-width banner with the "Uniquely Fresh Taste" headline and a call-to-action button |
| 3 | **Showcase** | — | Two image cards with overlaid titles (seasonal flavours, bundles) |
| 4 | **Merchandise** | `#Merchandise` | 8-item product grid with name, rating and price |
| 5 | **Discount** | `#Discount` | Promo banner: "Member's Discounts up to 40%" |
| 6 | **On Sale** | `#OnSale` | 4-item sale grid |
| 7 | **Showcase 2** | — | Four more image cards in a 2 × 2 grid |
| 8 | **Reservation** | `#Reservation` | Two-column form: contact info, guests, date, time slot, requests, payment |
| 9 | **Footer** | — | Opening hours, latest posts, contact info, search, other locations |
| 10 | **Footer Bottom** | — | Logo, social icons, copyright |

---

## Design System

### Color Palette

| Swatch | Hex | Used for |
|--------|-----|----------|
| ![#c7a07a](https://placehold.co/16x16/c7a07a/c7a07a.png) | `#c7a07a` | Light tan: accents, subtitles, heading underlines |
| ![#96736b](https://placehold.co/16x16/96736b/96736b.png) | `#96736b` | Rosy brown: hero headline accent |
| ![#98756d](https://placehold.co/16x16/98756d/98756d.png) | `#98756d` | Logo |
| ![#312a26](https://placehold.co/16x16/312a26/312a26.png) | `#312a26` | Espresso: buttons, text shadows |
| ![#212121](https://placehold.co/16x16/212121/212121.png) | `#212121` | Body and nav text |
| ![#f2f2f2](https://placehold.co/16x16/f2f2f2/f2f2f2.png) | `#f2f2f2` | Light section backgrounds |
| ![#ffffff](https://placehold.co/16x16/ffffff/ffffff.png) | `#ffffff` | Base background, text over images |

### Typography

All three fonts load from Google Fonts.

| Font | Role |
|------|------|
| **Oswald** | Logo, headings, product names (uppercase, condensed) |
| **Raleway** | Subtitles, buttons, links, product details |
| **Roboto** | Navigation and hero paragraph |

### Layout

- Content is inset with **7.5% horizontal padding** on every section.
- Columns are built with **`float`** and percentage widths: 2-up showcases at 48.5%, 4-up product cards at 24%.
- Hero and discount banners use **`background-size: cover`** images.
- Showcase titles are **absolutely positioned** over their images, with a text shadow so they stay readable.

---

## Project Structure

```
CoffeeBean/
├── coffee-bean.html          # The entire page
├── css/
│   └── coffee-bean.css       # All styles (~430 lines)
└── images/
    ├── banner-bg.jpg         # Hero background
    ├── discount-img.jpg      # Discount banner background
    ├── footer-img.jpg
    ├── ads-img1–6.jpg        # Showcase cards
    ├── merch-img1–12.jpg     # Product photos
    ├── reservation-cards.png # Accepted card logos
    └── icon-fb/ig/tw.png     # Social icons
```

---

## Built With

- **HTML5**: semantic sections, accessible form labels, `alt` text on every image
- **CSS3**: floats, absolute positioning, `object-fit`, Google Fonts

---

## Known Limitations

This is a static practice build, so a few things are intentionally out of scope:

- **No responsive breakpoints.** The float layout is designed for desktop widths and there are no media queries yet.
- **Forms do not submit anywhere.** The reservation and search forms post to `#`. The card fields are for layout only and no data is collected or stored.
- **Placeholder links.** The "Read More", "View Products" and social links have empty `href`s.
- **Static ratings.** Star ratings are text placeholders (`*****`).

## Possible Next Steps

- [ ] Replace floats with Flexbox or CSS Grid and add mobile breakpoints
- [ ] Add a hamburger menu for small screens
- [ ] Use real star icons and add hover states to product cards
- [ ] Add form validation, and remove the card fields or connect a real payment provider
- [ ] Fix the typo "Thusday" in the opening-hours table

---

## Credits

Built as part of the **Kredo IT Abroad** web development training (© 2021). Images are course-provided assets for educational use.
