# JFA Digital Shop Demo v0.1.0
Approved prototype baseline for Jahkims Fire Appliances Ltd.

## Included
- `index.html`: public landing page and eight business-object links.
- `modules/`: FE, FES, FA, FAS, CCTV, CCTVS, FFA and FFAS catalogue pages.
- `assets/css/app.css`: shared responsive styles.
- `assets/js/app.js`: JSON-backed renderer, demo role state and BIST checks.
- `data/catalog.json`: catalogue records, SKU aliases and placeholder pricing.
- `data/fsm.json`: FSM state/transition definition.
- `data/roles-and-io.json`: fictional role and permission fixtures.
- `portals/`: client, staff and admin interaction prototypes.
- `tests/bist.html`: browser BIST runner and DOM stencil.
- `tests/io-aliases.json`: test input/output aliases.
- `integrations/providers.json`: disabled future email, SMS, OAuth, social and webhook presets.
- `manifest.json`: package manifest.

## Run
Deploy this directory as the static site root on GitHub Pages or Cloudflare Pages. Because catalogue pages load JSON using `fetch`, use a local static server rather than opening via `file://` if your browser blocks local fetch.

## Demo aliases
`ADMIN-001`, `STAFF-001`, `CLIENT-001`, `CLIENT-NEW`. These are not passwords and do not provide secure authentication.

## Version control
Suggested Git tag: `jfa-demo-v0.1.0`. Keep this release as the approved prototype baseline. Use subsequent commits/tags for design changes.

## Important limitations
This is a front-end prototype. Sign-in, sign-up and request submission are simulated; there is no database, secure session, server-side RBAC, file upload, checkout, payments, OAuth, phone/email verification, social posting or live third-party API connection. Integration JSONs are planning presets only. Never expose API secrets in browser code.

All prices are placeholders. Confirm supplier quotations, taxes, certification, delivery and service scope before publication. Product selection and fire-class suitability must be confirmed against the actual label, applicable standards and competent site-specific assessment. Disposal must use appropriate authorised service/e-waste channels.

BIST currently checks module count, unique IDs, non-empty records, unique SKUs, FSM initial state/transitions and the DOM test mount. It is not a production security, API, accessibility or compliance test.
