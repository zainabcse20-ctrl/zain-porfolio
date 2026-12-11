# Zainab Personal Portfolio

A modern, responsive personal portfolio website built exclusively with **HTML5** and **CSS3** for **Zainab**, a Computer Science Engineering student and aspiring web developer.

## Features

- **100% HTML5 & CSS3 Only:** Zero JavaScript, no frameworks, no build tools, and no local server required.
- **Lavender & Purple Aesthetic:** Soft lavender gradients, crisp white surfaces, light purple accents, and deep purple contrast.
- **Sticky & CSS-Only Mobile Navigation:** Includes a personal `"Z"` monogram logo, smooth anchor scrolling, and a responsive CSS checkbox hamburger menu.
- **Complete Portfolio Sections:**
  - **Hero Section:** Introduction, circular profile frame, decorative CSS shapes, and call-to-action buttons.
  - **About Me:** Two-column layout with profile illustration and key academic/career highlights.
  - **Technical Skills:** Cards with CSS-only animated progress bars for HTML5, CSS3, Java, C Programming, JavaScript, and Git & GitHub.
  - **My Projects:** Four project cards with previews, tech tags, descriptions, and GitHub links.
  - **Education:** Vertical timeline with editable college, degree, branch, and academic year placeholders.
  - **Certifications & Achievements:** Clean cards for workshops, courses, and awards.
  - **Contact Section:** Contact details (Email, GitHub, LinkedIn) and a styled visual HTML/CSS contact form.
  - **Footer:** Social links, copyright information, and a back-to-top link.
- **Accessible & Responsive:** Semantic HTML5 landmarks, skip-to-content link, `alt` text, `:focus-visible` states, `prefers-reduced-motion` support, and media queries for desktop, tablet, and mobile.

## Project Structure

```text
zainab-portfolio-html-css/
├── index.html
├── style.css
├── README.md
└── images/
    ├── profile-hero.svg
    ├── profile-about.svg
    ├── project-portfolio.svg
    ├── project-sms.svg
    ├── project-solarsip.svg
    └── project-webdev.svg
```

## How to Open in Google Chrome

1. Open the `zainab-portfolio-html-css` folder in File Explorer.
2. Double-click `index.html` (or right-click `index.html` -> **Open with** -> **Google Chrome**).
3. No installation, `npm`, or development server is needed.

## Customization Guide

1. **Profile & Project Images:** Replace the `.svg` placeholder files inside `images/` with your own `.jpg`, `.png`, or `.svg` files and update the `src` paths in `index.html` if file extensions change.
2. **Project Repository Links:** Search `index.html` for `https://github.com/your-username/` and replace each URL with your actual GitHub repository links.
3. **Education & Certifications:** Update the bracketed placeholders (`[Your College / University Name]`, `[2023 – 2027]`, etc.) in the `#education` and `#certifications` sections of `index.html`.
4. **Contact Information:** Update `zainab.email@example.com`, `github.com/your-username`, and `linkedin.com/in/your-profile` in the `#contact` and `<footer>` sections.
5. **Contact Form Functionality:** The form in `#contact` is purely visual (HTML5 + CSS3). To receive real form submissions, set the `<form action="...">` attribute to a backend endpoint or a static form service such as Formspree or Web3Forms.
