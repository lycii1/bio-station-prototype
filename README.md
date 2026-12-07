# Bio-Station Limited — Multi-Page Redesign Prototype

**Status:** Prototype Concept (offline, self-contained multi-page static site with inline CSS/JS, embedded official Bio-Station logo, and zero external dependencies — ready for GitHub Pages).

This prototype restructures the Bio-Station Limited ([bio-station.net](https://www.bio-station.net)) Hong Kong life-science distributor redesign from a single scrolling page (`index-single.html`) into a clean **7-page static website** styled in a **blue-and-white** color scheme matched to the Bio-Station logo (`#004ea2` deep blue, `#009de1` medium sky blue, white backgrounds, and `#f2f8fe` / `#e3f2fd` light-blue tints).

## Site Pages

| File | Page Title | Summary |
| --- | --- | --- |
| [`index.html`](index.html) | **Home** | First in site navigation. Hero with Hong Kong value proposition and live catalog/keyword search entry, followed directly below the hero by a compact **Promotions** section representing the four retained `bio-station.net` posters (clearly labelled prototype / likely expired, linking to `promotions.html`), then quick-entry shortcuts, category shortcuts, featured core partner brands, reference HK-stock SKUs (`RR036A`, `AC027PM`), a **News & Events** section displaying the two retained `bio-station.net` items linking to `events.html`, and company overview / quotation CTA. |
| [`promotions.html`](promotions.html) | **Promotions** | Placed second in site navigation (directly after Home). Retains the four original promotion posters from `bio-station.net` (Abcam Primary Antibody Promotion, ABclonal 20 μL Buy 1 Get 1 Free Promotion, Abcam Buy 3 Get 1 Free Promotion, and Bioss In-Stock Antibodies and Abcam Promotion) with original images, links to original PDFs, exact printed poster dates, and clear prototype/eligibility-confirmation notices (since promotions are likely expired). |
| [`about.html`](about.html) | **About Us** | Company introduction (founded 2010 in Hong Kong), Fo Tan headquarters & controlled cold-chain hub details (2–8°C, -20°C, dry-ice), and core operational/service pillars. |
| [`brands.html`](brands.html) | **Main Brands** | Detailed introductions, key product lines, and applications for the four flagship partners (**Abcam**, **MCE / MedChemExpress**, **Takara**, **ABclonal**) plus additional supplied brands (**Bioss**, **Corning**, **Merck**, **Biotium**). Every brand card links directly to `products.html?brand=<Brand>`. |
| [`products.html`](products.html) | **Product Search** | Interactive 12-item demo catalog (including reference SKUs **Takara RR036A** and **ABclonal AC027PM** plus clearly labeled sample SKUs) with catalog/keyword search, category tabs, brand dropdown & quick chips (supporting `?brand=`, `?q=`, `?category=`, `?instock=1` URL parameters), HK local stock toggle, one-click SKU copy, add-to-enquiry buttons, and a Custom SKU quick-add bar. |
| [`events.html`](events.html) | **News & Events** | Displays the two News & Events entries retained verbatim from `bio-station.net` (`[Conference & Exhibition] Bio-Station Attended the Croucher Summer Course - Precision Genome Engin` and `[Conference & Exhibition] 1st CTSCB Symposium Stem Cell Translation`) with original photos, exact printed release times (`8/2/2023 9:00:00 AM` and `2/9/2023 9:00:00 AM`), Read More links to the original photo-only articles, and prototype/retained-content labelling. |
| [`contact.html`](contact.html) | **Contact & Enquiry** | Direct Hong Kong contact channels (Phone `+852-3565 0223`, WhatsApp, `sales@bio-station.net`, `cs@bio-station.net`), Fo Tan office address, 1-business-day quotation response notice, and a full on-page quotation enquiry form synced live with the `localStorage` Enquiry Cart. |

> **Legacy Reference:** `index-single.html` is retained as the previous single-page prototype snapshot.

## Key Shared Features

- **Blue-and-White Brand System:** Pure white primary surfaces, Bio-Station deep/medium blues (`#00234d`, `#004ea2`, `#009de1`) for headers, buttons, links, and accents, and soft light-blue section tints (`#f2f8fe`, `#e3f2fd`).
- **Shared Navigation & Footer:** Every page includes the `PROTOTYPE CONCEPT` notice banner, Hong Kong utility contact bar, sticky header with embedded Bio-Station logo (`data:image/png;base64`), global live catalog search bar, active-state multi-page navigation (desktop + mobile), and unified footer.
- **Cross-Page Enquiry Cart (`localStorage`):** Items added on any page persist across all pages under `biostation_proto_cart_v1`, stay synchronized across tabs/navigation, and prefill both the slide-over Enquiry Cart drawer and the on-page form on `contact.html`.
- **URL Parameter Filtering:** Brand links across `brands.html`, `index.html`, `events.html`, `promotions.html`, and the shared footer open `products.html` with filters preselected (e.g., `products.html?brand=Takara`, `products.html?instock=1`, `products.html?q=RR036A`).
- **Prototype & Content Hygiene:** All content is in English, retains explicit `PROTOTYPE CONCEPT` and eligibility-confirmation notices, uses Hong Kong lab channels (no legacy QQ fields), preserves original promotion posters and News & Events entries verbatim without claiming current validity or inventing descriptions/dates/venues, and displays `Price on Quotation` with zero invented prices.

## How to Preview

Open `index.html` directly in any modern desktop or mobile browser, or host the directory directly on GitHub Pages—each HTML file is completely self-contained.
