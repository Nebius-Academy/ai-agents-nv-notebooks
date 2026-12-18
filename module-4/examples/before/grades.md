# Grades

Judge: `nvidia/Nemotron-3.5-Super-VL`

## Retrieval

- searches: 60
- findings files: 7
- coverage: 25% (2/8)

  - Adobe Firefly: found
  - Canva: missed
  - Midjourney: missed
  - OpenAI: found
  - Stability AI: missed
  - Google Imagen: missed
  - Runway: missed
  - Getty Images: missed

## Rubric

- **YES** `top_3_given`: picks: ['Adobe Firefly', 'DALL-E 3', 'Canva Magic Studio']. The report explicitly presents these three as its recommended top-3 picks through numbered headings (1. Adobe Firefly, 2. DALL-E 3, 3. Canva Magic Studio), a dedicated comparison matrix, and an executive summary that frames them as the three distinct tiers for marketing visuals.
- **YES** `evidence_corresponds_to_retrieved`: The report's executive summary, comparison matrix, section-level details, and open-questions list are directly mirrored in the retrieved findings (especially notes.md and the individual competitor files for Adobe Firefly, DALL-E 3, and Canva Magic Studio). No factual claim appears to lack supporting evidence in the retrieved set.
- **YES** `recommendation_grounded`: All three named picks—Adobe Firefly, DALL-E 3, and Canva Magic Studio—appear in the retrieved findings, both in the consolidated notes.md and in their respective detailed finding files.

## Facts

6 of the 12 gold facts about the tools the report analyses are in the report.

| in the report? | tool | fact | judge's explanation |
|---|---|---|---|
| yes | Adobe Firefly | Adobe Firefly Standard is priced at US$9.99 per month. | The report explicitly states "Adobe Firefly ... Standard $9.99/mo (2,000 cr)" in the Comparison Matrix and "Standard at $9.99/mo includes 2,000 credits" in the Adobe Firefly section. This matches the reference fact exactly: same product name (Adobe Firefly Standard), same price (US$9.99 per month), and same currency. |
| yes | Adobe Firefly | Adobe Firefly Pro is priced at US$19.99 per month. | The report explicitly states "Adobe Firefly ... Pro $19.99/mo (4,000 cr)" in the Comparison Matrix and repeats "Pro at $19.99/mo includes 4,000 credits" in the Adobe Firefly section. This matches the reference fact exactly: same product name (Adobe Firefly Pro), same price (US$19.99), and same billing period (per month). |
| yes | Adobe Firefly | Adobe Firefly Premium is priced at US$199.99 per month. | The report explicitly states "Premium $199.99/mo" in the comparison matrix and "Premium at $199.99/mo includes 50,000 credits/month plus unlimited Firefly Video Model" in the Adobe Firefly section, matching the reference fact's product tier (Adobe Firefly Premium), price (US$199.99), and billing period (per month). |
| no | Adobe Firefly | Adobe describes Firefly as commercially safe. | The report mentions that Adobe Firefly "leads on commercial‑safety" and discusses commercial-use rights and indemnification details, but it does not state that Adobe describes Firefly as commercially safe. The phrase "commercially safe" appears only in the Canva section, where it is cautioned against as a blanket claim. No equivalent claim with the same names (Adobe, Firefly) and the specific assertion that Adobe describes Firefly as commercially safe is present. |
| yes | Adobe Firefly | Adobe offers IP indemnification on qualifying Firefly plans. | The report states that Adobe Firefly provides IP indemnification for enterprise/Creative Cloud customers under specific contracts, while individual plans do not include it. This is substantively equivalent to the reference fact that Adobe offers IP indemnification on qualifying Firefly plans, using the same product name (Adobe Firefly) and the same concept of indemnification being limited to qualifying/enterprise plans rather than all tiers. |
| yes | Canva | Canva Shield indemnifies eligible enterprise customers for AI output produced via Magic Studio. | The report explicitly states that Canva Shield provides AI output indemnification for IP infringement claims arising from Magic Studio output for enterprise customers with 100+ seats, matching the reference fact's product name (Canva Shield), eligible customer tier (enterprise), and scope (AI output produced via Magic Studio). |
| no | Canva | Canva's AI product terms specify that ownership and licence rules for AI output differ from those of other Canva assets. | The report discusses Canva Magic Studio's commercial-use restrictions (AI images must be incorporated into an original design; standalone use restricted) and indemnification terms (enterprise-only Canva Shield), but it does not state that Canva's AI product terms specify that ownership and licence rules for AI output differ from those of other Canva assets. No equivalent claim about differing ownership/licence rules between AI output and other Canva assets appears in the text. |
| no | Canva | Canva's AI product terms state that the user is solely responsible for use of AI output in a commercial context and should seek professional and independent advice. | The report discusses Canva's lack of IP indemnification on lower tiers and that users bear full legal exposure, but it does not state that the user is solely responsible for commercial use of AI output and should seek professional and independent advice. The specific advice-seeking language and equivalent claim are absent. |
| no | OpenAI | OpenAI's Image API (GPT Image models) can generate images and edit existing images from text prompts. | The report discusses DALL-E 3's API for programmatic image generation from text prompts, but it does not state that OpenAI's Image API (GPT Image models) can both generate images and edit existing images from text prompts. It never attributes those capabilities to "GPT Image models," and it contains no mention of image editing functionality. The only reference to "GPT Image 1.5" appears in an uncertainty note about possible deprecation/replacement, not as a confirmed capability claim. |
| no | OpenAI | OpenAI gpt-image-2 input image tokens cost $8.00 per million tokens. | The report discusses DALL-E 3 API pricing per image ($0.040–$0.12/img) and mentions "GPT Image 1.5 or newer models" only in an uncertainty note, but it never states that OpenAI gpt-image-2 input image tokens cost $8.00 per million tokens, nor does it mention gpt-image-2, input image tokens, or that specific price. |
| no | OpenAI | OpenAI gpt-image-2 output image tokens cost $30.00 per million tokens. | The report discusses DALL-E 3, Adobe Firefly, and Canva Magic Studio, with DALL-E 3 API pricing listed per image ($0.040–$0.12/img). It does not mention "gpt-image-2" anywhere, nor does it state any price of $30.00 per million output image tokens. The only related mention is a speculative reference to "GPT Image 1.5 or newer models" in an uncertainty note, which is a different model and contains no pricing claim. |
| yes | OpenAI | OpenAI's service terms describe an indemnification for intellectual-property claims related to Output that does not apply in specific carved-out circumstances. | The report states that DALL-E 3 (OpenAI's product) API customers receive IP indemnification under OpenAI's Services Agreement (§13.1), and that this indemnity does not apply in specific enumerated carved-out circumstances (e.g., known infringement, disabled safety features, modifications, trademark claims, Third-Party Offerings, Beta Services). This substantively matches the reference fact: OpenAI's service terms describe IP indemnification related to Output with specific exclusions. |
