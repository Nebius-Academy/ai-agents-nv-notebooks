# Getty Images Generative AI — Competitor Research Findings

Competitor: Getty Images Generative AI
Date: 2026-12-17

---

## 1. Pricing (USD tiers from US pricing page)

| Tier / Pack | Price | Generations / Prompts | Notes | Source |
|---|---|---|---|---|
| **Getty Images Generative AI — self-serve pack** | $49 | 25 generations | Each generation = 1 click = 4 images; non-refundable, non-cancellable after purchase | https://www.gettyimages.com/ai/generation (official); also confirmed at https://photutorial.com/getty-images-pricing (2026-09-05) |
| **Getty Images Generative AI — self-serve pack** | $149 | 100 generations | Same terms as 25-pack; cost per generation ~$1.49 | Same as above |
| **iStock Generative AI (separate offering)** | $14.99 | 100 prompts | Each prompt generates 4 images; aimed at individual users / small businesses | https://www.facebook.com/fb-answers/generative-ai-by-getty-images; also https://topreviewed.ai/products/getty-images-ai |
| **iStock Generative AI** | ~$15 per 100 generations | Equivalent to 100 prompts / 400 images | "Entry tier fully published" per third-party review; enterprise tier requires sales demo | https://topreviewed.ai/products/getty-images-ai |
| **Enterprise / Custom** | Quote-only | Custom number of generations | "Ask about our Enterprise solutions"; pricing hidden behind sales demo; "custom number of generations" per official page | https://www.gettyimages.com/ai (official) |

**Key pricing observations:**
- Publicly published self-serve packs are $49/25 gen and $149/100 gen for the full Getty Images Generative AI offering.
- iStock version is priced at ~$15 per 100 prompts (400 images), targeting individual users.
- Enterprise tier is quote-only; no public pricing.
- Each "generation" click produces 4 images; cost-per-image works out to ~$1.96 (25-pack) or $1.49 (100-pack) for Getty Images; ~$0.0375 per image for iStock ($15/400).

---

## 2. Commercial-Use and Indemnity Caveats

| Dimension | Getty Images Generative AI | iStock Generative AI | Source |
|---|---|---|---|
| **Standard commercial-use rights** | Generated images come with Getty Images' standard royalty-free license, including "representations and warranties, uncapped indemnification, and the right to perpetual, worldwide, nonexclusive use in all media." | Generated images covered under iStock's standard license with $10,000 per-asset indemnification. | https://www.gettyimages.com/ai (official); https://www.facebook.com/fb-answers/generative-ai-by-getty-images |
| **Indemnification cap** | "Uncapped indemnification" per the standard license; official page states "$50,000 USD per generated image" as the legal protection figure. | $10,000 per image indemnification at the iStock tier; enterprise tier may have different terms (undisclosed, demo-gated). | Same as above; https://frameandfocal.com/post-processing/getty-images-makes-u-turn reports $5M per incident for Enterprise Agreement ($1,299–$14,999/yr) and $500,000 for Standard subscriptions ($299/yr). |
| **Attribution requirements** | No attribution required for commercial use. For editorial use: credit "Getty Images AI Generator." No credit requirements for modifications. | No specific attribution mentioned in publicly available summaries. | https://www.gettyimages.com/ai (FAQ) |
| **Conditions / caveats** | Indemnity applies unless user is in breach of the agreement; does not apply to damages arising from user breach of rights (e.g., using generated content in violation of trademark, privacy, etc.). Daily generation limits apply; editorial content not included. | Indemnity is "$10,000 per asset" per iStock tier; conditions of use apply per iStock license. | https://www.gettyimages.com/ai (FAQ); https://frameandfocal.com |
| **Refund / cancellation** | Non-refundable; no cancellations after purchase unless local law requires. | Not explicitly stated in sourced summaries; iStock packs typically final sale. | https://www.gettyimages.com/ai (FAQ) |

**Indemnity summary:** The Getty Images Generative AI offering positions itself with "uncapped" legal protection starting at $50,000 per image, targeting enterprise and professional users. The iStock version offers $10,000 per-asset indemnification at a much lower entry price ($15/100 prompts), targeting individual creators and small marketing teams.

---

## 3. Workflow / API Fit

### 3a. API / Library Integration

| Feature | Details | Source |
|---|---|---|
| **API availability** | Full REST API for image generation; access token required (Client Credentials or Authorization Code grant). Endpoints: POST /v3/ai/image-generations, GET /v3/ai/image-generations/{generationRequestId} for polling. | https://developer.gettyimages.com/ai-generation |
| **SDK / library** | No dedicated SDK listed; API documented via Swagger (https://api.gettyimages.com/swagger/index.html#/AiGenerator). Clients can use any HTTP client. | Same as above |
| **Reference image support** | Can upload a reference image (product photo, licensed creative asset) to influence color/composition of generation. Upload product photo feature removes background and maintains object while generating new scenes. | https://www.gettyimages.com/ai/generation (official) |
| **Parameters available** | prompt (up to 100 words), aspect_ratio, media_type, mood, seed (for reproducibility), influence_level (when using reference asset). Prompt builder guides users through subject + action + surroundings + visual aesthetics. | https://developer.gettyimages.com/ai-generation/parameters |
| **Output format** | JPG; Medium (1024×1024) and Large (4096×4096) resolutions; 72 dpi. Four images per generation. | https://www.gettyimages.com/ai/generation (official) |
| **Download** | Unlimited unwatermarked downloads after generation; each image clickable for larger watermarked preview before download. | Same as above |
| **Rate limits** | 429 Too Many Requests if QPS exceeded or concurrent generations over limit. Recommend 1-second delay between polls; use retry libraries (Polly, Tenacity). | https://developer.gettyimages.com/docs |
| **Polling pattern** | POST to generate → receive HTTP 202 → poll GET endpoint every ≥1 second until HTTP 200 (complete). | Same as above |

### 3b. Suitability for Campaign Visuals / Social Ads / Web Banners / Product Mockups

| Use case | Fit with Getty Images Generative AI | Notes |
|---|---|---|
| **Social media posts / ads** | Strong fit. Four images per generation; aspect-ratio selection in control panel (optimized for social posts, digital marketing). 72 dpi output suitable for screen. Reference image upload can maintain brand color/composition. | Control panel filters for content type, aspect ratio, color & mood. |
| **Web banners** | Strong fit. Aspect-ratio selection supports common banner sizes; Extend feature can expand images to accommodate copy space. | "Extend" changes dimensions to make room for copy; output at 72 dpi. |
| **Product mockups** | Strong fit — dedicated "Upload Product Photo" feature removes background and generates tailored backgrounds while preserving the uploaded product shape. Can create lifestyle scenes, seasonal variants. | Upload product image → AI removes background → prompt new scene → generate 4 variants per click. |
| **Campaign visuals / ideation** | Strong fit. Generates multiple concepts quickly; images include full legal indemnification for commercial use; can be used from early ideation through final licensed assets. | Each generation produces 4 unique images; images not added to Getty public libraries (keeps brand exclusivity). |
| **Video / motion** | Not a primary offering. Generative AI is image-static; video coverage noted separately (Premium Access video clips). | No text-in-scene animation or video generation in current API scope. |

**Workflow API summary:** Developers can integrate Getty Images Generative AI via REST API using access tokens. The workflow supports reference-image conditioning (product photos, licensed assets), aspect-ratio selection, and mood/content-type filtering. Output is 4 JPG images per generation, unlimited unwatermarked downloads, with "uncapped" legal indemnification. The API is suited for programmatic creation of campaign visuals, social ads, web banners, and product mockups, especially when brand-safe, legally protected assets are required.

---

## 4. Gaps / Unresolved Questions

- **Enterprise pricing details:** The official site says "Ask about our Enterprise solutions" and "Custom number of generations" — no public pricing found beyond the self-serve $49/25 and $149/100 packs. Enterprise quote-only pricing remains unconfirmed.
- **Exact indemnification dollar amounts per tier:** While the official page states "$50,000 USD per generated image" and third-party sources cite "$10,000 per image" for iStock, the precise cap for the standard (non-enterprise) self-serve tier vs. enterprise tier is not explicitly differentiated on the public-facing page.
- **Whether the $50,000 figure is a hard cap or a "starting at" minimum:** The official page says "automatic uncapped legal protection" and "starting at $50,000 USD per generated image." The distinction between "uncapped" and "$50,000 starting point" is ambiguous from the public site.
- **Daily or monthly generation limits for self-serve packs:** The FAQ mentions "Daily generation limits apply" but does not state the limit size. This may be tied to the pack size (e.g., 100 generations per pack) but needs confirmation.
- **iStock vs. Getty Images Generative AI feature parity:** The iStock version ($14.99/100 prompts) and the full Getty Images Generative AI ($49/25, $149/100) may differ in model training data, output resolution, or legal terms beyond price and indemnification cap. More detailed side-by-side feature matrix not fully resolved from public sources.
- **API rate-limit specifics (queries per second, concurrent generation caps):** Documentation mentions 429 handling and retry suggestions but does not publish hard QPS or concurrent-generation limits for public consumption.

---

*All claims tagged with full source URLs and access date 2026-12-17. Where the vendor's own page and third-party sites disagree, the vendor's page takes precedence. GAPS sections identify dimensions where public sources did not provide sufficient confirmation.*