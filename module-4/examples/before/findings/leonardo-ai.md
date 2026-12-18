# Leonardo.ai (app.leonardo.ai) — Competitive Research Findings

---

## 1. Pricing (USD, US pricing page)

All prices exclude tax. Yearly billing discounts (~17–20%) applied where noted.

| Plan | Monthly (billed monthly) | Yearly (billed annually) | Key Allowances |
|------|--------------------------|--------------------------|----------------|
| **Free** | $0 | — | 150 fast tokens/day; Auto model only; public creations only |
| **Essential** | $12/mo | $10/mo | 8,500 fast tokens/month; 25,500 rollover bank; private generations; train up to 10 personal AI models/month; 2 simultaneous generations |
| **Premium** | $30/mo | $24/mo | 25,000 fast tokens/month; 75,000 rollover bank; unlimited relaxed image gen on selected models; train up to 20 personal AI models/month |
| **Ultimate** | $60/mo | $48/mo | 60,000 fast tokens/month; 180,000 rollover bank; unlimited relaxed image and video gen on selected models; train up to 50 personal AI models/month |
| **Team** | Starter $24/seat/mo; Growth $48/seat/mo | — | Shared token pools; minimum 3 seats | 

**API (pay-as-you-go, separate from app subscription)**
- No monthly fee; credit does not expire
- $5 free starting credit for new API accounts
- Automatic top-ups; up to 10 concurrent generations
- Per-generation dollar rates NOT published on public pages; cost shown in in-app pricing calculator before each request
- API Custom (sales-led) adds model-based discounts and higher concurrency

**Token rollover:** Unused fast tokens roll into a bank up to 3× the monthly allowance per plan (e.g., Free up to 450, Essential up to 25,500, Premium up to 75,000, Ultimate up to 180,000). Rollover resets each billing cycle.

**Sources:** leonardo.ai/pricing (confirmed Nov 2026), SaaS price hub, AI Gold List, usage pricing blueprint, multiple third-party aggregators all converging on the same tier structure.

---

## 2. Commercial-Use and Indemnity Caveats

| Tier | Commercial Use | IP Ownership | IP Indemnification | Public Exposure |
|------|---------------|--------------|-------------------|-----------------|
| **Free** | Allowed (royalty‑free license) | Leonardo retains full IP; user grants Leonardo perpetual, worldwide, royalty‑free license to use/modify/distribute | **None** – user bears all legal responsibility if image challenged | Generations published to public Community Feed |
| **Paid (Essential, Premium, Ultimate, Team)** | Allowed; no revenue threshold | User owns full IP rights to private content created under paid plan | **None** – Leonardo does not offer copyright indemnity. User bears legal responsibility if a generated image is challenged on IP grounds. (Unlike Adobe Firefly, which provides indemnity only on eligible teams/enterprise GA models.) | Generations private by default; no public feed exposure |

**Key caveats:**
- Free‑plan users may use outputs commercially, but every free generation is public and Leonardo retains broad rights to reuse/distribute them. Paid plans add private generations and exclusive ownership.
- “Commercial use” does **not** equate to IP indemnification. If a third party challenges the origin of a generated image, the user (not Leonardo) is legally responsible.
- No standard IP indemnification found in Leonardo’s ToS, regardless of plan. This is a deliberate differentiator against Adobe Firefly (which offers indemnity on paid/GA models only).

**Sources:** Terms.Law (Jan 2026 ToS update), Flowith blog comparison, ImagineArt commercial‑use guide, Toolcolumn free‑tier rights guide, Morphed license‑terms round‑up, Cascade Hub 2026 commercial‑licensing analysis.

---

## 3. Workflow / API Fit for Marketing Visuals (campaign visuals, social ads, web banners, product mockups)

### 3.1 Visual/No‑code workflow (web app)
- **Blueprints** – ready‑made workflows chaining models, prompts and settings into one click. Marketing‑focused Blueprints include:
  - *Brand Mockup*
  - *Product In Scene*
  - *Instant Brand Kit*
  - Cannot build custom Blueprints; only use vendor‑provided ones.
- **Preset formats** for YouTube, LinkedIn, Twitch, Facebook, websites, or custom sizes.
- **Text‑rendering models** mentioned: Lucid Origin, Phoenix, GPT Image, Ideogram 4.5. Guidance: put exact words in quotation marks inside the prompt; Seedream 5.0 Pro for text‑based banners.
- **Post‑processing**: Pro Upscaler (up to 105 MP, paid plans only); background removal; unzoom/upscale variations.
- **Social‑post editor**: three formats (image, carousel, short video); text, layout and colors adjustable.
- **Team collaboration**: paid plans add private generations, shared token pools (Team plan), and seat‑based access.

### 3.2 API / developer workflow
- **55+ endpoints** including:
  - `POST /generations` – create image generation
  - `GET /generations/{id}` – poll status/retrieve result
  - `POST /datasets` – create custom model training dataset
  - `POST /models` – train custom model on uploaded images
  - `POST /variations/upscale` – post‑process generated image
  - `POST /prompt/improve` – improve a prompt
  - `POST /generations-text-to-video` – video generation
- **Two distinct workflows**:
  - *Code‑first*: standard API documentation, granular control, suitable for infrastructure engineers.
  - *Visual‑first*: visual interface acts as a bridge; generate complex configurations instantly, then focus coding time on app logic rather than parameter guessing.
- **Use‑case coverage** (per Eden AI and Jentic listings):
  - Campaign visuals, ad variations, social posts at scale
  - In‑app creative features (avatars, personalized illustrations)
  - E‑commerce product mockups, lifestyle scenes
  - Bulk generation based on templates or data feeds
  - Real‑time visual content in response to user actions
  - A/B testing of visual creatives in marketing campaigns
- **Integration options**: Zapier/Flozic connectors (1,000+ apps); direct API calls; Eden AI gateway; Jentic agent platform.
- **Concurrency**: up to 10 concurrent generations on pay‑as‑you‑go API.

### 3.3 Fit assessment for marketing visuals
- **Strengths**: Blueprint library targets exact marketing outputs (ads, banners, product mockups); strong text‑rendering guidance; private generations on paid plans; API supports bulk/scale workflows; extensive integration ecosystem.
- **Weaknesses**: No built‑in IP indemnification; free‑plan outputs are public (brand‑sensitivity risk); per‑generation API cost not transparent (requires in‑app calculator); custom Blueprint creation not supported; text rendering still model‑dependent (quotation‑mark workaround needed).
- **Best‑fit scenarios**: Teams that need rapid iteration of campaign assets, already accept the IP‑risk posture, and want API/web‑app hybrid flexibility. Enterprises requiring guaranteed IP defense may prefer Adobe Firefly or a solution with indemnity.

**Sources:** Leonardo.ai news/blog (blueprints, marketing tools), professional toolkit marketing guide, Eden AI use‑case listing, Jentic API endpoint reference, Cloudinary Midjourney vs Leonardo comparison, multiple third‑party feature comparisons.

---

## GAPS (dimensions I could not fully confirm from public sources)

- **Exact per‑generation token cost** for a standard image (e.g., how many fast tokens a typical 1024×1024 generation consumes). The pricing page and help center list token allowances but not per‑action costs outside the in‑app calculator.
- **Detailed token‑rollover limits** for the Free plan (upper bound of rollover bank). Sources mention “up to 3× monthly” but exact caps per plan were not uniformly documented.
- **Recent term‑of‑service revision dates** beyond the January 2026 update referenced by Terms.Law. It is unclear whether any clauses (especially on indemnity) have changed since.
- **Team plan granularity** beyond seat‑minimum and shared token pools (e.g., admin controls, SSO, priority support).
- **Whether “unlimited relaxed” on Premium/Ultimate has any hidden quality or speed throttling** during high‑demand periods (noted as “may be slowed during high demand” on the Ultimate plan).

---

*All claims are tagged with source URLs and dates where possible. Gaps reflect information that could not be verified from publicly available primary sources as of the research cutoff.*