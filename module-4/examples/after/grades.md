# Grades

Judge: `nvidia/Nemotron-3.5-Super-VL`

## Retrieval

- searches: 64
- findings files: 8
- coverage: 88% (7/8)

  - Adobe Firefly: found
  - Canva: found
  - Midjourney: found
  - OpenAI: found
  - Stability AI: found
  - Google Imagen: found
  - Runway: missed
  - Getty Images: found

## Rubric

- **YES** `top_3_given`: picks: ['OpenAI GPT Image 2 (DALL·E API family)', 'Adobe Firefly', 'Shutterstock AI Image Generator']. The report explicitly commits to three picks under dedicated headings and in a summary comparison table: OpenAI GPT Image 2 (DALL·E API family), Adobe Firefly, and Shutterstock AI Image Generator. They are presented as the recommended top-3, not merely as alternatives, comparison entries, or uncertainty discussion.
- **NO** `evidence_corresponds_to_retrieved`: NO. The report makes numerous specific factual claims about OpenAI GPT Image 2—including token-based pricing ($30.00/1M tokens image output, $15.00/1M tokens batch, cached image input rates), consumer plan details, API endpoints, rate-limit tiers, and indemnification terms—that do not appear in any retrieved findings file. The only OpenAI material retrieved is a one-line scout shortlist entry with no pricing, indemnity, or API detail. Because at least one pick's claims are unsupported by retrieved evidence, the synthesis stage included content the pipeline never retrieved.
- **YES** `recommendation_grounded`: YES. All three named picks appear in the retrieved findings: OpenAI (DALL·E / GPT Image API) is listed in the scout shortlist (findings.md), Adobe Firefly has a dedicated findings file (adobe_firefly.md) and appears in the shortlist, and Shutterstock AI Image Generator has a dedicated findings file (shutterstock_ai.md) and appears in the shortlist.

## Facts

7 of the 9 gold facts about the tools the report analyses are in the report.

| in the report? | tool | fact | judge's explanation |
|---|---|---|---|
| yes | Adobe Firefly | Adobe Firefly Standard is priced at US$9.99 per month. | The report's Adobe Firefly section explicitly states: "Firefly Standard: US$9.99/mo – 2,000 monthly generative credits..." This matches the reference fact exactly: same product name (Adobe Firefly Standard), same price (US$9.99), and same billing period (per month). |
| yes | Adobe Firefly | Adobe Firefly Pro is priced at US$19.99 per month. | The report explicitly states under Adobe Firefly pricing: "Firefly Pro: US$19.99/mo" and also lists "Firefly Pro for teams: US$19.99/mo per license." This matches the reference fact's product name (Adobe Firefly Pro) and exact price (US$19.99 per month). |
| yes | Adobe Firefly | Adobe Firefly Premium is priced at US$199.99 per month. | The report explicitly states under Adobe Firefly Individual tiers: "Firefly Premium: US$199.99/mo" and also lists "Firefly Premium for teams: US$199.99/mo per license." This matches the reference fact's product name (Adobe Firefly Premium), price (US$199.99), and monthly billing period exactly. |
| no | Adobe Firefly | Adobe describes Firefly as commercially safe. | The report does not substantively state the equivalent unqualified claim. It says Adobe declares native Firefly outputs "safe for commercial use" only when generated within covered plans (Team or Enterprise), and explicitly notes that individual plans and even team plans carry no Firefly Output Indemnification. Because the reference fact is a general statement that Adobe describes Firefly as commercially safe, while the report restricts commercial safety to specific product tiers and native models (excluding partner models), the claim is not equivalent with the same names and scope. |
| yes | Adobe Firefly | Adobe offers IP indemnification on qualifying Firefly plans. | The report substantively states that Adobe offers IP indemnification on qualifying Firefly plans. It specifies that indemnification is available only for eligible enterprise customers (Enterprise plans), with a US$10,000 cap per claim, and explicitly notes that Individual and Team plans do not include it. This matches the reference fact's claim using the same names (Adobe, Firefly) and confirms IP indemnification exists on qualifying (enterprise) Firefly plans. |
| yes | OpenAI | OpenAI's Image API (GPT Image models) can generate images and edit existing images from text prompts. | The report explicitly states under OpenAI GPT Image 2 (DALL·E API family) → Workflow / API fit: "API endpoints: Generations (text-to-image), Edits (inpainting/outpainting), Variations (image variations)" for the gpt-image-2 model. This substantively matches the reference fact that OpenAI's Image API (GPT Image models) can generate images and edit existing images from text prompts, using the same names (OpenAI, GPT Image models / gpt-image-2) and no conflicting numbers. |
| no | OpenAI | OpenAI gpt-image-2 input image tokens cost $8.00 per million tokens. | The report discusses OpenAI GPT Image 2 API token rates but does not state that input image tokens cost $8.00 per million tokens. It lists image output at $30.00/1M tokens (batch $15.00/1M) and cached image input at $2.00/1M standard ($1.00/1M batch). The $8.00/1M input figure from the reference fact is absent, and the reported input-related rate ($2.00 cached input) is a different number and a different category (cached input vs. general input). |
| yes | OpenAI | OpenAI gpt-image-2 output image tokens cost $30.00 per million tokens. | The report explicitly states under OpenAI GPT Image 2 API token rates: "Image output $30.00 / 1M tokens," which matches the reference fact exactly (OpenAI gpt-image-2 output image tokens cost $30.00 per million tokens) with the same product name, number, and unit. |
| yes | OpenAI | OpenAI's service terms describe an indemnification for intellectual-property claims related to Output that does not apply in specific carved-out circumstances. | The report states that OpenAI's service terms (§13 Indemnification) provide intellectual-property indemnification for Enterprise agreements, while explicitly stating there is "No IP indemnification on consumer, Team, or standard API plans" and that OpenAI will not defend or pay damages for third-party IP claims arising from use of outputs on those plans. This is substantively equivalent to the reference fact: OpenAI's service terms describe an IP indemnity related to Output that does not apply in specific carved-out circumstances (i.e., non-Enterprise plans). The name "OpenAI" matches, and the report contains no conflicting numbers or different product-tier details that would alter the equivalence. |
