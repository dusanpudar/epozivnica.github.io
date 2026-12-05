<a href="https://epozivnica.org/"><img src=".github/assets/header.svg" width="100%" alt="epozivnica.org: digital invitations for weddings, christenings and birthdays. HTML, CSS, JavaScript, Google Apps Script, GitHub Pages. Live."></a>

<p>
  <a href="https://epozivnica.org/"><img alt="Live site" src="https://img.shields.io/badge/live-epozivnica.org-c5f467?style=for-the-badge&labelColor=17191c"></a>
  <img alt="Hosted on GitHub Pages" src="https://img.shields.io/badge/hosted%20on-github%20pages-c5f467?style=for-the-badge&logo=github&logoColor=c5f467&labelColor=17191c">
  <a href="https://pudar.me/"><img alt="Built by Dušan Pudar" src="https://img.shields.io/badge/built%20by-pudar.me-c5f467?style=for-the-badge&labelColor=17191c"></a>
</p>

<a href="https://epozivnica.org/"><img src=".github/assets/home.png" width="100%" alt="The epozivnica.org home page: a wedding invitation next to the headline"></a>

### `$ cat features.md`

```diff
+ Invitations for every occasion: weddings, christenings, birthdays and more
+ Example gallery, a step-by-step "how it works" and transparent pricing
+ Order form: occasion, package, names, date, location, contact and notes
+ Orders go to a Google Apps Script web app, which sends an email notification
+ Fast, dependency-free front end: plain HTML, CSS and JavaScript
```

### `$ tree`

```
.
├── index.html     every section of the site
├── css/style.css  layout, typography and animations
├── js/main.js     navigation, gallery, popup and the order form
├── uploads/       logo, favicons and example invitations
├── robots.txt     crawler rules and the sitemap location
├── sitemap.xml    the page list for search engines
└── CNAME          custom domain for GitHub Pages
```

### `$ deploy`

Every push to `main` is published by GitHub Pages at [epozivnica.org](https://epozivnica.org/).

<sub>Built and maintained by <a href="https://pudar.me/">Dušan Pudar</a>, Web / Frontend Developer from Belgrade.</sub>
