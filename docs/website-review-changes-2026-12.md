# PattaCare Website Review & Overhaul Change Log (`2026-12`)

Branch: `website/outcome-copy-review-2026-12`

## 1. Summary of Changes by Section

- **Metadata & JSON-LD (`index.html`)**
  - Updated `<title>`, meta description, Open Graph, Twitter, and JSON-LD `WebApplication` / `Organization` / `FAQPage` blocks to remove unsupported claims, align India-hosted HTTPS-in-transit wording, remove `legalName` pending confirmation, and set `parentOrganization.name` to `AlphaesAI`.
- **Navigation & Mobile Menu (`index.html`, `css/styles.css`, `js/main.js`)**
  - Deduplicated `Clinician Portal ↗` so it appears once in `<header>`.
  - Added `Use Cases` (`#hero-usecases`) and `Devices` (`#device-ecosystem`) nav items.
  - Added `id="nav-menu-list"`, `aria-expanded` state updates, `Escape`-key closing, and close-on-link-click behavior.
- **Hero & Below-Hero Strip (`index.html`, `css/styles.css`)**
  - Streamlined above-the-fold hero to eyebrow, H1, subheadline, two equal-weight CTAs (`Book a demo`, `Apply for 30-day pilot`), and the single `hero-ecosystem.jpg` visual.
  - Moved the 4-badge trust strip and 4-tab use-case switcher into `#hero-usecases` directly below the hero.
- **Section Reordering (`index.html`)**
  - Reordered sections to: Hero → Executive Value (`#executive-value`) → 4-Step Daily Loop (`#care-loop`) → Video Walkthrough (`#video-overview`) → Dual Personas (`#care-personas`) → Traditional vs. PattaCare Comparison (`#clinical-visibility`) → Safety & Governance (`#security-architecture`) → Availability & Roadmap (`#availability-roadmap`) → 30-Day Pilot (`#pilot`) → FAQ (`#faq`) → Demo Form (`#demo-form`) → Expansion Programs (`#capabilities`) & Device Ecosystem (`#device-ecosystem`).
- **Tables, Tabs & Accessibility (`index.html`, `css/styles.css`, `js/main.js`)**
  - Added `data-label` attributes and `<640px` card-stacking styles to `.comparison-matrix-table`.
  - Added `aria-controls`, `role="tabpanel"`, `aria-labelledby`, and arrow-key navigation (`ArrowLeft`, `ArrowRight`, `Home`, `End`) to use-case and RPM tabs.
  - Replaced emoji icons with inline SVGs (`aria-hidden="true"`), added `:focus-visible` outlines, fixed `.skip-to-content:focus` visibility, raised `.footer-bottom` contrast to `#CBD5E1`, and added `@media (prefers-reduced-motion: reduce)`.
  - Added a responsive `.mobile-sticky-cta-bar` below `1024px` with equal-weight `Book a demo` and `Apply for 30-day pilot` buttons and bottom body clearance.
- **Demo Form & Lead API (`index.html`, `js/main.js`, `api/leads.js`)**
  - Added required `I'd like to:` (`#inquiry-intent`: `See a demo`, `Apply for the 30-day pilot`, `Both`) and optional `Approximate monthly surgical volume` (`#surgical-volume`: `<100`, `100-300`, `300+`).
  - Made `WhatsApp number (we will reach you here)` (`#phone-number`) required.
  - Updated `api/leads.js` allowlist (`allowedKeys`), sanitization, strict enum validation, Google Sheets payload, and Resend email template to accept and forward `inquiryIntent` and `surgicalVolume`.
- **Trust Signal Placeholders & Performance (`index.html`)**
  - Added a commented-out HTML block above `#pilot` detailing required real proof assets.
  - Set `loading="lazy"` with `width`/`height` on below-the-fold images.

---

## 2. Claims Removed vs. Claims Kept

### Claims Removed
- Unsupported clinical/operational percentages (`85%`, `90%+`, `92%`, `94%`, `96%`, `40%+ dropout`, `30% non-adherence`, `6–8 hrs`, `65%`, etc.) and KPI metric strips.
- `14,000+` / unverified hospital deployment counts, `"Live in Hospital Pilot"`, `"Live in pilot"`, `"Start Free Pilot"`, and `"Leading Hospitals Deploy"`.
- `"zero clinical hallucination"` / `"zero diagnostic hallucination"` phrasing.
- `"Certified Alignment"`, `"ABDM-ready"`, `"NABH-compliant"`, `"DPDP compliant"`.
- `"TLS 1.3"`, `"AES-256"`, `"sovereign"`, `"immutable"`, `"dedicated hospital cloud tenants"`, `"regional data residency"`, and `"official Meta WhatsApp Business API"`.
- `"Alpha Esai Technologies"` / `"PattaCare Inc."` / `"Dr. Sarah Jenkins"` / US office placeholders.

### Claims Kept (with Source or Reason)
- **30-day post-op WhatsApp follow-up, rule-based Green/Amber/Red triage, nurse/surgeon worklist, surgeon-reviewed SBAR drafts, HL7 FHIR R4 data model** — Core live product capabilities confirmed in project scope.
- **Built on the WhatsApp Business Platform** — Accurate platform description without overstating official partnership wording.
- **Data is encrypted in transit over HTTPS and hosted in India** — Approved factual hosting/transport wording.
- **ABDM/ABHA and DPDP Act 2023 alignment in active development** — Accurate roadmap status.
- **Standard clinical thresholds (`SpO2 <90%`, NEWS2 Scale 1 `≥96%`, NEWS2 Scale 2 `88–92%`)** — Standard clinical scoring definitions (Royal College of Physicians NEWS2).

---

## 3. Open Items for Owner Confirmation
1. **Registered Company Legal Name:** Confirm exact legal entity name before re-adding `"legalName"` to JSON-LD `Organization`.
2. **Encryption-at-Rest Wording:** Confirm exact storage encryption wording once cloud KMS/disk encryption setup is finalized.
3. **Audit-Log Wording:** Confirm retention period / append-only storage mechanism if stronger audit-log guarantees are desired.
4. **Real Proof Points:** Provide approved pilot hospital logo(s), signed clinician quote(s), de-identified case study metrics, and team/advisor bios to populate the commented-out `#trust-signals` block.
5. **Security One-Pager:** Host the reviewed PDF at `/assets/docs/pattacare-security-summary.pdf` before enabling the download link.

---

## 4. Manual QA Checklist (Pre-Merge / Preview Deployment)
- [ ] **Desktop (`1280×800` & `1440×900`):** Verify hero fits cleanly above the fold, all 7 nav links + single `Clinician Portal ↗` + both equal CTAs fit without wrapping or clipping.
- [ ] **Mobile (`390×844`):** Verify no horizontal overflow, `.mobile-sticky-cta-bar` does not cover form submit or footer links, comparison table stacks into cards, and mobile menu opens/closes via click, link selection, and `Escape`.
- [ ] **Nav & Anchors:** Click every top-nav, below-hero, and footer `#anchor` link; confirm sticky header (`85px`) does not obscure section headings.
- [ ] **Form Submit (Preview Deployment):** Submit `#b2b-demo-form` with `inquiryIntent`, optional `surgicalVolume`, and required WhatsApp number; confirm `200 OK`, Google Sheet row (`inquiryIntent`, `surgicalVolume`), and Resend email formatting.
- [ ] **Lighthouse:** Run Chrome DevTools Lighthouse (Desktop & Mobile) on the Vercel preview URL and verify Accessibility/SEO/Best Practices ≥ 90.
