# GeoHealth Sentinel — Claude Strategic Replan 1

> **Document purpose**: A frank, structured strategic review of the GeoHealth Sentinel business idea — covering what is already strong, what needs fixing, a strengthened commercial model, competitive landscape analysis, visa criteria checklist, endorsing body guidance, and a ranked action plan.
>
> *Prepared: April 2026 | Strategic input generated with Claude (Anthropic) | For internal use by the founding team*

---

## Table of Contents

1. [The Founding Team — Profiles and Roles](#1-the-founding-team--profiles-and-roles)
2. [Project Overview — Plain Language](#2-project-overview--plain-language)
3. [Honest Assessment — What Is Already Strong](#3-honest-assessment--what-is-already-strong)
4. [Critical Gaps to Fix Before Submission](#4-critical-gaps-to-fix-before-submission)
5. [Competitive Landscape — Named Competitors and How You Are Different](#5-competitive-landscape--named-competitors-and-how-you-are-different)
6. [Strengthened Business Model and Revenue Streams](#6-strengthened-business-model-and-revenue-streams)
7. [Go-to-Market Strategy — Step by Step](#7-go-to-market-strategy--step-by-step)
8. [Innovator Founder Visa Criteria Checklist](#8-innovator-founder-visa-criteria-checklist)
9. [Choosing Your Endorsing Body](#9-choosing-your-endorsing-body)
10. [Technical Roadmap — Refined](#10-technical-roadmap--refined)
11. [Ranked Next Actions](#11-ranked-next-actions)

---

## 1. The Founding Team — Profiles and Roles

This is one of the most important sections of any Innovator Founder Visa application. Endorsing bodies are explicitly looking for teams where the founders are **directly qualified** to deliver what they are proposing. Your partnership is genuinely strong — the two roles map almost perfectly onto the two technical pillars of the product.

---

### Co-Founder 1 — Teslim Arowolo

**Current role**: Database Manager, UK Health Security Agency (UKHSA)

**Why this is exceptionally strong for this visa**:

UKHSA is the exact organisation named in the business plan as a target customer, data partner, and strategic stakeholder. Teslim is not an outsider proposing to work with UKHSA — he has spent his career inside it, managing the health data infrastructure that the platform will rely on. This gives the venture three things that money cannot buy:

- **Data fluency**: First-hand knowledge of how UKHSA's health surveillance datasets are structured, what their quality issues are, and how they can be queried. This directly reduces the biggest technical risk in the project (data access and data wrangling).
- **Institutional credibility**: Connections inside the primary target partner organisation. An endorsing body knows that a UKHSA database manager calling a UKHSA regional director is a warm introduction, not a cold call.
- **Market insight**: Direct understanding of what NHS and UKHSA operational teams actually need, how they procure tools, and what language resonates with decision-makers. This cannot be replicated by a team with no public health background.

**Primary role in the venture**: Chief Data Officer / Business Lead

- Database architecture and data pipeline design
- Stakeholder and partnership development (NHS, UKHSA, local authorities)
- Grant applications and procurement bidding
- Business development, sales strategy, and investor relations

---

### Co-Founder 2 — [Friend's Full Name]

**Current role**: Geospatial Analyst, [Current Organisation]

**Why this is exceptionally strong for this visa**:

The entire technical differentiation of GeoHealth Sentinel rests on the ability to build hyper-local (10–50 metre resolution) geospatial models. This is not a skill that can be learned quickly. Your co-founder is currently doing this professionally — working with geospatial datasets, coordinate reference systems, spatial analysis, and map visualisation as their day job. This directly de-risks the most common objection to technical startups: "how do you know you can actually build it?"

- **Technical execution confidence**: The platform's core capability (geospatial data fusion and spatial AI) is the co-founder's daily professional work. The MVP is not speculative.
- **Tooling knowledge**: Real-world experience with the tools cited in the business plan (QGIS, PostGIS, GeoPandas, spatial APIs). The tech stack is not aspirational — it is already in use.
- **Data source familiarity**: [Friend's name] likely already works with Ordnance Survey, Copernicus/Sentinel satellite data, and open environment datasets. This cuts months off the MVP timeline.

**Primary role in the venture**: Chief Technology Officer / Geospatial Lead

- Geospatial data pipeline and model architecture
- AI/ML model development and validation
- Platform and dashboard build
- Technical partnerships with research institutions and data providers

---

### Why the Founding Pair Is a Compelling Fit

| Dimension | Teslim | [Friend] |
|---|---|---|
| Domain | Health data / UKHSA | Geospatial analysis |
| Business skill | Data management, stakeholder relations | Technical product delivery |
| Visa relevance | Customer and partner network in target market | Core technical capability to build MVP |
| Credibility signal | Works inside primary target organisation | Currently delivering the core product capability professionally |

This is not a "two friends with an idea." It is a **health data professional from the sector's national agency** partnering with a **practising geospatial analyst**. Stated plainly like this, the founding team is one of the strongest parts of your application.

> **Action required**: Both founders need a one-page biography section in the formal business plan. Replace the placeholder `[Your Full Name]` and add the co-founder. Include current employer, years of experience, and one or two specific technical or project highlights that are directly relevant.

---

## 2. Project Overview — Plain Language

GeoHealth Sentinel is a software platform that tells local authorities, NHS trusts, and emergency planners — at the level of specific streets and postcodes — which areas are most likely to experience health emergencies caused by extreme weather, up to 72 hours before they happen.

The UK currently has national-level weather warnings (from the Met Office and UKHSA). What it does not have is a system that tells a local authority director: *"In the next 48 hours, these 15 specific postcodes in Manchester are at high risk for heat-related hospital admissions. Here is which cooling centres to activate and which care homes to call."*

GeoHealth Sentinel builds that system. It does so by stitching together existing open datasets — satellite temperature data, flood models, air quality monitors, UKHSA health surveillance, Ordnance Survey building data, Index of Multiple Deprivation — and running them through AI models trained to find the patterns that predict health events.

The platform delivers three outputs:
1. A live risk map updated every 6–12 hours at 10–50 metre resolution
2. Automated mitigation recommendations ("activate cooling centre X, perform welfare checks in postcodes Y and Z")
3. An equity dashboard that ensures the most deprived and vulnerable communities are prioritised, not just the loudest

---

## 3. Honest Assessment — What Is Already Strong

The existing `GeoHealth_Project.md` is a well-structured first draft. The following elements are genuinely strong and should be kept and strengthened, not replaced.

**1. The problem evidence is excellent**
The statistics cited (3,000 heat deaths in 2022, 10,000+ projected by 2050, 8 million flood-affected properties) are from credible, citable sources. They are compelling and verifiable. This section is already close to submission quality.

**2. The timing is very good**
The 2025 Climate Change Committee report created renewed urgency in UK government. The NHS is under financial pressure and actively looking for AI tools that reduce emergency admissions. The UK AI Strategy is a tailwind for this kind of venture. The macro environment is genuinely favourable.

**3. The open-data strategy is credible and lean**
Building on UKCP18, Environment Agency, ONS, UKHSA, and Ordnance Survey open datasets is not just cost-efficient — it is technically correct. These are the authoritative sources for the UK. A plan that tried to build proprietary data collection from scratch would be less convincing.

**4. The SaaS + grants hybrid model is appropriate**
Public sector healthtech almost always requires a hybrid approach in early years. Grants validate the technology; subscriptions build recurring revenue. The structure is right.

**5. Alignment with national strategies**
The business plan already cites the right policy documents. Endorsing bodies are looking for ventures that are coherent with UK national priorities. Climate adaptation + AI is squarely in the centre of the government's stated ambitions.

---

## 4. Critical Gaps to Fix Before Submission

These are the specific weaknesses that will likely generate difficult questions from an endorsing body. Each one has a concrete fix.

---

### Gap 1 — "No direct competitor exists" is not credible

**The problem**: The business plan currently states that GeoHealth Sentinel faces no direct equivalent. This is factually incorrect, and endorsing bodies will know it. Several well-funded companies operate in this space.

**The fix**: Name the competitors directly (see Section 5), then explain precisely why GeoHealth Sentinel is different and why the UK public sector / NHS market is both underserved and accessible to a new entrant. This actually makes the application *stronger*, not weaker — it shows market research and mature thinking.

---

### Gap 2 — The insurance and property market is completely missing

**The problem**: The plan focuses entirely on selling to local authorities and the NHS. Whilst this is the right long-term public-sector play, these are notoriously slow procurement cycles. The current plan has no fast-revenue commercial path.

**The fix**: Add UK insurers, reinsurers, and property companies as a co-primary commercial market (see Section 6). They are actively buying address-level climate risk data right now with commercial procurement processes. This transforms the viability story.

---

### Gap 3 — The founding team is understated

**The problem**: The plan describes "the founder" in the singular and gives only placeholder text. The team is described generically with no specific qualifications cited.

**The fix**: Add both co-founder profiles as described in Section 1. Teslim's UKHSA background and the friend's current geospatial role are core innovation credibility signals. They should be front and centre, not hidden.

---

### Gap 4 — No named pilot partners or letters of interest

**The problem**: Moving from "potential partnerships will be pursued" to "we have discussed this with the following organisations" is a significant leap in credibility.

**The fix**: Before submitting, contact at least two to three organisations and document the conversation. A one-paragraph email of interest is sufficient at this stage. Target organisations could include:
- A local authority with a climate team (Greater Manchester Combined Authority has an active climate office)
- A regional NHS Integrated Care System sustainability lead
- A university research group (e.g., UCL Institute for Environmental Design and Engineering, University of Leeds climate research)
- A community health charity or asthma/allergy charity (Asthma + Lung UK, for example)

---

### Gap 5 — Regulatory and data governance is too thin

**The problem**: The plan mentions GDPR in passing. For a platform that will handle health surveillance data and will be selling to NHS organisations, this is insufficient. Endorsing bodies know that NHS procurement requires compliance with specific standards.

**The fix**: Add a paragraph explicitly addressing:
- **NHS Data Security and Protection Toolkit (DSPT)**: Required for any vendor handling NHS data or working with NHS trusts
- **Cyber Essentials certification**: Strongly recommended (often required by NHS procurement)
- **UK GDPR Article 9**: Health data is special category data; even aggregated risk models using health data inputs require a lawful basis
- **ICO registration**: The company will need to register with the Information Commissioner's Office from day one

The plan does not need to have solved all of these. It needs to demonstrate that the founders understand they exist and have a plan to address them.

---

### Gap 6 — The proprietary / defensible element is unclear

**The problem**: What exactly is the IP that makes GeoHealth Sentinel hard to copy once it is demonstrated to work? The open data sources are open to everyone. The ML frameworks are open source. If the product works, what stops UKHSA or a larger company from replicating it?

**The fix**: Articulate the IP moat clearly. Likely candidates are:
1. **The training dataset**: The curated, cleaned, fused historical dataset linking specific climate events to postcode-level health outcomes is labour-intensive to build and may have proprietary elements once ONS and UKHSA data are integrated with derived features.
2. **The ensemble model architecture**: The specific combination of physics-informed downscaling + health outcome prediction is non-trivial. It can be described at a high level as proprietary methodology.
3. **The mitigation recommendation logic**: The prescriptive layer (what to do, where, in what priority order) is a product decision layer on top of the data — this is where domain expertise (Teslim's UKHSA knowledge) creates genuine competitive advantage.
4. **Customer relationships and calibration**: A model calibrated to Manchester's specific urban heat island patterns, care home distribution, and deprivation geography is a trained, validated asset — not just a codebase.

---

### Gap 7 — Year 1 milestones are vague

**The problem**: "Minimal revenue in Year 1 focused on validation" does not give an endorsing body a clear picture of progress markers.

**The fix**: State specific, time-bound milestones:
- Month 3: Proof-of-concept heat risk model for one city, validated against 2022/2023 historical heatwave data
- Month 6: Working MVP dashboard, one pilot partner engaged
- Month 9: First paid pilot agreement signed (even at a nominal fee)
- Month 12: Funding application submitted to Innovate UK Smart Grants or NHS AI Lab

---

## 5. Competitive Landscape — Named Competitors and How You Are Different

The following companies are operating in adjacent or overlapping spaces. You need to address them directly.

---

### Climate X (UK, raised ~£12M)

**What they do**: Climate physical risk analytics platform, primarily for financial institutions and insurers. Provides forward-looking asset-level climate risk scores (flood, heat, wind, wildfire) used for loan books, mortgage portfolios, and disclosure reporting.

**How GeoHealth Sentinel is different**:
- Climate X focuses on *financial* and *infrastructure* risk (property values, asset damage). GeoHealth Sentinel focuses on *human health outcomes* — hospital admissions, excess mortality, mental health.
- Climate X does not produce actionable mitigation recommendations for public health responders. It produces risk scores for analysts.
- GeoHealth Sentinel's equity-weighted prioritisation of deprived communities is not a feature of Climate X.

---

### Fathom (Bristol, acquired by Swiss Re)

**What they do**: Global flood risk modelling platform. Very high resolution flood maps and probabilistic risk models. Strong in insurance and government.

**How GeoHealth Sentinel is different**:
- Fathom is flood only; GeoHealth Sentinel is multi-hazard (heat, flood, air quality, vector).
- Fathom models physical flood extent; GeoHealth Sentinel models *health consequences* of flooding (waterborne illness, mental health, displacement).
- Fathom's outputs are risk scores for infrastructure planners; GeoHealth Sentinel's outputs are operational recommendations for NHS and local authority responders.

---

### Jupiter Intelligence (US)

**What they do**: Climate risk analytics for enterprise and government, particularly asset-level physical risk scores under multiple climate scenarios.

**How GeoHealth Sentinel is different**:
- Jupiter is primarily a US-focused, large-enterprise product. Its UK public sector penetration is minimal.
- Same distinction as above: physical asset risk vs. human health risk is a fundamentally different product category.
- Price point: Jupiter targets Fortune 500 companies. GeoHealth Sentinel targets NHS ICS directors and local authority chief resilience officers — a very different procurement context.

---

### Cervest / Climatize.earth

**What they do**: Climate intelligence platform, initially for agriculture and real assets. Climate scores for land and property.

**How GeoHealth Sentinel is different**:
- Cervest faced significant commercial headwinds and pivoted focus. The health sector was never their primary market.
- GeoHealth Sentinel is purpose-built for the nexus of climate and public health, with NHS-specific feature design.

---

### UKHSA Weather-Health Alerts + Met Office (Public Sector)

**What they do**: Regional-scale weather-health alerts, heat-health and cold-health alert systems.

**Why this is not a competitor but a partner and data source**:
- Government systems provide national/regional guidance. They do not — and are not designed to — provide hyper-local operational intelligence.
- UKHSA has explicitly called for private sector innovation to complement its national systems.
- GeoHealth Sentinel's outputs would plug into, not replace, UKHSA systems. This makes UKHSA a potential licensing partner and data provider, not a competitor.

---

### Summary Differentiation Table

| Competitor | Scale | Sector Focus | GeoHealth Sentinel Advantage |
|---|---|---|---|
| Climate X | Asset level | Finance / Insurance | Health outcomes, not asset damage; prescriptive actions |
| Fathom | Flood only | Insurance / Infrastructure | Multi-hazard; health consequence modelling |
| Jupiter Intelligence | Global enterprise | Large corporates | UK NHS-native; affordable public sector pricing |
| Cervest | Land / property | Agriculture / Real assets | Public health nexus; NHS procurement pathway |
| UKHSA / Met Office | National / regional | Government | Hyper-local resolution; mitigation recommendations |

**Your market position**: GeoHealth Sentinel occupies a specific niche that none of the above currently fill — **hyper-local, multi-hazard, health-outcome prediction with prescriptive mitigation for UK public sector and NHS responders**. This position is real and defensible.

---

## 6. Strengthened Business Model and Revenue Streams

The current plan relies almost entirely on B2G (Business-to-Government) sales. Adding two commercial verticals transforms viability.

---

### Revenue Stream A — B2G Public Sector (as planned, retain and strengthen)

**Customers**: Local authorities, NHS Integrated Care Systems, UKHSA, emergency services

**Product**: Full SaaS subscription — live risk dashboard, mitigation recommendations, equity analytics, API access

**Price range**: £5,000–£50,000 per year per organisation depending on size and tier

**Revenue timing**: Slow (12–24 month procurement cycles typical). Best route: pilot agreements first, then framework contracts (NHS Shared Business Services, Crown Commercial Service).

**Realistic Year 2 target**: 5–10 pilot customers at £8,000–£15,000 average = £40,000–£150,000 ARR

---

### Revenue Stream B — B2B Insurance and Reinsurance (NEW — add this)

**Customers**: UK insurers and Lloyd's of London syndicates (Aviva, AXA, Zurich, Swiss Re, Munich Re), specialty climate risk underwriters

**Product**: Address- and postcode-level climate-health risk index scores — delivered as a data feed or API. Insurers use these to price health-related climate liability, refine flood and heat premium models, and fulfil TCFD disclosure obligations.

**Why this is the fastest commercial path**:
- Insurance procurement cycles are 3–6 months, not 18–24 months
- Insurers pay well for validated risk data (£20,000–£200,000+ for data licences depending on scope)
- TCFD (Task Force on Climate-related Financial Disclosures) requirements mean insurers *must* buy climate physical risk data — it is regulatory, not optional
- Climate X and Fathom both serve this market but neither focuses on climate-health outcomes for people rather than assets

**Realistic Year 2 target**: 2–3 pilot data licences at £15,000–£40,000 each = £30,000–£120,000

---

### Revenue Stream C — B2B Property and Real Estate (NEW — add this)

**Customers**: Housing associations, property developers, conveyancers, mortgage lenders, real estate investment trusts

**Product**: Address-level climate-health risk score for properties — integrated into property transaction and portfolio management workflows

**Why this matters**: Rightmove and Zoopla already surface flood risk data. Climate-health risk (heat exposure risk for occupants, flood-related mental health risk, air quality risk) is the next layer that will become standard in property due diligence. The Levelling Up agenda and EPC obligations mean local authorities are also interested in housing stock health risk.

**Realistic Year 2 target**: 1–2 pilot contracts with housing associations at £10,000–£25,000 = £10,000–£50,000

---

### Revenue Stream D — Grants and Publicly Funded Innovation (important early accelerant)

These are not just funding — they provide credibility, peer review validation, and in some cases open doors to public sector customers. Apply for all of the following simultaneously in Year 1:

| Funding Body | Programme | Amount | Notes |
|---|---|---|---|
| Innovate UK | Smart Grants | £25,000–£500,000+ | Apply in first open round after incorporation |
| UKRI | Frontier Research Guarantee | Variable | Good for academic partnership element |
| NHS England AI Lab | NHS AI Lab Accelerator | £50,000–£100,000 cash + support | Requires NHS partnership letter |
| Wellcome Trust | Public Health programme | Variable | Strong fit with climate-health nexus |
| BEIS / DESNZ | Climate Adaptation Fund | Variable | Directly relevant programme |
| Local Authority pilots | Paid discovery contracts | £5,000–£20,000 | Ask councils for a paid feasibility study, not free work |

---

### Revised 5-Year Financial Summary

| Year | Revenue (Low) | Revenue (High) | Key Milestones |
|---|---|---|---|
| Year 1 | £0 | £30,000 | MVP built, 1–2 pilot agreements signed, Innovate UK application submitted |
| Year 2 | £80,000 | £300,000 | 5–10 B2G customers, 1–2 insurance data licences, first grant awarded |
| Year 3 | £300,000 | £700,000 | National NHS framework listing, insurance vertical growing, 1 hire |
| Year 4 | £600,000 | £1,500,000 | International pilot (1 market), 3–5 hires, Series A prep |
| Year 5 | £1,200,000 | £3,000,000 | International expansion or acquisition interest |

These projections are intentionally conservative on the low side and achievable on the high side. They are more precise and credible than "minimal revenue in Year 1."

---

## 7. Go-to-Market Strategy — Step by Step

### Phase 1 — Build and Prove (Months 1–4)

**Goal**: Have something to show. No visa is awarded for an idea alone.

1. Define the exact MVP scope: heat risk prediction for one city (recommend Greater Manchester — well-documented urban heat island, active climate office in the combined authority, strong NHS ICS)
2. Begin data pipeline: pull UKCP18 climate projections, Environment Agency flood risk layers, Ordnance Survey AddressBase, UKHSA excess mortality data, Index of Multiple Deprivation at LSOA level
3. Build the core heat risk model: start simple (gradient boosting regression), iterate toward ensemble methods
4. Build a basic web dashboard: Leaflet.js or Mapbox GL JS map, postcode search, colour-coded risk tiles
5. Validate against 2022 heatwave historical data — can the model retrodict which areas experienced the highest excess mortality?

**Deliverable by end of Month 4**: A working proof-of-concept that can be demonstrated in a browser. This is what you show to endorsing bodies, potential partners, and grant reviewers.

---

### Phase 2 — Partner and Validate (Months 3–8)

**Goal**: Move from a demo to a relationship with at least one real organisation.

1. Contact Greater Manchester Combined Authority's Climate Change and Environment team — they have an active adaptation programme
2. Contact the North West NHS ICS sustainability or population health team — UKHSA contacts can help open this door
3. Contact a UK university climate research group for academic endorsement and potential co-authorship on a methodology paper (this adds massive credibility)
4. Contact Asthma + Lung UK, British Heart Foundation, or Age UK — they are direct beneficiaries of the tool and can provide a letter of support
5. Apply to NHS England AI Lab or a university incubator programme (SETsquared Bristol, Barclays Eagle Labs)

**Deliverable by end of Month 8**: At least one letter of intent or paid pilot agreement. At least one university or research group engaged.

---

### Phase 3 — First Revenue and Grant (Months 6–12)

**Goal**: Money in the bank from sources other than your own pockets.

1. Submit Innovate UK Smart Grant application (runs multiple times per year)
2. First paid pilot: even a £5,000–£10,000 feasibility study contract from a local authority counts as meaningful validation
3. Begin conversations with 1–2 insurance sector contacts (Lloyd's Innovation Lab or InsurTech Gateway are good entry points)
4. Incorporate GeoHealth Sentinel Limited — needed before grant money can land

**Deliverable by end of Month 12**: At least one formal paid engagement and one grant application submitted or funded.

---

## 8. Innovator Founder Visa Criteria Checklist

The endorsing body will assess the business against three criteria. This section maps your business to each.

---

### Criterion 1 — INNOVATIVE

> The business must be genuinely new and different from what already exists. The applicant must have an active role in creating the idea.

| What endorsers look for | How GeoHealth Sentinel meets it | What to add / strengthen |
|---|---|---|
| New product or service not already commercially available | Hyper-local climate-HEALTH prediction with prescriptive mitigation — not offered by named competitors | Compare to named competitors explicitly in the plan |
| Technical or creative innovation, not just a new business doing an existing thing | Physics-informed AI + multi-hazard + health outcome integration is technically novel | Describe the dataset curation and model architecture as proprietary methodology |
| Active founder involvement in creating the idea | Both founders bring direct domain expertise (UKHSA health data + geospatial analysis) | Add biographical paragraphs with specific professional achievements |

**Strength score**: 7/10 currently. With the competitor table and founder bios added: 9/10.

---

### Criterion 2 — VIABLE

> The business must be realistic. The plan must show the founders can actually build and sustain it.

| What endorsers look for | How GeoHealth Sentinel meets it | What to add / strengthen |
|---|---|---|
| Credible budget and financial plan | £15,000 MVP plan with open-source tools is credible | Add specific Year 1 milestones with dates |
| Relevant skills and experience to execute | UKHSA database manager + practising geospatial analyst = direct match | Make this explicit with named qualifications and experience |
| Market evidence and potential customers | Identified market gap in UK public sector | Add named potential partners and evidence of conversations |
| Regulatory awareness | Weak currently | Add DSPT, Cyber Essentials, GDPR health data paragraph |

**Strength score**: 6/10 currently. With named partners and clearer milestones: 8/10.

---

### Criterion 3 — SCALABLE

> The business must have realistic potential for significant growth, job creation, and economic contribution to the UK.

| What endorsers look for | How GeoHealth Sentinel meets it | What to add / strengthen |
|---|---|---|
| Clear path beyond initial customers | NHS framework + insurance + international expansion | Add international expansion section (Gulf states, South Asia) |
| Job creation projections | Mentioned but vague | Add specific: Year 3: 2 hires data science; Year 4: 3–4 hires commercial + engineering |
| Revenue growth trajectory | Too vague currently | Replace "minimal Year 1" with specific milestone table (Section 6) |
| International market potential | Not currently addressed | Add paragraph on export potential: extreme heat markets globally |

**Strength score**: 6/10 currently. With revised financial table and international section: 9/10.

---

## 9. Choosing Your Endorsing Body

You have not yet selected an endorsing body. This is an important decision — different bodies have different focuses, track records, and requirements. Here is a comparison of the most suitable options for GeoHealth Sentinel.

---

### Option A — Innovator International

**Speciality**: Business innovation broadly; strong track record across tech, healthtech, cleantech

**Why it suits GeoHealth Sentinel**: High volume of successful applications; experienced assessors in tech and climate; no requirement for equity stake or investment

**Requirements**: Business plan, founder background evidence, product demonstration where possible

**Recommendation**: **First choice** if you want broad coverage and a well-established process with clear guidance

---

### Option B — SETsquared Partnership

**Speciality**: University-linked deep tech and research-adjacent ventures; strong in climate, energy, healthtech

**Why it suits GeoHealth Sentinel**: The platform has a clear academic research component (novel AI methodology, climate-health modelling). University partnership credibility is very strong here. SETsquared members include University of Bristol, Bath, Exeter, Southampton, and Surrey.

**Requirements**: May require a relationship with one of the member universities; good fit if you pursue a university research partnership (as recommended above)

**Recommendation**: **Strong second choice** especially if you secure a university collaboration. Could also run a university incubation programme simultaneously.

---

### Option C — Envestors

**Speciality**: Investor-facing; strong in ventures seeking equity investment

**Why it suits GeoHealth Sentinel**: If you plan to seek angel or VC investment in Year 2, Envestors has a large investor network

**Potential concern**: Envestors expects a clear investment readiness path. If the primary early funding strategy is grants and public sector contracts (as recommended), this may not be the best fit at this stage.

**Recommendation**: **Consider for a later application round** once the venture has traction, or if you plan an early equity raise

---

### Option D — Haatch Ventures

**Speciality**: SaaS businesses, early-stage digital products

**Why it suits GeoHealth Sentinel**: GeoHealth Sentinel is fundamentally a SaaS platform. Haatch understands the SaaS business model well.

**Recommendation**: **Good alternative to Innovator International** if you want assessors with strong SaaS-specific experience.

---

### Immediate Recommendation

Apply to **Innovator International** as primary choice. In parallel, engage with **SETsquared** to explore the university partnership pathway, which would then support a second or concurrent endorsement application.

Research each body's current intake schedule and application format before committing, as requirements and timelines change.

---

## 10. Technical Roadmap — Refined

### Stage 1 — Data Infrastructure (Months 1–2)

Set up the core data environment. Everything else depends on this.

**Datasets to ingest**:
- UKCP18 probabilistic climate projections (Met Office, free via CEDA archive) — temperature, precipitation at 2.2km resolution
- Environment Agency Flood Map for Planning (open data) — flood risk zones and return periods
- Copernicus Sentinel-2 satellite imagery (free, ESA) — land surface temperature, urban heat island identification
- Ordnance Survey AddressBase Premium (or AddressBase Plus open tier) — building-level addressing for spatial join
- ONS Census 2021 LSOA/MSOA data — age distribution, deprivation index, disability
- Index of Multiple Deprivation 2019 (MHCLG, open) — vulnerability weighting
- UKHSA excess mortality surveillance data (public summaries) or ONS mortality statistics by local authority

**Tools**: Python, GeoPandas, PostGIS (PostgreSQL), GDAL, Rasterio, Xarray for climate NetCDF files

**Output**: A clean, joined spatial database covering the pilot city (Greater Manchester) at LSOA and postcode level

---

### Stage 2 — Core Risk Model (Months 2–4)

Build the heat risk prediction model.

**Phase 2a — Model architecture**:
- Feature engineering: urban heat island intensity (from Sentinel-2 land surface temperature), building density, green space fraction, population age profile, deprivation score, distance to cooling centre
- Target variable: lagged LSOA-level excess heat mortality or heat-related A&E attendances (use ONS/UKHSA historical data for 2018, 2019, 2022 heatwaves)
- Model: start with Random Forest or XGBoost (interpretable, fast to validate); move toward ensemble methods
- Validation: holdout the 2022 heatwave data, train on all prior years, check AUC and spatial accuracy

**Phase 2b — Downscaling**:
- UKCP18 is at 2.2km. Use statistical downscaling (kriging or regression kriging) to bring projections to 100–200m resolution using Sentinel-2 surface temperature as a covariate
- This is where the co-founder's geospatial expertise is directly applied

**Phase 2c — Forecast integration**:
- Pull Met Office Open Data API for 72-hour forecast temperature and humidity
- Apply downscaling pipeline to produce 72-hour forward-looking risk maps updated every 12 hours

**Output**: A running model that produces postcode-level heat risk scores for the next 72 hours

---

### Stage 3 — Dashboard MVP (Months 4–6)

Build the user-facing interface. Keep it simple — the goal is to show, not to impress with UI.

**Technical stack**:
- Backend: FastAPI (Python) — lightweight, async, easy to deploy
- Geospatial API: GeoServer or PostGIS + pg_tileserv for vector tile serving
- Frontend: Mapbox GL JS (free tier sufficient for MVP) or Leaflet.js + OpenStreetMap tiles
- Hosting: AWS or GCP (both have free tier and startup credits programmes — apply for £10,000–£20,000 in cloud credits via AWS Activate or Google for Startups)

**MVP features**:
1. Interactive map — colour-coded postcode-level heat risk for next 72 hours
2. Postcode search — type a postcode, see the risk level and recommended actions
3. Risk detail panel — what is driving the risk (temperature forecast, vulnerability score, deprivation weighting)
4. Basic mitigation recommendations — "High risk: activate cooling centres, contact care homes, issue community alert"
5. Simple login for pilot partner access

**What the MVP does NOT need** (save for later):
- Mobile app
- Real-time IoT data feeds
- Flood or air quality hazards (add in Phase 2 development)
- Multi-user admin
- Billing system

---

### Stage 4 — Validation and Partner Engagement (Months 6–9)

Run the model retroactively against the July 2022 heatwave. Document what the model would have predicted 72 hours before peak mortality and compare it to what actually happened.

This retrospective validation exercise:
- Provides the evidence base for grant applications
- Creates the "product demo" for partner conversations
- Is publishable as a methodology paper or pre-print (arXiv, SSRN) which adds credibility

---

### Stage 5 — Expand Hazards (Year 2 onwards)

Once the heat module is validated and generating revenue:
- **Flooding module**: Add Environment Agency real-time river and tide gauge API data; predict flood-related health consequences (waterborne illness, mental health burden, displacement); integrate with the Met Office extreme precipitation forecast
- **Air quality module**: Use DEFRA Open Air Quality monitoring network + satellite NO2 data; predict respiratory risk at postcode level
- **Vector and pollen module** (longer term): Integrate PHE Lyme disease surveillance, Copernicus pollen forecast, temperature-driven vector habitat suitability models

---

## 11. Ranked Next Actions

These are prioritised by the combination of impact and effort. Do the high-impact, low-effort items first.

| Priority | Action | Effort | Impact | Deadline |
|---|---|---|---|---|
| 1 | Write both founder biographies (1 page each) and add to the main business plan | Low | Very High — transforms the application's credibility | This week |
| 2 | Rewrite the competition section using the named competitor table from Section 5 | Low | High — removes the most obvious endorser objection | This week |
| 3 | Apply for AWS Activate or Google for Startups cloud credits (free, online form) | Very Low | Medium — saves money and signals legitimacy | This week |
| 4 | Start data ingestion: download UKCP18 and ONS Census 2021 data for Greater Manchester | Low | High — begins real technical work | Week 2 |
| 5 | Identify and contact 3 potential pilot partners (list above) — email introduction only | Medium | Very High — a letter of interest before submission = major credibility boost | Month 1 |
| 6 | Add revised financial milestone table to business plan (use table from Section 6) | Low | High — replaces vague Year 1 language with credible specifics | Week 2 |
| 7 | Add regulatory paragraph (DSPT, Cyber Essentials, GDPR) to Section 7 of the plan | Low | Medium | Week 2 |
| 8 | Research and select endorsing body (Innovator International recommended) | Medium | High — determines the specific application format | Month 1 |
| 9 | Add insurance and property revenue streams to business plan Section 4 | Low | High — transforms the commercial viability story | Week 3 |
| 10 | Build data pipeline proof-of-concept for Greater Manchester heat risk | High | Very High — produces a demo to show everyone | Month 1–3 |
| 11 | Submit Innovate UK Smart Grant application (next round) | High | Very High — non-dilutive funding + validation | Ongoing |
| 12 | Draft and publish methodology pre-print once MVP validation is complete | High | Medium/High — academic credibility signal | Month 6–9 |
| 13 | Incorporate GeoHealth Sentinel Limited | Medium | Required before any contracts or grants | Month 2–3 |
| 14 | Register with ICO as a data controller | Very Low | Required for compliance | Upon incorporation |

---

## Appendix A — Key Open Data Sources

| Dataset | Source | Licence | URL |
|---|---|---|---|
| UKCP18 Climate Projections | Met Office / CEDA | Open Government Licence | ceda.ac.uk |
| Environment Agency Flood Map | Environment Agency | Open Government Licence | data.gov.uk |
| Copernicus Sentinel-2 imagery | ESA / Copernicus | Free / Open | sentinel.esa.int |
| Ordnance Survey AddressBase Plus | Ordnance Survey | Free tier available | osdatahub.os.uk |
| Index of Multiple Deprivation | MHCLG / ONS | Open Government Licence | gov.uk/govern... |
| ONS Census 2021 | Office for National Statistics | Open Government Licence | ons.gov.uk |
| DEFRA Air Quality monitoring | DEFRA / AURN | Open Government Licence | uk-air.defra.gov.uk |
| Met Office Open Data API | Met Office | DataPoint API (free) | metoffice.gov.uk |
| PHE / UKHSA health data | UKHSA | Varies — public summaries available | ukhsa.gov.uk |

---

## Appendix B — Glossary of Technical Terms (for the Application)

| Term | Plain language meaning |
|---|---|
| Hyper-local | At the level of individual streets or postcodes (10–50m resolution), not counties or regions |
| Geospatial data | Data that has a physical location attached to it — measurements linked to specific coordinates on a map |
| AI / Machine learning | Computer programs that learn patterns from historical data to make predictions about future events |
| Physics-informed AI | AI models that incorporate known scientific laws (e.g. heat transfer, fluid dynamics) rather than learning purely from data — this makes them more accurate with limited training data |
| Ensemble model | Using multiple AI models together and combining their predictions — more accurate and robust than any single model |
| SaaS | Software as a Service — software delivered via the internet on a subscription basis |
| API | Application Programming Interface — a way for different software systems to exchange data automatically |
| UKCP18 | The UK Climate Projections dataset, produced by the Met Office, providing climate forecasts to 2100 at various resolutions |
| IMD | Index of Multiple Deprivation — the official measure of relative deprivation for small areas in England |
| LSOA | Lower Super Output Area — small geographic units used by ONS containing approximately 400–1,200 households |
| DSPT | Data Security and Protection Toolkit — the NHS's framework for data security compliance, required for vendors working with NHS organisations |
| TCFD | Task Force on Climate-related Financial Disclosures — regulatory framework requiring financial institutions to disclose climate risks |

---

*Document version 1.0 — April 2026*
*For questions or to continue developing this plan, review the companion files `GeoHealth_Project.md` and `explanation_for_Teslim.md` in this repository.*
