# Shajara wireframe

Interactive, responsive website wireframe for Shajara, with project-led product discovery and a demo shopping journey.

Live preview: https://deisgne8.github.io/shajara-wireframe/

## Run locally

No dependencies or build step are required.

```sh
python3 -m http.server 8766 --bind 127.0.0.1
```

Open http://127.0.0.1:8766/.

## Pages and interactions

- Home, project portfolio and six sample case studies.
- Expanded audience page, About, process, UAE and Saudi Arabia pages.
- Fourteen regional solution pages drawn from the supplied landing-page proposal.
- Product category listings, search, sorting and product details.
- Size choices, cart quantities, removal and local cart persistence.
- Preview checkout and contextual project enquiry forms.

The logo and selected company copy come from Shajara’s website. Image placeholders are intentional. Project narratives, testimonials and shop products/prices are illustrative. See [content sources](CONTENT-SOURCES.md).

No enquiry, upload, order or payment is submitted. Checkout contact details are not saved. Only product IDs, size choices and quantities are stored locally for the cart.

## Files

- `app.js`: page templates, routing and enquiry interactions.
- `sample-data.js`: sample projects, product categories and sourced team/client lists.
- `commerce.js`: sample catalogue, cart and checkout.
- `solutions.js`: regional solution content and shared landing-page templates.
- `CONTENT-REVIEW.md`: proposal mapping and editorial decisions.
- `styles.css`: responsive wireframe layouts.
- `assets/`: official wordmark and supplied placeholder image.

## Publishing

GitHub Pages serves the repository root from the `main` branch. Push changes to `main` to update the published preview. Bump stylesheet/script version parameters in both HTML entry files when updating assets.

## Validation

Desktop, tablet and mobile layouts were checked locally with browser screenshots. Product filtering, cart totals and persistence, checkout preview, enquiry context and FAQs were exercised. The audience update was checked at 1440, 768 and 390 px without horizontal overflow or missing images.
