# TIO Lab Website

Static website for the **Theory of Intelligent Optimization (TIO) Lab** at Harbin Institute of Technology, Shenzhen.

## Live Site

Hosted on GitHub Pages: `https://zhengwj13.github.io/tio-lab-website`

## About

TIO Lab investigates the theoretical foundations of evolutionary computation and black-box optimization, with a focus on rigorous runtime analysis and the design of efficient algorithms.

## Structure

- `index.html` — main lab page
- `weijie-zheng.html` — PI personal homepage (full CV, publications, service)
- `assets/css/style.css` — global styles
- `assets/css/page.css` — personal page styles
- `assets/js/main.js` — mobile nav & smooth scroll
- `assets/images/tio-logo.png` — lab logo

## Local Preview

Open `index.html` directly in a browser, or run a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Updating Content

Most content is plain HTML and can be edited directly:

- Lab publications: `<section id="publications">` in `index.html`
- Team members: `<section id="team">` in `index.html`
- PI personal info & full publication list: `weijie-zheng.html`
- Contact info: `<section id="contact">` in both pages

## License

© 2026 TIO Lab. All rights reserved.
