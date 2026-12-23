<div align="center">

<img src=".github/assets/header.svg" width="880" alt="epozivnica.org: digital invitations for weddings, christenings, and birthdays">

# epozivnica.org

**Digital invitations for weddings, christenings, and birthdays.**

A fast, dependency-free static web application for browsing invitation examples, viewing transparent packages, and submitting custom invitation orders directly via Google Apps Script.

![Hosted on GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-c5f467?labelColor=17191c&logo=github&style=flat-square)
![Runtime dependencies: 0](https://img.shields.io/badge/runtime%20dependencies-0-c5f467?labelColor=17191c&style=flat-square)

[Live Site](https://epozivnica.org/) · [Portfolio](https://pudar.me)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Previews](#previews)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [License & Credits](#license--credits)

## Overview

`epozivnica.org` is the production website for personalized digital event invitations delivered within 24 hours. Visitors can inspect live invitation styles, follow the step-by-step ordering flow, and submit event details without leaving the page.

## Features

- **Invitation showcase:** Interactive gallery of wedding, christening, and birthday examples (`uploads/`).
- **Clear ordering flow:** Step-by-step process overview and transparent package pricing.
- **Order submission:** Structured form capturing occasion, package, names, date, location, contact details, and notes, handled by a Google Apps Script email webhook.
- **Zero-dependency frontend:** Built with plain HTML, CSS, and Vanilla JavaScript and served via GitHub Pages with a custom domain (`CNAME`).

## Tech Stack

- **Frontend:** HTML5, CSS3 (`css/style.css`), Vanilla JavaScript (`js/main.js`)
- **Backend Integration:** Google Apps Script (order email notifications)
- **Hosting & SEO:** GitHub Pages (`CNAME`), `robots.txt`, `sitemap.xml`

## Previews

<div align="center">
  <img src=".github/assets/home.png" width="900" alt="epozivnica.org home page showing a wedding invitation preview next to the headline">
</div>

## Getting Started

### Prerequisites

- Any static HTTP server or modern web browser

### Installation

```bash
git clone https://github.com/dusanpudar/epozivnica.github.io.git
cd epozivnica.github.io
```

### Usage

Open `index.html` through a local static server. Every push to `main` is automatically published by GitHub Pages to [epozivnica.org](https://epozivnica.org/).

## Project Structure

```text
epozivnica.github.io/
├── css/
│   └── style.css           Layout, typography, and animations
├── js/
│   └── main.js             Navigation, gallery, modal, and order form
├── uploads/                Logos, favicons, and invitation previews
├── CNAME                   Custom domain configuration for GitHub Pages
├── index.html              Main landing page
├── robots.txt              Crawler rules and sitemap reference
├── sitemap.xml             Search engine URL index
└── README.md
```

## License & Credits

© [Dušan Pudar](https://pudar.me). All rights reserved.

---

Built with care.
