# Xu Weiying — Data Science Portfolio

A single-page data science portfolio prepared for CISC7204 at the University of Macau. It presents the semester HDB analysis, Assignment 01 (Steam reviews) and Assignment 02 (student performance), with direct links to their public repositories.

## Live site

https://xuweiying.github.io/data-science-portfolio/

## Local development

```bash
npm install
npm run dev
```

The Vite development script accepts forwarded arguments, for example:

```bash
npm run dev -- --host 127.0.0.1 --port 7100
```

## Build check

```bash
npm run build
```

The public GitHub Pages site uses the repository root directly; `.nojekyll` disables Jekyll processing. The Vite build is an additional validation step and writes an ignored `dist/` directory.

## Project links

- [HDB Resale Price Analysis](https://github.com/XUWEIYING/hdb-resale-price-analysis)
- [Steam Positive Review Analysis](https://github.com/XUWEIYING/steam-review-analysis)
- [Student Academic Performance Analysis](https://github.com/XUWEIYING/student-performance-analysis)

## Structure

```text
├── index.html            # Semantic portfolio content
├── src/style.css         # Responsive layout, tokens and interaction states
├── src/main.js           # Minimal Vite entry point
├── assets/               # Optimised WebP versions of the project charts
├── package.json          # Local development and build commands
├── .nojekyll             # Static GitHub Pages publishing
└── README.md
```

All project figures come from the linked coursework repositories. Pair and team authorship, individual roles, data sources and analytical limitations are stated in the page and repository documentation.
