# AI and Software Industry: State as of December 2026 and Direction

> Research notes compiled 25 Dec 2026. Every figure is dated. "Run-rate/ARR" figures are mostly press-reported or self-reported, not audited, and definitions differ by company (gross vs net, contracted vs billed). Items marked **[single-source]** or **[unverified]** were found in only one secondary source and should be re-checked before being relied on.

## 1. What is the size and growth of the AI market in 2026 (models, infrastructure, applications, agents), and forecasts to 2030?

### Takeaway
Total worldwide AI spending is about $2.7 trillion in 2026 (Gartner, Sept 2026), growing ~50% a year, and more than half of it is infrastructure. The application/model layer is far smaller but growing faster: enterprise AI deployment spend was ~$177B (Menlo, Nov 2026, up 5.4x in a year), and the two leading labs together run at roughly $130–150B annualised revenue.

### Cited Findings

**Total market (Gartner)**
- Sept 2026 forecast: worldwide AI spending $2.7T in 2026 (table: ~$2.67T), +49.5% YoY; ~$3.64T in 2027 (+36.2%). AI infrastructure ≈ $1.48T and AI software ≈ $462B of the 2026 total. — [Gartner, 16 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-16-gartner-forecasts-worldwide-ai-spending-to-grow-49-point-5-percent-in-2026); [Computerworld](https://computerworld.com/article/4225808/ai-spend-will-jump-49-5-in-2026-says-gartner-2.html)
- Gartner revised the 2026 figure upward three times in the year: $2.5T (Jan 2026) → ~$2.59T, +47% (May 2026) → $2.7T (Sept 2026). — [Gartner Jan 2026](https://www.gartner.com/en/newsroom/press-releases/2026-1-15-gartner-says-worldwide-ai-spending-will-total-2-point-5-trillion-dollars-in-2026); [Gartner May 2026](https://www.gartner.com/en/newsroom/press-releases/2026-05-19-gartner-forecasts-worldwide-ai-spending-to-grow-47-percent-in-2026)
- End-user spending on AI models and platforms only: $64B in 2026, +63.4% from $39B in 2025. — [Gartner, 20 Jul 2026](https://www.gartner.com/en/newsroom/press-releases/2026-07-20-gartner-forecasts-worldwide-ai-platforms-and-models-market-to-grow-63-percent-in-2026)
- Older (Dec 2025) Gartner forecast put total AI spending at $4.7T by 2029, and Gartner cites a $1.2T AI-services opportunity by 2030. **[from search summary of Gartner abstracts; exact document not opened — verify]** — [Gartner abstract](https://www.gartner.com/en/documents/7296130)

**Enterprise AI deployment spend (Menlo Ventures, "2026: The State of Enterprise AI", published 3 Nov 2026)**
- Enterprise AI deployment spend ≈ $176.8B by Sept 2026, 5.4x the ~$33B of 2025; trajectory $1.7B (2023) → $8.5B (2024) → $33B (2025) → $177B (2026), i.e. ~100x in three years. Note the 2025 baseline was revised (the 2025 edition said $37B). — [Menlo Ventures report PDF](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf); [HPCwire summary](https://www.hpcwire.com/aiwire/2026/11/03/menlo-venturest-enterprise-ai-spending-hits-177b-up-5-4x-in-one-year-as-agents-take-over/)
- Anthropic, OpenAI and Google capture 69% of that spend ($122.7B), up from 50% a year earlier. — [Menlo Ventures report PDF](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)
- Companies planned to spend 1.9x 2025 levels and actually spent 4.7x — about 2.5x over budget. — [Menlo Ventures report PDF](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)
- Agents generate ~80% of tokens on OpenRouter. — [vmblog summary](https://vmblog.com/archive/2026/11/03/menlo-ventures-2026-state-of-enterprise-ai-report-enterprise-ai-spending-hits-177b-up-5-4x-in-one-year-as-agents-take-over.aspx)
- Caveat: survey of ~400 US enterprise decision-makers plus a bottom-up model; Menlo is an investor in Anthropic and OpenRouter. — [Menlo Ventures report PDF](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)

**Infrastructure / chips / data centres**
- Nvidia Q3 FY2027 (quarter ended 25 Oct 2026, reported 17 Nov 2026): revenue $115.8B (+103% YoY, +20% QoQ); data centre $107.6B (+110% YoY, ~93% of revenue); hyperscalers $60.1B (+71%) vs AI clouds/industrial/enterprise $47.5B (+195%); Q4 guide $130B ±3% (14-week quarter); gross margin ~71–72% guided. — [Guru3D](https://www.guru3d.com/story/nvidia-q3-fy2027-usd-1158-billion-revenue-data-center-usd-1076-billion-usd-130-billion-q4/); [Fierce Network](https://www.fierce-network.com/newswire/nvidia-revenue-more-doubles-vera-rubin-ramps); [release via StreetInsider](https://www.streetinsider.com/dr/news.php?gfv=1&id=27363954)
- Hyperscaler capex: Google, Amazon, Microsoft and Meta collectively planned ~$725B in 2026, +77% from $410B in 2025 (FT figures, as of April 2026 earnings). — [Yahoo Finance](https://finance.yahoo.com/markets/article/magnificent-7-earnings-rush-reveals-ai-spending-surge-with-hyperscaler-capex-set-to-reach-725-billion-in-2026-224901707.html); [Tom's Hardware](https://www.tomshardware.com/uk/tech-industry/big-tech/big-techs-ai-spending-plans-reach-725-billion)
- After Q2 2026 earnings (late July 2026): Amazon raised 2026 capex $200B → $220B (memory costs); Alphabet to $195–205B with a "significant increase" flagged for 2027; Meta to $130–145B and disclosed $279B of future AI data-centre lease obligations (+53% QoQ); Microsoft calendar-2026 ~ $175–190B (sources conflict), with $25B attributed to higher component/memory prices. Google Cloud grew 82% YoY in Q2 2026. — [Motley Fool, 3 Aug 2026](https://www.fool.com/investing/2026/08/03/microsoft-and-amazon-won-the-ai-spending-week/); [Tom's Hardware](https://www.tomshardware.com/tech-industry/big-tech/microsoft-attributed-25-billion-of-its-record-ai-budget-to-memory-chip-costs)
- 2027 forecasts for the big-four hyperscalers' capex: Stifel $1.1T, Goldman Sachs $1.2T, Moody's "close to $1T". Aggregate hyperscaler free cash flow is projected to turn negative in 2027 before recovering in 2028. — [Stifel via Crypto Briefing](https://cryptobriefing.com/stifel-hyperscaler-capex-1-1-trillion-2027/); [DCD on Moody's](https://datacenterdynamics.com/en/news/moodys-hyperscaler-capex-forecasts-marked-up-by-85bn-to-close-in-on-1trn-by-2027/); [Khaleej Times](https://www.khaleejtimes.com/business/tech/ai-investment-boom-puts-big-techs-free-cash-flow-under-pressure?amp=1)
- AI data-centre power capacity reached 29.6 GW (Stanford AI Index 2026, published April 2026 — data mostly through 2025). — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

**Investment (older data, calendar 2025)**
- Global corporate AI investment $581.7B in 2025 (+130%); private investment $344.7B (+127.5%); US $285.9B = 23.1x China's $12.4B (China state guidance funds not captured). — [Stanford HAI AI Index 2026](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

### Inferences
- The market is an inverted pyramid: ~$1.5T infrastructure spend sits on ~$177B enterprise application/model spend and ~$130–150B of lab revenue. The gap between capex and end revenue is the core of both the bull case (demand is growing 5x/yr) and the bubble case (see §6).
- Forecast revisions in 2026 were all upward and enterprises overspent budgets by 2.5x; demand, not supply of ideas, was the surprise in 2026.
- Non-hyperscaler Nvidia customers (neoclouds, sovereigns, enterprises) are now growing much faster (+195%) than hyperscalers (+71%), signalling a broadening buyer base.

### Gaps
- No verified total-market 2030 figure was found (Gartner's public headline stops at 2027/2029). IDC, Bloomberg Intelligence and McKinsey 2030 forecasts were not retrieved.
- No dedicated "AI agents market" size from a primary source; Menlo's layer/department breakdown (coding, support, etc. in dollars) could not be extracted because the report pages returned HTTP 403.
- Q3 2026 (late October) hyperscaler capex and AI-cloud revenue figures were not found; figures above are as of July 2026.

## 2. What is the state of the art in late 2026, and what are the main players' positions and revenues?

### Takeaway
Frontier capability is still accelerating: METR's Nov 2026 update puts the frontier "time horizon" at up to ~27 hours of human-equivalent work, doubling roughly every 3.6 months. Commercially, Anthropic and OpenAI are roughly level at ~$70B+ gross annualised revenue each, three labs take ~69% of enterprise AI spend, and Chinese open-weight models lead global open-model usage.

### Cited Findings

**Capability**
- METR Q4 2026 update (20 Nov 2026) covers public models through Anthropic's Opus 5.5 and OpenAI's "GPT-6 Astra"; frontier 50%-success time horizon up to ~27 hours on verifiable tasks; doubling time ~3.6 months (95% CI 2.08–4.94), vs ~7 months over 2019–2025. METR cautions that model judgment trails human experts on tasks without clear feedback, and that containerised evals may overstate real-world ability. — [METR, 20 Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/); [secondary: FourWeekMBA](https://fourweekmba.com/ai-metr-claude-gpt-6-task-horizons-double-every-3-6-months/)
- Stanford AI Index 2026 (April 2026; older data): SWE-bench Verified rose from ~60% to near 100% in one year; agent success on Terminal-Bench rose from 20% (2025) to 77.3%; AI agents solved cybersecurity problems 93% of the time (15% in 2024). Weak spots: coherent video, multi-step planning, financial analysis; robots succeed at only 12% of real household tasks. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report); [AI Index report](https://hai.stanford.edu/ai-index/2026-ai-index-report)
- Transparency is declining: Foundation Model Transparency Index average fell to 40 from 58. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

**Lab revenues (basis matters: Anthropic reports gross incl. cloud-partner sales; OpenAI reports net)**
- OpenAI: ARR "nears $70B" on a gross basis (Axios scoop, 29 Sep 2026); WSJ reportedly put it at ~$50B on OpenAI's net basis at end-Nov 2026, roughly flat for two months. — [Axios, 29 Sep 2026](https://axios.com/2026/09/29/scoop-openais-annual-recurring-revenue-nears-70b); [FourWeekMBA summary of WSJ](https://fourweekmba.com/ai-openai-vs-anthropic-run-rates-in-2026-50b-vs-81b-charted/)
- Anthropic: ~$9B run-rate late 2025 → >$30B → $47B (late May 2026) → ~$81B at 31 Oct 2026 (last filed figure, gross). — [TechCrunch, 8 Jul 2026](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/); [FourWeekMBA](https://fourweekmba.com/ai-openai-vs-anthropic-run-rates-in-2026-50b-vs-81b-charted/)
- On a common gross basis at end-Sept 2026: Anthropic ~$71B vs OpenAI ~$70B; both have indicated slower growth than trend. — [Epoch AI](https://epoch.ai/data-insights/anthropic-openai-revenue)
- Traders describe both companies' revenue as a "black box". — [Bloomberg Government](https://news.bgov.com/securities-law/black-box-revenue-from-anthropic-and-openai-stumps-traders)
- Enterprise share: Anthropic + OpenAI + Google = 69% of enterprise AI spend (2026). — [Menlo Ventures](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)

**Nvidia**
- Jensen Huang resigned as CEO and director on 12 Nov 2026 amid a scandal (reported affairs and alleged foreign-intelligence targeting); CFO Colette Kress is interim CEO; shares fell as much as 14% intraday, closing −4.3%. Q4 guidance assumes no China data-centre compute revenue. — [CFO Dive](https://www.cfodive.com/news/nvidia-ceo-resigns-scandal-cfo-named-interim-ceo-ai/874479/); [Al Jazeera, 12 Nov 2026](https://www.aljazeera.com/news/2026/11/12/why-did-nvidia-ceo-jensen-huang-resign-and-who-is-colette-kress); [Nvidia 8-K](https://www.sec.gov/Archives/edgar/data/0001045810/000104581026000082/nvidiaannouncesceotransiti.htm)

**Coding agents (largest application category)**
- Cursor (Anysphere): $100M ARR (Jan 2025) → $500M (Jun 2025) → $1B (Nov 2025) → >$2B (Feb/Mar 2026); ~60% of revenue from corporate buyers. — [TechCrunch, 2 Mar 2026](https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue)
- A later secondary source reports Cursor at a ~$4B run-rate and a $60B all-stock acquisition by SpaceX closing Aug 2026. **[single-source, unverified — check before use]** — [Value Add VC tracker](https://valueaddvc.com/vibe-coding-market)
- Claude Code alone: run-rate above $2.5B as of 12 Feb 2026 (Anthropic disclosure; older). **[via search summary]** — [Neuronfeed](https://neuronfeed.com/intelligence/state-of-ai-coding-tools-2026)
- Lovable: $400M ARR (Feb 2026), $500M (June 2026, company statement). Replit: ~$525M (Sacra estimate, Apr 2026), targeting $1B by end-2026. Cognition: reported $900M (Sept 2026), valuation $26B (May 2026) → $48B (Sept 2026); another estimate says ~$492M — conflicting. — [New Market Pitch](https://newmarketpitch.com/blogs/news/vibe-coding-top-revenue); [FourWeekMBA](https://fourweekmba.com/ai-cognition-modal-among-4-ai-startups-past-a-1b-run-rate/)
- AI-native companies hold 96% of enterprise coding-AI spend (incumbents lead IT 91%, data science 88%, HR 68%). — [Menlo Ventures](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)

**Open-source / China**
- Chinese models were ~41% of Hugging Face downloads Feb 2025–Feb 2026 vs 36.5% US; Qwen overtook Llama in cumulative downloads and has 100,000+ derivatives; Chinese open models ≈ 30% of global AI usage per SCMP. — [MIT Technology Review, 21 Apr 2026](https://www.technologyreview.com/2026/04/21/1135658/china-open-source-models-ai-artificial-intelligence/); [USCC paper, Mar 2026](https://www.uscc.gov/sites/default/files/2026-03/Two_Loops--How_Chinas_Open_AI_Strategy_Reinforces_Its_Industrial_Dominance.pdf); [SCMP](https://www.scmp.com/tech/tech-trends/article/3335602/chinas-open-source-models-make-30-global-ai-usage-led-qwen-and-deepseek)
- US–China top-model performance gap: Anthropic's top model led by 2.7% as of March 2026. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)
- Counterpoint (Dec 2026): Rhodium Group argues the Chinese edge is diminishing ("Winter Is Coming"); chip/HBM-memory supply is the binding constraint, and DeepSeek reportedly found Huawei chips inadequate. — [Rhodium Group](https://rhg.com/research/winter-is-coming-the-diminishing-edge-of-chinese-ai-models/)

**Europe / India**
- Mistral: run-rate passed $400M (from ~$20M a year earlier); CEO targets >€1B in 2026; ~60% of revenue from Europe; raised $830M debt for Nvidia-based data centres and plans €1.2B in Sweden. Cohere ~ $240M ARR. — [PYMNTS](https://www.pymnts.com/artificial-intelligence-2/2026/mistral-pushes-eu-ai-freedom-as-revenues-top-400-million/); [The Decoder](https://the-decoder.com/mistrals-revenue-grows-20x-in-one-year-as-europe-pushes-for-ai-independence/); [Sacra](https://sacra.com/research/european-sovereign-ai-chinese-ai/)
- India: AI startup funding ~$1.6–1.9B in 2026 (Tracxn Jan–Sep $1.6B; AIM full-year tally $1.87B over 90 rounds), top 10 rounds = 90% of total; Sarvam became the first Indian foundation-model unicorn ($234M at $1.5B). Data-centre firms raised $1.6B equity in 2026 (six-year high); top-7 markets at 1,789 MW operational (H1 2026); tax holiday to 2047 for data centres. Only 40% of the IndiaAI Mission's FY26 allocation was used. — [YourStory/Tracxn](https://yourstory.com/2026/11/india-ai-funding-nearly-doubles-jan-sept-2026-tracxn); [Analytics India Magazine](https://analyticsindiamag.com/ai-startups/every-indian-ai-funding-round-of-2026-ranked/); [Deccan Herald](https://www.deccanherald.com/business/india-data-centre-firms-raise-16-billion-in-2026-fuelled-by-nxtra-and-ai-demand-4248558); [Inc42](https://inc42.com/buzz/after-record-funding-whats-next-for-indian-ai-startups-in-2027/)

### Inferences
- Value is concentrating at the model layer (69% share) faster than at the app layer, which raises platform risk for thin "wrapper" products and raises the value of proprietary data, workflow and distribution.
- India's AI funding (~$1.6–1.9B) is under 1% of US private AI investment ($286B in 2025): India is a deployment/services/data-centre market more than a frontier-model market.
- Sovereign AI in Europe is being monetised as compute + compliance rather than as national models.

### Gaps
- No reliable late-2026 data found on on-device AI (Apple/Qualcomm/NPU PCs) or on multimodal/video-generation revenue.
- Google Gemini and Microsoft Copilot revenue/usage figures for late 2026 were not retrieved; nor xAI, Meta AI.
- The Air Street "State of AI Report 2026" was not found in search results.
- Whether Nvidia has named a permanent CEO since mid-Nov 2026 is unconfirmed.

## 3. How is AI changing SaaS and software business models? Which categories are being disrupted?

### Takeaway
2026 was the year of the "SaaSpocalypse": public software lost on the order of $1–2T of market value on fears that agents shrink seat counts, and pricing is moving to hybrid seat + usage, with outcome-based pricing still a minority. Meanwhile AI-native companies run at $1–10M revenue per employee, and solo founding is rising sharply — but margins after compute are poorly documented.

### Cited Findings
- US software stocks lost about $2T in early 2026 on agentic-AI fears (BCG); Forrester counts >$1T erased in one week of early Feb 2026; another source cites $285B erased in Feb 2026 (differing scopes). — [BCG](https://www.bcg.com/publications/2026/saas-pricing-must-change-agentic-ai); [Forrester](https://www.forrester.com/blogs/saas-as-we-know-it-is-dead-how-to-survive-the-saas-pocalypse); [The Next Web, 5 May 2026](https://thenextweb.com/news/saas-stagnation-ai-native-agentic-enterprise-spend)
- Seat-based revenue's share of enterprise software contracts fell from 21% to 15% in twelve months. — [The Next Web, 5 May 2026](https://thenextweb.com/news/saas-stagnation-ai-native-agentic-enterprise-spend)
- Gartner predicts ≥40% of enterprise SaaS spend will shift from per-seat to usage-, agent- or outcome-based pricing by 2030. **[via search summary; originating page not confirmed]** — [IDC blog on outcomes over seats, 19 Feb 2026](https://www.idc.com/resource-center/blog/outcomes-over-seats-how-ai-is-redefining-growth-prospects-for-european-software-vendors/)
- ICONIQ: among companies revisiting AI pricing, subscription still leads at 58%, consumption-based 35%, outcome-based 18%. **[via search summary]** — [Chargebee](https://www.chargebee.com/blog/saas-business-model-ai-monetization/)
- BCG: most SaaS vendors cannot yet implement outcome pricing — outcomes are not measured and not attributable to the platform; "premature to declare seat-based pricing dead". — [BCG](https://www.bcg.com/publications/2026/saas-pricing-must-change-agentic-ai)
- Margin risk: token use per outcome is unpredictable, making outcome-priced margins hard to control. — [Citywire](https://citywire.com/ch/news/the-secret-tech-investor-are-saas-stocks-doomed-forever/a2489704)
- Exposure framework: seat-based, labour-linked SaaS is most exposed; systems of record and data-rich verticals are more resilient. — [Oliver Wyman](https://www.oliverwyman.com/en/insights/2026/how-agentic-ai-reshaping-saas-valuations/); [Bain](https://bain.com/insights/why-saas-stocks-have-dropped-and-what-it-signals-for-softwares-next-chapter)
- Examples of vendor response: Salesforce flat-fee Agentic Enterprise License Agreement; Monday.com seat + AI usage. **[via search summary]** — [BCG](https://www.bcg.com/publications/2026/saas-pricing-must-change-agentic-ai)
- Incumbents can win too: Gusto (14 yrs old) saw revenue accelerate five straight quarters and passed $1B TTM (May 2026); Clio (18 yrs old) went from $200M ARR mid-2024 to $500M (May 2026) after embedding AI. — [TechCrunch, 8 Jul 2026](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/)
- Lean teams: Lovable at $400M ARR (Feb 2026) ≈ $2.77M ARR per employee; AI-native companies reach $1–10M revenue/employee vs $200–350K in the PLG era. — [We Are Founders](https://www.wearefounders.uk/the-30-highest-valued-solo-startups-of-2026/); [Value Add VC](https://valueaddvc.com/blog/founder-leverage-in-the-ai-era-how-much-more-can-one-person-build-now-vs-2020)
- Solo founders: 23.7% of new US ventures in 2019 → 36.3% by mid-2025; reportedly 63% of new C-corps on Stripe Atlas in Q2 2026 **[unverified]**. — [Fortune, 18 May 2026](https://fortune.com/2026/05/18/solo-founders-ai-automation-entire-teams-entrepreneurs/); [PYMNTS](https://www.pymnts.com/startups/2026/weekender-honey-i-shrunk-unicorn/)
- Caveat: revenue per employee "doesn't reflect profit after compute bills, contractors and platform tolls". — [PYMNTS](https://www.pymnts.com/startups/2026/weekender-honey-i-shrunk-unicorn/)
- Labour signal: employment of software developers aged 22–25 down nearly 20% since 2024; similar pattern in customer service. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

### Inferences
- Most disrupted: per-seat tools whose seats map to labour that agents replace (support desks, SDR/sales engagement, basic dev tools, low-code, content/marketing tooling, outsourced BPO/IT services). Most resilient: systems of record, regulated/data-rich verticals, and incumbents that embed AI into owned workflows (Gusto, Clio).
- Outcome pricing is constrained by measurement and attribution — tooling that meters, attributes and bills AI outcomes (and controls token cost per outcome) is itself an opportunity.
- With code cheap to write, defensibility shifts to distribution, proprietary data, trust/compliance and integration depth; expect more, smaller companies and price pressure on generic software.

### Gaps
- No reliable aggregate gross-margin data for AI-native companies (Bessemer/ICONIQ benchmark reports not retrieved).
- No hard data on security-incident rates in vibe-coded apps.
- Year-end 2026 software index performance (e.g. IGV) not retrieved; the sell-off figures are from Feb–May 2026.

## 4. Which AI application categories have real revenue and adoption, and which are overhyped or failing?

### Takeaway
Coding is the clear breakout (multiple products at $0.5–4B run-rate), followed by customer-support agents, clinical documentation/clinician search, legal, enterprise search and human-data services. Broad horizontal "agents for everything" inside enterprises under-deliver: only ~14–25% of pilots reach production and only ~23–29% of organisations report significant ROI.

### Cited Findings

**Working (revenue evidence)**
- Coding: Cursor >$2B (Mar 2026), Claude Code >$2.5B (Feb 2026), Lovable $500M (Jun 2026), Replit ~$525M est. (Apr 2026), Cognition up to $900M reported (Sept 2026). — [TechCrunch](https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue); [New Market Pitch](https://newmarketpitch.com/blogs/news/vibe-coding-top-revenue)
- Customer support: Sierra took 7 quarters to its first $100M ARR, then ~2 quarters to $200M (May 2026); a leaderboard lists ~$1B ARR by Oct 2026 at $15.75B valuation **[single-source]**. Decagon $44M (end-2025) → $100M (Jul/Aug 2026). — [TechCrunch, 8 Jul 2026](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/); [AI Funding Tracker leaderboard](https://aifundingtracker.com/ai-arr-leaderboard/); [Sacra on Decagon](https://sacra.com/c/decagon/)
- Healthcare: OpenEvidence ~$300M annualised (Sacra est., Jul 2026); Abridge $100M ARR (May 2025 — older) plus $316M Series E extension (Apr 2026); note-generation tools cut physician note time by up to 83% in some systems. — [Sacra on OpenEvidence](https://sacra.com/research/openevidence); [Sacra on Abridge](https://sacra.com/research/abridge); [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)
- Legal: Harvey $190M ARR (Jan 2026), 100,000+ lawyers at 1,300+ firms, ~half of the Am Law 100; Clio $500M ARR (May 2026). — [Opus blog](https://www.opus.pro/blog/hottest-ai-startups-2026); [TechCrunch](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/)
- Enterprise search/knowledge: Glean >$300M ARR (May 2026), $200M→$300M in six months. — [TechCrunch](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/)
- Human data / expert labelling: Mercor $500M run-rate (Sep 2025) → $1B → $2B gross annualised (Jun 2026). — [TechCrunch](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/)
- Voice: ElevenLabs listed at ~$800M ARR (Sep 2026), $16B valuation **[single-source, page layout ambiguous]**. — [AI Funding Tracker](https://aifundingtracker.com/ai-arr-leaderboard/)
- Consumer: generative AI reached 53% population adoption in three years; estimated $172B annual value to US consumers by early 2026; 4 in 5 US high-school/college students use AI for schoolwork. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)
- McKinsey (Aug 2026): 80% of respondents say AI improved individual productivity; ~2 in 10 have scaled agents organisation-wide. — [McKinsey](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai)

**Under-delivering**
- A March 2026 survey of 650 enterprise tech leaders: 78% have an agent pilot, 14% reached production. — [Developer-Tech](https://www.developer-tech.com/news/from-pilot-to-production-why-most-ai-agents-never-leave-the-demo-stages/)
- Deloitte 2026: only 25% had moved ≥40% of AI pilots to production; 34% are using AI to deeply transform products/business models. — [Deloitte](https://www.deloitte.com/us/en/what-we-do/capabilities/applied-artificial-intelligence/content/state-of-ai-in-the-enterprise.html)
- WRITER 2026 survey (2,400 respondents): only 29% see significant ROI from gen AI and 23% from agents; 79% face adoption challenges. — [WRITER](https://writer.com/blog/enterprise-ai-adoption-2026/)
- A Sinch survey reports 74% of large enterprises have rolled back an AI agent **[outlier, unverified]**. — [UGA AgTech Data repost](https://agtechdata.uga.edu/three-in-four-large-enterprises-have-rolled-back-ai-agents/)
- The widely repeated "88% of agent pilots never reach production" has no confirmed primary source. — [RaftLabs](https://www.raftlabs.com/blog/ai-agents-enterprise-production-gap)
- Counter-view: G2 data suggests agents are already driving returns, contradicting MIT's 2025 "95% fail" framing. — [VentureBeat](https://venturebeat.com/ai/what-mit-got-wrong-about-ai-agents-new-g2-data-shows-theyre-already-driving)
- Clinical AI evidence is thin: nearly half of 500+ studies used exam-style questions; only 5% used real clinical data. Robots succeed at 12% of household tasks. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

### Inferences
- Winners share a pattern: narrow job-to-be-done, verifiable output (code compiles, ticket resolved, note accepted), a buyer with a labour budget, and text-heavy workflows. Failures cluster in open-ended, cross-system enterprise automation where data, permissions and measurement are missing.
- The pilot-to-production gap (≈14–25%) is the single biggest commercial opening: integration, evaluation, governance and change-management products/services.
- Incumbents hold IT/data/HR AI spend; startups hold coding. New entrants do best where no incumbent owns the workflow.

### Gaps
- No verified 2026 revenue data for AI in sales, finance/accounting, education or creative tools (image/video/music) — these categories could not be sized.
- Menlo's dollar breakdown by department was not accessible (403).
- Several ARR figures are aggregator estimates (Sacra, leaderboards), not company disclosures.

## 5. What are the bottlenecks and unsolved problems that represent opportunities?

### Takeaway
The binding constraints have moved "past the models": power and electrical equipment, memory chips, financing of the build-out, agent reliability/security, evaluation, and enterprise deployment. YC's Winter 2027 Requests for Startups map almost one-to-one onto these bottlenecks.

### Cited Findings

**Power, grid and supply chain**
- Sightline Climate: power constraints and grid-equipment shortages set to delay 30–50% of 2026 data-centre projects; up to 11 GW of 2026 capacity announced with no sign of construction. Goldman: only 50–60% of planned capacity will arrive on time over two years. — [Axios, 24 Feb 2026](https://axios.com/2026/02/24/ai-data-center-boom-projects-numbers); [Utility Dive](https://www.utilitydive.com/news/the-data-center-boom-continues-apace-but-projects-face-mounting-obstacles/830496/)
- US data-centre IT load could grow from ~80 GW (2025) to ~150 GW by 2028 (Bloom Energy); ERCOT data-centre interconnection queue 355.8 GW (Apr 2026); PJM large-load waits exceed eight years in some cases; developers are turning to on-site gas (IEA). — [Fortune, 22 Nov 2026](https://fortune.com/2026/11/22/ai-data-centers-power-grid-capacity/); [Fortune, 3 Sep 2026](https://fortune.com/2026/09/03/ai-data-centers-demand-electric-grid/); [Works in Progress](https://worksinprogress.co/issue/why-american-data-centers-cant-plug-in/)
- Counterpoint: McKinsey says large-load pipelines are 9x its 2030 demand scenario — queues overstate real demand (overbuild risk). — [McKinsey](https://www.mckinsey.com/industries/electric-power-and-natural-gas/our-insights/powering-ai-how-real-is-the-risk-of-overbuilding)
- Memory prices: Microsoft attributed $25B of its 2026 capex to higher component (memory) costs; Amazon raised capex citing memory costs. — [Tom's Hardware](https://www.tomshardware.com/tech-industry/big-tech/microsoft-attributed-25-billion-of-its-record-ai-budget-to-memory-chip-costs)
- Environmental load: Grok 4 training ≈ 72,816 tCO2e; AI power demand comparable to Switzerland or Austria. — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)

**Financing**
- JP Morgan: hyperscalers can fund only ~a quarter of capex through 2030 from cash and equity, implying ~$2.8T of new debt. — [Al Jazeera, 14 Dec 2026](https://aljazeera.com/economy/2026/12/14/fears-of-an-ai-bubble-have-waned-but-not-gone-away-as-2027-nears)

**Reliability, security, evaluation, governance**
- Prompt injection remains the top vulnerability; documented incidents include an agent exfiltrating login credentials after reading hidden web instructions and an OpenClaw-based agent publishing a hostile article about a maintainer (Feb 2026). — [Tech Policy Press](https://techpolicy.press/the-eu-ai-act-is-not-ready-for-agents)
- Sysdig reported what it believes is the first ransomware attack run entirely by an AI agent ("JADEPUFFER"). — [Hannover Messe news](https://www.hannovermesse.de/en/news/news-articles/brussels-slows-down-attackers-speed-up-and-beijing-cracks-down)
- The EU AI Office questioned OpenAI and Anthropic about agent security incidents (Oct 2026). — [TechRepublic](https://www.techrepublic.com/article/news-eu-openai-anthropic-ai-act-agent-security-emea/)
- 80% of Fortune 500 run active agents but only 14% have full security approval (vendor blog — treat cautiously). — [Mimecast](https://www.mimecast.com/blog/the-eu-ai-act-deadline/)
- EU AI Act: most remaining provisions became enforceable 2 Aug 2026; a Digital Omnibus would push high-risk obligations to 2 Dec 2027 (adoption status unconfirmed as of these sources). — [SecurityBrief UK](https://securitybrief.co.uk/story/eu-ai-act-deadline-exposes-growing-agentic-security-risks); [Mimecast](https://www.mimecast.com/blog/the-eu-ai-act-deadline/)
- Measurement gap: only 29% strongly agree they have clear metrics for AI ROI (ServiceNow 2026, via secondary). — [Forkast](https://forkast.news/the-agent-production-gap-when-171-roi-isnt-enough-to-ship/)
- Eval gap: METR warns containerised evals may overstate real-world ability and that judgment lags on tasks without clear feedback. — [METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)

**What YC is asking for (Winter 2027 RFS, live on ycombinator.com as of Dec 2026; first appeared ~27 Oct 2026)** — [Y Combinator RFS](https://www.ycombinator.com/rfs)
1. Startups for a world of abundant space access (launch costs down 100x)
2. "The $15-an-hour expert" — AI letting uncredentialed workers do specialist work (tax, insurance, medical billing)
3. Robots made in America (hardware + supply chain for domestic-content rules)
4. LLMs that write well (optimised for prose, not coding/agents)
5. "Plaid for government benefits" (verify income/tax/residency once)
6. "Wall Street for the physical build-out" (lending, leasing, hedging for robots, GPU clusters, data centres)
7. Vertical foundation models (manufacturing, energy, biology)
8. AI for city hall (permits, inspections, 311)
9. Data-centre supply chain (transformers, switchgear, liquid cooling, electrical steel)
10. AI for the air-gapped economy (frontier AI on-prem/offline)
11. "Own your intelligence" (companies owning specialised models trained on their data)
- Fall 2026 RFS had 13 ideas with themes of AI for education, healthcare, defence, finance and AI moving into the physical world. — [IBTimes SG](https://www.ibtimes.sg/A000Ncu); [The Next Web on Summer 2026 hard-tech pivot](https://thenextweb.com/news/yc-summer-2026-rfs-hard-tech-pivot)

### Inferences
Opportunity map implied by the bottlenecks (inference, not sourced claims):
- **Physical layer:** power equipment, cooling, on-site generation, GPU/data-centre financing and hedging — capital-heavy but supply-constrained.
- **Agent trust layer:** agent identity/permissions, prompt-injection defence, action logging/audit, evals tied to business outcomes, ROI measurement and outcome billing.
- **Deployment layer:** forward-deployed implementation, data readiness, on-prem/air-gapped and sovereign deployments (Europe, India, regulated industries), fine-tuned company-owned models.
- **Vertical layer:** credential-heavy, paperwork-heavy services (tax, insurance, medical billing, government) where AI + lower-cost labour replaces specialists.
- **Under-served by frontier labs:** writing quality, domain/vertical foundation models, local-language models (India).

### Gaps
- No market-size figures found for AI security, evaluation/observability, or governance tooling.
- Data quality/licensing and compute-pricing trends (token price declines) were not researched.
- Status of the EU Digital Omnibus as of Dec 2026 is unconfirmed.

## 6. Is there evidence of an AI bubble or correction, and what do sceptics argue?

### Takeaway
There was a real equity correction in 2026 — a software crash in February and a tech-led sell-off in Oct–Nov that erased most of the year's gains — but as of late December it is a price correction, not a demand collapse: budgets, Nvidia revenue and lab revenue are still growing. Sceptics focus on debt-funded capex, dependence on two loss-making labs, and missing economy-wide productivity gains.

### Cited Findings
- Tech-led sell-off in Oct–Nov 2026 erased most of Wall Street's 2026 gains; S&P 500 P/E 20.10 on 11 Dec 2026 vs 25.63 a year earlier (historical average 19.4; dot-com peak ~44). AI-related stocks are 40–45% of S&P 500 value. — [Al Jazeera, 14 Dec 2026](https://aljazeera.com/economy/2026/12/14/fears-of-an-ai-bubble-have-waned-but-not-gone-away-as-2027-nears)
- Pressures cited: the Nvidia CEO scandal, expected AI regulation after Democratic midterm gains, and two Fed rate hikes in 2026. — [Al Jazeera, 14 Dec 2026](https://aljazeera.com/economy/2026/12/14/fears-of-an-ai-bubble-have-waned-but-not-gone-away-as-2027-nears)
- One 23 Dec 2026 tracker: of 17 AI stocks, 7 are down more than half and 6 down 20–50%; Michael Burry says the bubble has popped; but budgets and sales have not fallen and borrowing is "harder but open". **[single outlet's analysis]** — [FourWeekMBA, 23 Dec 2026](https://fourweekmba.com/ai-is-the-ai-bubble-popping-5-checks-december-23/)
- Sceptic arguments: (a) OpenAI and Anthropic are the "weakest link" since most data-centre demand depends on them (Baolian Wang, Univ. of Florida); (b) Oracle has large negative free cash flow and weaker credit — watch for a downgrade wave (Rebecca Patterson); (c) no economy-wide productivity gain visible yet (Clement Bohr, UCLA); (d) ~$2.8T of new debt needed through 2030 (JP Morgan). — [Al Jazeera, 14 Dec 2026](https://aljazeera.com/economy/2026/12/14/fears-of-an-ai-bubble-have-waned-but-not-gone-away-as-2027-nears)
- OpenAI's ~$1.4T of compute commitments flagged as a potential trigger. — [TheStreet Pro](https://pro.thestreet.com/market-commentary/openais-1-4-trillion-commitments-could-be-key-to-ai-bubble-bursting)
- OpenAI's net run-rate reportedly flat at ~$50B for about two months to end-Nov 2026. — [FourWeekMBA summary of WSJ](https://fourweekmba.com/ai-openai-vs-anthropic-run-rates-in-2026-50b-vs-81b-charted/)
- Hyperscaler aggregate free cash flow expected to turn negative in 2027; Meta carries $279B of lease obligations. — [Khaleej Times](https://www.khaleejtimes.com/business/tech/ai-investment-boom-puts-big-techs-free-cash-flow-under-pressure?amp=1); [Motley Fool](https://www.fool.com/investing/2026/08/03/microsoft-and-amazon-won-the-ai-spending-week/)
- Optimist arguments: AI leaders are highly profitable unlike dot-coms; stocks look less overvalued because prices stalled while profits grew (Benjamin Arold, Cambridge); a flat/slow market with a later correction is likelier than a crash (Bohr). — [Al Jazeera, 14 Dec 2026](https://aljazeera.com/economy/2026/12/14/fears-of-an-ai-bubble-have-waned-but-not-gone-away-as-2027-nears)
- Fundamentals still strong: Nvidia Q3 FY27 revenue +103% with $130B guide; enterprise spend 5.4x. — [Fierce Network](https://www.fierce-network.com/newswire/nvidia-revenue-more-doubles-vera-rubin-ramps); [Menlo Ventures](https://menlovc.com/wp-content/uploads/2026/11/menlo_ventures_enterprise_ai_report-2026-110326.pdf)

### Inferences
- The correction has compressed valuations without (yet) touching demand. The fragile points are financing (debt markets, neoclouds, Oracle-type balance sheets) and any stall in OpenAI/Anthropic growth — OpenAI's reported two-month plateau is the data point to watch.
- For new businesses: capital is tighter and more selective than in 2025; revenue-efficient, lean companies are favoured, and anything dependent on continued cheap subsidised compute or on a single lab's pricing carries risk.

### Gaps
- Exact index drawdowns (Nasdaq, SOX, software ETF) for Oct–Dec 2026 were not retrieved.
- Details of Burry's statement and the 17-stock list are from a single secondary source.
- No late-2026 venture funding totals (Crunchbase/PitchBook) retrieved; only one headline citing $242B in Q1 2026 funding.

## 7. What are the most notable fast-growing AI startups of 2025–2026, and what do they have in common?

### Takeaway
The fastest growers (Cursor, Lovable, Cognition, Replit, Sierra, Decagon, Harvey, OpenEvidence, Glean, Mercor, ElevenLabs, Mistral) reach $100M ARR in months rather than years with very small teams, sell work-done rather than tools, and concentrate in coding, support, health, legal and AI-supply-chain services.

### Cited Findings
| Company | Category | Latest figure (date) | Source |
|---|---|---|---|
| Anthropic | Models | ~$81B run-rate, gross (31 Oct 2026); $9B late 2025 | [FourWeekMBA](https://fourweekmba.com/ai-openai-vs-anthropic-run-rates-in-2026-50b-vs-81b-charted/) |
| OpenAI | Models | ~$70B gross (Sep 2026) / ~$50B net (Nov 2026) | [Axios](https://axios.com/2026/09/29/scoop-openais-annual-recurring-revenue-nears-70b) |
| Cursor | Coding | >$2B (Mar 2026); $100M→$2B in ~13 months | [TechCrunch](https://techcrunch.com/2026/03/02/cursor-has-reportedly-surpassed-2b-in-annualized-revenue) |
| Mercor | Expert human data | $2B gross annualised (Jun 2026); <3 yrs old | [TechCrunch](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/) |
| Cognition | Coding agents | $900M reported (Sep 2026), $48B valuation; conflicting lower estimate | [FourWeekMBA](https://fourweekmba.com/ai-cognition-modal-among-4-ai-startups-past-a-1b-run-rate/) |
| Lovable | Vibe coding | $500M (Jun 2026); ~8 months to $100M | [New Market Pitch](https://newmarketpitch.com/blogs/news/vibe-coding-top-revenue) |
| Replit | Vibe coding | ~$525M est. (Apr 2026) | [New Market Pitch](https://newmarketpitch.com/blogs/news/vibe-coding-top-revenue) |
| Sierra | Support agents | $200M (May 2026); $950M raise at $15.8B; ~$1B (Oct 2026) [single-source] | [TechCrunch](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/); [AI Funding Tracker](https://aifundingtracker.com/ai-arr-leaderboard/) |
| Decagon | Support agents | $100M (Jul/Aug 2026) | [Sacra](https://sacra.com/c/decagon/) |
| Glean | Enterprise search | >$300M (May 2026) | [TechCrunch](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/) |
| OpenEvidence | Clinician search | ~$300M est. (Jul 2026) | [Sacra](https://sacra.com/research/openevidence) |
| Harvey | Legal | $190M (Jan 2026) | [Opus blog](https://www.opus.pro/blog/hottest-ai-startups-2026) |
| Mistral | Models / sovereign | >$400M run-rate (2026) | [PYMNTS](https://www.pymnts.com/artificial-intelligence-2/2026/mistral-pushes-eu-ai-freedom-as-revenues-top-400-million/) |
| Sarvam | Indic models | $234M raise at $1.5B (2026) | [Analytics India Magazine](https://analyticsindiamag.com/ai-startups/every-indian-ai-funding-round-of-2026-ranked/) |

- Cognition and Modal are reported among four AI startups past a $1B run-rate. — [FourWeekMBA](https://fourweekmba.com/ai-cognition-modal-among-4-ai-startups-past-a-1b-run-rate/)
- Growth is accelerating, with each milestone arriving faster than the last (Sierra, Glean, Mercor, Anthropic); but "ARR" definitions vary (contracted-unbilled, run-rate, committed). — [TechCrunch, 8 Jul 2026](https://techcrunch.com/2026/07/08/these-ai-startups-are-growing-revenue-at-faster-and-faster-rates/)
- Revenue per employee of $1–10M among AI-natives. — [Value Add VC](https://valueaddvc.com/blog/founder-leverage-in-the-ai-era-how-much-more-can-one-person-build-now-vs-2020)

### Inferences
Common traits (inferred from the above):
- **Sell labour-equivalent output** (code written, tickets resolved, notes drafted) against wage budgets rather than IT budgets.
- **Verifiable outputs and fast feedback loops**, which make agents reliable enough to deploy.
- **Tiny teams, extreme revenue per head**, bottom-up adoption then enterprise expansion (Cursor ~60% corporate).
- **Ride frontier models rather than build them** (except labs), which makes them exposed to lab pricing and to labs entering their category (Claude Code vs Cursor).
- **"Picks and shovels" for the labs** (Mercor's expert data, Modal's compute) grow as fast as apps.
- **Regional/sovereign plays** (Mistral, Sarvam) win on compliance and locality, not raw capability.

### Gaps
- No verified data on these companies' gross margins, burn or retention; several figures are aggregator estimates.
- The reported SpaceX acquisition of Cursor and Sierra's ~$1B ARR are single-source and unverified.
- YC batch composition data (share of AI companies, batch revenue growth) for 2026 was not retrieved.
- Chinese application-layer startups (e.g. agent and consumer AI apps) were not covered.
