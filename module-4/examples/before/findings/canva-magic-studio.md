# Canva Magic Studio — Competitor Research Findings

---

## 1. Pricing (USD from US pricing page, as of late 2026)

- **Free**: $0 — includes shared monthly AI allowance for Mockups and text-to-image; no Background Remover, Background Generator, Magic Edit, Magic Eraser, Magic Expand, or Magic Grab.
- **Pro**: $18/mo (monthly) or $144/yr (yearly, verified on Canva US pricing page Sept 2026, one person). Some third-party readers captured $180/yr; the official yearly price is $144. Full photo tools + 10× the Free plan's shared AI allowance for premium/ultra tools.
- **Business**: $25/mo (monthly) or $250/yr per person (verified on Canva US pricing page Sept 2026). All Pro features + 20× the Free allowance per member + AI admin controls.
- **Enterprise**: Custom quote / contact sales. Includes 20× the Free allowance, REST API for custom apps, and AI output indemnity from 100 seats upward.

**AI add‑ons** (available on Pro and Business plans):
- **AI Pass**: $100/mo per person — provides Pro‑plan allowance ×40 (Business ×20). Adds AI credits beyond the monthly allowance.
- **AI top‑up**: One‑time block equal to the Business monthly allowance, valid 30 days, for Business subscribers only; price not publicly listed.

**Enterprise‑only features**:
- 100+ paid-user seats required.
- REST API for custom apps (no AI image‑generation endpoints documented; API covers design management, Autofill, and brand templates).
- AI output indemnity (Canva Shield) at no extra cost for IP claims arising from Magic Studio output.

---

## 2. Commercial‑use and indemnity caveats

- **Free, Pro, Teams plans**: Zero IP indemnification. Users bear full legal exposure if a copyright dispute arises over AI‑generated images. Canva's maximum aggregate liability is the greater of $100 or subscription fees over the prior 12 months.
- **Enterprise (100+ seats)**: Canva Shield provides AI output indemnification for IP infringement claims arising from Magic Studio output, at no extra cost. Indemnity Content Control can be switched on to limit team access to indemnified assets only.
- **Commercial use permission**: Canva permits commercial use of AI‑generated images from Magic Studio within its Terms of Service, but this is **not** a legal indemnification. The license requires that content be incorporated into an original design with multiple elements — standalone use is restricted.
- **Copyright status**: Many jurisdictions (including the United States) do not currently grant copyright protection to AI‑created works, limiting the ability to prevent others from copying them.
- **Key caveat**: "Commercially safe" should not be treated as a blanket claim. Indemnity scope is enterprise‑only; lower tiers provide only a license, not protection from third‑party IP claims.
- **Model provenance**: Some Magic Studio features use third‑party generators (e.g., DALL·E, Imagen). Users should confirm which feature uses which model and whether the Creator Compensation Program opt‑in applies to their account.

---

## 3. Workflow / API fit

- **In‑platform workflow**: Magic Studio tools (Magic Design, Magic Eraser, Magic Expand, Magic Grab, Magic Media, etc.) are embedded throughout the Canva editor. Users do not need to leave the platform; the workflow is template‑based, approachable for non‑designers, and optimized for fast marketing visuals (social ads, web banners, product mockups).
- **API availability**:
  - **Connect (REST) APIs**: Enterprise plan only. Used for custom app integrations, design management, Autofill, and brand templates. No documented AI image‑generation or background‑removal endpoints.
  - **Apps SDK**: For building in‑Canva experiences; not a headless generation API.
  - **Overall**: Canva does not expose an API for programmatic AI image generation. The "API fit" is for design‑operation automation (create variants from templates, export assets, integrate with brand kits) — not for standalone image generation pipelines.
- **Workflow fit assessment**: Canva Magic Studio is a strong fit for teams that need quick, template‑driven marketing visuals within a unified design editor. It is less suitable for headless, API‑driven AI image generation at scale. Teams already invested in Adobe workflows may prefer Firefly; teams needing pure template‑based design with AI assistance will find Canva's integrated approach efficient.

---

## Gaps:

- Exact per‑plan AI credit counts (number of text‑to‑image generations per month) for Free, Pro, and Business tiers beyond the qualitative "10×" and "20×" multipliers.
- Detailed list of which Magic Studio features use Canva‑owned models vs. third‑party (DALL·E/Imagen) models.
- Enterprise API endpoint catalog (exact REST paths, rate limits, authentication flow) — publicly documented only at a high level.
- Pricing for AI top‑up blocks (one‑time Business‑allowance blocks, 30‑day validity) — not listed publicly.
- Legal jurisdiction specifics for the "no copyright protection for AI works" caveat (varies by country).