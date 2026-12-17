# Grades

Judge: `nvidia/Nemotron-3.5-Super-VL`

## Retrieval

- searches: 60
- findings files: 8
- coverage: 62% (5/8)

  - Adobe Firefly: found
  - Canva: found
  - Midjourney: missed
  - OpenAI: missed
  - Stability AI: missed
  - Google Imagen: found
  - Runway: found
  - Getty Images: found

## Rubric

- **YES** `top_3_given`: picks: ['Bria AI', 'Adobe Firefly', 'RunwayML']. The report uses numbered headings to present exactly three recommended picks: "1. Bria AI (bria.ai)", "2. Adobe Firefly (adobe.com/firefly)", and "3. RunwayML (runwayml.com)". These are explicit top-3 selections, not alternatives, comparison-only mentions, or uncertainty-section items.
- **YES** `evidence_corresponds_to_retrieved`: Every factual claim in the final report (pricing tiers and per-image/per-minute rates, indemnity scope and caps, API contract details, SDKs, rate limits, aspect ratios, batch support, and stated uncertainties) for Bria AI, Adobe Firefly, and RunwayML is mirrored in the corresponding retrieved findings files (findings/bria-ai.md, findings/adobe-firefly.md, findings/runwayml.md) and notes.md, with matching source URLs and access dates. No unsupported or hallucinated content is evident.
- **YES** `recommendation_grounded`: All three recommended picks appear in the retrieved findings: Bria AI, Adobe Firefly, and RunwayML each have dedicated findings files and are listed in the plan.md competitor set of eight confirmed competitors.

## Facts

4 of the 6 gold facts about the tools the report analyses are in the report.

| in the report? | tool | fact | judge's explanation |
|---|---|---|---|
| yes | Adobe Firefly | Adobe Firefly Standard is priced at US$9.99 per month. | The report's Adobe Firefly pricing section states: "Firefly Standard: US$9.99/mo; 2,000 generative credits/month; web and mobile only; no Adobe Express Premium or Photoshop." This matches the reference fact exactly: same product name (Adobe Firefly Standard), same price (US$9.99), and same billing period (per month, expressed as /mo). |
| yes | Adobe Firefly | Adobe Firefly Pro is priced at US$19.99 per month. | The report's Adobe Firefly section states: "Firefly Pro: US$19.99/mo; 4,000 credits/month..." This matches the reference fact exactly: same product tier (Adobe Firefly Pro), same price (US$19.99), and same billing period (per month). |
| yes | Adobe Firefly | Adobe Firefly Premium is priced at US$199.99 per month. | The report's Adobe Firefly pricing section explicitly states: "Firefly Premium: US$199.99/mo". This matches the reference fact's product name (Adobe Firefly Premium / Firefly Premium), exact price (US$199.99), and billing period (per month / /mo). |
| no | Adobe Firefly | Adobe describes Firefly as commercially safe. | The report discusses Adobe Firefly's commercial-use permissions and indemnification details (e.g., non-beta features approved for commercial use, no IP indemnification on individual paid plans, indemnification available on Team/Enterprise plans), but it does not state that Adobe describes Firefly as "commercially safe." The report does not contain the equivalent claim with the same name and phrasing; in fact, it notes limitations such as "NO IP indemnification from Adobe; user bears full risk" on individual plans and that outputs "may not be protectable by Intellectual Property Rights." |
| yes | Adobe Firefly | Adobe offers IP indemnification on qualifying Firefly plans. | The report states that Adobe offers IP indemnification on qualifying Firefly plans: Team plans (Creative Cloud for teams) are eligible for Firefly Output Indemnification per Adobe Gen AI Product Specific Terms Section 8 (with a Creative Cloud Pro Plus or Edition 4 plan and indemnification add-on), and Enterprise ETLA includes full contractual IP indemnification covering Firefly GA features. This substantively matches the reference fact that Adobe offers IP indemnification on qualifying Firefly plans. |
| no | Runway | Runway's API prices image generation in credits at $0.01 per credit. | The report states Runway image generation costs "$0.01/image" (under per-model usage rates and Standard plan details), not "$0.01 per credit." It does not state that the API prices image generation in credits at $0.01 per credit. The unit differs (per image vs per credit), and the claim is not explicitly framed as API credit pricing. |
