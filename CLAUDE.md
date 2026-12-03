# KSA Website Prototype: handoff notes

Internal visual prototype of the Kromax South Asia (KSA) website. Read this first, then `.impeccable.md` for the design system.

Last updated: 2026-12-03, after commit `ab51b59` (pushed and live). The project is now handed to a developer: the remaining work is content, photography, verification and audits (see "Pending / open").

## Session log: 2026-12-03

- **Images:** all Unsplash hotlinks were stored locally in `images/unsplash/`.
- **Pages built:** Fab (v1), Gas (v1 to v5) and Parts (v3 to v4), so no Semiconductor stubs remain.
  - The Gas materials section ended up as Tab 5.
  - Parts names the AdvanTorr and NanoPure series.
- **Landing page:** the keyword cards deep-link to the Fab and Gas tabs, and all "Coming Soon" and "Soon" labels are removed.
- **Images:** the Parts hero and the landing Parts card now show stainless piping and valves, replacing a pills photo. The Advanced Packaging card now shows a circuit board.
- **Layout:** removed narrow `max-width` caps so tab intros and band text span the full width on Fab, Gas and Parts.
- **Energy, Intelligent Solar tab:** added a 16:9 video placeholder before the site-assessment CTA. The old upper video slot became a photo placeholder.
- **Forms:** the gated modal gained the enquiry and consult modes, and the Parts enquiry modal was added.

## CTA button inventory (for consolidation)

There are 12 classed button styles plus about 32 one-off inline-styled buttons. By role:

| Role | Classes (count) |
|---|---|
| Primary action (yellow pill) | `.btn-primary` (58), `.nav-cta` (1, "Get in Touch" in the nav), `.form-btn` (1, contact form) |
| Secondary / outline | `.btn-outline-white` (19, dark backgrounds), `.btn-outline` (3, white text, so it needs an override on light backgrounds) |
| Small "Enquire" in lists and accordions | `.med-acc-enquire` (79), `.med-prod-enquire` (39), `.ph-module-enquire` (11) |
| Download brochure | `.semi-res-btn` (9) |
| Page-specific variants | `.med-sol-btn` (5, links), `.ph-sub-hero-btn` (5), `.ph-content-cta` (3) |
| Inline-styled, no class | Modal submits (Get Access, Send Enquiry, Checkout, Place Order), shop Add to Cart (6), Download PDF (4), Register / Watch Recording, Subscribe, Contact Sales and others |

Recommendation for the developer: reduce these to 4 components, all with the same states (hover, focus, disabled):
- Primary
- Secondary (one outline style with light and dark variants)
- Small or inline Enquire
- Text link

## What this is

- **One file does everything:** `index.html` is a single-page app. Every "page" is a `<div id="page-NAME" class="page">`, and `showPage('NAME')` switches between them (it adds the `page-` prefix itself).
- **Images:** all photos are stored locally in `images/` and `images/unsplash/`. Nothing is hotlinked, so `index.html` needs the `images/` folder next to it.
- **Live site:** https://aalxcsk-wrk.github.io/ksa-website-prototype/
  - GitHub Pages deploys from `main` on every push, so **a push publishes immediately**.
  - The repo is **public**, and the site has no `noindex` tag. Ask the owner before pushing.
- **Backups:** `index_v22_backup_20260616.html` and `index_v16_backup_20260408.html` are old restore points. Don't edit them.
- **Old scripts:** the `.py` files in the root are one-off edit scripts from earlier sessions. Don't rerun them.

## Local test

```
python3 -m http.server 8765 --bind 127.0.0.1   # then open http://127.0.0.1:8765/index.html
```

Check every change at desktop (1280px+) and phone (390px) widths, with no horizontal scroll and no console errors.

## Business units / pages

- **Semiconductor & Industrial** (`page-semi` landing + 6 subpages). **All 6 subpages are full builds as of 2026-12-03:**

  | Page id | Built from copy deck (owner's Downloads folder) | Status |
  |---|---|---|
  | `semi-energy` | EnergyMgmt v1 / master v4 | Approved |
  | `semi-predictive` | PredictiveMonitoring v1 | Approved |
  | `semi-heating` | IndustrialHeating v1 | Approved |
  | `semi-fab` | FabInspection v1 | Approved. 3 tabs: inspection, furnace, bonding |
  | `semi-gas` | GasChemical **v5** | **Draft**. 5 tabs: analysis, gas, scrubbers, vacuum, supply |
  | `semi-parts` | PartsConsumables **v4** FINAL DRAFT | **Draft**. 8-group accordion + parts enquiry modal |

- **Healthcare & Medical:** `page-medical` plus the `med-*` subpages.
- **Personal Health:** `page-personalhealth` plus the `ph-*` subpages.
- **Site-wide pages:** about, contact, news, resources, careers, shop and partnerships already exist. Don't rebuild them.

### When a new copy deck version arrives

The decks are `.xlsx` files. There is no `openpyxl`, so parse them with stdlib `zipfile` and `xml`.

1. Diff the copy column against the previous version. Change only the rows that differ.
2. Build rows with Status = Draft/Approved. Skip "NOT FOR BUILD", "HOLD" and "Alt" rows.
3. Where the deck lists an open decision, use its recommended option.

## Reusable components and JS

- **Tabs:**
  - Markup: `.med-tab-bar-wrap > .med-cat-tab-bar > .med-tab-inner > .med-cat-tab`, with sections `.med-product-section`.
  - `medTabClick(el, sectionId)` switches tabs.
  - `showMedTab(page, sectionId)` opens a page at a given tab. The landing-page keyword cards use it.
- **Accordions:** `.med-acc-item > .med-acc-trigger + .med-acc-body`, toggled by `toggleMedAcc(el)`. Wrap a group in `.semi-acc-single` to allow only one open at a time.
- **Blocks:** `.med-highlight-grid/.med-highlight-item`, `.semi-stat-strip/.semi-stat-grid/.semi-stat-fine`, `.semi-inline-cta`, `.semi-gallery` (placeholders), `.semi-img-ph` (image placeholder), `.semi-also-cards` (`.five` for 5 cards), `.semi-cross-sell`, `.med-cta-strip`, `.semi-seq` (3-step diagram), `.semi-scope-grid`, `.semi-video-ph` (16:9 video placeholder with play button; first used in the Energy page Intelligent Solar tab, before the site-assessment CTA; developer swaps in a lazy-loaded embed).
- **Text classes:** `.semi-tab-h2`, `.semi-tab-intro`, `.semi-tab-capability`, `.semi-acc-p`, `.semi-text-link`.
  - Don't put a `max-width` on text blocks inside sections. Narrow paragraphs read as "cut off" to the owner. Hero paragraphs are the exception.
- **Gated modal:** `showGatedForm(title, mode)` has 3 modes:
  - `'download'` (default): brochure or case study download.
  - `'enquiry'`: Gas page. Adds a process free-text field and a file upload, with fine print saying details may be shared with the manufacturing partner.
  - `'consult'`: Fab page. Fine print says details are not shared with third parties.
- **Parts enquiry:** `openPartsEnquiry(category)` opens `#partsModal`.
  - The category is pre-selected.
  - An "equipment down" tick box adds a WhatsApp prompt to the confirmation.
  - `partsJump(id)` drives the jump chips.
- **`.btn-outline` is white text for dark backgrounds.** It needs a scoped override on light backgrounds (see `.semi-materials-band .btn-outline, #partsModal .btn-outline`).
- **Esc** closes the gated, checkout, parts and search overlays.

## Copy and content rules (Semiconductor)

- "Kromax South Asia" in full in body copy.
- 22 years in the semiconductor business, never 15.
- Use `&mdash;` entities, not literal em dashes.
- Every performance figure gets "Up to" where relevant, plus a footnote in the stat strip.
- No partner company logos.
  - Product series names may appear where the deck says so (TS Series V, SmartTag, AdvanTorr, NanoPure, Takano on the Fab page).
  - Never name a partner company unless the deck explicitly allows it.
- **Images:** industrial or semiconductor only. No medical imagery on Semiconductor pages.
  - Photo `photo-1585435557343-...` is pills. Use it only on the Pharmaceutical tiles.
  - Gas hero: stainless process lines with valve actuators (`photo-1620203853151-...`). Parts hero: stainless fittings, regulator and valve bodies (`photo-1642797735471-...`). The landing Parts card still uses the old piping photo (`photo-1513828583688-...`).

## Git notes

- Stage specific files only. Moving the folder earlier flipped file modes, so use `git -c core.fileMode=false status` to see real changes, and never commit `.DS_Store` or mode-only changes.
- Push auth uses the macOS keychain. `gh` is not installed.

## Pending / open

- **Gas and Parts copy is still Draft:** the decks list facts for sales or partners to verify. For Gas, that includes the SEMI S2 scope, turnkey install scope, 2,000+ valve units, and whether all lines are still active. For Parts, it's the HOLD rows (reply time, certificates).
- **Photography:** real product photos and videos are still needed. All galleries are `.semi-img-ph` / `.semi-gallery-img` placeholders.
- **Energy page:** it still has the equipment energy monitoring tab and its cross-sell panels, but that partnership ended in Oct 2026. Waiting on a decision.
- **Waiting on the client:**
  - The real WhatsApp number (currently a placeholder).
  - Whether the home trust bar says "20+" or "22 years".
  - The search overlay is a mockup only.
- **Deferred by the owner:** the WCAG AA accessibility audit (many clickable `div`s with no keyboard support) and the performance audit.
- **Search visibility:** consider adding `<meta name="robots" content="noindex">` while the drafts are live.
