Stability AI Stable Diffusion API — Competitor Research Findings
================================================================

Date of research: 2026-12-17

PRICING (USD tiers, US pricing page / docs.stability.ai)
--------------------------------------------------------
- Credit model: 1 credit = $0.01 USD (prepaid, per successful generation).
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide and
  https://agentdeals.dev/vendor/stability-ai (both reference docs.stability.ai/pricing).
- Stable Image Core: 3 credits/image → $0.03/image.
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide, https://costbench.com/software/ai-image-generators/stable-diffusion.
- Stable Diffusion 3.5 Large: 6.5 credits/image → $0.065/image.
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide, https://agentdeals.dev/vendor/stability-ai.
- Stable Diffusion 3.5 Large Turbo: 4 credits/image → $0.04/image.
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide.
- Stable Diffusion 3.5 Medium: 3.5 credits/image → $0.035/image.
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide.
- Stable Diffusion 3.5 Flash: 2.5 credits/image → $0.025/image.
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide.
- Stable Image Ultra: 8 credits/image → $0.08/image (flagship high-quality).
  Source: https://apiframe.ai/guides/stable-diffusion-api-guide, https://agentdeals.dev/vendor/stability-ai.
- Edit & Control endpoints: 3–25 credits per operation (erase, inpaint, background removal, search/replace, structure/style control).
  Source: https://docs.stability.ai/api-reference/upscale/creative-upscale-async (60 credits for Creative Upscale); npm stability-ai-api package lists 19 endpoints (3 generate, 3 upscale, 7 edit, 4 control, 2 image-to-3D).
- Upscalers: Fast (2 credits), Conservative (40 credits), Creative (60 credits).
  Source: https://docs.stability.ai/api-reference/upscale/creative-upscale-async.
- New accounts: 25 one-time starter credits (~$0.25), not a monthly allowance.
  Source: https://agentdeals.dev/vendor/stability-ai, https://apiframe.ai/guides/stable-diffusion-api-guide.
- No monthly free allowance or subscription tier; pay-as-you-go only.
  Source: https://saascrmreview.com/stable-diffusion-pricing, https://openapipricing.com/blog/imagegen/stability-ai.
- Self-hosting cost: $0 marginal per-image cost (own hardware + electricity).
  Source: https://kb.stability.ai/knowledge-base/self-hosting-101-deploying-stable-diffusion-models, https://saascrmreview.com/stable-diffusion-pricing.

COMMERCIAL-USE AND INDEMNITY CAVEATS
--------------------------------------
- Community License (last updated July 5, 2024) permits commercial use
  free of charge for individuals/organizations with annual revenue < $1M
  (or local currency equivalent), regardless of whether revenue derives
  from Stability AI models or derivative products.
  Source: https://stability.ai/license, https://stability.ai/news-updates/license-update, https://stability.ai/community-license-agreement.
- Revenue ≥ $1M annually requires a paid Enterprise License (custom pricing).
  Source: https://stability.ai/license, https://stability.ai/news-updates/license-update.
- Registration required for commercial use: must fill out brief form at
  https://stability.ai/creator-license.
  Source: https://stability.ai/news-updates/license-update.
- Attribution requirements for commercial use under Community License:
  must retain "This Stability AI Model is licensed under the Stability AI
  Community License, Copyright © Stability AI Ltd. All Rights Reserved" in
  a "Notice" text file; must prominently display "Powered by Stability AI"
  on website, UI, blogpost, about page, or product documentation.
  Source: https://stability.ai/community-license-agreement (Section IV.a).
- Output ownership: user owns outputs generated from Core Models or Derivative
  Works, to the extent permitted by applicable law.
  Source: https://stability.ai/license (FAQ section).
- No formal indemnity or warranty: models provided "AS IS" without warranties
  of title, non-infringement, merchantability, or fitness for a particular
  purpose. User assumes all risks.
  Source: https://stability.ai/community-license-agreement (Section IV.d, IV.e).
- AUP (Acceptable Use Policy) compliance required; violation terminates
  license.
  Source: https://stability.ai/community-license-agreement (Section IV.b).
- For enterprises over $1M: purchase Enterprise License for legal
  indemnification; Community License does not apply.
  Source: https://stability.ai/license FAQ, https://layer3labs.io/guides/stable-diffusion-3-5-explained.
- IP restriction: may not use outputs to create or improve any foundational
  generative AI model (excluding Stability AI Models or Derivative Works).
  Source: https://stability.ai/community-license-agreement (Section IV.b.ii).

WORKFLOW / API FIT
------------------
- API endpoints (19 total):
  * Generate: Stable Image Ultra, Stable Image Core, Stable Diffusion 3.5
  * Upscale: Fast, Conservative, Creative (async, poll for results)
  * Edit: Erase, Inpaint, Remove background, Search/Replace, Sketch/Structure/Style control
  * Control: 4 control endpoints (conditioning-like)
  * Image-to-3D: Stable Fast 3D, Stable Point Aware 3D
  Source: https://docs.stability.ai/api-reference/generate/stable-diffusion-35, https://docs.stability.ai/api-reference/upscale/creative-upscale-async, npm stability-ai-api package (17 endpoints: 3 generate + 3 upscale + 7 edit + 4 control).
- Authentication: Bearer token (API key) in Authorization header.
  Source: https://platform.stability.ai/ (sign-up and console flow).
- Self-host options:
  * Local: ComfyUI (node-based, modular, ideal for custom workflows),
    Automatic1111 WebUI, InvokeAI.
    Source: https://kb.stability.ai/knowledge-base/self-hosting-101-deploying-stable-diffusion-models.
  * Cloud VM: AWS EC2 (g4dn.xlarge+, GCP, Azure), Docker deployment.
    Source: https://kb.stability.ai/knowledge-base/self-hosting-101-deploying-stable-diffusion-models.
  * Hosted inference providers: Replicate (one-click API), RunPod (GPU pods,
    ComfyUI templates), Modal, Vast.ai.
    Source: https://kb.stability.ai/knowledge-base/self-hosting-101-deploying-stable-diffusion-models; https://apiframe.ai/guides/stable-diffusion-api-guide.
- Fine-tuning / LoRA: Community supports LoRA and hypernetwork training on
  top of Stable Diffusion models; Stability AI docs reference "Fine-Tuning &
  LoRA Training" as a next-step topic after self-hosting.
  Source: https://kb.stability.ai/knowledge-base/self-hosting-101-deploying-stable-diffusion-models; https://github.com/aself101/stability-ai-api; https://replicate.com/stability-ai/stable-diffusion-3.5-medium (links to fine-tuning guide).
- Suitability for campaign visuals / social ads / web banners / product
  mockups:
  * Stable Image Core ($0.03/img) and Stable Image Ultra ($0.08/img) are
    the primary endpoints; Core is cost-effective for high-volume mockups,
    Ultra for high-quality campaign assets.
    Source: https://apiframe.ai/guides/stable-diffusion-api-guide pricing table.
  * API credit model enables bursty workloads (no monthly minimum), ideal
    for campaign spikes.
    Source: https://saascrmreview.com/stable-diffusion-pricing, https://openapipricing.com/blog/imagegen/stability-ai.
  * Open weights allow self-hosting at zero marginal cost for high-volume
    production (e.g., thousands of product mockups), eliminating per-image
    OpEx once infrastructure is in place.
    Source: https://kb.stability.ai/knowledge-base/self-hosting-101-deploying-stable-diffusion-models, https://saascrmreview.com/stable-diffusion-pricing.
  * Attribution "Powered by Stability AI" required for commercial use under
    the Community License (<$1M revenue); enterprises >$1M must purchase
    Enterprise License or risk loss of rights.
    Source: https://stability.ai/community-license-agreement (Section IV.a), https://stability.ai/license.
  * Prompt adherence and quality: SD 3.5 family improves on SDXL; Stable
    Image Ultra is the flagship quality tier. Community blog posts cite
    SD 3.5 Medium as better than SDXL in prompt adherence, diversity, detail
    (though early issues with body poses noted; Stability says fixed in
    upcoming releases).
    Source: https://stability.ai/news-updates/license-update, https://layer3labs.io/guides/stable-diffusion-3-5-explained, https://apiframe.ai/guides/stable-diffusion-api-guide comparison table.
  * Rate limits / SLA: No public status page or formal uptime SLA on the
    self-serve API tier (noted by third-party guides).
    Source: https://openapipricing.com/blog/imagegen/stability-ai, https://apiframe.ai/guides/stable-diffusion-api-guide.
  * Edit/control endpoints (inpaint, background removal, search/replace)
    make it suitable for iterative ad creative production and mockup
    refinement without leaving the API.
    Source: https://docs.stability.ai/api-reference/generate/stable-diffusion-35, https://docs.stability.ai/api-reference/upscale/creative-upscale-async.

GAPS:
--------
- No direct USD pricing page from stability.ai (the /pricing page returned
  404; all prices compiled from third-party summaries that reference the
  credit model and $0.01/credit rate). The official pricing page could not
  be read directly.
- Exact credit cost for every edit/control sub-endpoint (ranges 3–25 credits
  cited but per-endpoint breakdown not confirmed on vendor site).
- Formal SLA or uptime guarantees for the hosted API (not published).
- Detailed fine-tuning API workflow or hosted fine-tuning service details
  (only local LoRA/training references found).
- Specific credit costs for image-to-3D endpoints (noted as 2 endpoints but
  credit counts not separately listed in the sources retrieved).
- Terms of Service page specifics regarding dispute resolution or
  jurisdictional clauses beyond the Community License governing law.