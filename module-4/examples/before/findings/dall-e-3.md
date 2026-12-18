# DALL-E 3 Research Findings — OpenAI (openai.com)

---

## 1. Pricing (USD from US pricing page)

### ChatGPT subscription tiers (US)
- **ChatGPT Free**: Limited DALL-E 3 access via ChatGPT interface only; daily limit not precisely specified but described as "limited" (~2 images/day per some sources).
- **ChatGPT Plus**: $20/month (US pricing). Includes DALL-E 3 with ~50 images per day. Access through ChatGPT interface only; no separate API access.
- **ChatGPT Team**: $25/user/month. Enhanced features, same commercial rights as Plus.

### API pricing (pay-per-image, USD) — as of publicly listed rates
| Resolution / Quality | Price per image |
|---|---|
| DALL-E 3 Standard 1024×1024 | $0.040 |
| DALL-E 3 Standard 1024×1792 or 1792×1024 | $0.080 |
| DALL-E 3 HD 1024×1024 | $0.080 |
| DALL-E 3 HD 1024×1792 or 1792×1024 | $0.120 |

*Sources: wecompareai.com (Jul 2026), Lumenfall, comparedge.com, LLM model listings. Note: OpenAI deprecated DALL-E 3 API as of May 12, 2026 per some listings; however, pricing and API access remain referenced in multiple third-party aggregators as of 2026. No direct capture from openai.com/dall-e-3 pricing page itself was retrieved.*

### Free-to-use routes (no cost)
- **Microsoft Copilot (Bing Image Creator)**: Free with limited generations; "boosts" available with Microsoft 365 Pro subscription.
- **ChatGPT Free tier**: Limited image generation included.

---

## 2. Commercial-use and indemnity caveats

### Commercial-use rights by access method
- **ChatGPT Plus / Team**: Users receive "full commercial rights to outputs." OpenAI's terms explicitly state you may use DALL-E 3 outputs for "any legal purpose, including commercial use" (selling prints, merchandise, book covers, marketing materials, etc.).
- **API customers**: Broad commercial application rights. OpenAI's Services Agreement (§13.1) and Service-Specific Terms assign all right, title, and interest in Outputs to the Customer. API customers receive IP indemnification — but with enumerated exclusions:
  - Indemnity does **not** apply if the Customer or End Users knew or should have known the Output was infringing.
  - Indemnity does **not** apply if the Customer disabled, ignored, or did not use relevant citation, filtering, or safety features.
  - Indemnity does **not** apply if the Customer modified or combined the Output.
  - Indemnity does **not** apply to trademark claims on use in commerce.
  - Indemnity does **not** apply to Output from Third-Party Offerings.
  - Beta Services are excluded from indemnification.
- **ChatGPT Free**: Commercial rights unclear; some sources indicate free-tier outputs may have restrictions or watermarks. Advised to check current terms before using free-tier outputs in client work.

### Key caveats / limitations
- OpenAI does **not** guarantee copyright in the outputs. Purely AI-generated images likely cannot be copyrighted under existing law; this is a limitation of copyright law, not OpenAI's terms.
- Indemnification is **not** available for Beta Services.
- Some third-party analysts note that DALL-E 3's indemnification is less comprehensive than Adobe Firefly's, which explicitly indemnifies enterprise customers against third-party IP claims. DALL-E 3's indemnification is described as available for API and Enterprise customers but with the above carve-outs.
- OpenAI reserves the right to use Customer Content (inputs + outputs) to develop or improve the Services, unless the Customer explicitly agrees to opt out.

### Sources
- terms.law DALL-E 3 Commercial Rights comparison (2026)
- archibal.ai DALL-E 3 commercial use analysis (2026)
- staymodern-ui.vercel.app DALL-E 3 review (2026)
- openai.com policies / Service Terms (updated 2026)
- aichatdaily.com DALL-E 3 review 2026
- book.st-hakky.com DALL-E commercial use guide

---

## 3. Workflow / API fit

### Primary workflow contexts
- **ChatGPT-native workflow**: Best for quick visual ideation, concept art, social media draft assets, and marketing mockups. Users simply prompt ChatGPT ("create an image of…) and DALL-E 3 generates the image in-stream. No API integration required.
- **API / developer workflow**: Designed for programmatic image generation, integration into applications, and automated workflows. Enables developers to embed DALL-E 3 generation inside products, internal tools, or marketing automation stacks.

### API workflow characteristics
- **Per-image generation**: The API generates one image per request. Batch generation requires parallel/concurrent requests (API does not natively return multiple images in a single call, though developers can parallelize).
- **Supported resolutions**: 1024×1024, 1024×1792, 1792×1024 (standard and HD variants). No image editing capabilities via API (text-to-image only).
- **Prompt handling**: DALL-E 3 automatically rewrites prompts to add detail and ensure safety. Users can view the `revised_prompt` field in the API response. Special prefixes can reduce rewrite extent.
- **Concurrency & caching**: API supports parallel requests for batch generation. Developers are advised to implement caching (prompt fingerprinting) to avoid duplicate generations and control costs.
- **Cost tracking**: Pay-per-image model enables predictable cost tracking for integrated workflows. Volume pricing / enterprise agreements available (per OpenAI enterprise terms).

### Fit for marketing visual use cases
- **Campaign visuals**: Strong — prompt fidelity is "very good"; ideal when accurate text-on-image and complex instruction following matter (e.g., product mockups with specific copy).
- **Social ads**: Strong — quick iteration inside ChatGPT or via API; good for A/B testing variants.
- **Web banners**: Strong — supported resolutions include widescreen (1024×1792 / 1792×1024) suitable for banner dimensions.
- **Product mockups**: Strong — prompt precision is a highlighted strength; text-in-image capability aids mockup labeling.

### Fit assessment summary
DALL-E 3 fits best as an **idea-to-image layer** within a broader design stack. It works best **before** layout, editing, brand review, and publishing steps — not as a complete replacement for those workflows. It is ideally suited for teams already using ChatGPT or OpenAI APIs who want programmatic or semi-programmatic image generation integrated with their existing tools. The API route is preferred when controlled generation, predictable integration, and cost tracking are priorities; the ChatGPT route is preferred for rapid, non-integrated creative ideation.

### Sources
- topaistacks.com DALL-E 3 overview & plan fit (2026)
- crazyrouter.com DALL-E 3 vs Seedream 4.0 API workflow benchmark (2026)
- apiyi.com DALL-E 3 API best practices (2026)
- dev.to SaaS MVP image API selection comparison (2026)
- comparedge.com DALL-E 3 pricing & plans (2026)

---

## GAPS:
- **Direct capture from openai.com/dall-e-3 pricing page**: Not achieved; all pricing figures come from third-party aggregators (wecompareai, comparedge, Lumenfall) as of 2026. The official OpenAI pricing page itself was not directly scraped.
- **Exact daily image limit for ChatGPT Free tier**: Sources vary (~2 images/day per some; "limited" per OpenAI); no authoritative figure confirmed from primary source.
- **Enterprise volume pricing details**: OpenAI enterprise agreements for DALL-E 3 API are referenced but no specific volume discount tiers captured.
- **Current deprecation status of DALL-E 3 API**: Some third-party listings say "deprecated — will stop being supported on May 12, 2026," but this could not be confirmed from the official OpenAI domain. The API may have been superseded by GPT Image 1.5 or newer models; this boundary was not resolved.