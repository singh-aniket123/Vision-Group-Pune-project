# Vision Group Pune – Website

A multi-page corporate website for **Vision Group Pune**, a construction and real estate company. The site showcases the company's project portfolio across multiple categories, along with an About page, image gallery, and contact page.

🔗 Live structure: static HTML/CSS/JS site — no backend or build step required.

## Features

- Responsive design built with **Bootstrap 5**
- Animated UI elements using **WOW.js** and **Animate.css**
- Sticky/collapsible navigation with a "Our Projects" dropdown
- Project portfolio pages split by category:
  - Bungalow & Residential Projects
  - Commercial Projects
  - Hospitality Projects
  - IT Construction Projects
  - Industrial Projects
  - Institutional Projects
  - Upcoming Projects
- Filterable **Gallery** page driven by a JSON-style data file (`js/gallery-data.js`)
- About Us and Contact pages
- Loading spinner and smooth-scroll interactions

## Project Structure

```
Vision Group/
├── index.html                          # Home page
├── about.html                          # About Us page
├── contact.html                        # Contact page
├── Gallery.html                        # Image gallery (filterable)
├── Bunglow & Residential Projects.html
├── Commercial Projects.html
├── Hospitality Projects.html
├── IT Construction Projects.html
├── Industrial Projects.html
├── Institutional Projects.html
├── Upcoming Projects.html
├── css/
│   ├── bootstrap.min.css
│   └── style.css                       # Custom site styles
├── js/
│   ├── main.js                         # Site interactions (spinner, navbar, etc.)
│   └── gallery-data.js                 # Gallery image/category data
├── lib/
│   ├── animate/                        # Animate.css library
│   ├── easing/                         # jQuery easing plugin
│   ├── waypoints/                      # Waypoints.js scroll library
│   └── wow/                            # WOW.js (scroll animations)
├── img/                                # General site images (logo, banners, carousel)
└── img-All/                            # Project images grouped by category
    ├── img-Bungalow/
    ├── img-Commercial/
    ├── img-Hospital/
    ├── img-Hotel/
    ├── img-Industrial/
    ├── img-Institutional/
    └── img-Residential/
```

## Tech Stack

| Layer            | Technology                                  |
|-------------------|----------------------------------------------|
| Markup            | HTML5                                         |
| Styling           | CSS3, Bootstrap 5, Google Fonts (Playfair Display, Roboto) |
| Icons             | Font Awesome 5, Bootstrap Icons               |
| Scripting         | jQuery, JavaScript (ES5)                      |
| Animations        | WOW.js, Animate.css, jQuery Easing            |
| Scroll utilities  | Waypoints.js                                  |

All third-party libraries are included locally in `lib/`, with a few CDN-hosted assets (Google Fonts, Font Awesome, Bootstrap Icons, Bootstrap CSS) linked in the `<head>` of each page.

## Getting Started

This is a static website with no dependencies to install or build step to run.

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>/Constra
   ```
2. Open `index.html` directly in your browser, **or** serve it locally for the best experience (some browsers restrict local file access for scripts):
   ```bash
   # Using Python
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000` in your browser.

## Customization

- **Site content/branding**: update text, logo (`img/logo.png`), and contact details directly in the relevant `.html` files.
- **Gallery images**: add or edit entries in `js/gallery-data.js` (category, image path, title, description) and drop the corresponding image into `img-All/img-<Category>/`.
- **Styling**: global theme tweaks go in `css/style.css`.

## Notes

- File and folder names contain spaces (e.g. `Bunglow & Residential Projects.html`) — keep this in mind if scripting deployments or links.
- No server-side code is included; forms (e.g. the contact form) will need a backend or a third-party form service to actually send submissions.

## License

Copyright 2026 Vision Group. All rights reserved. Designed By Bizzporto.com