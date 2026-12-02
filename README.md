# Tiffin Rush: Food Delivery Website

A responsive static website for a food delivery app, built with HTML5 and CSS3 only.
Made for Web Dev I, Lab Assignment 5 (Capstone).

**Designed and built by Swastik.**

## Theme

Food Delivery App, with a home page, restaurant listings, a menu, and a contact form.

## Pages (4)

| File | Page | What it has |
| --- | --- | --- |
| index.html | Home | Hero banner, categories, offers, customer reviews |
| restaurants.html | Restaurants | Restaurant cards, how it works steps |
| menu.html | Menu | Filter buttons, dish cards with prices |
| contact.html | Contact | Labeled feedback form with required fields |

## Features

- Semantic HTML: header, nav, main, section, article, footer
- Skip to main content link on every page
- Navigation links that show the current page
- Hero banner with a fade-in animation
- Category, restaurant, and dish cards in CSS Grid
- Header and footer built with Flexbox
- Offers, reviews, and a form with labels and placeholders
- Footer with links, SVG social icons, and credit
- Hover effects and transitions on cards, buttons, and links

## Breakpoints

| Screen size | Layout |
| --- | --- |
| Desktop (above 1024px) | 4 restaurant cards, 6 categories, 3 menu columns |
| Tablet and laptop (up to 1024px) | 2 restaurant columns, 3 categories, 2 menu columns |
| Tablet (up to 768px) | Single-column grids, stacked header |
| Phone (up to 480px) | Smaller text and spacing |

## Project structure

```
tiffin-rush/
├── index.html
├── restaurants.html
├── menu.html
├── contact.html
├── style.css
├── README.md
└── images/
    ├── hero.jpg
    ├── restaurant1.jpg
    ├── restaurant2.jpg
    ├── restaurant3.jpg
    └── restaurant4.jpg
```

## How to run

1. Put your images in the `images` folder using the file names above.
2. Double-click `index.html` to open the site in your browser.
3. Use the menu at the top to move between pages.
4. Resize the window to check the responsive layout.
5. Or copy this link and try <= https://swastikgarg-code.github.io/Web-Dev-Capston-Using_Html-CSS-/ =>

To publish online (optional), upload the folder to GitHub and turn on GitHub Pages.

## Notes

- Compress images before adding them so the page loads quickly.
- The menu filter buttons show the active style only. They do not filter items yet.
- The contact form checks required fields in the browser but does not send messages.
