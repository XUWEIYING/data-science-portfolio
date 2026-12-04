# Portfolio checklist and verification record

Verified on 4 December 2026.

## Content and attribution

- [x] The portfolio identifies Xu Weiying and links to three coursework repositories.
- [x] The semester project is presented as a six-person team project; Xu Weiying's role is stated without claiming sole authorship.
- [x] Assignments 01 and 02 retain their pair-project attribution.
- [x] Each project documents its research question, data source, methods, findings, limitations and reproduction steps.
- [x] Numerical claims were checked by executing the supplied analysis or independent verification scripts.
- [x] The Steam repository includes a documented 50,000-row working extract rather than the approximately 901 MiB original CSV; the original checksum and sampling limitation are recorded.

## Website verification

- [x] Production build completed successfully with Vite.
- [x] Browser checks passed at 375 × 812, 768 × 1024, 1024 × 768 and 1440 × 1000 pixels.
- [x] No horizontal page overflow occurred at those viewport widths.
- [x] All seven images loaded successfully.
- [x] Navigation, the main call to action, the featured project link, expandable figure details and back-to-top navigation were exercised.
- [x] The browser checks recorded zero console errors, page errors, failed requests and HTTP error responses.
- [x] All in-page anchors resolve to existing elements; no placeholder links are used.
- [x] The page has a viewport declaration, visible keyboard focus states and reduced-motion support.

## Analysis verification

- [x] HDB: independent checks passed for raw and cleaned counts, all RQ1–RQ5 tables, the official index and all 14 manifest outputs.
- [x] Steam: `analysis.py` regenerated its figures and result tables; weak observed correlations are reported without claiming a dominant driver.
- [x] Student performance: `analysis.py` regenerated its figures and results; held-out metrics are reported next to a median baseline.

## Public release verification

- [x] The portfolio website and all three project repositories return successful anonymous public responses.
- [x] The public website contains the expected portfolio identity and current project content.
- [x] A real-browser check of the public website passed with HTTP 200, seven loaded images, working navigation and expandable figures, and no console errors, page errors, failed requests or HTTP error responses.
