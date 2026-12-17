# Getimg.ai Competitive Research Findings

## Pricing (USD from US pricing page)

**Consumer subscription plans (monthly / yearly per-month):**

- **Entry**: $15/mo / $180/year (8,000 credits/mo; no yearly discount)
- **Core**: $35/mo / $26/mo billed yearly ($312/year) (19,000 credits/mo; access to all models; 4 concurrent generations; up to 8K upscale)
- **Plus**: $79/mo / $59/mo billed yearly ($708/year) (42,500 credits/mo; access to all models; 8 concurrent generations; up to 16K upscale; top-up credits)
- **Ultra**: $199/mo / $149/mo billed yearly ($1,788/year) (107,500 credits/mo; access to all models; 10 concurrent generations; up to 16K upscale)

**Key pricing notes:**
- Credits reset monthly with **no rollover**
- Yearly billing saves ~26% on Core, Plus, and Ultra; Entry has no yearly discount
- **Developer API is billed separately** from consumer subscriptions
- API is **pay-as-you-go**: from **$0.015 per image** (varies by model and resolution); from $0.022 per second for video
- API has **no subscription, no minimum spend**; every response reports exact cost
- API **$10 minimum top-up** requirement
- Top-up credits available on Plus and Ultra plans when balance drops below 10%

**Sources:** getimg.ai pricing pages (devcosts.com, aiTrendTool, exploreai.directory), getimg.ai/blog commercial rights post, getimg.ai/tools/api pricing page

---

## Commercial-Use and Indemnity Caveats

**Commercial licensing:**
- **Every paid plan** (Entry through Ultra) includes **full commercial licensing**
- Users can **publish, sell, and use generated content** in client work, merchandise, advertising, and social media **without an additional license fee**
- **No enterprise tier gating** commercial rights; included from day one
- Same commercial terms apply across shared team spaces— all members generate under the same terms

**Copyright / IP indemnification:**
- **getimg.ai does NOT offer IP indemnification** — it grants a commercial license but does not defend or cover copyright infringement claims
- Because getimg.ai resells third-party models, it inherits their copyright-provenance questions
- **No licensed-data guarantee** — training-data risk is inherited from the underlying models (FLUX, Nano Banana, GPT Image, Seedream, Qwen Image, etc.)
- **Distinction**: commercial license ≠ copyright ownership. Purely AI-generated material may not be copyrightable per U.S. Copyright Office; this is a separate question from the platform's commercial grant

**Free plan:**
- Free tier does **not** include commercial rights for business use

**Sources:** getimg.ai/blog "Can AI-Generated Images & Videos Be Used Commercially?"; tinytiny.tools commercial-use comparison; getimg.ai vs Adobe Firefly comparison post; quantumrun.com listing

---

## Workflow / API Fit

**API capabilities:**
- Official API at **docs.getimg.ai** with OpenAPI spec
- **20+ text-to-image models** behind one synchronous endpoint (Nano Banana, Seedream, Qwen Image, GPT Image and more)
- **Video generation**: text-to-video and image-to-video with first/last frame control
- **Image editing tools**: inpainting, outpainting, AI Canvas, background removal, smart resize, upscaling up to 16K
- **Real-time image generation** as you type prompts
- **ControlNet** support for fine-tuning poses, expressions, and compositional elements
- **Elements** feature for encoding product and style consistency across campaign assets

**Developer experience:**
- Official client libraries: **Node.js and Python**
- Authentication: bearer token in `Authorization` header
- Rate limits and retry behavior documented
- Every API response reports exact `usage.total_cost`
- Model listing endpoint with supported parameters and per-model pricing

**Workflow integrations:**
- No native triggers in Zapier/Pabbly for getimg.ai as trigger; works as **action step** (another app starts workflow, getimg.ai creates image)
- Integrations via **viaSocket**, **Pabbly Connect** (2 actions: Text to Image Essential, Text to Image FLUX.1)
- **LiveContext** integration for AI agent workflows (MCP server, Claude Code, Cursor, Codex)
- API-first design suitable for embedding into software pipelines

**Fit for marketing visuals use case (campaign visuals, social ads, web banners, product mockups):**
- ✅ Commercial rights included on all paid plans — no extra licensing needed for ads/banners/mockups
- ✅ Multi-model access (FLUX, GPT Image, Nano Banana, Seedream) — can choose model per visual type
- ✅ API access for programmatic generation into marketing automation pipelines
- ✅ Elements and consistent product generation for mockup workflows
- ✅ Upscaling to 16K for high-res banner/outputs
- ⚠️ No IP indemnification — legal risk if training-data copyright claims emerge
- ⚠️ Credit-based pricing requires monitoring; no rollover means unused credits lost monthly
- ⚠️ API cost per image varies ($0.015–$0.18) — heavy campaign use can add up vs. flat subscription

**Sources:** docs.getimg.ai (OpenAPI spec, introduction, models guide); getimg.ai/tools/api; getimg.ai/blog commercial rights; viaSocket/Pabbly integration listings; mujo.ai comparison post; getimg.ai Elements/ControlNet feature descriptions

---

## GAPS

The following dimensions could not be fully resolved from public sources:

1. **Exact per-model API pricing grid** — individual model rate table (e.g., Nano Banana vs. GPT Image vs. Seedream per-resolution costs) is referenced in API docs but not fully enumerated in searchable snippets
2. **Specific rate-limit numbers** (RPM, concurrent requests per plan) — documented in API docs but not surfaced in search results
3. **Team/collaboration pricing** — getimg.ai mentions "shared team spaces" and enterprise plans with per-seat pricing, but exact seat-tier pricing was not confirmed in public sources
4. **Refund / cancellation policy** for subscriptions — no definitive public source found
5. **Exact credit cost per image** across models at consumer-plan level (vs. API per-image cost) — consumer plans bundle credits; API charges separately
