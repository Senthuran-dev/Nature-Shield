# Nature Shield - Protecting Life on Land

> A multi-page static website built with pure HTML and CSS. The site raises awareness about sustainable land use, eco-friendly farming, biodiversity conservation, and mitigating land pollution.

---

## Project Overview

**Nature Shield** is a website project focused on protecting and preserving life on land by promoting sustainable practices, conserving biodiversity, and restoring ecosystems. The website provides educational articles, ecosystem tables, community project tracking, and interactive feedback forms.

---

## Project Structure

The project is structured with a modular approach to CSS and organized media assets.

```
nature-shield/
│
├── index.html                   # Welcome splash screen with auto-redirect
├── home.html                    # Main landing page with topics grid
├── volunteer.html               # Projects and volunteering information
├── table.html                   # Detailed ecosystems data table
├── team.html                    # About Us team member profiles
├── sitemap.html                 # SVG-based interactive sitemap
├── profile.html                 # User login and profile area
├── feedback.html                # Interactive user feedback form
│
├── pages/                       # Content Articles
│   ├── content-agriculture.html # Sustainable Land Use & Agriculture
│   ├── content-climate.html     # Climate Change & Land Degradation
│   ├── content-community.html   # Community Involvement in Conservation
│   └── content-waste.html       # Land Pollution & Waste Management
│
├── css/                         # Individual CSS files for each page
│   ├── global.css               # Shared styles (typography, header, footer, nav)
│   └── ...                      # Page-specific stylesheets
│
├── docs/validation/             # W3C validation screenshots
│
└── images/                      # Optimized image assets
```

---

## Key Features & Technical Highlights

- **Pure HTML5 & CSS3:** Relies purely on semantic HTML and modern CSS without frontend frameworks.
- **Responsive Design:** Utilizes CSS Flexbox and Grid, along with media queries, to ensure a seamless experience.
- **Interactive UI Elements:** Dynamic hover effects, sticky internal navigation menus, and an interactive Emoji rating system.
- **Accessible & Semantic:** Consistent use of ARIA attributes, standard heading hierarchies, proper form labels, and `alt` text for images.
- **Validation:** Code is strictly checked and compliant with W3C HTML and CSS validators.

---

## How to Run Locally

No build tools or server setups are required. This is a static site.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/nature-shield.git
   ```

2. **Navigate and Launch:**
   ```bash
   cd nature-shield
   ```
   Simply double-click `index.html` to open it in your default web browser.
