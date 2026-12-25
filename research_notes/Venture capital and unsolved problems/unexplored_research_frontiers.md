# Unexplored and Neglected Research Frontiers (state as of 25 December 2026)

Reading notes for the report writer:

- **Date convention:** every finding carries the date of the source or event. Anything older than 2025 is flagged "(older)".
- **Verification markers:** "[primary]" = I opened the page or its data myself. "[search summary only]" = I saw the claim only in a search-result summary and did not open the page; treat as unverified.
- **"Never been done" claims** are reported as stated by a named source. I did not independently confirm any of them.
- **Largest caveat in this file:** several December 2026 claims about AI-generated mathematics (Riemann hypothesis, Navier-Stokes) are extraordinary and, per the sources themselves, not yet verified by the mathematical community.

---

## 1. What are the widely recognised major open problems in each field?

### Takeaway
The best field-by-field inventory I could verify directly is Convergent Research's Gap Map (103 named R&D gaps across 20 fields), which frames open problems as missing tools rather than missing theories. Classic lists (Science's 125 questions, the Millennium Prize problems) still stand as reference lists, but in late 2026 the mathematics entries are in flux because of unverified AI-generated proof claims.

### Cited Findings

**Recognised lists**
- Science published 125 open questions in 2005 for its 125th anniversary, highlighting 25 it judged might be answerable within 25 years (older, 2005). [search summary only] — [Phys.org](https://phys.org/news4862.html)
- A second edition, "125 Questions: Exploration and Discovery", was produced with Shanghai Jiao Tong University (about 2021, older) and is organised by discipline. Sample questions: what makes prime numbers special; how to measure interface phenomena at the microscopic level; can ageing be stopped; why only some cells can become other cell types. [search summary only] — [SJTU/Science booklet PDF](https://shaohaibin.github.io/images/125-science-questions/2021/sjtu-125.pdf)
- One Chinese-language summary says life sciences make up 46% of the 2005 list, universe and earth 16%, and matter-related questions over 14%. [search summary only] — [The Paper](https://m.thepaper.cn/newsDetail_forward_10464124)

**Physics and cosmology**
- Is dark energy constant? DESI DR2 BAO plus CMB gives about 3.1σ against ΛCDM; adding DES supernovae gave about 4.2σ, later lowered to about 3.2σ after a supernova re-analysis. Sceptical papers say the signal is dataset-dependent and driven mainly by two galaxy tracers (2025-2026). [search summary only] — [arXiv 2504.04417](https://arxiv.org/abs/2504.04417v4); [arXiv 2602.05368](https://arxiv.org/abs/2602.05368); [arXiv 2510.08339](https://arxiv.org/html/2510.08339v2)
- Gap Map physics gaps (data last edited July 2026) [primary]: quantum gravity is experimentally hard to constrain; turbulence cannot be modelled; robust compact plasma confinement for fusion is unsolved; room-temperature superconductivity science is noisy (proposed remedy: "Conduct Rigorous, Non-Fraudulent Experiments"); low-energy nuclear reactions are incompletely resolved; particle accelerators are large and expensive; experimental platforms are "artisanal". — [Gap Map](https://www.gap-map.org/)
- Gap Map astrophysics gaps [primary]: frontier telescopes take decades to build; gravitational waves are detected in only part of the frequency spectrum (decihertz and high-frequency bands are named as missing); formation flying blocks higher-resolution views; major planetary and astrobiology missions are not being done by government agencies. — [Gap Map](https://www.gap-map.org/)
- Standard open questions listed in a reference list: quantum gravity, theory of everything, origin of neutrino mass, matter-antimatter asymmetry, dark matter and dark energy. [search summary only] — [Wikipedia: List of unsolved problems in physics](https://en.wikipedia.org/wiki/List_of_unsolved_problems_in_physics)
- A 2026 roundup says the muon g-2 puzzle was "largely reconciled" in July 2026 by lattice calculations, and lists the source of a record-energy KM3NeT neutrino as unresolved. Secondary source; [search summary only]. — [Interesting Engineering](https://interestingengineering.com/science/science-puzzles-unsolved-in-2026)

**Mathematics**
- Science named "AI's transformation of mathematics" its 2026 Breakthrough of the Year (17 December 2026). Per Xinhua's report of the Science issue [primary for the Xinhua article, not for Science itself]: a claimed AI proof of the Riemann hypothesis was announced on 20 November 2026 by Anthropic in-house mathematician Levent Alpöge in a four-page post; OpenAI claimed a solution of the Navier-Stokes problem; OpenAI and Anthropic each reported a refutation of the exponential time hypothesis. — [China Daily / Xinhua](https://www.chinadaily.com.cn/a/202612/18/WS6b244ff5e4b03ebf851a2f54.html)
- Verification status, same source: "it remains unclear how many of these results will withstand scrutiny"; the Riemann argument sits in 17 million lines of Lean code; OpenAI withdrew three manuscripts within a day of posting 722 AI-generated mathematical manuscripts in one evening. — [China Daily / Xinhua](https://www.chinadaily.com.cn/a/202612/18/WS6b244ff5e4b03ebf851a2f54.html)
- Erdős problems database (3 August 2026) [primary]: 565 solved, 652 open. On 20 May 2026 OpenAI said an unreleased model found a counterexample to Erdős's 1946 unit distance conjecture; Tim Gowers: "No previous AI-generated proof has come close to that." The integer sum-product conjecture remains open. — [Quanta](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803)
- Gap Map lists "Proving math theorems is challenging for both humans and AI" as a gap, with one proposed capability: reinforcement learning from interactive theorem prover feedback [primary]. — [Gap Map](https://www.gap-map.org/)

**Computer science and AI**
- Gap Map computation gaps [primary]: AI could go rogue; AI could be misused; AI is still narrow in reasoning and planning; the compute stack is insecure "but fundamentally doesn't have to be"; silicon compute is massively energy intensive compared with brains; silicon scaling faces fundamental limits; biological life is the only working example of complex evolved computation. — [Gap Map](https://www.gap-map.org/)
- An October 2026 interpretability survey (preprint) lists six open problems, including whether reasoning traces stay monitorable under optimisation pressure and whether models have introspective access to their own states. [search summary only] — [Preprints.org](https://www.preprints.org/manuscript/202610.0435)
- The standard reference is "Open Problems in Mechanistic Interpretability" (Sharkey, Chughtai and 28 co-authors, January 2025). [search summary only] — [arXiv 2501.16496](https://arxiv.org/abs/2501.16496v1)
- Stanford AI Index 2026 (13 April 2026): frontier models match or beat human baselines on PhD-level science questions but fall short on end-to-end scientific workflow benchmarks such as PaperArena. [search summary only] — [Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report)

**Biology and neuroscience**
- Gap Map neuroscience gaps [primary]: most brain circuitry is still invisible; most of the human brain remains inaccessible; no high-resolution movies of, or intervention in, brain computation at single-neuron level; model systems do not represent the real human brain. — [Gap Map](https://www.gap-map.org/)
- Gap Map cell biology and immunology gaps [primary]: fundamental biomolecular actors in cells remain largely invisible (metabolomics, single-cell proteomics, DNA regulatory code); molecules cannot be imaged in native context; the immune recognition code is unknown; immune memory holds an exposure history "but we can't read it". — [Gap Map](https://www.gap-map.org/)
- Gap Map biophysics gaps [primary]: no structure prediction for highly dynamic (disordered) proteins; live-cell nanoscale imaging is destructive; light scattering blocks optical access to deep tissue; quantum effects in biology are not directly measured; life as a far-from-equilibrium phenomenon is not understood. — [Gap Map](https://www.gap-map.org/)

**Medicine**
- Gap Map physiology and medicine gaps [primary]: "When we put a molecule in the human body, we can't predict what it will do"; measurements do not reveal what actually causes many diseases; limited longitudinal data in humans; complex payloads cannot be delivered safely to chosen targets; models of human physiology are inadequate; clinical trials are inefficient, slow and scarce. — [Gap Map](https://www.gap-map.org/)

**Chemistry and materials**
- Gap Map chemistry gaps [primary]: chemical reaction space is poorly understood; synthesis is manual and laborious; molecular simulation is "slow and kludgy"; no programmable synthesis of biopolymers other than nucleic acids; animal olfaction cannot be replicated synthetically; structures cannot be reliably identified by spectroscopy; materials cannot be imaged atom by atom. — [Gap Map](https://www.gap-map.org/)
- Gap Map materials gaps [primary]: searching materials space is slow and expensive; many molecules cannot be crystallised; macroscale materials cannot be designed and synthesised scalably; limited ability to acquire, concentrate and substitute chemical elements (lanthanide separation, non-neodymium magnets, metal recovery from waste). — [Gap Map](https://www.gap-map.org/)

**Earth, climate and ecology**
- Gap Map climate gaps [primary]: integrated Earth climate models are insufficient (including a predictive system for tipping points); monitoring of climate processes is insufficient; emergency climate interventions are inadequate; intervening in Earth systems at scale is "largely untested"; greenhouse gas removal interventions are inadequate. — [Gap Map](https://www.gap-map.org/)
- Gap Map ecology gaps [primary]: ecosystem tipping points cannot be anticipated; much of the biosphere remains uncharted; resilient ecosystems cannot be tracked or restored. — [Gap Map](https://www.gap-map.org/)

**Energy**
- Fusion confinement is the only energy-specific gap in the Gap Map (capabilities: AI-driven plasma control, magneto-inertial confinement) [primary]. — [Gap Map](https://www.gap-map.org/)

**Economics and social science**
- Gap Map social science gaps [primary]: weak tools for economic modelling and forecasting; translational gaps in development economics (including "Long-Run Followups on Major Economic Studies"); policy creation and evaluation is manual; societal data is ephemeral and locked on proprietary platforms; civic platforms do not use scalable technology; labour-replacing AI could lead to human disempowerment; education does not scale. — [Gap Map](https://www.gap-map.org/)
- SCORE replication programme (Nature, 1 April 2026): 49% of 164 social and behavioural science papers replicated on the most common criterion; range 28.6% to 74.8% across 13 methods; average replication effect about r = 0.10 versus 0.25 originally. [search summary only] — [Karolinska Institutet](https://news.ki.se/half-of-social-science-results-cannot-be-replicated); [PsyPost](https://www.psypost.org/only-about-half-of-social-science-findings-held-up-when-retested-major-replication-project-finds/)

### Inferences
- The most current "open problems" lists are increasingly framed as missing instruments, data sets and infrastructure, not missing theories. That framing is more useful for someone looking for buildable work.
- Mathematics is the one field where the open-problem list itself may have changed in 2026, but the reader should treat every headline result as provisional until human or formal verification is accepted.
- The Gap Map has only one energy gap and few in pure economics; it reflects the interests of its authors (biology, neuroscience, computation) and is self-described as "not comprehensive - at all!".

### Gaps
- I did not open Science's own Breakthrough of the Year article, Alpöge's post, or any Clay Mathematics Institute statement. I found no source saying any Millennium Prize has been awarded for these claims.
- I did not retrieve the full Science 125-question lists or the Clay Millennium Prize page in this session, so the seven Millennium problems are not itemised here with a verified source.
- No verified field survey was retrieved for energy (beyond fusion), for economics open problems, or for consciousness science.
- I could not open the 2026 Nature and Quanta year-end lists; the seven unnamed Science runners-up are unknown to me.

---

## 2. What systematic maps of missing research exist, and what do they name?

### Takeaway
At least five organisations now publish explicit maps or programme lists of research that falls between universities and companies: Convergent Research (Gap Map and FROs), ARIA (seven opportunity spaces), NSF X-Labs (five topics, $1.5B), ARPA-H and DARPA (programme lists), and Wellcome Leap (14 programmes). The Gap Map is the only one that is a structured, downloadable inventory.

### Cited Findings

**Convergent Research Gap Map**
- Self-description [primary]: the "Fundamental Development Gap Map v1.0" links R&D gaps to "bridge-scale fundamental development" efforts, in three linked layers (gaps, foundational capabilities, resources). It says v1.0 is "not comprehensive - at all!". — [Gap Map](https://www.gap-map.org/)
- Size, counted from the site's embedded data on 25 December 2026 [primary]: 103 gaps, 369 foundational capabilities, about 1,068 distinct resource links, 20 fields. Records were last edited between April 2025 and 28 July 2026. — [Gap Map](https://www.gap-map.org/)
- The 20 fields [primary]: Neuroscience; Cellular and Molecular Biology; Physiology and Medicine; Immunology; Metascience; Mechanical Engineering; Synthetic Biology; Astrophysics; Computation; Ecology; Physics; Social Science; Chemistry; Biosecurity; Biophysics; Geophysics and Climate; Global Health; Nanoscale Fabrication; Space Engineering; Materials Science. — [Gap Map](https://www.gap-map.org/)
- Published 15 April 2025 as v1.0; lead authors Adam Marblestone, Mary Wang and Joseph Fridman with 30+ contributors; thesis that roughly 100 bridge-scale projects at about $20-50M each could unlock very large downstream value; modelled on Frontier Climate's carbon removal knowledge-gaps database. Source is a third-party GitHub notes file, not Convergent itself. — [GitHub: uk-gap-map reference notes](https://github.com/Gap-Map-UK/uk-gap-map/blob/main/reference-models.md)
- Selected named capabilities by field (all [primary], from the embedded data) — [Gap Map](https://www.gap-map.org/):
  - Computation: reversible computing; probabilistic computing hardware; millivolt switching; neuromorphic systems; formally verified software synthesis; guaranteed safe AI architectures; automated AI interpretability; hardware governance; jailbreak resistance.
  - Chemistry: open synthesis database; "Multi-Modal Chemical Data to Enable AlphaChem"; chemputers for automated synthesis; cheap enzymatic DNA synthesis; cheap long peptide synthesis; universal spectroscopic databases; map of odorant receptor binding; high-quality experimental chemistry benchmarks.
  - Materials: materials property bank; self-driving lab with ML property prediction; computational crystal growth; efficient lanthanide separation; high-strength non-neodymium magnets.
  - Nanoscale fabrication: bottom-up synthetic cells; molecular 3D printing; vacuum mechanosynthesis exploration; nano modular electronics; laser direct write.
  - Synthetic biology: new microbial chassis; easier genetic access to plants; map of cell adhesion codes; modular bioreactors; biosynthesis of inorganic materials.
  - Neuroscience: faster electron microscopy for connectomics; in-vivo connectomics; digital replicas of the whole brain of a model organism; minimally invasive ultrasound whole-brain interface; noninvasive blood-based brain biomarkers; in-vitro models of human cortex.
  - Medicine: pharm-ome mapping; predictive drug safety and efficacy models; whole-body connectomes; combinatorial ageing interventions screening; breast milk-ome profiling; expanded biobanks; delivery systems that "de-target" the liver; ectogenesis; organ cryopreservation and rewarming; digital-twin clinical trials.
  - Immunology: T-cell and B-cell receptor antigen mapping; longitudinal multi-omic immune profiling across populations; large-scale infection profiling to expose links to neurodegeneration.
  - Biosecurity: early detection via sequencing; trustless DNA synthesis screening; watermarking AI-generated protein sequences; better PPE; broad-spectrum antiviral discovery; "Civilization Reboot Toolkit".
  - Climate and ecology: predictive system for tipping points; integrated methane and N2O monitoring; solar radiation modification fundamentals; dense ocean DNA sampling; genomic maps of global microbiomes; ML to communicate with animals; cow microbiome modification.
  - Astrophysics and space: space telescope factory; independent planetary missions; decihertz gravitational wave detection; formation flying; in-situ resource utilisation.
  - Mechanical engineering: transferable multiphysics foundation model; large-scale tactile data collection; robot foundation model; AI design of manufacturing systems and buildings; cheap five-axis electrochemical machining.
  - Social science: modernised survey infrastructure; "Real-World SimCity with AI Agents"; prediction markets and AI forecasting; formalisation of policy; an internet archive for critical societal data; digital tutors; large-scale economic experiments in multiplayer games.
  - Metascience: automated scientific fraud detection; AI literature agents; post-publication peer review layer; frugal science; novel research organisation structures; decentralised patient-reported clinical studies.
  - Global health: multiplexed molecular diagnostics; point-of-care lead testing; decentralised low-resource vaccine production.

**Focused Research Organizations (FROs)**
- Convergent Research, created 2021, says it has secured "almost $400m" and launched "almost a dozen" subsidiary FROs with 30+ funders [primary, page read December 2026]. — [Convergent Research: About](https://www.convergentresearch.org/about)
- Wikipedia gives different figures: more than $450M raised and 15 FROs as of 2026. [search summary only]; conflicts with the About page. — [Wikipedia: Convergent Research](https://en.wikipedia.org/wiki/Convergent_Research)
- FRO portfolio [primary, December 2026] — [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio):
  - Active: Arbor Neuroscience (redesigning brain circuits); [C]Worthy (open tools for ocean CO2 removal); Dragonfly (imaging the cosmic web); E11 Bio (whole mammalian brain circuit mapping); Echo Labs (ecological monitoring and forecasting); EvE Bio (mapping the pharmome); Lean FRO (formal mathematics and verification); Melody (protein devices that sense and adjust body chemistry); Meridial (dynamic synaptic maps in living animals); Oath (tools to oversee advanced AI); Parallel Squared Technology Institute (scaled protein analysis).
  - Completed: CHI-FRO (machine-executable models of the human mind); Cultivarium (making diverse microbes accessible); Forest Neurotech (ultrasound for whole-brain interfaces); Imprint (decoding immune memory).
- Meridial and Echo Labs were launched with ARIA as UK FROs in April 2026. [search summary only] — [Bolsamania press release](https://www.bolsamania.com/nota-de-prensa/mercados/convergent-research-and-aria-launch-two-new-uk-focused-research-organizations--22322405.html)
- December 2026 [primary]: Theia Labs (single-molecule mapping of proteins and glycans in tissue) notified of NSF intent to fund X-Labs Phase 0 (7 December); a UK FRO open call for 2027 with ARIA (15 December); an "AI Resilience FRO" open call with Coefficient Giving (16 December). — [Convergent Research: About](https://www.convergentresearch.org/about)
- Adam Marblestone reportedly moved to a strategic advisory role on 1 December 2026. Wikipedia only; [search summary only]. — [Wikipedia: Convergent Research](https://en.wikipedia.org/wiki/Convergent_Research)

**ARIA (UK)**
- On 3 August 2026 ARIA announced seven new opportunity spaces after its first two Programme Director cohorts launched 15 programmes and funded more than 200 R&D Creator teams [primary]. — [ARIA: Opportunity spaces, three years in](https://aria.org.uk/insights/opportunity-spaces-three-years-in)
- The seven spaces and their programmes [primary, read December 2026] — [ARIA: Opportunity spaces](https://aria.org.uk/opportunity-spaces):
  - Scalable Neural Interfaces: Precision Neurotechnologies; Massively Scalable Neurotechnologies.
  - Programmable Physiology: Sustained Viral Resilience; Precision Mitochondria.
  - Nature-Inspired Computation: Scaling Compute; Olfactory Perception.
  - Abundant Manufacturing: Universal Fabricators; Synthetic Plants.
  - Trust Everything, Everywhere: Scaling Trust; Safeguarded AI.
  - Resilient Climate and Ecosystems: Forecasting Tipping Points; Accelerated Adaptation; Exploring Climate Cooling.
  - Adaptive Machines: Robot Dexterity; Enduring Atmospheric Platforms; Robot Locomotion.
- ARIA "opportunity seeds" give up to an initial £500k for speculative work aligned to a space; programmes are £10-100M in total. [search summary only] — [ARIA funding opportunities](https://aria.org.uk/funding-opportunities)

**NSF X-Labs (US)**
- NSF describes X-Labs as a $1.5B initiative over a decade funding independent teams on milestone-based terms; previewed as "Tech Labs" in December 2025. [search summary only] — [NSF X-Labs](https://www.nsf.gov/funding/initiatives/nsf-x-labs)
- On 7 December 2026 NSF named seven teams for Phase 0 awards (up to $10M combined) in the first topic, Scientific Instrumentation for Sensing and Imaging, from more than 300 proposals; four are led by universities, two by nonprofits, one by a company. [search summary only] — [NSF announcement](https://www.nsf.gov/news/nsf-announces-inaugural-x-labs-selections-focused-advancing)
- Other 2026-2027 topics: Super Intelligence for Physical Systems; From Sequence to Function; Computation at the Limit of Physics; and a quantum topic on interconnects and integrated photonics. Selections pending. [search summary only] — [NSF X-Labs](https://www.nsf.gov/funding/initiatives/nsf-x-labs)
- NSF is also establishing an Office of Metascience as a testbed for novel review and funding mechanisms. [search summary only] — [NSF X-Labs](https://www.nsf.gov/funding/initiatives/nsf-x-labs)

**ARPA-H (US)**
- Programmes open as of 28 August 2026 [primary for this secondary page]: REST (home sleep-quality measurement and closed-loop overnight interventions); FASTPASS (rapid screening of drug shipments through packaging for substandard medicines); STREAM (safer crop protection, herbicide drift monitoring and removal). — [BIDMC research office](https://research.bidmc.org/translational-hubs/news/new-arpa-h-research-programs-and-initiatives-updated-8282026)
- Other 2026 launches named: Delphi (16 March), 1-CURE (2 April), TIGAR and IGoR, the "Intelligent Generator of Research" (5 May), BRAINS (7 May), REST (16 June); late-2025 launches MOCS (obstetrics) and AIR (robotic surgery). [search summary only]; the summary warned that one source's descriptions were garbled. — [ResearchAmerica PDF](https://www.researchamerica.org/wp-content/uploads/2026/07/ARPA-H-Health-Innovation-Projects-and-Initiatives-6.2.26.pdf); [HHS on IGoR](https://hhs.gov/press-room/arpa-h-launches-intelligent-generator-of-research-igor-program.html)

**DARPA (US)**
- 2026 programmes and solicitations named in Biological Technologies Office newsletters: HUBBLE (protein-binding interactome mapping), Firefox (optical sensing), Convergence, Personalized Protective Biosystem, Guardian; PENG (protein engineering) in the Defense Sciences Office; ERIS (rolling office-wide solicitation on human health and performance). [search summary only] — [DARPA BTO newsletter, October 2026](https://www.darpa.mil/sites/default/files/attachment/2026-10/darpa-newsletter-bto-october-2026.pdf); [DARPA PENG overview](https://www.darpa.mil/sites/default/files/attachment/2026-08/program-peng-program-overview.pdf)

**Wellcome Leap**
- Site navigation lists 14 programmes: VISIBLE, FORM, The Missed Vital Sign, CARE, Untangling Addiction, Dynamic Resilience, Q4Bio, SAVE, In Utero, R3 Global, MCPsych, Delta Tissue, 1kD, HOPE. A January 2026 showcase covered neurodevelopment, maternal care, depression, surgical training and RNA manufacturing. [search summary only] — [Wellcome Leap](https://wellcomeleap.org/)

**Speculative Technologies, Renaissance Philanthropy, Institute for Progress**
- Speculative Technologies (founder Ben Reinhardt) focuses on materials and manufacturing and runs the Brains Research Accelerator for people with "an ambitious research idea that's beyond the scope of a startup or academic lab"; 2026 cohort applications opened 1 October 2025. [search summary only] — [Ben Reinhardt on Bluesky](https://bushdrum.com/bsky/benjaminreinhardt.com)
- Renaissance Philanthropy's AI for Math Fund (founding donor XTX Markets) has reached $35.1M pledged, with a later $17.1M commitment backing 22 projects; grants $100K-$1M for 12-24 months. It also houses the Mathlib Initiative. [search summary only] — [Renaissance Philanthropy: AI for Math Fund](https://www.renaissancephilanthropy.org/ai-for-math-fund); [EdTech Innovation Hub](https://www.edtechinnovationhub.com/news/ai-for-math-fund-expands-to-351m-as-new-grants-back-open-tools-theorem-proving-and-ai-generated-proofs)
- Institute for Progress (Caleb Watney) provided policy input on the Tech Labs / X-Labs model. [search summary only] — [IFP Update, January 2026](https://instituteforprogress.substack.com/p/ifp-update-january-2026)

### Inferences
- Three separate funders (Gap Map, ARIA, NSF X-Labs) converge on the same clusters: neural interfaces and brain mapping; programmable or automated biology; new computing substrates; scientific instrumentation; climate tipping points and intervention; robot dexterity; trust and verification for AI. Convergence across independent maps is the strongest available signal of a real gap.
- The FRO model has moved from experiment to institution in 2026: ARIA co-launches FROs, NSF funds FRO-like teams, and four FROs have completed.
- The Gap Map's embedded data is a free, structured starting list for anyone hunting for a research direction: each gap links to papers, roadmaps and existing organisations.

### Gaps
- I could not open the Issues in Science and Technology (Fall 2025) article by Marblestone et al. on FRO lessons; the PDF could not be read with the tools available.
- No budget figures were retrieved for ARIA in 2026, and no official ARPA-H or DARPA master programme list was opened.
- I found no complete list of Renaissance Philanthropy funds and no 2026 funding figures for Speculative Technologies.
- Astera Institute and Arc Institute research agendas were not retrieved beyond the items cited in other sections.
- A "UK Gap Map" GitHub repository exists, but its owners and status are not stated.

---

## 3. Which fields are judged neglected relative to their importance?

### Takeaway
Named sources document specific neglect in women's health (under 9% of NIH spending), replication (about half of social science findings fail), non-English AI (over 98% of African languages unsupported), deep-ocean observation (0.001% of the deep seafloor seen), and mirror-life biosecurity governance (no binding rules). For ageing biology, the microbiome, soil science, consciousness and negative results I found assertions of neglect but no verified funding-share numbers.

### Cited Findings
- **Women's health:** a 2025 National Academies report found on average 8.8% of NIH spending in FY2013-FY2023 went to women's health research, with the share falling as the NIH budget rose; it recommended $16B in new funding and a new NIH institute. A committee member's summary cites 7.9%. [search summary only] — [National Academies report](https://www.nationalacademies.org/read/28586/chapter/6); [National Academies news](https://www.nationalacademies.org/news/to-advance-womens-health-research-nih-should-form-new-institute-and-congress-should-appropriate-new-funding-says-report)
- **Women's health, 2026:** a July 2026 proposal calls for $20B over 10 years to close the gap. [search summary only] — [AJMC](https://www.ajmc.com/view/-20-billion-national-strategy-aims-to-close-the-women-s-health-gap)
- **Ageing biology:** the FY2026 presidential budget proposed cutting the National Institute on Aging from $4.4B to about $2.7B; Congress resisted. The FY2027 request reportedly includes $25M for ageing biomarkers (source is AFAR, an advocacy group). [search summary only] — [Kiplinger](https://www.kiplinger.com/retirement/government-research-cuts-hit-older-adults); [AFAR](https://www.afar.org/news/afar-news-as-informed-by-afars-amplifying-geroscience-initiative-presidents-fy2027-budget-request-includes-25-million-for-nia-to-support-biomarkers)
- **Ageing and menopause:** a Substack post claims 99% of ageing-biology studies do not account for menopause. Unverified; [search summary only]. — [Robyn O'Brien, Substack](https://robynobrien.substack.com/p/one-percent)
- **Mirror life and biosecurity:** as of 21 August 2026 "no new regulations have been developed" for mirror life research, per a Bulletin of the Atomic Scientists opinion piece; a July 2026 White House policy on high-risk life sciences research mentions mirror organisms in a footnote; RAND (31 July 2026) recommends shared risk assessment and early norm-setting; several US funders say they will not fund creation of mirror life; UKRI added mirror biology to its misuse-risk guidance. [search summary only] — [Bulletin of the Atomic Scientists](https://thebulletin.org/2026/08/mirror-life-is-a-mass-extinction-risk-we-dont-need-to-take/); [RAND](https://www.rand.org/pubs/research_briefs/RBA4335-1.html)
- **Mirror life counterpoint:** a UK government science note warns restrictions on mirror components could harm legitimate therapeutic research. [search summary only] — [GOV.UK: Mirror life](https://www.gov.uk/government/publications/mirror-life/mirror-life)
- **Replication:** SCORE (Nature, 1 April 2026; DARPA-funded; coordinated by the Center for Open Science) found 49% of 164 social and behavioural science papers replicated; a companion robustness study found only 55% of examined claims stayed significant on reanalysis. [search summary only] — [Karolinska Institutet](https://news.ki.se/half-of-social-science-results-cannot-be-replicated); [LMU Open Science Center](https://www.osc.lmu.de/news/news/2026-06-11-collection-of-papers-published-in-nature.html)
- **Replication counter-evidence:** a Berkeley-linked team reported replication effects 97% the size of originals for 16 findings produced with pre-registration and large samples. [search summary only] — [Berkeley Haas](https://newsroom.haas.berkeley.edu/?p=32297)
- **Non-English AI:** a 2026 paper finds 41-42 African languages supported by LLMs, only four (Amharic, Swahili, Afrikaans, Malagasy) consistently, and "over 98%" of African languages unsupported, with 23 public data sets. [search summary only] — [Hussen et al., PMLR 2026](https://proceedings.mlr.press/v302/hussen26a.html)
- **Non-English AI, benchmarks:** IrokoBench (17 African languages) and AfroBench show a significant gap versus English and French. [search summary only] — [AfroBench, arXiv](https://arxiv.org/pdf/2311.07978); [Stanford HAI white paper, 2025](https://hai.stanford.edu/policy/mind-the-language-gap-mapping-the-challenges-of-llm-development-in-low-resource-language-contexts)
- **Ocean:** a Science Advances study of 43,681 deep-sea dives since 1958 concluded humans have visually observed 0.001% of the deep seafloor, and estimated over 100,000 years to see it all at the current rate (likely 2025). [search summary only] — [Gizmodo](https://gizmodo.com/humans-have-never-seen-99-999-of-the-seafloor-study-finds-as-trump-greenlights-deep-sea-mining-2000598914)
- **Ocean sediment life:** 60% of DNA sequences from marine sediments could not be assigned at a higher taxonomic level (older, 2022). [search summary only] — [Natural History Museum](https://www.nhm.ac.uk/discover/news/2022/february/two-thirds-life-seabed-unknown-science.html)
- **Metascience, longitudinal data, microbiome, materials synthesis as named gaps** [primary]: the Gap Map lists "Limited longitudinal data in humans", "Genomic maps of global microbiomes", "Fraud in the scientific literature", "Post-publication peer review layer", "Long-Run Followups on Major Economic Studies", and "Limited ability to design and scalably synthesize macroscale materials". — [Gap Map](https://www.gap-map.org/)
- **AI interpretability and evaluation** [primary]: the Gap Map lists "Automate AI Interpretability" and "Understand AI Psychology without Assuming Human-Like Psychology" as missing capabilities. — [Gap Map](https://www.gap-map.org/)
- **Mental health mechanisms:** Wellcome Leap runs MCPsych and Untangling Addiction; ARPA-H launched BRAINS in May 2026. [search summary only] — [Wellcome Leap](https://wellcomeleap.org/); [ResearchAmerica PDF](https://www.researchamerica.org/wp-content/uploads/2026/07/ARPA-H-Health-Innovation-Projects-and-Initiatives-6.2.26.pdf)

### Inferences
- Neglect is best evidenced where someone has counted: funding share (women's health), coverage share (languages, seafloor), or failure rate (replication). Fields without such a count (soil, consciousness, negative results) are neglected by assertion only in what I found.
- Mirror life is unusual: the neglected work is not the science but the governance, detection and countermeasure research around a capability that funders have agreed not to build.
- Non-English AI and replication are two neglected areas where a small team can contribute with data collection and careful method, without a wet lab.

### Gaps
- No verified figure for the share of research funding spent on replication studies, on publishing negative results, on soil science, or on consciousness research.
- No verified funding-share figure for ageing biology relative to disease-specific research.
- No microbe-specific estimate of undescribed species was found.
- Searches on consciousness research (for example adversarial collaborations) returned nothing usable.

---

## 4. What new research became possible in 2024-2026, what was tried for the first time, and what has not been attempted?

### Takeaway
2026 is the first year in which AI systems are credibly reported to have run closed research loops (hypothesis, experiment choice, analysis) and to have produced historically significant mathematics, alongside new instruments coming online (Rubin's 10-year survey, a 25,000-neuron mouse brain map, fully read Herculaneum scroll). The untried frontier is physical-world validation at scale: no independently verified AI-discovered material, no synapse-level mammalian whole-brain connectome, and virtual cell models that only recently began to beat naive baselines.

### Cited Findings

**AI scientists and automated labs**
- "Robin", a multi-agent system (Nature 655, 497-505, 2026), is described by its authors as "one of the first AI systems to autonomously discover and validate novel therapeutic candidates within an iterative lab-in-the-loop framework"; in dry age-related macular degeneration it identified ripasudil and KL001 as enhancers of RPE phagocytosis. The Nature page returned an error when I tried to open it; [search summary only]. — [Nature](https://www.nature.com/articles/s41586-026-10652-y)
- Sakana's "Towards end-to-end automation of AI research" appeared in Nature 651, 914-919 (2026). [search summary only, via reference lists] — [arXiv 2612.09490](https://arxiv.org/pdf/2612.09490)
- A 2026 Nature Cancer commentary describes AI scientists that generate hypotheses, select experiments and direct robots. Commentary, not a result. [search summary only] — [Nature Cancer](https://www.nature.com/articles/s43018-026-01310-3)
- Stanford AI Index 2026 (13 April 2026): "AI is accelerating science, but it isn't yet doing science unsupervised." [search summary only] — [Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report)
- ARPA-H launched IGoR ("Intelligent Generator of Research") on 5 May 2026. [search summary only] — [HHS](https://hhs.gov/press-room/arpa-h-launches-intelligent-generator-of-research-igor-program.html)
- NSF announced a Programmable Cloud Laboratories Network in July 2026. [search summary only] — [Lab Manager](https://www.labmanager.com/nsf-announces-new-support-for-lab-infrastructure-and-digital-first-instruments-36086)

**AI in mathematics** (all [primary] from Quanta, 3 August 2026, unless marked) — [Quanta](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803)
- First: Erdős problem 728 solved by early January 2026 using GPT-5.2 Pro, with Harmonic's Aristotle checking the logic, and no prior solution found.
- First of historical significance: the 20 May 2026 unit-distance counterexample. Humans "substantially improved" on it within weeks.
- Scale: a 21-researcher Google DeepMind team reported in May 2026 that its best agent resolved 9 of 353 open Erdős problems at "a few hundred dollars" per problem. On 1 August 2026 OpenAI said an unreleased model, Astra, made 10 advances including three more Erdős problems.
- Cautions: a claimed first autonomous solution (problem 333, Christmas 2025) turned out to have been solved by Erdős in 1977. Thomas Bloom calls 100-200-page AI papers that "no human has read" "a huge challenge".
- A DeepMind case study found many AI "solutions" were technically valid but vacuous readings of the problem, or rediscoveries. [search summary only] — [arXiv 2601.22401](https://arxiv.org/abs/2601.22401)
- Human response: Noga Alon stopped working on Erdős problems ("Once AI started to solve them, there is no point anymore"); Jacob Tsimerman, a 2026 Fields medallist, announced he was leaving academia for OpenAI.

**Biology foundation models**
- Arc Institute's 2026 Virtual Cell Challenge was zero-shot: predict knockdown responses in unseen cell lines, no training set released. Illumina's BioInsight AI Lab announced on 19 November 2026 that it won, using its Billion Cell Atlas (company claim). [search summary only] — [Arc Institute](https://arcinstitute.org/news/virtual-cell-challenge-2026); [Illumina](https://www.illumina.com/company/news-center/press-releases/2026/29411.html)
- In the 2025 challenge, models "are not yet consistently outperforming naive baselines across all metrics" (Hani Goodarzi). The 2025 data set is now public in the Arc Virtual Cell Atlas. [search summary only] — [Arc Institute wrap-up](https://arcinstitute.org/news/virtual-cell-challenge-2025-wrap-up)
- A study of AlphaFold2 found downstream basic research increased on proteins that previously lacked structures. [search summary only] — [arXiv 2609.28504](https://arxiv.org/html/2609.28504)

**Materials**
- MIT Technology Review (15 December 2025): AI materials discovery has not had a breakthrough moment; the author wrote "for now, I'm calling hype." [search summary only] — [MIT Technology Review](https://www.technologyreview.com/2025/12/15/1129210/ai-materials-science-discovery-startups-investment/amp/)
- Periodic Labs raised a $300M seed (30 September 2025) with a high-temperature superconductor as its stated goal. I found no peer-reviewed 2026 discovery from Periodic Labs or Lila Sciences. [search summary only] — [TechCrunch](https://techcrunch.com/2025/09/30/former-openai-and-deepmind-researchers-raise-whopping-300m-seed-to-automate-science)
- A February 2026 survey argues autonomous materials discovery is limited by missing integrated frameworks more than by weak models. [search summary only] — [arXiv 2602.00169](https://arxiv.org/html/2602.00169v2)

**Connectomes**
- A Nature paper of 16 December 2026 from the BRAIN Initiative Cell Census Network reconstructs about 25,000 neurons across the adult mouse brain (about 200,000 imaged across several hundred brains). It is a mesoscale map, not a synapse-level connectome. [search summary only] — [NIH news release](https://www.nih.gov/news-events/news-releases/expansive-blueprint-neuronal-circuitry-reveals-hidden-rules-brain-architecture); [Singularity Hub](https://singularityhub.com/2026/12/22/scientists-map-the-entire-mouse-brain-in-unprecedented-detail/)
- For scale: the adult fruit fly connectome (Nature, October 2024, older) has 139,255 neurons and 50 million connections; MICrONS covers one cubic millimetre of mouse visual cortex. An MIT investigator thinks a complete mouse connectome is achievable in 10 to 15 years. [search summary only] — [MIT McGovern Institute](https://mcgovern.mit.edu/2025/12/15/all-the-connections/)
- Meridial (FRO, 2026) is building microscopy to map synaptic connections in living animals over time; E11 Bio aims at whole mammalian brains [primary]. — [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio)

**Telescopes and sky surveys**
- Rubin Observatory began its 10-year LSST survey in June 2026. Early Data Preview 2 was released 27 July 2026 (proprietary for two years); the Data Preview 1 paper appeared in the Astronomical Journal in June 2026. [search summary only] — [Rubin: recent data releases](https://rubinobservatory.org/for-scientists/data-products/recent-data-releases); [NSF](https://www.nsf.gov/science-matters/nsf-doe-vera-c-rubin-observatory-exploring-space-never)

**Ancient texts**
- In June 2026 the Vesuvius Challenge team virtually unwrapped and read PHerc. 1667 from beginning to end, described as the first Herculaneum papyrus read in full this way (about 140 columns; apparently a Stoic work on ethics). More than 600 scrolls remain unread. [search summary only] — [Archaeology Magazine](https://archaeology.org/news/2026/06/29/entire-carbonized-herculaneum-scroll-virtually-unwrapped/); [Vesuvius Challenge](https://scrollprize.org/firstscroll)

**Other firsts reported for 2026**
- Science's runners-up include the first nuclear clocks (independent European and Chinese teams) and new BESIII evidence for the glueball [primary for the Xinhua article]. — [China Daily / Xinhua](https://www.chinadaily.com.cn/a/202612/18/WS6b244ff5e4b03ebf851a2f54.html)

**Named as not yet attempted or not yet achieved**
- Gap Map states that intervening in Earth systems at scale is "largely untested" and that there is no dedicated field for planetary terraforming [primary]. — [Gap Map](https://www.gap-map.org/)
- Gap Map proposes, as not-yet-existing capabilities: whole-body connectomes; digital replicas of the whole brain of a model organism; a universal latent variable model of cellular state; pharm-ome mapping; a materials property bank; an open synthesis database; targeted experiments for quantum gravity; decihertz gravitational wave detection [primary]. — [Gap Map](https://www.gap-map.org/)
- A survey-based paper reports 37% of scientists have a growing backlog of untested hypotheses, with verification consuming much of the time AI saves. [search summary only] — [arXiv 2609.28504](https://arxiv.org/html/2609.28504)

### Inferences
- The binding constraint has moved from generating ideas to verifying them. Mathematics shows it most sharply (17 million lines of Lean, withdrawn manuscripts); biology and materials show it as a backlog of untested hypotheses.
- Work that verifies, benchmarks, replicates or curates AI-generated science is newly valuable and largely unclaimed. It also suits small teams.
- Fields with open data and cheap verification (mathematics with Lean, astronomy with Rubin alerts, single-cell biology with the Arc atlas) are where outsiders can do first-of-a-kind work soonest.

### Gaps
- I could not open the Robin paper or the Sakana paper, so the split between autonomous and human-performed steps is not confirmed.
- A philarchive essay claims three near-simultaneous Nature papers in May 2026 marked a shift to AI-native discovery; I could not confirm which papers.
- No 2026 Euclid cosmology results, no JWST findings, and no large-scale simulation milestones were retrieved.
- No verified 2026 results on sequencing cost or on protein-design foundation models were retrieved.

---

## 5. Is scientific progress slowing, and what do researchers propose to fix it?

### Takeaway
The two anchor papers (Bloom et al. 2020; Park et al. 2023) still frame the debate and remain contested; 2026 adds evidence that AI raises individual output while narrowing what science explores collectively. Proposed fixes are mostly institutional: new organisation types (FROs, X-Labs, ARPA-style agencies), metascience experiments on funding, and infrastructure for verification and replication.

### Cited Findings
- Park, Leahey and Funk (Nature, January 2023, older): the share of disruptive papers and patents has fallen over decades, across about 25 million papers and 4 million patents; the authors say it is unlikely to be explained by changes in quality or citation practice. [search summary only] — [Nature paper](https://dx.doi.org/10.1038/s41586-022-05543-x); [Nature news](https://www.nature.com/articles/d41586-023-00183-1)
- Pushback: the absolute number of highly disruptive papers has stayed roughly steady, so the falling share may reflect growth in consolidating work (2023, older). [search summary only] — [Axios](https://www.axios.com/2023/01/12/disruptive-science-slowing)
- Bloom et al. ("Are Ideas Getting Harder to Find?", American Economic Review 2020, older): research effort is rising substantially while research productivity is falling sharply. [search summary only] — [Physics World](https://physicsworld.com/a/progress-could-be-slowing-down-in-science-and-technology-finds-study/)
- Suggested causes: exhausted low-hanging fruit, longer training, publication pressure, and difficulty funding and peer-reviewing disruptive ideas (Russell Funk, 2023, older). [search summary only] — [Physics World](https://physicsworld.com/a/progress-could-be-slowing-down-in-science-and-technology-finds-study/)
- AI effect (Nature study of 41.3 million papers, reported 2026): AI-adopting scientists publish 3.02 times more papers and receive 4.84 times more citations, while the volume of topics studied narrows by 4.63% and follow-on engagement falls 22%. Observational, not causal. [search summary only] — [Reicho, Substack](https://reicho.substack.com/p/ai-can-generate-thousands-of-hypotheses); [arXiv 2607.24879](https://arxiv.org/pdf/2607.24879)
- Theory (2026 preprint): modest AI favours incremental work; only highly capable AI pushes exploration. Another model caps the research productivity gain from unlimited machine intelligence at about 2.25 times. [search summary only] — [arXiv 2604.02189](https://arxiv.org/pdf/2604.02189)
- A 2026 Scientific Reports article states research productivity has declined across most fields and argues AI plus supercomputing correlates with high-novelty work. [search summary only] — [Scientific Reports](https://www.nature.com/articles/s41598-026-63438-7)
- Proposed structural fix, stated by the Gap Map as a gap [primary]: "A limited set of rigid organizational structures for organizing and funding research constrains the forms of R&D that get done"; proposed capabilities are novel research organisation structures, decentralised science funding, and new models to reduce scientists' fundraising burden. — [Gap Map](https://www.gap-map.org/)
- Proposed publishing fixes [primary]: post-publication peer review layer; disrupting traditional publishing models; frugal science; automated fraud detection. — [Gap Map](https://www.gap-map.org/)
- Implemented fixes in 2026: NSF X-Labs ($1.5B, milestone-based, Other Transaction contracts, independent teams) and an NSF Office of Metascience. [search summary only] — [NSF X-Labs](https://www.nsf.gov/funding/initiatives/nsf-x-labs); [FAS](https://fas.org/publication/bullish-on-xlabs/)
- ARIA's stated lesson after three years (3 August 2026) [primary]: transformative research tends to emerge where biology, engineering, computing and physical sciences intersect, so it organises by opportunity space, not discipline. — [ARIA](https://aria.org.uk/insights/opportunity-spaces-three-years-in)

### Inferences
- The slowdown thesis and the "AI is transforming science" thesis are both live in late 2026 and are not yet reconciled by evidence; the 2026 AI-and-mathematics results are too recent to appear in productivity data.
- If AI narrows topic choice, deliberately choosing unfashionable or data-poor topics is a differentiator for small teams.
- Reformers have largely stopped arguing about whether a problem exists and are running institutional experiments; the next evidence will come from FRO and X-Labs outcomes.

### Gaps
- I did not open the Bloom, Park or 41.3-million-paper studies directly; all figures here come via search summaries.
- No 2025-2026 update to the Bloom et al. productivity estimates was found.
- No evaluation of FRO outcomes versus conventional grants was retrieved.

---

## 6. What routes let an individual or small team do original research outside a university?

### Takeaway
Routes that verifiably exist in late 2026: FRO founding calls, ARIA seeds (up to £500k), NSF X-Labs (open to nonprofits and companies), Renaissance Philanthropy funds that explicitly welcome independent researchers, Emergent Ventures, the Astera residency, the Brains accelerator, prize competitions (ARC Prize, Vesuvius Challenge, XPRIZE), and open data sets and problem lists that outsiders have already used to produce results.

### Cited Findings

**Funding and fellowships**
- Convergent Research has two open calls announced December 2026: a UK FRO call for 2027 (with ARIA) and an AI Resilience FRO call (with Coefficient Giving) [primary]. — [Convergent Research: About](https://www.convergentresearch.org/about)
- ARIA opportunity seeds: up to an initial £500k for speculative research aligned to an opportunity space. [search summary only] — [ARIA funding opportunities](https://aria.org.uk/funding-opportunities)
- NSF X-Labs funds "independent teams of researchers, engineers and entrepreneurs"; two of the first seven selected teams are nonprofits and one is a company (7 December 2026). [search summary only] — [NSF announcement](https://www.nsf.gov/news/nsf-announces-inaugural-x-labs-selections-focused-advancing)
- Renaissance Philanthropy: AI for Math Fund seed grants up to $100,000 state "Independent researchers are welcome to apply"; Ikigai microgrants up to $5,000; a 2026 summer fellowship paid $20,000-$30,000 for 10 weeks. [search summary only] — [Renaissance Philanthropy: AI for Math Fund](https://www.renaissancephilanthropy.org/ai-for-math-fund)
- Emergent Ventures (Mercatus Center): rolling applications, no typical grant size; one aggregator says it announced 285 awards in 2026. [search summary only] — [GrantSnap](https://www.grantsnap.pro/blog/emergent-ventures-explained)
- Astera Institute residency: 12 to 18 months, fully funded, focused on creating public goods; 2026 deadline was 19 April; roughly two cycles a year. Aggregator source; [search summary only]. — [Granted AI listing](https://grantedai.com/grants/astera-residency-program-astera-institute-c2aae5ea)
- Brains Research Accelerator (Speculative Technologies): part-time programme of about 15 weeks for researchers with ideas beyond the scope of a startup or academic lab; a special AI security and governance cohort also ran. [search summary only] — [EA Forum](https://forum.effectivealtruism.org/posts/fxanrYkzWELbLongb/brains-fellowship-applications-open)

**Prizes**
- ARC Prize 2026: ARC-AGI-3 launched March 2026 with frontier systems under 1% and humans at 100%. Kaggle winners: Tufa Labs 72.6%, Yi-Chia Chen 71.2%, NVARC3 59.3%. The first ARC-AGI Grand Prize has been awarded (for ARC-AGI-2). ARC-AGI-4 is planned for Q1 2027. A 100% score listed for a November 2026 OpenAI entry is unverified. [search summary only] — [ARC Prize results](https://arcprize.org/results)
- Vesuvius Challenge: $2,199,250 awarded since 2023, including a $150,000 First Letters award in November 2026. [search summary only] — [Vesuvius Challenge winners](https://scrollprize.org/winners)
- XPRIZE active prizes: $119M Water Scarcity, $101M Healthspan (ten finalists got $1M each in August 2026), $11M Wildfire. [search summary only] — [XPRIZE](https://www.xprize.org/prizes)
- Arc Virtual Cell Challenge drew roughly 800 to 1,500 teams in 2026 (sources disagree). [search summary only] — [Arc Institute](https://arcinstitute.org/news/virtual-cell-challenge-2026)

**Open data and open problem lists**
- erdosproblems.com: 652 open problems as of 3 August 2026; non-specialists have elicited solutions with commercial models that mathematicians then checked [primary]. — [Quanta](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803)
- Gap Map: the full data set is embedded in the public page, and the site has an "API & Data" page and a contribution form [primary]. — [Gap Map](https://www.gap-map.org/)
- Arc Virtual Cell Atlas: the full 2025 challenge data set is downloadable. [search summary only] — [Arc Institute](https://arcinstitute.org/news/virtual-cell-challenge-2025-wrap-up)
- The December 2026 mouse brain neuron reconstructions are publicly released. [search summary only] — [NIH](https://www.nih.gov/news-events/news-releases/expansive-blueprint-neuronal-circuitry-reveals-hidden-rules-brain-architecture)
- Rubin Early Data Preview 2 is proprietary for two years, so it is not open to everyone yet. [search summary only] — [Rubin Observatory](https://rubinobservatory.org/for-scientists/data-products/recent-data-releases)
- Lean and Mathlib: maintained by the Lean FRO and the Mathlib Initiative [primary for Lean FRO]. — [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio)

**Lab and compute access**
- Cloud labs offer remote access to automated instruments; a US Senate "Cloud LAB Act" draft (March 2026) and NSF's Programmable Cloud Laboratories Network (July 2026) aim to widen access. Biosecurity experts have raised concerns about who can use them. [search summary only] — [Cloud LAB Act draft](https://www.biotech.senate.gov/wp-content/uploads/2026/03/Cloud-LAB-Act-FINAL.pdf); [The Scientist](https://www.the-scientist.com/how-cloud-labs-and-remote-research-shape-science-71734)
- NIH Cloud Lab gives up to 90 days and $500 of cloud computing credits (compute training, not a wet lab). [search summary only] — [NIH Cloud Lab](https://cloud.nih.gov/resources/cloudlab)

### Inferences
- The lowest-barrier routes need only a laptop: formal mathematics, AI benchmarks and evaluation, open biological data sets, and literature synthesis.
- Wet-lab independence remains hard; cloud labs are the likeliest route but I found no current pricing or access terms.
- The verification bottleneck in AI mathematics (people posting proofs they cannot check) shows that outsider participation now depends on pairing with formal verification tools.

### Gaps
- No current pricing for Emerald Cloud Lab or Ginkgo cloud services; nothing on NAIRR compute access or community biolabs.
- I did not verify Emergent Ventures, Astera or Brains details on their own sites.
- No information retrieved on independent research institutes such as Arc or Astera as employers, or on citizen-science platforms.

---

## 7. Which open research problems are closest to becoming products or companies in the next 3-10 years?

### Takeaway
I found no authoritative ranking, so this section is mostly inference. The best available signals are which gaps already have funded programmes with deliverables and which FROs have completed; by that test the nearest are verification tools for AI-generated mathematics and software, neural interfaces, drug-interaction and cell-response prediction, automated labs, and sensing instruments.

### Cited Findings
- Four FROs have completed their term: Cultivarium (microbe accessibility), Forest Neurotech (ultrasound brain interface), Imprint (immune memory decoding), CHI-FRO (models of the human mind) [primary]. — [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio)
- Formal verification: the Gap Map names "Formally Verified Software Synthesis" as the capability to fix an insecure compute stack; the Lean FRO is active; the AI for Math Fund has $35.1M pledged [primary for the first two]. — [Gap Map](https://www.gap-map.org/); [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio)
- AI mathematics already costs "a few hundred dollars" per resolved open problem in one DeepMind test (May 2026) [primary]. — [Quanta](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803)
- Neural interfaces: ARIA has two programmes (Precision Neurotechnologies; Massively Scalable Neurotechnologies) [primary]. Neuralink was expected to implant its third to sixth patients in 2026 on the way to a pivotal trial; a headline list reports the first brain-computer interface cleared in the EU to restore reading vision (Science Corporation), unconfirmed. [search summary only for the last two] — [ARIA](https://aria.org.uk/opportunity-spaces); [DeepTechIntel Q1 2026](https://deeptechintel.ai/report/state-of-deep-tech-q1-2026/); [Frontier Milestones](https://frontiermilestones.org/headlines/)
- Drug and cell prediction: EvE Bio is mapping the pharmome [primary]; Illumina (a public company) won the 2026 Virtual Cell Challenge; the AI Index notes AI proposes candidate molecules at scale but clinical trials still decide whether they work. [search summary only for the last two] — [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio); [Illumina](https://www.illumina.com/company/news-center/press-releases/2026/29411.html); [Stanford HAI](https://hai.stanford.edu/ai-index/2026-ai-index-report)
- Automated science: Periodic Labs raised $300M at seed (September 2025); independent reporting in December 2025 called the materials segment "hype" for now. [search summary only] — [TechCrunch](https://techcrunch.com/2025/09/30/former-openai-and-deepmind-researchers-raise-whopping-300m-seed-to-automate-science); [MIT Technology Review](https://www.technologyreview.com/2025/12/15/1129210/ai-materials-science-discovery-startups-investment/amp/)
- Instruments: NSF's first X-Labs topic is scientific instrumentation for sensing and imaging; three of the seven teams work on quantum sensing and single-photon imaging. [search summary only] — [Quantum Computing Report](https://quantumcomputingreport.com/nsf-selects-three-quantum-sensing-and-single-photon-imaging-teams-in-inaugural-10-million-x-labs-cohort/)
- Health programmes with product-shaped goals: ARPA-H REST (home sleep measurement and closed-loop intervention) and FASTPASS (through-package drug screening) [primary for the secondary page]. — [BIDMC research office](https://research.bidmc.org/translational-hubs/news/new-arpa-h-research-programs-and-initiatives-updated-8282026)
- Fusion: reported 2026 items include a commercial fusion licence in Tennessee for Type One Energy and a $465M Helion round; another source says no commercial plant will be built this decade. Low-quality sources; [search summary only]. — [Frontier Milestones](https://frontiermilestones.org/headlines/)
- Solid-state batteries: sources disagree; most place all-solid-state cells at pilot scale in 2026-2027, with semi-solid cells in limited use. Low-quality sources; [search summary only]. — [Wikipedia: Solid-state battery](https://en.wikipedia.org/wiki/Solid-state_battery)
- Ocean carbon removal measurement: [C]Worthy builds open tools for scalable ocean CO2 removal [primary]. — [Convergent Research: FRO portfolio](https://www.convergentresearch.org/fro-portfolio)

### Inferences
- Nearest term (about 3-5 years), by my reading of the evidence above: verification and auditing tools for AI-generated proofs, code and scientific claims; benchmark and evaluation services; data products built on newly open atlases (cells, neurons, drug interactions); language technology for unsupported languages; home health sensing.
- Medium term (about 5-10 years): neural interface therapies; automated and cloud labs as a service; AI-guided materials (only after a first independently verified discovery); ecological and climate monitoring as paid infrastructure.
- Longer or uncertain: fusion, whole-brain connectomics, programmable physiology, climate intervention. These have programmes but no verified near-term product evidence in what I retrieved.
- A recurring pattern: FROs and ARPA-style programmes build the tool or data set; companies form afterwards around applying it. Watching completed FROs and ending programmes is a practical way to spot company-ready areas.

### Gaps
- No authoritative source ranks research areas by time to commercialisation; the ordering above is my inference.
- I did not find what the four completed FROs became (spin-out companies, nonprofits, or wound down).
- No verified 2026 information on in-vivo gene editing approvals or quantum error-correction roadmaps.
- Fusion, battery and brain-interface items rest on low-quality or unconfirmed sources and should be re-checked before use.
