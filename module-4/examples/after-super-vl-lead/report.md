# Top-3 Image Generation Tools

## 1. Bria AI (bria.ai)

### Pricing caveats (USD, vendor US pricing page, accessed 2026-12-17)
- Free tier: 100 free generations, no credit card; 10 actions/minute; no indemnification. Source: https://bria.ai/pricing (accessed 2026-12-17)
- Pay-as-you-go: "Starting from $0.018 per generation." Per-image rates include: Fibo $0.032/Image, Fibo Lite $0.0288/Image, Fibo Structured Prompt $0.02/Call, Fibo 2K $0.048/Image; Image Editing (Fibo Edit $0.032/Image, Background Removal $0.018/Image, Gen Fill $0.032/Image, Image Expansion $0.032/Image); Product Shot (Lifestyle by Text $0.032/Image, Product Cut Out $0.025/Image, Virtual Try-On $0.032/Image); Video (Video Background Removal $0.04/Sec, Video Increase Resolution $0.06/Sec). Source: https://bria.ai/pricing (accessed 2026-12-17)
- Business tier: Custom / volume pricing; 150 actions/minute; full IP & privacy indemnity. Source: https://bria.ai/pricing (accessed 2026-12-17)
- Enterprise tier: Custom pricing; private hosting (BYOC on AWS/Azure, on-premises, air-gapped); uncapped IP indemnity; SOC 2 Type II, ISO 27001, GDPR, EU AI Act coverage. Source: https://bria.ai/pricing (accessed 2026-12-17)
- Rate limits: Free 10 req/min; Pay-as-you-go 60 req/min; Enterprise 1000 req/min (customizable). Source: https://bria.ai/pricing (accessed 2026-12-17)
- Uncertainty: Exact cap amounts for "standard/capped" indemnification on Pay-as-you-go are not numerically specified in public docs (only "defined limit specified in your agreement"). Business tier cap is "greater of 12 months' fees or US$100." Enterprise volume-discount schedule not published. Enterprise custom pricing requires sales contact.

### Commercial-use and indemnity caveats (accessed 2026-12-17)
- Models trained exclusively on 100% fully-licensed, commercial-grade data (partners include Getty Images, Alamy, Envato); no web scraping, no synthetic training data, opt-in data only. Source: https://docs.bria.ai/safety (accessed 2026-12-17); https://bria.ai/pricing (accessed 2026-12-17)
- Free plan: No IP warranty or indemnity; products provided "as is"; Bria's liability capped at US$100; user indemnifies Bria; commercial use allowed for own use only, not for building products for others. Source: https://docs.bria.ai/safety (accessed 2026-12-17)
- Pay-as-you-go (Development): "Capped Liability" — standard indemnification against third-party infringement claims up to a defined limit specified in the agreement (exact cap not publicly stated). Source: https://docs.bria.ai/safety (accessed 2026-12-17)
- Business tier: Bria warrants Output from its own models doesn't infringe third-party IP, privacy or publicity rights; liability capped at greater of 12 months' fees or US$100; full IP & privacy indemnity. Source: https://docs.bria.ai/safety (accessed 2026-12-17)
- Enterprise tier: Bria indemnifies against claims that its products infringe IP, and against claims about its training data and the Output of its own models (copyright, moral rights, trademark, privacy, publicity); the indemnity is NOT capped (E 7.1), subject to applicable terms. Source: https://docs.bria.ai/safety (accessed 2026-12-17)
- Every output carries C2PA credentials, invisible watermark, structured VGL description, attribution traceability. Source: https://docs.bria.ai/safety (accessed 2026-12-17)
- Uncertainty: Exact dollar cap for Pay-as-you-go indemnification not published; boundary of Free-tier "commercial use for own use" vs. productization not fully clarified.

### Workflow / API fit (accessed 2026-12-17)
- API contract: v2 REST endpoints asynchronous by default; submit returns request_id + status_url; poll GET /v2/status/{request_id} or pass webhook_url for push delivery; sync: true available for blocking calls (quick tests, low volume). Source: https://docs.bria.ai (accessed 2026-12-17)
- SDKs: Python (bria-client), TypeScript (@bria-ai/client), cURL/REST, MCP server, agent skills. Source: https://docs.bria.ai (accessed 2026-12-17)
- VGL (Visual Generation Language): Every output returns a structured JSON description of subjects, composition, lighting, style, camera parameters; VGL can be inspected, edited one attribute at a time, and re-rendered without drift. Source: https://docs.bria.ai (accessed 2026-12-17)
- Editing: Fibo 2 supports instruction-based edits, background removal/replacement, erase, Gen Fill, image expansion, upscaling, restyling, relighting; product shot endpoints for cutouts, packshots, shadows, lifestyle scenes, virtual try-on, automotive. Source: https://docs.bria.ai (accessed 2026-12-17)
- Batch: Workflow DAG API supports .times(n) fan-out and batch(...) cross-branch dedupe. Source: https://docs.bria.ai (accessed 2026-12-17)
- Aspect ratios: Fibo 2 supports 21 aspect ratios including panoramic and tall formats. Source: https://docs.bria.ai (accessed 2026-12-17)
- Uncertainty: Exact polling interval recommendations not officially published; webhook signature verification details not fully specified; precise asset retention TTL not quantified.

---

## 2. Adobe Firefly (adobe.com/firefly)

### Pricing caveats (USD, accessed 2026-12-17)
- Firefly Standard: US$9.99/mo; 2,000 generative credits/month; web and mobile only; no Adobe Express Premium or Photoshop. Source: https://renderahouse.com/blog/adobe-firefly-pricing (accessed 2026-12-17); corroborated by https://costbench.com/software/ai-image-generators/adobe-firefly (accessed 2026-12-17)
- Firefly Pro: US$19.99/mo; 4,000 credits/month; includes Photoshop web/mobile and Adobe Express Premium; 4 concurrent generations. Source: https://toolradar.com/tools/adobe-firefly/pricing (accessed 2026-12-17); https://bestbots.com/adobe-firefly-pricing (accessed 2026-12-17)
- Firefly Pro Plus: US$49.99/mo; 10,000 credits/month; 6 concurrent generations. Source: https://toolradar.com/tools/adobe-firefly/pricing (accessed 2026-12-17)
- Firefly Premium: US$199.99/mo; 50,000 credits/month plus unlimited Firefly Video Model access; 6 concurrent generations (implied by top tier per third-party pricing summaries; not explicitly confirmed on Adobe's public pricing page). Source: https://renderahouse.com/blog/adobe-firefly-pricing (accessed 2026-12-17)
- Team plans: per-user, billed annually; per-user rates match individual plans ($19.99/user/mo Pro, $49.99/user/mo Pro Plus, $199.99/user/mo Premium). Enterprise ETLA: custom, contact Adobe sales. Source: https://costbench.com/software/ai-image-generators/adobe-firefly (accessed 2026-12-17); https://community.adobe.com (accessed 2026-12-17)
- Credits reset monthly, do not roll over. Source: https://bestbots.com/adobe-firefly-pricing (accessed 2026-12-17)
- Uncertainty: Exact annual prepaid pricing per tier not fully confirmed from Adobe's own US pricing page (third-party aggregators vary; Adobe's own page shows placeholders). Enterprise ETLA custom pricing could not be confirmed from public pages — requires Adobe sales quote. Whether individual Firefly Premium (without Creative Cloud Pro Plus add-on) triggers indemnification per Adobe's Gen AI Product Specific Terms Section 8 is ambiguous in public docs.

### Commercial-use and indemnity caveats (accessed 2026-12-17)
- Features without the "beta" label are approved for commercial use on all plans including Free. Source: https://business.adobe.com/au/products/firefly-business/firefly-ai-approach (accessed 2026-12-17)
- Free tier: commercial use permitted for non-beta features, but outputs are watermarked and have no IP indemnification. Source: https://licenseorg.com/blog/adobe-firefly-indemnification-explained (accessed 2026-12-17)
- Individual paid plans (Standard, Pro, Pro Plus): commercial use permitted; NO IP indemnification from Adobe; user bears full risk. Source: https://licenseorg.com/blog/adobe-firefly-indemnification-explained (accessed 2026-12-17); https://podvector.ai/articles/product-and-design-randd/adobe-firefly-commercial-use-license-terms-2026 (accessed 2026-12-17)
- Team plans (Creative Cloud for teams): eligible for Firefly Output Indemnification per Adobe Gen AI Product Specific Terms Section 8 (effective 2026-04-23), provided the seat has a Creative Cloud Pro Plus or Edition 4 plan with the indemnification add-on. Adobe defends third-party infringement claims and pays damages up to US$10,000 per Output or per Infringement Claim; statute of limitations 2 years. Source: https://www.adobe.com/go/adobe-gen-ai-addl-terms (accessed 2026-12-17); https://business.adobe.com/assets/pdfs/products/firefly-business/firefly-legal-faqs-enterprise-customers-2024-06-11.pdf (accessed 2026-12-17)
- Enterprise ETLA: full contractual IP indemnification available as a separate entitlement covering Firefly GA features that generate imagery. Source: https://business.adobe.com/assets/pdfs/products/firefly-business/firefly-legal-faqs-enterprise-customers-2024-06-11.pdf (accessed 2026-12-17)
- Conditions to indemnification (Section 8.3): Adobe will NOT indemnify if the claim arises from modification of Output, combination with other materials, use in violation of Terms, use after Adobe instructs stop, Output based on non-text Input, context of Output use, or technical metadata. User must notify Adobe promptly, provide assistance, give exclusive right to control/settle, refrain from admissions without consent. Source: https://www.adobe.com/go/adobe-gen-ai-addl-terms (accessed 2026-12-17)
- Ownership: Adobe states generated Output "may not be protectable by Intellectual Property Rights" (Section 3.2); user retains whatever rights attach, but Adobe disclaims warranty of uniqueness or protectability. Source: https://www.adobe.com/go/adobe-gen-ai-addl-terms (accessed 2026-12-17)
- Training data: Models trained on licensed content (Adobe Stock) and public domain; Adobe does not train on customer data. Source: https://business.adobe.com/au/products/firefly-business/firefly-ai-approach (accessed 2026-12-17)
- Uncertainty: Whether individual Firefly Premium (without Creative Cloud Pro Plus) qualifies for indemnification per the exact contract language is ambiguous — third-party interpretations differ.

### Workflow / API fit (accessed 2026-12-17)
- API: Firefly Creative Production Workflow API (public, documented at developer.adobe.com/firefly-services/docs/workflow-builder-api); separate individual generative APIs (Generate Image, Generate Video, Generate Audio, etc.) under the Firefly API suite. Source: https://developer.adobe.com/firefly-services/docs/workflow-builder-api (accessed 2026-12-17); https://developer.adobe.com/firefly-services/docs/firefly-api/getting-started/changelog (accessed 2026-12-17)
- Workflow API: execute batches with a workflow ID; list/filter batches with pagination; monitor progress (total/completed/failed/pending/processing); cancel pending/running batches; retrieve per-asset results; supports concurrency/rate limiting per batch. Source: https://developer.adobe.com/firefly-services/docs/workflow-builder-api/feature-guide (accessed 2026-12-17)
- Individual generative APIs: synchronous (wait) and asynchronous (check-back) patterns; changelog (March 2026) deprecated non-synchronous APIs — users must use async versions. Source: https://developer.adobe.com/firefly-services/docs/firefly-api/getting-started/changelog (accessed 2026-12-17)
- SDKs: No official SDKs (Python/JS) publicly confirmed; integration via REST API with OAuth 2.0 (client ID/secret flow). Source: https://apiframe.ai/blog/adobe-firefly-api (accessed 2026-12-17)
- Concurrency per plan: Free 1, Standard 2, Pro 4, Pro Plus 6. Source: https://toolradar.com/tools/adobe-firefly/pricing (accessed 2026-12-17); https://community.adobe.com (accessed 2026-12-17)
- Editing: Generative Fill (inpainting) and Generative Expand (outpainting) standard on paid plans. Source: https://business.adobe.com/au/products/firefly-business/firefly-ai-approach (accessed 2026-12-17)
- Aspect ratios: 1:1, 4:3, 3:2, 16:9 plus custom freeform. Source: https://toolradar.com/tools/adobe-firefly/pricing (accessed 2026-12-17)
- Batch: Workflow API supports up to 500 assets per batch. Source: https://developer.adobe.com/firefly-services/docs/workflow-builder-api/feature-guide (accessed 2026-12-17)
- Model control: Firefly Image Model 5 (4MP native, Oct 2025); enterprise customers can train Custom Models on approved assets; partner models (Kling 4.0, Google Veo 2, OpenAI GPT Image 2.6, Nano Banana 2.1) available within Firefly depending on plan and region. Source: https://aigcwhy.com/adobe-firefly-update-history (accessed 2026-12-17); https://business.adobe.com/au/products/firefly-business/custom-models (accessed 2026-12-17)
- Uncertainty: Exact per-plan API rate limits (requests/minute, tokens/minute) not publicly documented beyond concurrency numbers; no public SDK download links confirmed; Enterprise ETLA pricing requires sales quote.

---

## 3. RunwayML (runwayml.com)

### Pricing caveats (USD, vendor US pricing page, accessed 2026-12-17)
- Free: $0; 125 one-time credits; watermarked videos; limited models; 5GB storage. Source: https://runwayml.com/pricing?tab=dev (accessed 2026-12-17)
- Standard: $144/year ($12/mo billed annually) or $15/mo billed monthly; 625 credits/month; image gen from $0.01/image. Source: https://runwayml.com/pricing?tab=dev (accessed 2026-12-17); https://www.anygen.io/showcase/runwayml-pricing/index.html (accessed 2026-12-17)
- Pro: $336/year ($28/mo billed annually) or $35/mo billed monthly; 2,250 credits/month; unlimited upscaling. Source: https://runwayml.com/pricing?tab=dev (accessed 2026-12-17)
- Max: $912/year ($76/mo billed annually) or $95/mo billed monthly; 9,500 credits/month (1-month rollover); HDR, ProRes, image sequences; 3 custom voice clones; 20 parallel generations; up to 10 projects; early access to new models. Source: https://runwayml.com/pricing?tab=dev (accessed 2026-12-17); https://saascrmreview.com/runway-ml-pricing (accessed 2026-12-17)
- Enterprise: Custom (contact sales); unlimited members & workspaces; SSO; SOC 2 Type II; ISO/IEC 27001; no training on your data; uncapped IP indemnification; forward-deployed support; SLAs. Source: https://runwayml.com/pricing?tab=dev (accessed 2026-12-17)
- Per-model usage rates: Video from $0.05/sec; Image from $0.01/image; Audio from $0.0025/sec. Source: https://runwayml.com/pricing?tab=dev (accessed 2026-12-17); https://docs.dev.runwayml.com/guides/pricing/ (accessed 2026-12-17)
- Uncertainty: Exact rate limits / API quotas for the self-serve tier not publicly quantified; detailed credit consumption per model per resolution beyond high-level rates not fully parsed; exact exclusions within Enterprise IP indemnity beyond general categories not confirmed.

### Commercial-use and indemnity caveats (accessed 2026-12-17)
- Output ownership: Runway does not claim ownership of inputs or outputs (§4.4, ToS); users retain rights, but output may not be unique. Source: https://dev.runwayml.com/learn/commercial-use (accessed 2026-12-17)
- Commercial use: Permitted on all plans per ToS, but Runway may use Inputs/Outputs to train/improve models by default for Free, Standard, Pro, and Max plans. Source: https://dev.runwayml.com/learn/commercial-use (accessed 2026-12-17)
- IP indemnification: NOT included on Free/Standard/Pro/Max; user indemnifies Runway for user's Content/Applications (ToS §9). Source: https://dev.runwayml.com/learn/ip-indemnification (accessed 2026-12-17)
- Enterprise: Runway defends and indemnifies customer against third-party IP infringement claims for damages and attorneys' fees, outside the liability cap; covers Runway's own models and models hosted from other labs. Source: https://dev.runwayml.com/learn/ip-indemnification (accessed 2026-12-17)
- Data training opt-out: Enterprise includes contractual "no training on your data" commitment; lower tiers default to allowing training. Source: https://dev.runwayml.com/learn/commercial-use (accessed 2026-12-17); https://dev.runwayml.com/enterprise (accessed 2026-12-17)
- Key exclusions: Indemnity excludes claims arising from customer Inputs, breach of terms, unapproved modifications, or customer applications where infringement would not but for the application. Source: https://dev.runwayml.com/learn/ip-indemnification (accessed 2026-12-17)
- Uncertainty: Whether the Free plan explicitly permits commercial use beyond the general ToS statement was not clarified on vendor's own pages; exact indemnity exclusions (trademark vs. copyright scope, geographic limitations) not confirmed.

### Workflow / API fit (accessed 2026-12-17)
- API: Async, task-based API via Runway Dev portal; SDKs for Python (`runwayml`) and JavaScript/TypeScript (`@runwayml/sdk`). Source: https://docs.dev.runwayml.com/model-routers/generating (accessed 2026-12-17); https://github.com/runwayml/sdk-python/blob/main/CHANGELOG.md (accessed 2026-12-17)
- Sync vs async: Async only — API returns a task ID immediately; client polls for completion (typical 10–30 sec). Source: https://litellm.vercel.app/docs/providers/runwayml/images (accessed 2026-12-17)
- Rate limits: Not publicly quantified; enterprise custom quotas available. Source: https://dev.runwayml.com (accessed 2026-12-17)
- Editing: Gen-4 Image supports advanced settings; full video editing suite (inpainting, motion tracking, object tracking) in Runway Studio UI; API supports reference images for style/subject guidance. Source: https://help.runwayml.com/hc/en-us/articles/37053594806419-Creating-with-Gen-4-Image (accessed 2026-12-17)
- Aspect ratios: Gen-4 Image: 1:1, 16:9, 9:16, 4:3, 3:4 (default 9:16); newer models (Nano Banana 3, Seedream 5.5) support 14 aspect ratios including 21:9 plus auto_1k/auto_1.5k/auto_2k. Source: https://help.runwayml.com/hc/en-us/articles/37053594806419-Creating-with-Gen-4-Image (accessed 2026-12-17); https://docs.dev.runwayml.com/api-details/api_changelog (accessed 2026-12-17)
- Batch: Gen-4 Image "Quantity" generates 4 images per prompt; API outputCount parameter supports 1–4 images per request; Automator extension enables bulk queuing. Source: https://help.runwayml.com/hc/en-us/articles/37053594806419-Creating-with-Gen-4-Image (accessed 2026-12-17)
- Model control: seed parameter for reproducibility; aesthetic range for variation; reference images guide style/subject; newer models add mask edits, background transparent/opaque, SVG output, multi-thinking levels. Source: https://help.runwayml.com/hc/en-us/articles/37053594806419-Creating-with-Gen-4-Image (accessed 2026-12-17)
- Workflows: Visual pipeline builder (input nodes → media model nodes → LLM nodes → output); publish as endpoint and call from Runway Dev; supports mixing Runway models with select third-party models. Source: https://dev.runwayml.com/workflows (accessed 2026-12-17)
- Uncertainty: Exact API rate limits not publicly quantified; per-credit costs for specific model/resolution combinations not fully parsed; Free plan commercial-use boundary not clarified.