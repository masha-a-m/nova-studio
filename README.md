# NOVA STUDIO — Creative Brand Landing Page

A modern, fully responsive landing page built for a creative studio brand. This design combines a sleek editorial aesthetic with smooth interactions, delivering a **Webflow-like premium feel** using only HTML, Tailwind CSS, and vanilla JavaScript.

## ✨ Live Preview Features

- **Fully responsive** – Looks stunning on desktop, tablet, and mobile devices.
- **Smooth parallax & hover effects** – Interactive cards, image scaling, and animated marquee.
- **Modern navigation** – Sticky blurred navbar with mobile hamburger menu.
- **Dynamic components** – Client logo marquee, testimonial cards, project gallery, and bold call-to-action sections.
- **Tailwind CSS powered** – Utility-first styling for fast customization and consistency.
- **No external dependencies** – Lightweight, font icons via Font Awesome, and clean JavaScript.

## 🚀 Tech Stack

| Technology    | Purpose                          |
|---------------|----------------------------------|
| HTML5         | Semantic structure               |
| Tailwind CSS  | Utility-first styling & layout   |
| JavaScript    | Mobile menu toggle + scroll effects |
| Font Awesome  | Icon library (v6)                |
| Google Fonts  | 'Inter' font family              |

## 📁 Project Structure

```
.
├── index.html          # Complete landing page (self-contained)
└── README.md           # Project documentation
```

> No build steps, no installation required — just open `index.html` in any modern browser.

## 🎨 Design Highlights

- **Hero section** with bold typography, animated badge, and immersive imagery.
- **Services grid** featuring hover-lift cards, smooth color transitions, and icon animations.
- **Project showcase** with overlay text on hover, reflecting a portfolio-first approach.
- **Scrolling brand marquee** (infinite loop) to build trust and showcase partners.
- **Testimonial section** with real user avatars and quotes.
- **Large CTA** with a dark contrasting block and subtle blur background effects.
- **Footer** organized with social links, sitemap, and contact info.

## 🛠️ Customization Guide

### 1. Changing Brand Assets

- **Logo** – Replace the `✦` inside the `.w-9.h-9` circle div or change the text "NOVA STUDIO".
- **Images** – All Unsplash URLs are inside `<img>` tags. Replace with your own asset paths.
- **Colors** – Modify Tailwind classes like `bg-black`, `text-white`, or customize the `tailwind.config.js` (inline using CDN config via `tailwind.config` object if needed).

### 2. Editing Content

- **Hero headline** – Update `<h1>` inside `.space-y-7`.
- **Services** – Each card has its own icon, heading, and description in the grid.
- **Projects** – Replace image `src` and overlay text in each `.group` div.
- **Testimonials** – Modify the quote text and author details.
- **Footer links** – Update `<ul>` lists with your actual URLs.

### 3. Interactive Behavior

- The mobile menu toggles via JavaScript (`mobile-menu-btn`).
- Navbar background intensifies on scroll.
- All external anchor links with `href="#"` can be replaced with real page URLs. For internal anchor links, use `#section-id` and the smooth scroll will work automatically.

## 📱 Responsive Breakpoints

Tailwind's default breakpoints are used:
- `md:` → tablet & desktop (768px)
- `lg:` → large screens (1024px)

Mobile-first design ensures the layout collapses gracefully on smaller devices.

## 🌟 Key Interactive Elements

| Element               | Interaction                                 |
|-----------------------|---------------------------------------------|
| Service Cards         | Lift effect + shadow + icon color change    |
| Project Images        | Scale on hover + dark overlay + title slide |
| Marquee               | Infinite auto-scroll animation (CSS)        |
| Navigation            | Sticky + background blur + responsive menu  |
| Buttons               | Scale, shadow, and hover transitions        |

## 🔧 Performance & Compatibility

- All images are loaded from Unsplash CDN (fast & optimized).
- Tailwind CDN is used for simplicity – for production, consider purging unused styles.
- Works on Chrome, Firefox, Safari, Edge (latest versions).
- No heavy libraries or jQuery – minimal vanilla JS ensures fast load times.

## 📄 License

This project is free for personal and commercial use. You may modify and redistribute as needed. Attribution is appreciated but not required.

## 📬 Credits

- **Design inspiration** – Webflow & modern creative agency trends.
- **Images** – Unsplash (random high-quality studio / tech visuals).
- **Icons** – Font Awesome Free CDN.
- **Font** – Google Fonts 'Inter'.

---

### 🧩 Quick Start

1. Download or clone the `index.html` file.
2. Open directly in any browser.
3. Customize text, images, and colors to match your brand.
4. Deploy to Netlify, Vercel, or any static hosting.

> **Pro tip**: To achieve a full Webflow-like CMS structure, you could later integrate this front-end with a headless CMS (like Sanity or Contentful).

---

**Built with ✦ by a creative mind — for studios that dare to stand out.**