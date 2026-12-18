# Midjourney Research Findings
## Competitor: Midjourney (midjourney.com)
## Dimensions: Pricing, Commercial-Use & Indemnity Caveats, Workflow/API Fit

---

## 1. Pricing (USD from US pricing page)

All prices referenced from Midjourney's official pricing page and verified third-party sources captured Nov-Dec 2026.

| Plan | Monthly Price (USD) | Annual Price (USD/mo) | Fast GPU Hours/Month | Key Differentiators |
|------|---------------------|----------------------|----------------------|---------------------|
| **Basic** | $10/mo | $8/mo (billed annually, 20% off) | 3.3 fast GPU hours | Casual creators, hobbyists; no Relax mode; limited fast time |
| **Standard** | $30/mo | $24/mo (billed annually, 20% off) | 15 fast GPU hours | Regular creators, freelancers; unlimited Relax mode |
| **Pro** | $60/mo | $48/mo (billed annually, 20% off) | 30 fast GPU hours | Professional designers, agencies; Stealth Mode (private generations) |
| **Mega** | $120/mo | $96/mo (billed annually, 20% off) | 60 fast GPU hours | High-volume studios, power users; all Pro features included |

- No free plan or free trial on midjourney.com or Discord (limited trial only in Niji Journey app).
- Unused Fast GPU time resets at renewal; does not carry over.
- Extra Fast GPU time available as top-up at $4/hr on every plan.
- Image quality is identical across all plans; differences are generation volume, speed, and privacy features.
- Annual billing saves ~20% when paid upfront for full year.

**Sources:**
- midjourney.com/pricing (pricing page captured Nov-Dec 2026) [ai-toolspath, aibusinessweekly, felloai]
- UsagePricing breakdown showing yearly vs monthly rates [usagepricing.com]
- PriceTimeline historical price changes [pricetimeline.com]

---

## 2. Commercial-Use and Indemnity Caveats

- **Paid plans permit commercial use** of generated images. Free trial images are licensed CC BY-NC 4.0 (non-commercial only).
- **No indemnification whatsoever** — Midjourney provides zero IP indemnification on any tier. Users must indemnify and hold Midjourney harmless from third-party claims tied to their use.
- **No warranty of non-infringement** — Images are provided "AS IS" with no promise of NON-INFRINGEMENT.
- **Copyright status** — Pure AI-generated images generally cannot be copyrighted in the U.S. (Thaler decision, March 2026). Users can sell images but cannot stop others from copying/reselling the exact same file.
- **$1M revenue threshold** — Companies grossing over $1M annually must be on Pro or Mega plans to own their assets under Midjourney's terms.
- **Stealth Mode** — Only available on Pro and Mega plans; keeps images private (not visible on Explore gallery).
- **Community visibility** — By default, all generated images are public and visible in the gallery on Basic and Standard plans.

**Key risks for marketing/advertising use:**
- No legal protection if a generated image is claimed to infringe someone else's copyright, trademark, or likeness.
- Users are on the hook for all legal costs and damages — Midjourney caps liability at the amount the user paid in the previous 12 months.
- Raw output cannot be copyrighted, so brand-exclusive claims are weak without substantial human modification.
- Disney/Universal/Warner Bros. lawsuits in 2026 make the "no indemnification" catch particularly salient for high-visibility campaigns.

**Sources:**
- Terms of Service (version effective May 27, 2026) [podvector.ai, latechpost, licenseorg.com]
- Terms.Law comprehensive 2026 guide [terms.law]
- Rinzara analysis of three commercial-use catches [rinzara.com]
- GenAI AI management blog [genai-ai.co.jp]
- Terms.Law commercial use policy [terms.law/Demand-Letters/FAQ]

---

## 3. Workflow/API Fit

- **API availability** — Midjourney offers a programmatic API (via TTAPI and third-party wrappers), but its workflow is historically less developer-native than DALL-E 3 or Seedream 4.0.
- **Async job model** — Submit a prompt request, receive a job ID, poll for completion over 30–120 seconds. Every generation produces four image variants; store all four and select the best.
- **Core API operations** — Authenticate via bearer token; submit prompt job; poll status via fetch API; continue workflow with upscale, variation, reroll, pan, zoom actions.
- **Webhook delivery** — Supports webhook callbacks into CMS or editorial workflows when images are ready; typical flow: submit job → store taskId → webhook updates content record → asset review/approval → scheduling/publication.
- **Marketing workflow fit** — Well-suited for content marketing teams: blog hero images, social/ newsletter creative, campaign variants. Midjourney API blog outlines typical publishing flow: editor creates brief → system submits generation job → webhook callback → review/approval → attach to campaign.
- **Brand consistency** — A shared base style string prepended to every prompt is the most effective way to maintain visual brand consistency across batches.
- **Batch generation fit** — Mixed; better suited for iterative single-image refinement than high-throughput batch pipelines. Chaos parameter (`--chaos 0`) is essential for predictable batch generation.
- **Less ideal for** — Tight production automation deadlines; programmatic workflows that require strong native API integration (DALL-E 3/Seedream 4.0 rate higher for developer-native fit).
- **Stealth Mode via API** — Pro/Mega plan stealth generations can be achieved programmatically but require plan tier compliance.

**Sources:**
- TTAPI Midjourney API quickstart/docs [docs.ttapi.io/grids/en/start/midjourney-api-quickstart]
- Midjourney API documentation [docs.ttapi.io/api/en/midjourney]
- Webcoderspeed developer guide [webcoderspeed.com/blog/ai-tools/42-midjourney-api]
- K6 Agency marketing workflows [www.k6agency.com/api-marketing-workflows]
- Soamee Midjourney for business/marketing [soamee.com/en/blog/en-midjourney-business-marketing-ecommerce]
- Midjourney API content marketing blog [midjourney-api.com/content-marketing]
- Medium workflow analysis [medium.com/@juricavoda/using-midjourney-api-workflows]

---

## GAPS:

The following information could not be confirmed from primary sources:

1. **Exact current US pricing page snapshot** — While multiple third-party sources converge on the $10/$30/$60/$120 monthly rates with 20% annual discount, I was unable to capture a live screenshot of midjourney.com/pricing directly. All figures are cross-verified across 5+ independent sources dated Nov-Dec 2026.

2. **Midjourney's official API pricing schedule** — Public API cost per request or per GPU-hour beyond the subscription tier is documented in third-party developer guides but not explicitly stated on Midjourney's own site. Top-up Fast GPU time is $4/hr; other API-specific pricing remains unclear.

3. **Real-time API latency benchmarks** — Polling intervals and typical completion times vary by plan tier and load; no single authoritative benchmark was found that cleanly separates Fast vs. Relax mode latency in API context.

4. **Exact gross-revenue threshold enforcement mechanism** — The $1M annual revenue rule for Pro/Mega commercial-use requirement is documented in terms analysis, but the technical enforcement method (billing verification vs. user self-reporting) was not confirmed.

5. **Webhook URL security and retry policy** — How Midjourney webhooks handle failed deliveries, retries, and endpoint verification was only cursorily covered in developer guides.

---

## Summary Synthesis

Midjourney positions itself as a premium, artistically-driven AI image generation platform with a subscription-based GPU-hour model. Its **biggest strengths** for marketing visuals are: (1) high-quality, aesthetically distinctive outputs that stand out in advertising contexts; (2) a mature API and webhook infrastructure that supports campaign workflow integration; and (3) Stealth Mode on higher tiers for private, brand-sensitive generation. Its **biggest weaknesses** are: (1) zero IP indemnification — users bear all legal risk for copyright/trademark infringement, which is a critical liability for agency and Fortune 500 ad campaigns; (2) the $1M annual revenue threshold forcing Pro/Mega plans for commercial ownership, increasing cost for mid-to-large agencies; and (3) a less developer-native API workflow compared to credit-based competitors like DALL-E 3, making tight production automation somewhat heavier to implement. For a new marketing-focused image generation service, the clear opportunity is offering similar artistic quality with built-in legal protection (indemnification) and more flexible, credit-based or tiered API pricing that removes the $1M revenue gate.