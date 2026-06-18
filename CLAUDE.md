# FINNO Web — Project Guide

FINNO is a medical insurance agency in Malaysia, representing Allianz Malaysia exclusively. The site's primary job is to generate leads that flow into the FINNO CRM.

## Stack

- **Astro** — static-first, near-zero JS. Chosen for fast, SEO-friendly marketing pages plus a markdown-based blog.
- Blog posts are markdown with frontmatter under `blog/`, rendered via a dynamic `/blog/[slug]` route (Astro content collections).
- Forms use a small inline `<script>` for the submit handler (see lead-form rules); everything else ships as static HTML.

---

## Project files & folders

| Path | Purpose |
|---|---|
| `Website-copy.md` | All page copy (7 pages: Home, Medical Card, Co-payment, Deductible, Policy Review, Blogs, Contact) |
| `Brand.md` | Design tokens, typography, component styles, voice rules — read this before building any UI |
| `leadform-spec.md` | **Canonical spec for every lead form.** Field names, allowed values, payload shape, and the two-hop security model. Follow it exactly. |
| `FINNO example.html` | Reference implementation of the site design |
| `blog/` | Blog post files (markdown or HTML). One file per post, named by slug (e.g. `medical-card-malaysia-guide.md`). |
| `blog-template.md` | **Canonical template for new blog posts.** Frontmatter rules, slug conventions, AIO/SEO checklist, body scaffold, and closing CTA format. Copy this file and fill in the placeholders for every new post. |
| `media/` | Images and other media assets used across the site and blog posts. |

---

## Lead forms — non-negotiable rules

Every form on this site must follow `leadform-spec.md` exactly. Key points:

- **Required fields:** `full_name`, `mobile` — the CRM rejects (422) if either is missing.
- **Field names and values are fixed** — use the exact JSON keys and allowed values from the spec. Wrong values are silently dropped or stored as null.
- **`date_of_birth` must use `<input type="date">`** — this guarantees `YYYY-MM-DD` format.
- **Never POST the `X-Intake-Secret` from the browser.** The form posts to a webhook (n8n or a server route); that server attaches the secret and forwards to the CRM. See §2 of the spec for the data flow diagram.
- **Include the honeypot field** (`name="company_website"`, visually hidden) on every form.
- **Every form must set `source`** as a hidden field — one distinct value per landing page (e.g. `medical-lp`, `home`). This is how the CRM tracks which page a lead came from.
- **The product hidden field is named `product`** (singular), not `product_interest`. The submit handler wraps its value into the `product_interest` array the CRM expects. For multi-select, send the selected array instead.
- Fill in `{{FORM_WEBHOOK_URL}}`, `{{REDIRECT_URL}}`, and `{{SOURCE}}` before going live.

> **Infra dependency:** forms are dead until `{{FORM_WEBHOOK_URL}}` exists — an n8n webhook (or server route) that holds `X-Intake-Secret` and forwards to the CRM `/api/intake`. Build the UI freely, but the form won't submit successfully until that hop is live.

### Contact form — intent mapping

The Contact page dropdown ("What can we help you with?") offers **New Medical Card / Policy Review / General Enquiry**. Only product values (`medical`, etc.) are valid for `product_interest` — "Policy Review" and "General Enquiry" are **not**. To avoid losing the visitor's intent:

- Keep `product_interest: ["medical"]` as the product.
- Capture the dropdown choice in `source` instead — e.g. `contact-new-card`, `contact-policy-review`, `contact-general`. This keeps intent visible in CRM reporting without sending an invalid product value.

Payload shape:
```json
{
  "full_name": "Sarah Tan",
  "mobile": "012-345 6789",
  "email": "sarah@example.com",
  "date_of_birth": "1990-05-21",
  "gender": "female",
  "smoking_status": "non_smoker",
  "product_interest": ["medical"],
  "source": "medical-lp"
}
```

Do **not** send `state` or `case_size` — those are filled in by the agent later.

---

## Landing pages

Each landing page is a standalone page targeting a specific campaign or product. When building one:

1. Give it a unique `source` value (e.g. `medical-lp`, `ci-lp`, `life-lp`, `pa-lp`).
2. Set the appropriate `product_interest` default as a hidden field.
3. Use the reference form from `leadform-spec.md §4` as the starting point.
4. Style it with the tokens from `Brand.md` (navy/teal palette, Plus Jakarta Sans, 8px input radius, 16px card radius).

Source values to use:

| Page | `source` | `product_interest` |
|---|---|---|
| Home | `home` | `["medical"]` |
| Medical card LP | `medical-lp` | `["medical"]` |
| Critical illness LP | `ci-lp` | `["critical_illness"]` |
| Life LP | `life-lp` | `["life"]` |
| Personal accident LP | `pa-lp` | `["personal_accident"]` |

---

## Blog / SEO pages

Blog posts live under `src/content/blog/[slug].md`. **Use `blog-template.md` as the starting point for every new post** — it contains the full frontmatter schema, slug rules, AIO checklist, body scaffold, and the correct closing CTA format.

Quick reference:

- **Slug:** kebab-case, keyword-first, no date (e.g. `medical-card-malaysia-guide`). Slugs are permanent.
- **Frontmatter:** `title`, `description` (≤160 chars), `date` (`YYYY-MM-DD`), `category`, `tags`.
- **Valid categories:** `Medical Card` · `Claims` · `Policy Review` · `Industry & Premiums`
- **Internal linking:** link to `/services/medical-card`, `/services/co-payment`, `/services/deductible`, `/services/policy-review` where relevant.
- **CTA at the end of every post:** use `source: blog-[slug]` in the `/contact` link so CRM can track blog-generated enquiries.

Seed articles from `Website-copy.md §PAGE 6`:
1. `medical-insurance-malaysia-guide`
2. `why-medical-insurance-premium-keeps-increasing`
3. `is-cashless-hospital-admission-real-malaysia`
4. `how-much-life-insurance-do-you-need`

---

## SEO (build this in from day one)

SEO is a primary goal, so bake the mechanics into the base layout — don't retrofit:

- **Per-page meta:** every page sets a unique `<title>` and `<meta name="description">`. Drive these from page frontmatter / props so no page ships with a default.
- **Open Graph + Twitter cards:** `og:title`, `og:description`, `og:image`, `og:type`, `twitter:card` on every page.
- **Structured data (schema.org JSON-LD):**
  - Site-wide: `InsuranceAgency` (name FINNO, area served Malaysia, representing Allianz) in the base layout.
  - Blog posts: `Article` (headline, description, datePublished, author).
- **`sitemap.xml`:** use `@astrojs/sitemap` so it generates automatically.
- **`robots.txt`:** allow crawling, point to the sitemap.
- **Canonical URLs** on every page.
- **Semantic HTML + one `<h1>` per page**, descriptive `alt` on all `media/` images.

---

## Brand rules (quick reference)

Full details in `Brand.md`. Essentials:

- **Colours:** Navy `#1A4E94` (primary) · Teal `#00A88F` (accent/CTA) · Dark `#0B1F3A` (backgrounds)
- **Font:** Plus Jakarta Sans (Google Fonts) — no other typefaces
- **Brand name:** Always **FINNO.** — all caps, period included
- **Currency:** `RM 150/month`, `RM 2 million` — always prefix RM, add space
- **Buttons:** Primary = solid navy · CTA = solid teal · 8px radius
- **Icons:** Lucide Icons only (2px stroke, 24px) — no emoji in UI, no hand-rolled SVGs
- **Emoji:** Never in body or headlines. Sparingly in forms only.
- **Copy tone:** Warm, direct, reassuring — experienced advisor + trusted friend
- **No vague claims** — use real numbers

---

## Copy source

All page copy lives in `Website-copy.md`. When building pages, pull copy from there rather than writing it from scratch. The file covers all 7 pages in full.
