# Pay for verified actions, earn outcome finance later

**Biophilia's most promising economic model is a sponsor-funded, beneficiary-aligned procurement programme for verified environmental actions. Ecological Intelligence (EI) chooses where money goes. Payments follow transparent, published price tiers. Funding is released in milestones on verified completion and persistence. Records are non-transferable and evidence-linked. Outcome payments are added only where a domain-specific counterfactual design can attribute them.** Nothing in the evidence supports a token, a transferable credit, or a reward economy as the core. In every market where transferable environmental units worked, five external conditions held together: binding regulatory demand, a standardised measurable unit, an authoritative registry, time-limited third-party verification and, often, a public price floor. Residential stewardship in Plainsboro meets none of them ([Shortle 2013](https://ageconsearch.umn.edu/record/148400/files/ARER%202013%2042x1%20Shortle.pdf); [Green Finance Institute on DC SRC](https://www.greenfinanceinstitute.com/hive/revenues-for-nature/case-studies/dc-stormwater-retention-credit-trading-programme/); [Wauchope et al. 2024](https://discovery.ucl.ac.uk/id/eprint/10202558/1/wauchope-et-al-2024-what-is-a-unit-of-nature-measurement-challenges-in-the-emerging-biodiversity-credit-market.pdf)). Two forces dominate everything else Biophilia can control, both in this investigation's executed simulations and in the published record. The first is **paying people who would have acted anyway**: in synthetic retroactive $20 claims, 73% of paid claims were non-additional while fraud was about 4%. The second is **per-action transaction cost**: a synthetic student pilot costs about $57 cash but about $600 in economic cost per verified action. Mechanism sophistication matters much less. Joint ecological–financial optimisation does help. Against a tuned, adaptive cost-effectiveness baseline it adds about 8–10% under additive benefits and 31–49% under strong connectivity or threshold benefits. But that gain is synthetic, about half of it comes from running sequential rounds rather than from joint pricing, and it reverses when the planner wrongly assumes connectivity. The Ecological Intelligence report's 99–150% connectivity gain reappears only against weak baselines. For January 2027 the credible demonstration is a small, real, end-to-end workflow:
- a nursery-fulfilled or fiscally sponsored in-kind pool;
- one or two winter-feasible, pre-registered campaigns (nest boxes before February, with optional NJ Salt Watch data);
- a registry with signed attestations and a public ledger;
- an unpaid but well-supported device-hosting agreement;
- immediate collection of the participation, cost and additionality data that every later mechanism depends on.

New Jersey's P.L. 2026, c. 25 now bans selling or licensing precise geolocation and children's data at any organisational scale. Sponsors must therefore fund the programme, never the data.

**Evidence labels** used throughout:

| Tag | Meaning |
|---|---|
| [EMP] | Published empirical finding (field, quasi-experimental, lab or audit evidence), cited |
| [THEORY] | Published theoretical result |
| [PROG] | Verified programme characteristic (rules, amounts, dates, counts reported by the operator) |
| [CALC] | Analytic calculation in this report, reproducible by hand or in the accompanying code package |
| [SIM] | Executed synthetic simulation from the accompanying code package; **never empirical evidence** |
| [ASSUMP] | Assumption |
| [HYP] | Hypothesis to be tested |
| [PROP] | Proposed mechanism or design |
| [OPEN] | Unresolved question |

Nothing here is legal, tax or accounting advice. Legal statuses are dated to 30 November 2026.

**Source access.**
- **Canonical project document:** all tabs were read, comments excluded.
- **Ecological Intelligence report:**
  - The Google Doc returned "not found", so the 96-page PDF export was used. Its SHA-256 hash matches the repository register.
  - Its six experiments' code and raw outputs are unrecoverable, so all its numbers are treated as unverified.
- **GitHub repository and product-development materials:**
  - The repository was cloned and read, but nothing in it was executed.
  - The Product R&D report was read from its Markdown export. That report and its reliability register are treated as leads, not decisions.
- **External sources not read in full:**
  - Several primary sources were paywalled or blocked: Parkhurst & Shogren 2002 results, Polasky et al. 2014, Mason & Plantinga's contract form, and the Shepherd Creek bid data.
  - These are cited only through accessible summaries, or not at all.

**Deliverable map**:

| # | Deliverable | Section |
|---|---|---|
| 1 | Executive synthesis | §1 |
| 2 | State of the art | §2 |
| 3 | Mechanisms and markets | §3 |
| 4 | Decentralised finance | §4 |
| 5 | Economic foundations | §5 |
| 6 | Valuation | §6 |
| 7 | Contribution classes and evidence standards | §7 |
| 8 | Mechanism comparison | §8 |
| 9 | Joint optimisation formulations | §9 |
| 10 | Spatial coordination | §10 |
| 11 | Participation models | §11 |
| 12 | Additionality and persistence | §12 |
| 13 | Verification and fraud | §13 |
| 14 | Funding sources and partners | §14 |
| 15 | Architecture | §15 |
| 16 | Representations and credits | §16 |
| 17 | Governance, settlement, law | §17 |
| 18 | Experiments A–G | §18 |
| 19 | Original research | §19 |
| 20 | January pilot | §20 |
| 21 | Roadmap | §21 |
| 22 | Limitations, rejected alternatives, self-audit | §22 |
| — | Prioritized synthesis | §23 |
| — | Conclusion | — |

---

## 1. Additionality and transaction costs decide whether money buys nature

The investigation set out to test whether a small student-led project can turn environmental intelligence into economically sustainable environmental action. The answer is yes, but only if the financial system pays for the right things and is honest about what it bought. The central economic fact is a wedge. A homeowner bears all the cost of an intervention, while part of the benefit goes to neighbours, wildlife and downstream ratepayers. That divergence is real and measurable. In Portland, a single street tree added **$7,130 to its own house and $12,828 combined to the 7.6 houses within 100 feet**, roughly one-third private and two-thirds external [EMP] ([USDA PNW Science Findings 126](https://fs.usda.gov/pnw/sciencef/scifi126.pdf)). The size of the external benefit is not the payment a programme should make, though. The minimum payment that changes behaviour is the owner's private shortfall plus hassle. Anything above that is a transfer, not new welfare (§5).

### Ten findings that should change decisions

The evidence converges on ten findings, each labelled by evidence type.

1. **Non-additionality is the dominant leak, not fraud.**
   - In this investigation's verification model, 73% of paid retroactive $20 claims went to actions that already existed or were planned anyway; fraud was 3–4% of claims [SIM]. Real cost-share programmes show the same pattern. USDA practices with little private benefit were 80–88% additional, but conservation tillage was about 56% [EMP] ([USDA ERS 2014](https://ers.usda.gov/amber-waves/2014/september/additionality-in-agricultural-conservation-programs)). Toilet rebates were over 67% free-ridden [EMP] ([Brelsford & Abbott, citing Bennear et al.](https://arxiv.org/pdf/1803.04593)).
   - Prospective pre-registration raised benefit per dollar by about 22% in a paired synthetic comparison. The best audit regime raised it by about 2% [SIM].
2. **Per-action transaction costs, not reward size, determine sustainability.**
   - A simulated volunteer pilot spent about **$57 cash but about $602 economic cost per verified action**, 94% of it economic overhead [SIM].
   - Minnesota's Lawns to Legumes, the closest real precedent, spent about **$742 per completed project all-in**, of which only about $248 was the grant itself [CALC from [LCCMR 2019 08f](https://www.lccmr.mn.gov/projects/2019/finals/2019_08f.pdf)].
3. **Joint ecological–financial optimisation helps modestly, and mostly through adaptivity.**
   - Adaptive joint optimisation beat a tuned adaptive cost-effectiveness rule by +8–10% under additive benefits and +31–49% under strong connectivity or threshold benefits [SIM].
   - A one-shot joint optimiser was statistically indistinguishable from that rule in 4 of 7 benefit structures [SIM].
   - When the planner wrongly assumed connectivity and the truth was additive, joint optimisation **lost** 1.3 points (8%) [SIM].
4. **The earlier 99–150% connectivity claim is reproducible only against weak baselines.**
   - Joint optimisation beat open first-come cost-share by +34% to +232% and uniform payments by +26% to +64%. Against a tuned adaptive baseline the gain was 8–49% [SIM].
   - Assuming known individual participation probabilities, as the EI experiment did, inflated the advantage by about 40–90% [SIM].
5. **Open-enrolment agglomeration bonuses did not pay.**
   - They ranked 8th–11th of 11 mechanisms in every benefit structure [SIM].
   - The only field evaluation found, Switzerland's network bonus, showed **no significant connectivity effect** across 220 municipalities [EMP] ([Häusler & Zabel 2024](https://boris.unibe.ch/198648/1/H_usler_Zabel_2024_Sites_side_by_side__Can_an_agglomeration_bonus_with_an_adjacency_rule_connect_agri-environmental_sites.pdf)).
6. **Auctions are only as good as bidders' entry and honesty.**
   - A truthful, full-entry reverse auction beat everything (25.6 vs 17.5) [SIM].
   - Realistic entry and shading pulled it below simple targeting (14.3) [SIM].
   - Theoretically incentive-compatible auctions collapsed under "bid low, withdraw if underpaid" [SIM].
   - BushTender's famous ~7× saving rests on an untested counterfactual [EMP] ([Stoneham et al. 2003](https://ageconsearch.umn.edu/record/118151/files/j.1467-8489.2003.t01-1-00224.x.pdf)). Lab replications found 10–60% gains that eroded as bidders learned [EMP] ([Latacz-Lohmann & Schilizzi 2007](https://ageconsearch.umn.edu/record/7616/files/cp07la04.pdf)).
7. **Token-funded hardware hosting collapses when the token does.**
   - WeatherXM's own two-year retrospective: 334 of 2,321 donated stations were active. One South African deployer retained about 70%; the rest of the rollout retained 5.5% [PROG] ([WeatherXM, 6 Oct 2026](https://blog.weatherxm.com/targeted-rollouts-two-years-later-c9e7cb3b91cd)).
   - WXM was down about 99.6% from its high [EMP] ([CoinGecko](https://www.coingecko.com/en/coins/weatherxm)).
   - In this investigation's model, monitoring stipends of $5 or more per probe-month cannot pay for themselves through better uptime [SIM].
8. **Shapley values are cheap to compute but do not guarantee participation.**
   - Exact Shapley payments made the efficient corridor a stable outcome in only 28–43% of convex and connectivity games [SIM].
   - They rewarded redundant contributors outside the core, and they rewarded splitting one parcel into several identities [SIM].
9. **Nobody pays for residential biodiversity outcomes yet.**
   - The only NJ payer with a regulatory motive found is municipal stormwater. Tier A MS4 Watershed Improvement Plan deadlines fall on 1 January 2027 and 1 December 2027 [PROG] ([NJ Future MS4 Primer](https://gitoolkit.njfuture.org/wp-content/uploads/2026/01/NJF_MS4PermitPrimerFinal.pdf)).
   - The most accessible cash for a school-linked team is a $2,000 Sustainable Jersey for Schools grant, due **8 March 2027** [PROG] ([SJ for Schools PSEG cycle](https://www.sustainablejerseyschools.com/grants/pseg-cycle)). That is too late for January.
10. **Data law now forbids data monetisation built on residential coordinates.**
    - NJ P.L. 2026, c. 25 bars any controller, "regardless of the number of consumers," from selling sensitive data, including location within 1,750 feet. There is no consent exception, and the penalty is $50,000 per record [PROG] ([chapter text](https://pub.njleg.gov/bills/2026/PL26/25_.HTM)).
    - This corrects an earlier note in the project's research that the pilot was safely below NJ Data Privacy Act thresholds.

### Conflicts between project documents, reconciled

The project's own documents disagree on several consequential figures. The table settles each one explicitly; none of these settlements is a project decision until the team adopts it.

| Conflict | Positions | Reconciliation and reason |
|---|---|---|
| Pilot pool size | Canonical: illustrative $200–500 (unsecured). EI report: $500–1,500 plus a +$15–25 neighbour voucher bonus. Product report: $15–25 neighbour-unlock bonus. | **Plan on $200–500, and only once secured.** The EI figure is a report suggestion, not a decision. At about 2× the median action cost ($500 for habitat actions), every simulated mechanism had a 25–90% chance of producing zero additional benefit [SIM]. A $500 pool funds a workflow demonstration, not measurable impact. The $15–25 bonus sits inside the $5–30 band where small payments may lower participation (prior probability 0.25 [ASSUMP]), and it is below per-action transaction cost. **No paid neighbour bonus in January.** Use zero-cost cluster priority and a sponsor-match "unlock" instead (§10). |
| Fleet size | Brief and EI register: ~30–40 FWPs, first cohort ~10. Canonical tabs: "≥10 toward 30–50". Product report: 5–10 by January, 30–40 in spring (recommendation only). EI: Cohort 2 in spring (not approved). | **Design the finance layer to be independent of fleet size.** Plan Class 1 economics for 30–40 and Class 3 designs for ≥10 sites. A 10-probe cohort supports fixture-level light measurements, not programme-level outcome claims. |
| Paid monitoring in January | EI: Class 1 "YES (core Jan 2027 pilot)" with a composite quality-score payout. Canonical: defines Class 1 but commits no payment. | **Compute the quality score, but pay hosts in kind, not cash.** A $5/probe-month stipend would need an uptime gain of about 37 percentage points to break even on cost per useful probe-day. That is infeasible in about 90% of draws [SIM]. To pay for itself through avoided $215 replacements, it would need a ≥56-point survival gain [CALC]. WeatherXM shows payments to remote hosts did not buy maintenance once their value fell [PROG]. Fund maintenance capacity instead. |
| Connectivity gain | EI: +99% to +150%. | **Reported as 8–49% against tuned adaptive baselines, depending on benefit structure.** Large only against weak baselines or with oracle participation knowledge [SIM]. |
| Behavioural calibration | Joint-optimisation model: ~26% uptake at full-cost offers, ~4% unpaid. Participation priors: sign-up means 8–17% for cheap actions; other models assume 10–60% non-additional. | **These are different scales.** A targeted offer covering a $1,500–2,200 intervention's full cost is not a small reward for a cheap action. A re-run bracketing both directions (§11) kept the adaptive optimiser's advantage under strong connectivity (+15% to +26%). Under additive benefits the advantage shrank to +5%, with a confidence interval spanning zero, when response to money is weak [SIM]. |
| Auctions | Literature headline ~7×; simulations under truthful bidding very favourable. | **Truthful bidding is not an equilibrium of pay-as-bid.** Strategic regimes recovered 3–27% of the full-information optimum for every mechanism [SIM]. No auction in the pilot; at most a small Horizon 2 test (§8). |
| Shapley-based payment | Brief and EI: Shapley-inspired allocation as a candidate. | **Use Shapley only as an explanatory fairness layer** on top of an all-or-nothing group contract and receipted costs. Never use it as the payment mechanism (§10). |
| Individualised pricing | The joint optimiser's offers ranged from 0.25× to 2.5× of cost. | **Publish tiers or block-level prices.** Lawns to Legumes dropped zone-differentiated payments ($500/$350/$150) for a flat payment with priority-weighted selection [PROG] ([LCCMR 2019 08f](https://www.lccmr.mn.gov/projects/2019/finals/2019_08f.pdf)). The gain attributable to individualisation alone was not isolated [OPEN]. |
| Fiscal sponsor and rewards | Earlier recommendation: HCB with Transparency Mode for the pool. | HCB excludes "activities primarily benefiting private individuals" [PROG] ([HCB eligibility](https://help.hcb.hackclub.com/en/articles/14451842-who-can-apply-for-fiscal-sponsorship)). The IRS has found impermissible landowner private benefit in conservation contexts [EMP] ([PLR 201110020 summary](https://landtrustalliance.org/resources/learn/explore/irs-private-letter-ruling-201110020)). **Get HCB's written approval.** Prefer sponsor-direct fulfilment or in-kind materials, and exclude insiders (§17). |
| Data sharing with sponsors | Earlier notes: pilot far below NJ Data Privacy Act thresholds. | **Superseded.** The c. 25 controller sale ban applies at any scale. Sponsors receive only aggregates (§17). |

---

## 2. Ecosystem-service finance pays for actions, and effects are usually modest

Four decades of payments for ecosystem services (PES), cost-share programmes and conservation tenders give Biophilia a sobering baseline. The best-identified study is a randomised trial in Uganda. Forest owners in 60 of 121 villages were paid to conserve for two years. Tree cover fell 2–5% in treated villages versus 7–10% in controls, with no detectable leakage [EMP] ([NBER 22378](https://www.nber.org/papers/22378)). Four years after payments stopped, the difference in deforestation rates had disappeared, though forest gained during the programme was largely retained [EMP] ([EfD on Kemigisha et al. 2023](https://www.efdinitiative.org/publications/payment-environmental-services-reduce-deforestation-do-positive-effects-last-0)).

At scale the picture weakens. A Campbell systematic review of 44 impact evaluations across 18 programmes found a pooled forest-cover effect of SMD 0.32 and a deforestation effect of −0.12. Just over half the studies were at critical risk of bias. The authors called large-scale PES "a high-risk climate mitigation strategy" until better evidence exists [EMP] ([Snilstveit et al. 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC8356506)). Mexico's biodiversity PES was additional on only 12–14.7% of enrolled area, because enrolled parcels were rarely at risk [EMP] ([Costedoat et al. 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4373862)).

The pattern that matters for Biophilia is that **private benefit predicts both completion and non-additionality**. US EQIP practices with high private benefit had high completion and low additionality [EMP] ([USDA ERS 2019](https://www.ers.usda.gov/amber-waves/2019/june/conservation-practices-with-greater-benefits-to-farmers-and-ranchers-have-higher-eqip-completion-rates)). Persistence splits the same way:
- **Continuous-abstention actions decay.** About 79% of expiring Conservation Reserve Program land returned to crops [EMP] ([USDA ERS 2020](https://www.ers.usda.gov/amber-waves/2020/february/in-recent-years-most-expiring-land-in-the-conservation-reserve-program-returned-to-crop-production)).
- **Durable physical conversions persist.** Las Vegas turf removal showed "no evidence that water savings degrade as the landscape ages." Its measured savings were 438 gal/m²/yr against an engineering estimate of about 600 [EMP] ([Brelsford & Abbott](https://arxiv.org/pdf/1803.04593)).

That engineering-versus-measured gap is a direct warning: Biophilia's modelled benefits will likely overstate realised ones.

Outcome finance exists but has been tried only at utility scale. DC Water's $25 million Environmental Impact Bond was tiered on measured runoff reduction. It landed at almost 20%, inside the no-payment band of 18.6–41.3% [PROG] ([UNC EFC](https://www.sog.unc.edu/blogs/environmental-finance/results-are-evaluating-dc-water%E2%80%99s-eib)). Theory supports blending action and result payments. A combination of action-based and performance-based payments is optimal for a risk-neutral regulator in most cases, with the performance share falling as the regulator's risk aversion rises [THEORY] ([Derissen & Quaas 2013](https://ideas.repec.org/a/eee/ecolec/v85y2013icp77-84.html)). Result-based payments are preferable "in theory" but costly to measure, which motivates model-informed result payments [THEORY] ([Bartkowski et al.](https://arxiv.org/abs/1908.08219v2)).

The state of the art therefore points Biophilia toward **action payments with persistence conditions now and outcome components later**, not the reverse.

---

## 3. Transferable credits worked only where regulation manufactured demand

### Carbon and biodiversity markets: thin, over-credited, or both

The voluntary carbon market is the cautionary tale. A synthetic-control evaluation found that only about **6% of examined REDD+ credits** were linked to real additional reductions [EMP] ([Cambridge on West et al. 2023](https://www.energy.cam.ac.uk/news/millions-carbon-credits-are-generated-overestimating-forest-preservation)). California's forest offsets were over-credited by **29.4%** through coarse regional baselines and adverse selection. Even the 5th-percentile estimate would consume 83% of the buffer pool, so **buffers sized for reversal do not cover baseline error** [EMP] ([Badgley et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9299598)). The market was worth about US$0.8–0.9 billion in 2025, at an average secondary price of US$4.6/t. CCP-labelled credits were about 4% of issuance [PROG] ([Climate Focus 2026](https://climatefocus.com/wp-content/uploads/2026/01/Carbon-Markets-2025-Review.pdf)).

Urban tree carbon exists only at institutional scale. City Forest Credits requires non-profit or government project leads and recommends 2,000+ trees per year with a 25–26-year commitment [PROG] ([CFC FAQ](https://www.cityforestcredits.org/faq/)). A yard tree sequesters well under a tonne a year. At US$22–45/t, a single-yard credit would be worth a few dollars, far below verification cost [CALC].

Voluntary biodiversity credits are even thinner. Total sales to 2024 were estimated at **US$0.3–1.9 million**, mostly brand-driven, with 81% of operators reporting that buyers care about location [PROG] ([Pollination 2024](https://pollinationgroup.com/wp-content/uploads/2024/09/BiodiversityCreditMarkets_2024-FINAL.pdf)). Researchers reviewing every methodology concluded that "fungibility is a social construct, not an ecological property." Credits help biodiversity mainly when "purchased to quantify positive contributions rather than as direct offsets" [EMP] ([Wauchope et al. 2024](https://discovery.ucl.ac.uk/id/eprint/10202558/1/wauchope-et-al-2024-what-is-a-unit-of-nature-measurement-challenges-in-the-emerging-biodiversity-credit-market.pdf)). Terrasos in Colombia models that contribution framing with a defined unit, 10 m² of verified habitat for 30 years, sold to TNFD at $45 [PROG] ([Trellis, Nov 2026](https://trellis.net/article/terrasos-tebu-biodiversity-footprint/)).

### Compliance markets: demand created by regulators

Wetland mitigation banking has enforced demand, ratios above 1:1 and agency oversight. Even so, a National Research Council review found no-net-loss unmet and monitoring lasting about 5 years against up to 20 years for wetland function [EMP] ([EurekAlert on NRC 2001](https://www.eurekalert.org/pub_releases/2001-06/aaft-wl062701.php)). Water-quality trading "mostly failed to trade." Its trading ratios were "set at levels thought politically acceptable," and trusted intermediaries mattered more than market design [EMP] ([Shortle 2013](https://ageconsearch.umn.edu/record/148400/files/ARER%202013%2042x1%20Shortle.pdf)).

The closest residential analogue is Washington DC's Stormwater Retention Credit, where 1 SRC is one gallon of retention capacity for one year. By 2024 it had sold about **US$1.7 million across 26 sellers**. That rested on regulated developer demand, a government price floor (Price Lock) and **US$12.75 million of public investment** [PROG] ([GFI](https://www.greenfinanceinstitute.com/hive/revenues-for-nature/case-studies/dc-stormwater-retention-credit-trading-programme/); [DOEE Price Lock](https://doee.dc.gov/service/src-price-lock-program)). New Jersey deliberately chose the opposite design. Stormwater utilities must give fee credits, but Raritan Township's credits require professional-engineer certification and **expire on change of ownership** [PROG] ([Raritan credit manual](https://www.raritantwpnj.gov/forms-documents/forms/department-documents/stormwater-utility/credit-policy-3/490-raritan-credit-manual-final-10-23-25/file)). New Jersey's SREC-II moved to administratively fixed values ($85, falling to $77/MWh for residential registrations from 27 July 2026). That is evidence that **price certainty mattered more than tradability for small producers** [PROG] ([NJBPU order, May 2026](https://www.nj.gov/bpu/pdf/boardorders/2026/20260521/8C%20ORDER%20ADI%203%20Year%20Review%20Cost%20Cap.pdf)).

### Residential cost-share programmes: the real prior art

Biophilia's design should borrow from residential cost-share programmes, not from credit markets.

**Minnesota's Lawns to Legumes (L2L)** offers reimbursement-only micro-grants (now up to $400), administered by a nonprofit intermediary (Metro Blooms/Blue Thumb). It adds coaching, workshops, photo-and-receipt verification, a yard sign and a separate Demonstration Neighborhood tier of $20,000–40,000 community grants [PROG] ([BWSR](https://bwsr.state.mn.us/node/13561); [Blue Thumb guide](https://bluethumb.org/wp-content/uploads/sites/2/2025/06/L2L-Printable-Guide-Fall-2025.pdf)). Phase I results:
- **12,207 applicants, 2,973 awards (24%), and 1,195 completers (40% of awardees)**;
- participants added **145% matching spend**;
- the binding constraint was completion, not demand [PROG] ([LCCMR 2019 08f](https://www.lccmr.mn.gov/projects/2019/finals/2019_08f.pdf)).

A shortened four-month window in phase II gave 57% completion [PROG] ([LCCMR 2021 08p](https://www.lccmr.mn.gov/projects/2021/finals/2021_08p.pdf)). After seven years no ecological outcome evaluation has been published. Verification checks installation, not persistence. That gap is precisely where a monitoring layer could add value.

Other programmes add lessons:
- **Seattle's RainWise** reimbursed up to 100% (average about $4,000). Applications skewed to higher-income areas because owners paid upfront and waited weeks. The fixes were contractor credit lines, community development finance loans and $500 access grants [PROG] ([NRDC 2016](https://www.nrdc.org/experts/alisa-valderrama/seattles-pioneering-rainwise-stormwater-pollution-prevention-program-just)).
- **Montgomery County's RainScapes** averaged about $4,750 per rebate, but 55 of 60 sampled projects had no on-site inspection within three years [PROG] ([OIG 25-05](https://montgomerycountymd.gov/OIG/Resources/Files/PDF/IGActivity/FY2025/OIGPublication25-05.pdf)).
- **Sacramento's shade-tree giveaway:** only 84.9% of delivered trees were planted and 70.9% of those survived five years [EMP] ([Roman et al. 2014](https://research.fs.usda.gov/treesearch/46338)).
- **Portland's Backyard Habitat Certification Program** is the only independently evaluated certification found. Only its top (platinum) tier differed ecologically, and surrounding landscape mattered more to birds than yard vegetation. The author concluded yards support wildlife mainly if neighbourhood participation is widespread [EMP] ([Gibbs 2018](https://pdxscholar.library.pdx.edu/open_access_etds/4386)).

Gibbs's finding is the strongest empirical support for spatially coordinated incentives. It is also a warning that loose certification tiers do not track habitat quality.

---

## 4. Tokens recruited hardware but never created demand

### Decentralised physical infrastructure networks (DePIN)

WeatherXM is the most relevant precedent because it is a home- and partner-hosted environmental sensor network. Its October 2026 retrospective by Manolis Nikiforakis is verified via the blog's feed [PROG] ([WeatherXM](https://blog.weatherxm.com/targeted-rollouts-two-years-later-c9e7cb3b91cd)). It reports:
- about $600,000 raised through SwissBorg, with stations shipped free to deployment partners;
- 2,321 stations delivered, 1,592 deployed or claimed, and **334 active (14.4%)**; "active" is undefined;
- Thermitec/DepinSA in South Africa received 320, deployed 309 and kept 223 online. "The rest of TR1 combined sits at 5.5%."

On a deployed basis, which is the right comparison for a project that installs its own probes, the figures are 21.0% overall, 72.2% for the South African partner and 8.7% for the rest [CALC]. At equal capital per station, the partner's cost per surviving station was about $370, against about $4,660 for the rest, roughly 12.6× worse [CALC].

WeatherXM's causal story is a self-report, not an analysis: "maintenance was funded by token rewards, and when the crypto market turned, those rewards no longer covered the cost." The **Product R&D report omits WeatherXM's key counter-evidence**: mission-driven deployers such as universities "were no better" because "internal approvals and procedures slowed deployment," and "caring about the data is not enough on its own." The product report's description of the South African partner as "mission-aligned" is unsupported. A secondary source describes a commercial data business serving governments, utilities and insurers [EMP-secondary] ([DePINHub](https://9o1hbtdj3x.depinhub.io/news/weather-xm-and-de-pin-south-africa-deploy-320-hyperlocal-weather-stations-in-south-africa-24266)).

The partner-versus-rest gap must **not be read as causal**. Ten confounders apply:
1. after-the-fact selection of the best of many deployers, with n = 1 partner;
2. organisation type (an organised commercial operator versus dispersed hosts);
3. operational capacity (staff, vehicles, local presence);
4. site quality;
5. connectivity (LoRaWAN gateway coverage; all 260 Venezuelan stations were never unboxed);
6. country logistics;
7. token-price timing, which interacts with business model rather than acting as an independent treatment;
8. deployment vintage;
9. the undefined "active";
10. possibly different partner terms.

The defensible lesson is narrower than either report implies. **Someone with both a non-token reason to want the data and the operational ability to fix faults quickly must own maintenance.** The documented faults are "dead AA batteries or changed Wi-Fi credentials." At Biophilia's scale that owner is most plausibly Biophilia's own local team. Hosts supply site, power and access. WeatherXM's second rollout, which required deployers to lock tokens as a data-quality bond, proved "unworkable" and is on hold [PROG].

Other networks confirm the demand problem:
- **Helium** sold $6,651 of data in June 2022 after raising $200 million [EMP] ([Blockworks](https://blockworks.co/news/where-is-the-revenue-helium-investors-inquire)). Its legacy IoT network earned about $11.5K in Q4 2025, about 0.2% of revenue [PROG] ([Helium Q4 2025 report](https://cms.blockworks.co/wp-content/uploads/2026/02/Blockworks-Advisory-Helium-Token-Holder-Report-Q42025.pdf)).
- Helium's anti-spoofing defence was an operator-maintained denylist with appeals [EMP] ([RAKwireless](https://news.rakwireless.com/what-is-helium-network-gaming/)). Decentralised ledgers did not remove the need for an accountable human quality-control authority.
- Non-token networks also leak. CoCoRaHS volunteers lose about 3,000 of roughly 24,000 active observers per year, and only about 60–64% of new sign-ups ever file a first report [PROG] ([CoCoRaHS WERA 2024](https://media.cocorahs.org/docs/WERA_2024_15_RecruitingRetention_Spies.pdf)). The product report's "~60% retention" is that first-report rate, not retention.
- Owner-purchased PurpleAir sensors showed about 11.5% non-reporting in a cross-section and 26.2% missing sensor-dates [EMP] ([deSouza et al. 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC10208317/)).

### Tokenised carbon and impact registries

Tokenised carbon "swept the floor." About 28% of credits bridged to Toucan came from "zombie projects," and 84.8% would fail a Paris-style pre-2013 cutoff, while KLIMA rose past $3,000 and collapsed [EMP] ([CarbonPlan](https://carbonplan.org/research/toucan-crypto-offsets)). Verra banned tokenising retired credits in May 2022 [PROG] ([Verra](https://verra.org/verra-addresses-crypto-instruments-and-tokens/)). The fate of other ventures:
- Nori closed in September 2024 after raising about $17 million [PROG] ([GeekWire](https://www.geekwire.com/2024/nori-a-seattle-based-carbon-removal-marketplace-that-raised-17m-shuts-down-after-7-years/)).
- Flowcarbon refunded token buyers [PROG] ([Cointelegraph](https://cointelegraph.com/news/adam-neumann-flowcarbon-refunds-failed-token-launch-report)).
- Toucan went open source, citing "questionable integrity in some major projects" [PROG] ([Toucan](https://blog.toucan.earth/toucan-protocol-is-going-open-source-and-introducing-cedar)).

The more credible projects moved toward **attestations rather than tradable tokens**:
- Regen reports 6.1 million credits issued across 57 projects (self-reported) [PROG] ([State of Regen 2025](https://forum.regen.network/t/the-state-of-regen-2025/565)).
- Open Forest Protocol uses expert remote validators [PROG] ([OFP](https://medium.com/@openforestprotocol/open-forest-protocol-validators-101-39eec3ff4e9d)).
- Hypercerts shifted to AT Protocol plus EAS attestations [PROG] ([Hypercerts Foundation](https://hypercerts.leaflet.pub/3mb6z2bku2c2z)).

Money through these channels stayed tiny. GainForest's 46 projects raised about **$31,724 in ten months**, with a median donation of about $5 and a Gini of 0.86. About 70% came from one Gitcoin round [PROG] ([GainForest](https://gainforest.substack.com/p/environmental-impact-certificates)).

### Public-goods funding protocols

Quadratic funding is first-best only "under the standard model" [THEORY] ([Buterin, Hitzig & Weyl](https://arxiv.org/abs/1809.06421)). Gitcoin's GG21 climate round crowdfunded $22,050 from 794 donors, down from $58,000 [PROG] ([Gitcoin](https://gitcoin.co/case-studies/gg21-ccn-climate-solutions-retrospective)). Optimism concluded that "mega rounds devolve into popularity contests" and recommended "metrics propose, experts refine" [PROG] ([Optimism forum](https://gov.optimism.io/t/lessons-learned-from-two-years-of-retroactive-public-goods-funding/9239)). Sarafu's community-currency RCT shows real short-run circulation effects in a liquidity-constrained Kenyan setting [EMP] ([Frontiers in Blockchain](https://www.frontiersin.org/article/10.3389/fbloc.2021.739751)), a rationale that does not transfer to affluent central New Jersey.

**What decentralisation genuinely contributed** across these cases was:
- independently hosted hardware;
- published, deterministic reward rules (location validity × data quality × photo verification × per-cell caps);
- append-only public audit logs;
- multi-funder transparency.

**What it never contributed** was physical truth, demand or durable host compensation.

---

## 5. Payments are transfers; only physical change creates welfare

### A formal model of private benefit, external benefit and minimum incentive

For owner *i*, intervention *j*, years *t* = 0..T, discount factor δ = 1/(1+r), stochastic survival or performance S_ijt and state of the world ω [THEORY/PROP]:

```
NPV^P_ij = E_ω[ Σ_t δ^t S_ijt (B^P_ijt − C^M_ijt − C^O_ijt) ] − C^I_ij − E[δ^τ C^R_ij]      (private)
NPV^E_ij = E_ω[ Σ_t δ^t S_ijt (B^E_ijt − B^E,baseline_ijt) ]                              (external, monetised part only)
Q_ij     = vector of non-monetised physical outcomes (habitat m², birds avoided, dark fixture-hours, gallons)
CE^P_ij  = E[NPV^P_ij] − ½ ρ_i Var(NPV^P_ij)                                                (risk-averse owner)
s^min_ij = max(0, −CE^P_ij) + H_ij                                                         (minimum effective incentive)
NPV^S_ij = NPV^P_ij + NPV^E_ij − V_ij − A_ij − (μ − 1)·s_ij                                 (social; V verification, A admin,
                                                                                            μ marginal cost of funds)
```

The terms are:
- B^P: private benefits (bill savings, drainage, comfort, amenity).
- B^E: external benefits net of the counterfactual. Avoided municipal cost counts only with probability p_cf that the municipality would really have spent it.
- C^I, C^M, C^O, C^R: implementation, maintenance, opportunity (including owner time) and removal costs.
- H: hassle, transaction and risk premium.

The payment s_ij appears in NPV^P and, negatively, in the payer's account. **It cancels in social welfare except through the marginal cost of funds and the behaviour it induces.** A stormwater fee credit works the same way. It raises private NPV but is paid by other ratepayers, so it nets to zero socially.

### Six funding decisions follow from the signs of these terms

| Category | Condition | Right instrument | Example (synthetic, 3% discount) [SIM] |
|---|---|---|---|
| No subsidy needed | CE^P ≥ H | Information, attention; paying is pure transfer | Outdoor lighting retrofit: NPV^P P50 +$281; 93% of draws need no subsidy |
| Small nudge | 0 < s^min ≤ ~$50 | Free materials, recognition, simplified verification, social proof | Some shade-tree draws (≈4–5%) |
| Partial cost share | nudge < s^min < C^I and s^min ≤ NPV^E | Pay s^min, not NPV^E (paying external value overpays inframarginal owners) | Large west-side shade tree: 30–34% of draws |
| Full cost share | s^min ≥ C^I but NPV^S > 0 or a sponsor's priority objective | Full cost plus maintenance contract (owner has no private stake in persistence) | Rain garden where an MS4 town would really spend on equivalent green infrastructure: 70% full, 30% partial; social NPV P50 +$2,742 |
| Collective funding | Non-excludable, diffuse or threshold benefits | Municipal, sponsor, pooled or assurance funding | Connectivity, downstream stormwater, migratory birds |
| Not justified | NPV^S < 0 and not competitive on the sponsor's physical objective | Do not fund, despite "some benefit" | Rain garden with no binding municipal counterfactual and valued owner time: 98% of draws not justified; social NPV P50 −$1,980 |

These illustrative results come from the accompanying code package (`foundations_examples.py`, 20,000 draws per case, re-run and confirmed deterministic). They rest on sourced anchors:
- Northeast Community Tree Guide values;
- measured Sacramento energy effects;
- street-tree survival meta-analysis;
- Rutgers rain-garden sizing;
- Philadelphia green-infrastructure costs;
- Maplewood and Raritan fee structures;
- bird-collision rates.

Costs, owner time and kWh are [ASSUMP]. Three robust messages survive the uncertainty:
- **Discount rates flip tree programmes.** Shade-tree social NPV is +$489 at 2% and −$90 at 7% with zero carbon value [SIM].
- **The municipal spending counterfactual decides stormwater.** It is the single most decisive parameter [SIM].
- **High private benefit means low additionality.** Lighting retrofits are mostly privately profitable, so cash payments for them are mostly non-additional [SIM].

Fee credits are too small to motivate action alone. At $40–85 per Equivalent Residential Unit (ERU) per year and at most 30% credit, they are worth **$12–26/yr** against a $450–750+ garden [CALC from [ANJEC/Maplewood](https://anjec.org/wp-content/uploads/2025/11/Stormwater-Utility-ANJEC-Presentation-11-10-25.pdf); [WRNJ on Raritan](https://wrnjradio.com/raritan-township-freezes-2026-stormwater-utility-rate-at-40-keeping-fee-at-2025-level/)].

### Market failures and distribution

The market failures at work are:
- **Free-riding on non-excludable benefits.** Diffuse beneficiaries will not volunteer payment (§14).
- **Information asymmetry.** Owners know their own costs and intentions, producing adverse selection toward non-additional claimants (§12).
- **Principal–agent moral hazard.** Maintenance effort falls after payment.
- **Transaction costs.** They exceed small rewards (§13).
- **Split incentives for renters.** Renters are 52.3% of Plainsboro households according to the EI report's census reading. They cannot make durable changes without landlord consent, and greening benefits capitalise to owners.

Distributional accounts should be reported alongside welfare. Reimbursement programmes skew toward liquid, higher-income owners (RainWise, RainScapes), so pay vendors directly or deliver in kind.

---

## 6. Only four monetary methods survive at single-yard scale

At household and small-community scale, four monetary methods are defensible:
- **direct private savings**, if metered with weather normalisation;
- **avoided cost**, only where the payer would actually have spent the money;
- **hedonic results**, transferred as functions, with wide error bands and a haircut for overlap;
- **social cost of carbon**, reported over an explicit range.

Benefit transfer carries a **median absolute error of 39%** even in validation studies, and function transfers beat unit-value transfers [EMP] ([Kaul et al. 2013](https://ideas.repec.org/a/eee/jeeman/v66y2013i1p90-104.html)). Original contingent valuation or choice experiments are infeasible per property. A small community choice experiment could inform priority weights, but not prices.

| Method | Residential defensibility | Biophilia use |
|---|---|---|
| Direct cost savings (bills) | High if metered and weather-normalised | Private account; possible Class 3 for energy |
| Avoided cost | Valid only with a real counterfactual expenditure (p_cf explicit) | Stormwater with a municipal partner |
| Replacement cost | Upper bound at best; not willingness to pay | Sensitivity only |
| Damage cost | Needs hazard models; per-parcel effects mostly undetectable | Owner's own drainage |
| Hedonic pricing | Strong for trees; weak or unknown for natives, rain gardens, dark skies; a stock, not a flow | Neighbour spillover share of trees, with haircut |
| Stated preference / choice experiment | Infeasible per property; possible as one community study | Multi-criteria decision weights, not prices |
| Benefit transfer | ~39% median error | Screening with ranges |
| Social cost of carbon | Documented science, contested policy | Physical tCO2 plus a $0 / $140 / $230 range |
| Shadow prices | Implied by a sponsor's budget or a town's binding target | **Core**: price against a real objective without claiming willingness to pay |
| Cost-effectiveness analysis | $ per physical unit | **Core** for birds, light, habitat |

### Domain valuations

- **Carbon:** policy status changed, the science did not. EPA's 2023 estimate remains the best-documented one ($190/t for 2020 emissions and ~$230/t for 2030 at 2%) [EMP] ([EPA SC-GHG 2023](https://www.energy.gov/sites/default/files/2024-02/114.%20EPA%2C%20Final%20Report%20on%20the%20Social%20Cost%20of%20GHGs.pdf)). Federal use was withdrawn in 2025, and OMB says agencies "should not monetize" [PROG] ([OMB M-25-27](https://www.whitehouse.gov/wp-content/uploads/2025/02/M-25-27-Guidance-Implementing-Section-6-of-Executive-Order-14154-Entitled-Unleashing-American-Energy.pdf)). A mature large yard tree at $190–230/t is worth $20–70/yr in carbon; young trees are worth almost nothing [CALC].
- **Bird–window collisions:** residences cause ~44% of US building-collision deaths but average only ~2.1 birds per house per year [EMP] ([Loss et al. 2014](https://media.audubon.org/documents/loss_et_al_bird-building_collisons_condor_2014.pdf)). Treating 2–4 high-risk windows avoids a median ~5 birds over the treatment's life at ~$44 per bird avoided (P10–P90 $16–116) [SIM]. That is a cost-effectiveness metric, not a dollar value.
- **Artificial light at night (ALAN):** caterpillar abundance fell 33–52% under street lights [EMP] ([Boyes et al. 2021](https://pmc.ncbi.nlm.nih.gov/articles/PMC8386932/)). Dark-sky willingness to pay exists only for destination parks, with ~4× model sensitivity, and transferring it to suburban yards would be invalid [EMP] ([Eiswerth et al. 2026](https://raw.githack.com/yangguanyi/Published/main/2026_AJAE_Eiswerth_Mullen_Yang.pdf)).
- **Pollination:** crop pollination is delivered by a few common bees, so "conserving the biological diversity of bees therefore requires more than just ecosystem-service-based arguments" [EMP] ([Kleijn et al. 2015](https://experts.umn.edu/en/publications/delivery-of-crop-pollination-services-is-an-insufficient-argument/)). Valuing native yards by hive rental would overstate value and misstate why they matter.

### Multi-objective funding without universal monetisation

Run **separate accounts** [PROP]:
- a monetary account (private savings, real avoided municipal cost, carbon at a stated range);
- physical accounts (habitat m² × condition, connectivity contribution, birds avoided, dark fixture-hours, gallons retained).

Each sponsor funds its own objective k by solving `max Σ x_ij q^(k)_ij s.t. Σ x_ij s_ij ≤ B_k`, subject to minimum-standard constraints such as no invasive plantings, rain gardens that drain within 24 hours, and no net radiant harm. The Lagrange multiplier λ_k is reported as the sponsor's **shadow price per unit**, not imposed as society's value. Multi-criteria weights must be published and shown beside, never merged into, monetary net present value. Co-funded actions carry explicit attribution shares, so two sponsors never claim one outcome.

### Double-counting rules, nonlinearity, seasonality and disservices

The double-counting rules are [PROP]:
- use hedonic value or the component sum, never both;
- count each kWh once, as either bill saving or utility avoided cost, with only the retail–marginal wedge as an additional external piece;
- never let tree interception and rain-garden infiltration claim the same roof gallons;
- one physical unit supports one claim, enforced by a registry;
- the payment itself is never a benefit.

Nonlinearity, seasonality and disservices must be screened:
- One native yard in a lawn matrix is not 1/20 of a corridor.
- North-side trees raised summer bills by $7.48 [EMP] ([PNW 126](https://fs.usda.gov/pnw/sciencef/scifi126.pdf)).
- Rain gardens must drain within 24 hours to avoid mosquito breeding [PROG] ([Rutgers Rain Garden Manual](https://ocean.njaes.rutgers.edu/wp-content/uploads/2024/09/rain-garden-manual-NJ.pdf)).
- Reflective pavement raised midday mean radiant temperature by about 4 °C [EMP] ([Middel et al. 2020](https://dx.doi.org/10.1088/1748-9326/ab87d4)).
- Building-collision records are about 60% from fall migration [EMP] ([Loss et al. 2014](https://media.audubon.org/documents/loss_et_al_bird-building_collisons_condor_2014.pdf)).

---

## 7. Split Class 2, and pay each class only for what it can certify

The three-class framework should be **retained but sharpened into four claim types plus a collective modifier**. Each type differs in what is bought, how evidence is judged and what a sponsor may say. Mixing them creates perverse incentives. Paying hosts per detection rewards baiting and re-siting devices. Paying outcomes measured on the payee's own probe invites tampering. A Dutch scheme that paid per meadow-bird nest ignored chick survival while populations still declined [PROG] ([EU CAP Network](https://eu-cap-network.ec.europa.eu/sites/default/files/2023-06/gp_nl_cooperative_rbaps_web.pdf)).

| Class | What is bought | Additionality required? | Evidence | Payment basis | Sponsor claim allowed |
|---|---|---|---|---|---|
| **1 Monitoring service** | Working, well-sited, privacy-compliant sensing: uptime, quality-control pass rate, calibration currency, siting compliance, maintenance access | No (the data would not otherwise exist); environmental-improvement claim is **nil** | Signed heartbeats with monotonic counters, automated quality control, neighbour consistency, scene-hash vs install photo, relocation penalty | In-kind host value, recognition; any cash a flat, uptime-gated USD fee. **Never** on detections, species, rarity, lux or temperature | "Funded N quality-controlled data-months" |
| **2R Recognition of existing stewardship** | Education, retention, inventory | No (stated explicitly) | Tier T1–T3 photo evidence | Recognition, sign, small in-kind | "Recognised N existing habitats", not "created" |
| **2P Prospective verified action** | A pre-registered, independently verified new action plus persistence | **Yes** (prospective eligibility, baseline photo and historical orthophoto) | T1–T4 by domain (table below) | Cost-share tiers paid on completion, plus a persistence bonus at 12 months | "Funded N verified new actions in Plainsboro, 2027" |
| **3 Attributable outcome** | A change in a physical outcome against a counterfactual | Yes, by design | Pre-registered stepped-wedge, encouragement or BACI design; instruments the payee does not control | Programme- or cohort-level; payment on a conservative bound; delayed | Outcome with uncertainty, never "offset" |
| **C modifier (collective)** | Contiguous clusters, sub-catchment sets | As in the base class | Verified at group scale | Group contract (§10) | Attributed per cluster |

### Domain-appropriate evidence standards

Carbon-market thresholds should not be imported wholesale. The EI report's Class 3 rule ("90% CI half-width <100%," pay on the 10th percentile) borrows Verra VM0047's afforestation rule. That rule also applies a minimum 10% uncertainty deduction and matched control plots [PROG] ([Verra VM0047](https://verra.org/documents/vm0047-afforestation-reforestation-and-revegetation-v1-1)). A half-width-below-estimate floor is a reasonable minimum sanity check for any quantitative outcome claim. But the **domain decides the metric and the design**: lux or sky brightness for light, m³ for stormwater, standardised effort-corrected occupancy for birds. Evidence tiers run:
- **T0:** self-declaration;
- **T1:** in-app capture, device-signed, hashed, EXIF-checked;
- **T2:** T1 plus independent corroboration (orthophoto, sensor, neighbour data);
- **T3:** human remote review;
- **T4:** site visit or third-party inspection.

| Domain | Class 2P minimum | Automatable | Needs a human | Not establishable per property today |
|---|---|---|---|---|
| Native planting | Baseline photo plus 2020 (1 ft) or 2025 (6 in) leaf-off NJ orthophoto; in-app photos with scale; plant list or receipts; 12-month persistence photo | Duplicate and reuse checks; bed presence and area; date/location consistency | Species ID; "replaces lawn vs replaces natives" | Biodiversity outcome of one small planting |
| Light reduction | Day and night fixture inventory; shielding, colour temperature and timer evidence | With an on-site probe: night illuminance change against a pre-enrolment archive the host could not manipulate | Fixture photo review | Satellite verification of one home (VIIRS pixels are 742 m and "blue-blind"; one documented LED retrofit moved the satellite signal opposite to ground skyglow) [EMP] ([Chelan County study](https://arxiv.org/pdf/2107.02026)); insect or bird response per property |
| Bird-safe windows | Product meeting American Bird Conservancy Threat Factor ≤30 (≥50% collision reduction) or a 2"×2" pattern, with coverage photos [PROG] ([ABC](https://abcbirds.org/wp-content/uploads/2025/06/What-is-a-Threat-Factor-6-9-25.pdf)) | Product match, photo de-duplication | Coverage adequacy | Collision reduction at one home (rare events) |
| Stormwater | Dimensions, ponding/infiltration photo, downspout routing; design per Rutgers sizing | De-paving and footprint visible in orthophoto | Design adequacy, drainage area | Measured runoff without flow instrumentation. **Modelled** design-storm volume is acceptable as "Class 2 plus", not Class 3 |
| Monitoring (Class 1) | Signed telemetry, quality-control flags, calibration logs | Nearly all | Annual calibration visit (doubles as audit) | Accuracy from signatures alone |

Earlier instrumentation work in this project fixes what probes can attribute.
- **Per-property detection is plausible** when the intervention changes the sensor's own radiative environment, such as shade directly over it. A shade-sail point-air effect of about −0.7 K would sit at a 90% half-width of about ±0.14 K, inside a VM0047-style ceiling [CALC from that work].
- **Per-property detection is not plausible** for air cooling from a tree 10–30 m away (about −0.07 K at maturity), for single-home cool roofs, or for neighbourhood cooling. These need randomised programme-level designs of at least 10–20 sites.

Earlier instrumentation work also proposed a claim ladder:
- **L1** physical effect;
- **L2** causal attribution;
- **L3** programme-level outcome;
- **L4** net benefit;
- **L5** credit.

Passing one rung does not license the next. **Class 3 payments sit at L4–L5 only.**

The EI report's ALAN power estimate (99.9% at one pair) is an unverified simulation. Fixture-level lux reduction is an L1 fact, not a community-scale biological outcome, as the EI register itself says.

### Hosts and outcomes

Hosts should not hold privileged access to outcome rewards. The product report's proposal to give hosts "direct before/after on-site Class 3 physical attribution" puts the measuring device and the payment in the same hands. It also channels outcome money toward a mostly owner-occupied group of hosts. **Class 2 must remain equally open to renters and non-hosts.** Class 3 should pay cohorts, or report to funders only.

---

## 8. Simple, transparent mechanisms win on robustness; sophistication wins only with good evidence

The comparison below combines published evidence with this investigation's simulations, under identical budgets. All [SIM] entries are synthetic.

| Mechanism | Cost-effectiveness | Individual rationality / incentive compatibility | Robustness to strategy and non-additionality | Admin burden | Fairness | Verdict for Biophilia |
|---|---|---|---|---|---|---|
| Uniform posted payment | Adaptive joint optimisation exceeded it by 26–64% [SIM]; 9–30% of the efficient biodiversity gain in Oregon [SIM] ([Lewis et al. 2011](https://sites.science.oregonstate.edu/~lewisda/REE_Lewis_EtAl_11_OA.pdf)) | Take-it-or-leave-it, so truthful | Pays the most non-additional households (15% of spend [SIM]) | Lowest | High (equal) | Baseline; acceptable for recognition-scale amounts |
| Open cost-share (receipts) | Weakest under spatial objectives [SIM] | Invites cost inflation | Degrades least under non-additionality when benefit-screened [SIM] | Low | Skews to liquid owners [PROG] | Use **benefit-screened** reimbursement, paying vendors directly |
| Benefit-screened posted tiers / reimbursement | Best worst-case: 18.8–19.2% of the oracle in the worst regime, maximin-best in 20 of 24 cells [SIM] | Truthful if one offer per household | Robust to bid shading by construction | Low | High if tiers are published | **Pilot default** |
| Adaptive cost-effectiveness rounds (rank by eco value per estimated $, one published rate, 4 rounds) | Within 8–10% of joint optimisation on additive benefits [SIM] | Truthful (posted) | Needs no participation model | Low–medium | High | **Horizon 1–2 default** |
| Participation-aware targeting at a fixed price (EI approach) | −11% to −12% vs simple ecological targeting on additive benefits; +15% to +42% on strong or threshold [SIM] | Truthful | Needs probability estimates | Medium | Medium | Only with strong complementarity evidence |
| Adaptive joint optimisation (individual offers 0.25×–2.5×) | Best in all 7 structures [SIM] | Truthful only if no re-offers; ratchet risk | Model-error sensitive (loses when connectivity is wrongly assumed) | High | **Low** unless tiers are published | Research extension; restrict to published tiers |
| Reverse auction (pay-as-bid) | 7× (BushTender, counterfactual) [EMP]; 10–60% eroding in the lab [EMP]; beats all only if truthful with full entry [SIM] | Not incentive-compatible; 25% information rents in equilibrium [SIM] | Strategic regimes 13–22% of oracle [SIM]; Malawi bids uncorrelated with conservation cost [EMP] ([Jack & Jayachandran 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6431215)) | Medium–high | Opaque to residents | Defer; test with multi-round format in Horizon 2 |
| Dominant-strategy-truthful budget-feasible auctions (Singer; clock auctions) | 4.75-approximation for submodular value [THEORY] ([Balkanski et al.](https://ar5iv.labs.arxiv.org/html/2107.09239)) | Truthful in theory | Collapses under "lowball and withdraw" without deposits [SIM] | High | Medium | Not for volunteers without enforceable commitment |
| Agglomeration bonus (open enrolment) | Ranked 8th–11th [SIM]; Swiss field null [EMP] | Truthful | Pays adjacency wherever clusters form | Medium | Medium | **Reject as default**; test targeted variants |
| Group-contingent / assurance contract | Coordination fix (§10) | All-or-nothing | Fragile with heterogeneous values | Medium | High | Use for clusters |
| Milestone / persistence holdback | Raised maintenance from 56–69% to 98–100% [SIM]; effect on benefit per $ ranged −8% to +20% across models [SIM] | — | Targets moral hazard | Low | Medium | Use, framed as a **bonus on top**, escrowed |
| Outcome-contingent payment | Theory favours action+result blends [THEORY] | Risk shifted to the participant | Requires attribution designs | High | Low for risk-averse households | Horizon 3, cohort level |
| Quadratic funding | First-best only in the "standard model" [THEORY] | — | 50 free sybil identities captured +$416 of a $1,000 pool [SIM] | Medium | — | Not for money allocation; non-monetary priority signals only |

### Auctions under truthful vs strategic bidding

The difference is decisive.
- **Truthful bidding** made pay-as-bid reach 80–86% of the full-information oracle [SIM]. That is an artefact, because truthful bidding is not an equilibrium of pay-as-bid.
- **Approximate equilibrium bidding** dropped it to 13.5%, with information rents of 25% of spend and 64% of payments going to non-additional bidders [SIM].
- **Learning bidders** converged to markups of 0.73–0.87× median cost under every sealed-bid rule [SIM].
- **Bid rings** in 40% of blocks barely mattered [SIM].
- **Lowball and withdraw:** half of residents bidding 10% of cost and walking away if underpaid cut the Singer mechanism from 26.9% to 15.4%. One re-auction recovered 22.2% [SIM].

The field literature's auction advantage assumes bidder ordering does not change across schemes, and it does not address non-additional bidders. Once 10–60% of residents would act anyway, rankings cross at an NA share of about 0.3–0.4. Above that, benefit-screened posted prices lead [SIM].

### Individualised pricing vs fairness

The adaptive joint optimiser's edge partly comes from individualised offers between 0.25× and 2.5× of estimated cost. In a small neighbourhood this raises:
- perceived unfairness;
- privacy concerns, from inferring willingness to accept;
- the ratchet problem, where owners who learn that refusing brings a better offer will refuse.

The adaptive cost-effectiveness rule, which offers one published rate (125–150% of estimated cost), captured most of the value. Against it, joint optimisation added +5% to +8% (additive) and +15% to +26% (strong connectivity) across behavioural calibrations [SIM, §11]. Individualisation and joint selection are bundled in that gap. **A three-tier published menu was not simulated and is the first follow-up experiment** [OPEN].

The fairness rules are [PROP]:
- publish the tier menu;
- personalise only on transparent attributes (intervention type, ecological priority zone, resident-requested income-based equity top-ups);
- never personalise on inferred willingness to accept;
- one offer per household per round;
- equalise upward within a block after each wave;
- audit for disparities by tenure and neighbourhood.

Lawns to Legumes' shift from tiered zone payments to flat awards with priority-weighted lottery access is the operational precedent [PROG] ([BWSR Snapshots 2023](https://bwsr.state.mn.us/sites/default/files/2023-10/snapshots-story-2-november-2023-l2l_update.pdf)). Hiding part of the scoring rule, as BushTender hid its significance score, reduces rent-seeking [EMP] ([Stoneham et al. 2003](https://ageconsearch.umn.edu/record/118151/files/j.1467-8489.2003.t01-1-00224.x.pdf)). It trades against transparency, so Biophilia should publish the rule and keep only parcel-level ecological sensitivity (for example, rare-species proximity) private.

---

## 9. A joint ecological–financial formulation must price the bonus and separate payments from cost

The EI report's optimiser chose only *which K parcels to target*. It had:
- no subsidy amount, cost or dollar budget;
- exogenous, known participation probabilities;
- an agglomeration bonus entering only as an assumed +0.18 adoption lift whose cost was never charged.

Its "+150%" therefore compared strategies with unequal spending. The formulations below repair each gap [PROP/THEORY].

**Sets and data.**
- Parcels i ∈ N.
- Feasible interventions j ∈ J_i, after a deterministic gate (tenure, safety, setbacks, season).
- Published offer tiers l ∈ L with amounts S_ijl = m_l · ĉ_ij, where ĉ is the site-assessed cost estimate.
- Rounds t = 1..T.
- Sponsor objectives k with metrics f_k.

**Decision variables.**
- x^t_ijl ∈ {0,1}: offer i intervention j at tier l in round t, with Σ_{j,l,t} x^t_ijl ≤ 1 (one offer per household).
- o_i ∈ {0,1}: outreach effort.
- g_C ≥ 0: group bonus for a pre-declared cluster C.
- v_i ∈ {remote, site}: verification intensity.
- Implementation timing τ_i, within seasonal windows.

**Behaviour (preference uncertainty).**

```
W_ij  = c_ij (1 − φ_i) + η_i + ε_i                    willingness to accept: cost net of private-benefit share φ, hassle η, noise ε
a_ij  = 1[ S_ijl ≥ W_ij − γ n_i ]                     acceptance; n_i = committed neighbours, γ = peer effect (unknown; may be 0)
z_ij  = a_ij · κ_i · m_i                              maintained intervention: completion κ_i, persistence m_i (Bernoulli)
z^0   = spontaneous adoption without the programme    (the counterfactual; never paid)
```

**Ecology (outcome uncertainty, kept separate).**

```
ΔF_k(z) = f_k(z ∨ z^0; θ) − f_k(z^0; θ)               additional benefit under ecological parameters θ ~ posterior
```

Here f_k may be:
- additive: Σ A_i;
- weakly complementary: + λ Σ_edges √(A_i A_k);
- strongly connective: √(Σ_components (Σ A_i)²);
- threshold: A_i · 1[#neighbours ≥ k];
- species-specific source reachability;
- multi-objective.

**Money (sponsor payments ≠ social cost).**

```
P   = Σ_i Σ_j S_ijl x_ijl 1[completed] + Σ_C g_C 1[cluster C verified] + Σ_i V(v_i)      sponsor outlay
SRC = Σ_ij (c_ij + η_i) z_ij + admin + Σ_i V(v_i) − Σ_ij B^P_ij z_ij                     social resource cost
P − SRC = net transfer to participants (+ private benefit) — redistributive, not welfare
```

**Problem P1: budgeted ecological maximisation.**

```
max_π  E_{θ,ω}[ ΔF_k(z_π) ]
s.t.   P(π) ≤ B almost surely      (worst-case commitment per round, or rationing: reserve face value at acceptance, wait-list)
       Σ_i 1[v_i = site] ≤ V̄         (verification capacity)
       x feasible per gate; S_ijl ∈ published tiers  (fairness/transparency)
       Σ_{i ∈ G} x_i ≥ ρ_G · Σ_i x_i  for equity groups G (renters, environmental-justice blocks)
```

Individual rationality holds by construction, since owners accept only if the offer is at least their willingness to accept. Incentive compatibility holds for take-it-or-leave-it tiers with no re-offer.

**Problem P2: target cost-minimisation.** `min E[P] s.t. Pr(ΔF_k ≥ T_k) ≥ 1 − α`.

**Problem P3: welfare.**

```
max E[ Σ_ij (B^P_ij + B^E_ij − c_ij − η_ij) z_ij − admin − V − (μ − 1) P ]
```

This is used only where monetary values are defensible (§6). Transfers enter only through μ − 1.

**Problem P4: risk-adjusted.** `max E[ΔF] − λ · CVaR_α(−ΔF)`, or `max min_{θ∈Θ} E[ΔF | θ]` over an ambiguity set of benefit structures. This matters because a planner who assumed connectivity when benefits were additive **lost 8%** [SIM].

**Problem P5: multi-sponsor, non-monetised.**

```
max ΔF_habitat   s.t. ΔF_storm ≥ ε, separate budgets B_k, attribution shares σ_kij with Σ_k σ_kij ≤ 1
```

The dual variables are each sponsor's shadow price.

**Adaptive policy.** π is a sequential policy. After each round, acceptances and completions update a Bayesian posterior over population parameters (μ_φ, τ, γ). The next round re-optimises on the remaining budget.

### Complexity and guarantees

Under monotone submodular value, budget-feasible truthful mechanisms achieve constant factors (4.75, deterministic clock auction) [THEORY] ([Balkanski et al.](https://ar5iv.labs.arxiv.org/html/2107.09239)). Bayesian posted prices approach optimal as the number of selectable agents grows [THEORY] ([Balkanski & Hartline](https://ar5iv.arxiv.org/html/1506.04198)). Connectivity objectives are **supermodular**, and for those no budget-feasible guarantee was found [OPEN]. Choosing which agents get a discount under network complementarities is NP-hard even with full information [THEORY] ([Candogan et al.](https://www.arxiv.org/abs/1101.5617)).

The implementation used a sample-average-approximation greedy with lazily evaluated "cluster moves" to escape zero-gain traps. On the additive case it reached 99.0% of the exact HiGHS MILP optimum on average (minimum 97.0%) in about 0.12 s [SIM]. Runtimes were:
- posted, targeted and auction mechanisms: under 1 ms;
- one-shot joint optimisation: 0.11–0.38 s;
- adaptive joint optimisation: 0.26–0.89 s per instance.

Computation is not the constraint at 100 parcels. Information is.

### Budget safety comes from contract design, not optimisation

A chance-constrained "honour every acceptance" variant was allowed a 1% in-sample overrun probability. It showed **0.000 in-sample but 17–32% realised overruns**, up to $17.4k on a $40k budget, because sample-average chance constraints suffer the optimiser's curse and break under correlated acceptances [SIM]. Every mechanism that reserved face value at acceptance, paid on verified completion and wait-listed once funds were committed stayed within budget in every run. This is enforced by tests [SIM].

**Sponsor payments are not social cost.** In the additive case:
- adaptive joint optimisation paid about $37.5k;
- completed interventions cost about $28.9k to implement;
- participants were net-compensated by about $8.5k.

That surplus covers hassle and negative private valuations. It is a transfer, and only 13–22% of eligible households received any payment under any mechanism [SIM].

---

## 10. Coordinate clusters with assurance contracts and priority access, not adjacency bonuses

Spatial complementarity is real. Gibbs found surrounding landscape mattered more than individual yards [EMP], and the Pollinator Pathway movement uses an explicit rule that properties be no more than about half a mile apart [PROG] ([CT Examiner 2025](https://ctexaminer.com/2025/07/06/300-towns-in-11-states-join-pollinator-pathway-movement/)). The mechanisms that exploit it are weaker than their theory suggests:
- **Swiss network bonus:** CHF 1,000/ha/yr for meadows, triggered by one connection. No significant connectivity effect [EMP] ([Häusler & Zabel 2024](https://boris.unibe.ch/198648/1/H_usler_Zabel_2024_Sites_side_by_side__Can_an_agglomeration_bonus_with_an_adjacency_rule_connect_agri-environmental_sites.pdf)). The same paper reports that only about 10% of spatial-coordination studies are empirical.
- **Lab spatial auctions** found multi-round formats beat single rounds on benefits, coordination and markups. Joint bidding helped only without an individual bonus, and it lowered cost-effectiveness [EMP-lab] ([Banerjee et al. 2021](https://business.purdue.edu/research/working-papers-series/2021/1327.pdf)).
- **Framed field experiment with 120 Chinese farmers:** **overestimating** adjacency benefits was worse than underestimating them (−12.93 vs −2.27), partly because bids rose. The authors recommend conservative link parameters [EMP] ([Liu et al. 2026](https://eprints.gla.ac.uk/391559/1/391559.pdf)).
- **Agglomeration bonus vs alternatives:** never dominated by both a homogeneous payment and a connected-only "agglomeration payment," with the ranking depending on side payments between neighbours [SIM-lit] ([Wätzold & Drechsler 2014](https://ideas.repec.org/a/eee/resene/v37y2014icp85-101.html)).

In this investigation's simulations:
- An open-enrolment bonus ($1,000 per funded adjacent neighbour, tuned) ranked 8th–11th in every benefit structure [SIM].
- The calibration grid in the strategic experiment chose a bonus of zero in 14 of 24 calibrations [SIM].
- Spatial scoring in auctions helped only under strong complementarity: +1.56 points (strong) and +2.32 (threshold), and approximately 0 otherwise [SIM].

**Coordination failure, not the division rule, is the binding problem.** In convex corridor games where every parcel is needed, *not participating* was a Nash equilibrium under every payment rule in 99% of instances. Best-response dynamics from no participants reached 0% of efficient welfare [SIM]. Hence the design [PROP]:
1. **Group-contingent offers.** An all-or-nothing contract pays a pre-declared cluster only if at least m contiguous households complete. This is an agglomeration payment fused with an assurance contract.
2. **Sponsor-funded refund bonus** for cluster pledges. Dominant-assurance designs roughly doubled provision over plain assurance in simulation (0.44–0.53 vs 0.16–0.40 when values are 3× cost) [SIM]. In a lab benchmark, refund bonuses raised success from 43.5% to 60.5–67.0% [EMP-lab] ([Cason & Zubrickas](https://web.ics.purdue.edu/~cason/early_refund_crowdfunding.pdf)).
3. **Weighted access instead of zone prices.** Priority points or lottery weight go to corridor or cluster locations, following Lawns to Legumes.
4. **Delegated "demonstration neighbourhood" block grants** to an HOA, school or neighbourhood captain, budgeted for intermediary turnover and unspent funds. L2L lost $23,600 to partner staff turnover, and some grantees returned funds because resident participation was voluntary [PROG] ([LCCMR 2021 08p](https://www.lccmr.mn.gov/projects/2021/finals/2021_08p.pdf)).
5. **Conservative adjacency parameters**, following Liu et al.

**Shapley's limits** are economic, not computational:
- Exact Shapley computation took about 0.3 ms at n = 10 and 0.6 s at n = 20. Monte Carlo with 1,000 permutations reached 1–4% error at n ≤ 50 [SIM].
- **Rewarding redundant contributors:** with two parallel stepping stones and one bottleneck worth $900, Shapley pays (150, 150, 600). That allocation lies outside the core, (0, 0, 900) [SIM, exact counterexample].
- **Ignoring costs:** it prices out efficient costly parcels. With costs (100, 100, 600) and a value of $1,000, equal Shapley shares of $333 leave the $600 parcel out [SIM].
- **Identity splitting:** splitting a veto parcel raised its combined Shapley share by 50–78% [SIM].
- **Cost-adjusting does not help.** "Surplus Shapley" equals gross Shapley exactly, because cost is additive and Shapley is linear (tested) [CALC]. A cost floor needs cost-plus-Shapley, which reintroduces manipulable cost reports. Inflating reported cost by 25% raised payment by about 18–21% under cost-based rules [SIM].
- **The opposite domain:** Moulin–Shenker's positive result for Shapley cost-sharing applies to submodular *costs*, not to paying for supermodular benefits [THEORY] ([Moulin & Shenker 2001](https://ideas.repec.org/a/spr/joecth/v18y2001i3p511-533.html)).
- **Affordability:** raw leave-one-out payments always supported the efficient corridor but cost 1.35–5.5× its value [SIM].

The recommended collective-reward design therefore has four parts [PROP]:
- an assurance contract to coordinate;
- receipted out-of-pocket costs covered from the pool;
- any surplus split by Shapley shares of modelled value, as an explanatory fairness layer;
- one registration per verified address.

---

## 11. Model participation as a funnel, learn it from Biophilia's own rounds

The behavioural evidence rules out blanket claims in either direction about whether money helps.
- **Crowding-out is real but inconsistent.** A review of 16 biodiversity-incentive studies found 10 reporting crowding-out, only 3 significant, and concluded "evidence remains inconclusive" [EMP] ([Rode et al. 2015](https://core.ac.uk/download/42109109.pdf)). The Product R&D report's claim that Rode et al. "documented real motivation crowding out" overstates this.
- **Small payments are the danger zone.** Very small payments can do worse than none [EMP] ([Gneezy & Rustichini 2000](https://doi.org/10.1162/003355300554917)).
- **Framing matters.** Recognition-framed payments fared better [EMP] ([Rode et al.](https://core.ac.uk/download/42109109.pdf)).
- **Peer effects are local and decaying.** One extra nearby solar installation within 0.5 mile raised later installations by 0.44 per block group per quarter, falling to 0.12 at 1–4 miles [EMP] ([Graziano & Gillingham 2015](https://resources.environment.yale.edu/gillingham/GrazianoGillingham_15_SpatialPatternsPVSystems.pdf)).
- **Messengers matter.** Community ambassadors who had installed solar themselves recruited **62.8% more** installers [EMP] ([Kraft-Todd et al. 2018](https://www.nature.com/articles/s41586-018-0647-4)).
- **Hassle dominates.** In a Baltimore choice experiment, paying upfront and waiting for a rebate, plus paperwork and inspection, cut a 75% rain-garden cost share ($9.38/sq ft) to the equivalent of **$1.85/sq ft** [EMP] ([UMD on Johnston et al. 2022](https://agnr.umd.edu/news/adding-costs-enroll-stormwater-management-incentive-programs)). Free weatherization worth ~$5,000 drew about 1% uptake passively and about 6% with intensive encouragement [EMP] ([Fowlie et al. 2018](https://doi.org/10.1093/qje/qjy005)).
- **Many willing participants need no cash.** In Cincinnati's Shepherd Creek auction, "nearly half of the received bids were for $0" [EMP] ([Odom Green et al. 2012](https://core.ac.uk/download/20047277.pdf)).
- **Feedback effects persist partially.** Home energy reports decayed 10–20% per year after stopping [EMP] ([Allcott & Rogers](https://www.nber.org/papers/18492)).
- **Durable assets fail at completion and early care.** Sacramento: 84.9% planted, 70.9% survived [EMP].

Biophilia should model participation as a **funnel with separate stages**, keeping preference uncertainty apart from ecological uncertainty [PROP]:

```
logit P(sign-up_i) = α_action + α_block[i] + β·reward + γ·1[0 < reward < τ] + δ·Σ_k decay(d_ik, t_ik)·adopt_k + λ·messenger + x_i'θ
E[benefit_i] = P(sign-up)·P(complete | sign-up)·P(persist | complete)·E[ΔF | intervention, site]
```

Estimation should use hierarchical partial pooling across blocks and actions. Identification should come from **randomising reward tiers by block or mailing wave**, including a $0 recognition-only arm. Messenger type should also be randomised, and peer effects estimated only from randomised seeding. Allocation should then adapt by batch exploration sampling over the published tier menu [THEORY] ([Kasy & Sautmann 2021](https://doi.org/10.3982/ECTA17527)), with minimum arm shares. Nudge effect sizes from academic papers should be shrunk roughly 3–6×: nudge-unit trials averaged 1.4 percentage points against 8.7 in published papers [EMP] ([DellaVigna & Linos 2022](https://doi.org/10.3982/ECTA18709)).

The literature-anchored priors are in `participation_priors.py` [ASSUMP with sources]. For example, sign-up means are 8–17% by action type with 90% intervals spanning ~1–36%. A small-payment penalty has probability 0.25. The peer effect is +0.10 log-odds per adopter within 500 m, with a 6–18-month half-life.

### Reconciling the two behavioural calibrations

The joint-optimisation model assumes ~3.9% unpaid uptake and **26% uptake at a full-cost offer** (44% at 1.5×) for $1,500–2,200 interventions. Its never-taker share is 30% and median hassle $350 [ASSUMP]. The participation priors and the strategic and verification models instead assume sign-up of 8–17% for cheap actions at small rewards and **10–60% non-additional actors**.

These describe different offers: a full-cost targeted offer versus a small reward. They are not contradictory. But the 26% full-cost uptake is optimistic relative to field anchors:
- Los Angeles turf rebates reached 1.53% of single-family households by 2015 [EMP] ([UCLA Luskin 2019](https://innovation.luskin.ucla.edu/wp-content/uploads/2019/03/Turf_Replacement_Program_Impacts_on_Households_and_Ratepayers.pdf)).
- RainWise had low participation even at 100% rebates [EMP] ([Frontiers 2023](https://www.frontiersin.org/articles/10.3389/frsc.2023.1277066)).

The probable effect of over-optimism is to **inflate absolute benefits for every mechanism and to favour mechanisms that depend on a good participation model**.

To check, this investigation re-ran the core comparison under two re-calibrated populations [SIM, `sens_behavior_priors.py`, 30 seeds, $40k]. The simple mechanisms were re-tuned *ex post on the test seeds*, which favours them. The joint optimisers kept their frozen hyper-parameters with calibrated beliefs, which favours them.

| Population | Unpaid uptake / full-cost uptake | Benefit structure | Adaptive joint | Adaptive cost-effectiveness* | Uniform* | Auction* | Adaptive joint − cost-effectiveness [95% CI] | One-shot joint − cost-effectiveness [95% CI] | Non-additional pay share (uniform / cost-eff. / joint) |
|---|---|---|---|---|---|---|---|---|---|
| Base | 3.9% / 26% | additive | 17.63 | 16.36 | 14.06 | 14.61 | +1.26 [+0.44, +2.08] | +0.45 [−0.46, +1.38] | 0.14 / 0.09 / 0.09 |
| Base | | strong | 15.00 | 11.91 | 9.56 | 8.35 | +3.09 [+1.61, +4.76] | +0.99 [−0.06, +2.22] | 0.14 / 0.08 / 0.07 |
| More would-act-anyway | 9.8% / 40.7% | additive | 18.59 | 17.18 | 12.57 | 14.25 | +1.41 [+0.43, +2.35] | +0.13 [−0.81, +1.04] | 0.26 / 0.22 / 0.15 |
| | | strong | 15.74 | 12.87 | 8.82 | 7.26 | +2.87 [+1.46, +4.38] | +0.95 [−0.15, +2.13] | 0.26 / 0.21 / 0.14 |
| Weak response to money | 2.1% / 15.0% | additive | 13.33 | 12.69 | 11.11 | 9.99 | +0.64 [−0.07, +1.40] | +0.51 [−0.05, +1.13] | 0.10 / 0.08 / 0.07 |
| | | strong | 10.24 | 8.91 | 7.33 | 5.01 | +1.34 [+0.45, +2.27] | +0.21 [−0.60, +1.05] | 0.10 / 0.05 / 0.05 |

\* Tuned ex post. Units: additional benefit, % of landscape maximum.

The ranking survived both directions. Adaptive joint optimisation stayed ahead under strong connectivity (+15% to +26% relative). Under additive benefits its edge shrank to +5% with a confidence interval spanning zero when response to money is weak. Static joint optimisation was never significantly better than the adaptive cost-effectiveness rule. With more would-act-anyway households, **uniform payments sent 26% of spend to non-additional households versus 15% for the joint optimiser**. Absolute benefits fell 25–30% for every mechanism under weak response.

The conclusion is unchanged: adaptivity and benefit screening are robust; individual pricing is not essential. Two findings also show that a tiny pilot cannot calibrate the model:
- a 15-household randomised pilot recovered population parameters poorly, with the posterior correlating only 0.26 with the truth [SIM];
- learning should therefore come from the programme's own sequential rounds.

---

## 12. Screen additionality prospectively, and reward existing stewardship honestly

Additionality is **essential** whenever someone claims a payment caused an environmental change:
- outcome credits;
- impact statements of the form "sponsor X produced N plantings";
- anything resembling an offset.

It is **not required** when the stated purpose is buying a service (Class 1) or recognising existing stewardship (2R), provided the claim is worded accurately. The National Wildlife Federation's Certified Wildlife Habitat programme shows how far recognition alone scales. It reported "over 332,000" certified habitats in 2025 from a $25 fee and an online application with no described inspection [PROG] ([NWF 2025](https://impact.nwf.org/2025/our-reach/)).

| Additionality type | Feasible test for a $20–100 reward | Note |
|---|---|---|
| Financial | Rarely meaningful below action cost | Relevant only for larger cost-shares (stormwater, window retrofits) |
| Behavioural | Prospective pre-registration with baseline photo plus 2020/2025 orthophoto; route "already done" to 2R; stated-intention questions (weak); programme-level randomised waitlist or encouragement | "Planned anyway" actors are screened only by price and contract design |
| Environmental | Does the action replace lawn or existing natives? Is the light already shielded? | Requires baseline evidence |
| Regulatory | Checklist of ordinances and HOA rules | NJ specifics not researched [OPEN] |

**Baselines must come from information the participant cannot control.** That means historical orthophotos, pre-enrolment probe archives and not-yet-treated controls. Baselines must never use levels, which select already-dark or already-shaded lots, as California's offsets showed [EMP] ([Badgley et al. 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9299598)). Theory offers a screening fix: menus of two-part contracts that induce owners to reveal their type cut simulated US government spending by $5.3 billion versus a uniform subsidy, at about $110 million in extra opportunity cost [THEORY/SIM] ([Mason & Plantinga 2013](https://ideas.repec.org/a/eee/jeeman/v66y2013i1p1-14.html)).

Self-selection hurts most when enrolment costs are uncorrelated with, or positively correlated with, conservation cost. In Uganda, about one-third of control landholders showed no net deforestation anyway [EMP] ([Jack & Jayachandran 2019](https://pmc.ncbi.nlm.nih.gov/articles/PMC6431215)). In this investigation's models:
- The share of "already done" actions was the most influential parameter. It moved benefit per $1,000 about tenfold, from 824 to 79, across shares of 0–60% [SIM].
- At a $5 reward, about 99% of paid claims were non-additional; a $5 reward is recognition, not procurement [SIM].
- **Prospective pre-registration raised benefit per $1,000 from 371.8 to 454.0 (+22%) on the same 200 parameter draws**, even with 15–50% leakage through the screen and doubled verification cost [SIM].
- Some screened-out agents switched to fraud: the fraud share rose from 4.3% to 7.0% [SIM].

**Persistence and reversal** call for three tools, in order of preference:
1. **Holdback or milestone payments**, where nothing needs recovering.
2. **A programme buffer** sized for random reversal only, because buffers do not cover baseline error.
3. **Clawback** as a last resort. Households and minors are effectively judgment-proof for $20 [THEORY] ([Polinsky & Shavell](https://www.nber.org/papers/w11780.pdf)).

Two models disagree on holdbacks' net value, and both are synthetic:
- In the strategic experiment, a 30% holdback raised maintenance among paid additional participants from 56–69% to 98–100%. Benefit per $1,000 improved 7–20% even after a $45.84 follow-up visit [SIM].
- In the verification model, on paired draws, an *uncompensated* 50% holdback lowered benefit per $1,000 by about 8% (342.8 vs 371.8). A holdback compensated by a higher headline reward lowered it by about 2% (364.2), while raising persistence by assumption [SIM].

The difference is structural. Holdbacks discourage marginal genuine participants, while zero-cost non-additional claimants still claim. **Holdbacks should therefore be a persistence bonus on top of a base payment, escrowed at award.** In the multi-year funding model, unescrowed 30% holdbacks left unpaid maintenance obligations in 76–97% of draws [SIM].

Living assets need tranches tied to establishment: Sacramento lost 29.1% of trees within five years and 15.1% were never planted [EMP] ([Roman 2014](https://www.fs.usda.gov/nrs/pubs/jrnl/2014/nrs_2014_roman_001.pdf)). Durable conversions can be front-loaded. Repeated behaviours such as lights-off need ongoing feedback or norms, because continuous-abstention payments show weak permanence.

**Double counting is concrete.** One yard can simultaneously be an L2L grantee, an NWF habitat, a Monarch Waystation, a Homegrown National Park entry and a Garden for Birds participant. The June 2026 Homegrown National Park–Cornell link deliberately creates one entry counted in two programmes [PROG] ([HNP release](https://homegrownnationalpark.org/?p=17975)). Biophilia's registry should key each record on parcel × intervention × period × claimant, with a sponsor-ownership field. External certifications should be referenced, never re-claimed.

---

## 13. Verification should cost under a fifth of the reward, and identity beats audits

Deterrence theory sets the frame. A zero-moral-cost agent cheats if the gain exceeds the expected penalty. Errors in review dilute deterrence: the threshold becomes g > (1 − ε_A − ε_C)·p·f, where ε_A and ε_C are mistaken acquittals and mistaken convictions [THEORY] ([Polinsky & Shavell](https://www.nber.org/papers/w11780.pdf)). For Biophilia's rewards [CALC]:
- With **no ban or bond**, no feasible audit rate deters fraud on a $20 claim.
- With an automated screen catching about 40% of fraud and a ban worth about $60 in lost future rewards, **the screen alone suffices**.
- A $100 one-off reward needs 50–67% audit rates, or splitting into milestones.

Acceptance sampling gives sponsors cheap batch-level assurance. Auditing **59 random claims and finding none fraudulent bounds the batch fraud rate below 5% at 95% confidence**, for about $300 at $5 per remote review [CALC]. EU farm-payment agencies apply the same proportionality: no follow-up below €50, a 5% sample for medium impact, and full follow-up above €250 per beneficiary [PROG] ([ECA SR 04/2020](https://op.europa.eu/webpub/eca/special-reports/new-tech-in-agri-monitoring-4-2020/en/index.html)).

The verification model compared 24 regimes over 400 uncertain parameter draws, all synthetic [SIM]:

| Regime ($20 claims) | Benefit per $1,000 (mean / P5) | Fraud share | Genuine claims wrongly rejected per 1,000 | Verification share of cost |
|---|---|---|---|---|
| Automated screening only | 355.6 / 71.6 | 3.4% (P95 14.9%) | 60 | 6.7% |
| **Automated screen + human review of flags + appeal** | 355.8 / 75.8 | 4.3% | **3.0** | 8.0% ($1.71/claim) |
| Targeted remote audits, q = 5% | 357.4 | 2.8% | — | — |
| Random 5% site visits | 306.7 | — | — | 18.5% |
| Full remote verification | 278.0 | 0.3% | 40 | 24% |
| Full site verification | 25.7 | 0.0% | — | 73.5% ($58/claim) |

The model's other results:
- The best regime beat automated-only by a median of about 2%.
- Automated screening with human escalation was within 5% of the best regime in 82% of draws, and cut wrongful rejections twentyfold.
- **Organised rings** (5% of the population, 5 identities each) pushed fraud to 16–21%, where targeted audits won. An $8 identity cost cut ring fraud to 6.6–8.0%.
- **Adaptive adversaries** erased targeting's edge, so a random audit floor should be kept.
- **DePIN-style spoof farms** without hardware identity reached 34.7% fraud. **With secure-element device identity issued by Biophilia, fraud fell to about 0%.**
- **Class 1 at $5/month** with strong automated quality control and a $100 deposit or future value needed no audits. Site audits above 10% made participation collapse in some draws.

The model has stated biases. Automated-only's false rejections "save" money with no modelled trust cost, so its parity overstates it. **Use automated screening plus escalation and appeal, not automated screening alone.**

The fraud catalogue for pilot scale ranks threats by realistic likelihood:
- Non-additional claims are very likely. They are not fraud if the rules allow them; the defence is the 2R/2P split and pre-registration.
- Reused or old photos are likely; competitive citizen-science events have seen sockpuppets, colluding new accounts and old photos [EMP-anecdotal] ([iNaturalist forum 2025](https://forum.inaturalist.org/t/large-numbers-of-falsified-observations-for-this-years-city-nature-challenge/64547)). The defence is in-app capture only, perceptual hashing, EXIF checks and reverse search on flags.
- Duplicate and Sybil claims: one claim per parcel per type, payout to a verified household address, and velocity limits.
- Reversal after payment: persistence holdback, evidence expiry, and the probe archive for lights.
- Baseline manipulation: historical or unannounced baselines.
- Concealed downtime: signed heartbeats with monotonic counters; backfilled data is not counted as uptime.
- Fabricated wildlife: weight device-captured records; no cash per sighting.
- Collusion among community reviewers: random independent assignment, seeded gold-standard items, a staff spot-check of 5–10%, and reviewer pay not tied to approvals.
- Sponsor greenwashing: claim-wording rules per class.

Cryptographic provenance proves who signed what, not what is true. Content-provenance manifests "must be read as statements," and for time and location "there is no separate proof, only the Signer's good word" [PROG] ([C2PA guidance](https://spec.c2pa.org/specifications/specifications/1.4/guidance/Guidance.html)). The FWP's ATECC608B secure element, about $1.20 landed according to the earlier hardware investigation, gives firmware-independent identity. That is tamper evidence after capture, not proof of honest placement. **Do not buy** anti-GPS-spoofing hardware, tamper-proof enclosures beyond basic seals, or AI-video forensics for speculative attacks.

---

## 14. Who pays: municipal stormwater, school sustainability grants and in-kind sponsors

No sponsor, partner or funder has committed to Biophilia. Everything below is a verified programme characteristic, a dated opportunity or an unverified lead. **None is a promise of eligibility.**

| Source (verified date) | Why it would fund | Benefits aligned | Direct savings? | Regulatory? | Mechanism and timing | Student accessibility |
|---|---|---|---|---|---|---|
| **Tier A MS4 municipalities** (Plainsboro, West Windsor; permittee status very likely, unverified) | Public-education categories; Watershed Improvement Plan Phase 2 due 1/1/2027, final 12/1/2027 [PROG] ([NJ Future](https://gitoolkit.njfuture.org/wp-content/uploads/2026/01/NJF_MS4PermitPrimerFinal.pdf)) | Stormwater sites, resident education, green-infrastructure candidates | Possibly (avoided green-infrastructure spending only if binding) | **Yes** | Endorsement or in-kind now; contracted administration later | Medium; confirm with the stormwater coordinator whether partner activity counts |
| **Plainsboro Environmental Advisory Committee; Shade Tree Advisory Committee** [PROG] ([Plainsboro EAC](https://plainsboronj.com/304/Environmental-Advisory-Committee)) | Advisory remit over open space and water | All | No | Indirect | Presentations, endorsement | High |
| **Plainsboro Preserve** (township runs it Nov–Mar; NJ Audubon seasonal; "trial year"; past bluebird-box adoptions; article year unverified) [PROG] ([Community News](https://communitynews.org/?p=316899)) | Programming, monitoring | Nest boxes, monitoring | No | No | In-kind venue and partner | High |
| **Sustainable Jersey for Schools, PSEG cycle** ($2,000 green-team and $10,000 project grants; Stage 1 due **8 March 2027**; webinar 17 Dec 2026) [PROG] ([SJ Schools](https://www.sustainablejerseyschools.com/grants/pseg-cycle)) | School sustainability projects | Habitat, education | No | No | Grant to a registered public school green team | High via a teacher; **spring money, not January** |
| **Captain Planet ecoSolution** ($500–2,500; youth-led; no landscaping/"beautification"; deadlines unlisted) [PROG] ([CPF](https://captainplanetfoundation.org/?p=25)) | Youth environmental projects | Habitat (if framed as solution, not landscaping) | No | No | Educator applies | Medium |
| **NFWF Five Star & Urban Waters** ($30k–150k; 5+ partners; 2026 proposals closed 4 June 2026) [PROG] ([NFWF](https://www.nfwf.org/programs/five-star-program/five-star-grant-program-2026-request-proposals)) | Restoration with partners | Stormwater, habitat | No | No | Annual; nonprofit or government lead | Horizon 2–3 via partner |
| **NJ DEP Urban & Community Forestry** (municipal; Leafing Out "not being accepted at this time") [PROG] ([NJ DEP](https://nj.gov/dep/parksandforests/forest/urbanandcommunity/grants.html)) | Community forestry | Trees | No | No | Through the township or shade tree committee | Low directly |
| **Rutgers Water Resources rain-garden rebate** ($3/sq ft up to $450; four Somerset towns; NJ Water Supply Authority co-funded) [PROG] ([Rutgers](https://water.rutgers.edu/Projects/RGRebate/RGRebate.html)) | Downstream water-supply beneficiary pays upstream | Stormwater | Yes, for the water supplier | No | Template; ask about a Middlesex pilot | Medium |
| **Xerces Mid-Atlantic habitat kits** (private homes **ineligible**; next window expected early Jan 2027; Pinelands Nursery, Columbus NJ, as partner) [PROG] ([Xerces](https://www.xerces.org/pollinator-conservation/habitat-kits/mid-atlantic)) | Pollinator habitat on shared spaces | Habitat | No | No | Kit application by a school or community garden | Medium (school or Preserve site only) |
| **Watershed Institute NJ Salt Watch** (free chloride strips; no training) [PROG] ([Watershed Institute](https://thewatershed.org/volunteer/)) | Winter road-salt data | Water quality | No | MS4-relevant | Data partnership | High; **winter-native** |
| **Princeton Area Community Foundation** (501(c)(3) applicants; no environment priority; 2026 due 17 June) [PROG] ([PACF](https://pacf.org/wp-content/uploads/2026-CIG-Guidelines.pdf)) | Community priorities | — | — | — | Poor fit | Low |
| **Local nurseries, hardware stores, businesses** (no terms verified) | Customer acquisition, incremental native-plant sales; nursery discounts work as marketing (Portland BHCP precedent) | Habitat, nest boxes | Yes, for the sponsor (sales) | No | **Sponsor-issued vouchers fulfilled directly** | High, **the realistic January source** |
| **Earth Prize** ($10,000 per regional winner, contingent; Blueprint due 31 January per prior audit, unverified) | Competition | All | — | — | Contingent; never present as committed | — |

The classification matters. Socially valuable benefits (connectivity, bird-strike reduction, light reduction) have **no identified payer** beyond advocacy. Stormwater has a **regulatory payer**. Habitat and education have **programme support** through school grants and in-kind partners. **No demonstrated market demand** exists for any residential environmental credit at this scale. No NJ buyer of residential biodiversity or bird-safety outcomes was found.

### Residential conservation partnerships

These partnerships offer recruitment and legitimacy rather than cash.
- **Cornell Lab's Garden for Birds and Homegrown National Park** linked on 1 June 2026. Adding a habitat to the HNP map enrols the participant in Garden for Birds; more than 50,000 individuals were on the map. No eBird or NestWatch integration was mentioned [PROG] ([HNP release](https://homegrownnationalpark.org/?p=17975)).
- **HNP's 2025 revenue of $1.03 million** came mostly from individual donors; merchandise was about 2% [PROG] ([HNP 2025 Annual Report](https://hnp-event-materials.s3.us-east-1.amazonaws.com/2025+Annual+Report.pdf)). Its self-reported 168,000 acres from 47,000 individuals (about 3.6 acres each) shows why self-reported area metrics are not comparable to measured planted area [CALC].
- **Jersey-Friendly Yards** went statewide on 6 January 2025 with a 40-item checklist (30 required) plus photos [PROG] ([Barnegat Bay Partnership](https://barnegatbaypartnership.org/jersey-friendly-yards/jersey-friendly-yards-resident-certification-program-goes-statewide-2/)).
- **A utility can buy down participation fees.** Clackamas Water Environment Services paid for free Backyard Habitat Certification enrolment through June 2026 [PROG] ([Clackamas County](https://www.clackamas.us/news/2026-06-09/free-enrollment-in-backyard-habitat-certification-program)).
- **A university can pay for monitoring access to verified sites.** A proposed (unconfirmed) University of Minnesota study would recruit 150 established L2L patches, survey bees and butterflies, and pay participants stipends with individualised reports [PROG] ([LCCMR Proposal 2027-198](https://www.lccmr.mn.gov/proposals/2027/originals/Proposal_2027-198.pdf)).

**Biophilia's clearest partnership niche** is the layer none of these programmes provides: **verified persistence and monitoring**. It should feed verified sites into HNP or Garden for Birds rather than compete with them. The realistic institutional revenue role is a contracted administrator or verifier for a public or utility sponsor, as Metro Blooms is for L2L and the Chesapeake Bay Trust is for Maryland county rebates [PROG] ([CBT](https://cbtrust.org/empowering-people-to-restore-nature-rebates-for-residents/)).

### Beneficiary and collective funding

Voluntary keep-it-all contributions essentially never funded a $2,000 shared good in simulation, even when summed values were 3× cost (≤0.03) [SIM]. The simulated results for other designs:
- Plain assurance contracts reached 0.16–0.40.
- Refund-bonus (dominant assurance) contracts reached 0.44–0.53, at a mean sponsor cost of $179–334, paid only on failure.
- 1:1 matched assurance reached 0.69–0.87.
- Provision fell with group size: 0.15, 0.09 and 0.05 for n = 10, 20 and 40.

Quadratic funding was highly sybil-sensitive unless identities carried real cost or per-project caps applied [SIM].

Charging individual neighbours for spillovers is neither feasible nor appropriate. The only legal "beneficiary charge" vehicle is a municipal stormwater utility, with mandatory fee credits under N.J.S.A. 40A:26B-8 [PROG] ([Justia](https://law.justia.com/codes/new-jersey/title-40a/section-40a-26b-8/)). As of 2023 no NJ locality had implemented one [PROG] ([Pew 2023](https://www.pewtrusts.org/en/research-and-analysis/articles/2023/06/30/to-reduce-flood-risk-new-jersey-invests-in-local-stormwater-utilities)); Maplewood (2024) and Raritan Township (2025) have since. None was found near Plainsboro.

Realistic collective designs, in order of feasibility [PROP]:
1. a **participation-threshold sponsor match** ("$X if 15 verified nest boxes are installed"), which needs no refund handling;
2. HOAs or apartment complexes as aggregators (unverified);
3. employer matching through the fiscal sponsor;
4. later, refund-bonus cluster pledges with flexible amounts.

The progression is from a sponsor-backed micro-pool, to school and municipal programme money, to a contracted verification role for MS4 or utility payers, to multi-partner restoration bids.

---

## 15. Decentralise evidence integrity, not money or truth

A smart contract can enforce only rules over inputs it receives, such as "release X to Y when k of n authorised verifiers sign attestation Z before T." Whether a shrub survived, decals were applied or lights stayed off are off-chain facts that reach the contract through a human or device oracle. The W3C Verifiable Credentials 2.0 Recommendation (May 2025) states this directly: verifiability establishes authorship and tamper-evidence, not truth [PROG] ([W3C VC 2.0](https://www.w3.org/TR/vc-data-model-2.0/)).

| Criterion | A: Centralised registry | B: Federated / verifiable (signed observations, VCs or off-chain EAS, append-only Merkle log, optional anchor) | C: Hybrid (selected on-chain attestations, transparent pool, L2 settlement) | D: Extensive (DAO, on-chain credits, trading) |
|---|---|---|---|---|
| Scientific integrity | Methodology-bound | Plus tamper evidence after capture | Same as B | Worse: token incentives reward gaming; fungibility erases heterogeneity |
| Transparency | Only as published; operator can edit silently | Strong: anyone can audit history | Strong for fund flows | High for transactions, low for substance |
| Trust | Operator | Key custody, log witnesses; misbehaviour detectable | Plus chain, contract, stablecoin issuer | Plus governance capture |
| Chain fees (pilot) [SIM, `architecture_costs.py`] | $0 | ~$2–4/yr (daily root on Base) | ~$5–20/yr | $31.5k–210k/yr |
| Fixed engineering and legal overhead [ASSUMP at $25/h] | ~$1.6k/yr | ~$3.2k/yr | ~$6.7k/yr | ~$25k/yr |
| Overhead ÷ $500 pool | 3.3× | 6.4× | 13.5× | 471× |
| UX, minors, privacy | Best | Same as A for participants | Wallets unsuitable for minors; public-chain leakage risk | Worst |
| Legal | Simplest | Same as A | Custody and transmission questions | Securities, commodities, claims |
| Settlement | Reversible, disputable | Same | Final, irreversible | Plus market risk |

Chain fees are trivial on L2s: the cross-L2 median user fee was 0.19¢ in October 2026 [PROG] ([growthepie](https://www.growthepie.com/llms-full.txt)). **Engineering and legal overhead dominate, and they exceed the reward pool itself.**

**Components that genuinely benefit from decentralisation:**
1. **Independently hosted devices** with hardware-bound identity.
2. **Tamper-evident evidence logs.** Rekor-style transparency logs give append-only inclusion proofs without a blockchain [PROG] ([Sigstore Rekor](https://docs.sigstore.dev/logging/overview/)).
3. **Independent verifier attestations under the verifiers' own keys**, so verification is not Biophilia vouching for itself.
4. **Portability** of participants' credentials if Biophilia disappears.
5. **Published deterministic reward computations**, with daily roots of cumulative entitlements (the WeatherXM pattern, minus the token).
6. **Multi-funder escrow**, but only once several independent sponsors want programmatic release rules.

**Components that do not benefit:**
- ecological truth;
- raw data storage;
- model inference;
- payouts to minors;
- dispute adjudication;
- pilot governance, where a written charter with named adults is more legitimate than a DAO.

The recommended path is **"A operationally, B for evidence integrity, C as an optional Horizon 2–3 module for multi-funder pools."** Escrow should release to the fiscal sponsor's account, never to individuals.

---

## 16. Records are evidence, not money; transferable credits need five conditions Biophilia lacks

For the pilot and Horizon 2, issue **non-transferable, non-fungible contribution records** as Verifiable Credentials or off-chain attestations. Each record carries:
- class (1, 2R, 2P, 3, C);
- intervention type;
- coarsened location;
- start date and committed duration;
- evidence tier;
- modelled vs measured basis;
- verifier, sponsor and expiry or re-verification date;
- an explicit statement that it is **not a payment instrument, financial asset, offset, speculative token or legally recognised credit**.

Keep the record separate from the reward. The reward is an in-kind item or sponsor voucher.

| Representation | Pilot fit | Main risk |
|---|---|---|
| Non-transferable contribution record | **Core** | Privacy (coarsen) |
| Stewardship certificate (with re-verification date) | **Core**; useful for student portfolios | Implying outcomes |
| Sponsor voucher / in-kind materials | **Strong**: aligns reward, action and sponsor | Gift-card rules if issued by third parties |
| Direct reward (gift card) | Workable through a fiscal sponsor | Tax, platform age limits, private benefit |
| Redeemable points | Avoid | Stored value, escheat, looks like a currency |
| Fungible token | **Reject** | Collapses heterogeneity; speculation; securities |
| Non-fungible, non-transferable on-chain anchor | Optional later (hash only) | Location leakage |
| Outcome certificate | Horizon 2+ with counterfactual design | Additionality; FTC substantiation |
| Transferable credit | **Not now** | Double counting, offset claims, regulatory exposure, c. 25 "sale" risk |
| Data access right | Only for non-personal aggregates | c. 25 |

**Transferable credits are justified only when all five market conditions hold together** (§3):
- (a) a regulator or utility creates compliance demand, such as a NJ stormwater utility accepting off-site credits as DC does;
- (b) the unit is a standardised engineering quantity with an approved calculation method, such as modelled gallons of retention capacity;
- (c) one authoritative registry with retirement prevents double counting;
- (d) periodic, time-limited third-party re-verification exists;
- (e) a price floor or fixed schedule gives small sellers certainty.

Even under all five, DC's decade produced 26 sellers and $1.7 million. For biodiversity, any transferability should be geographically bounded (like mitigation service areas) and like-for-like. Aggregation for sponsor reporting should stay within classes (for example, "modelled retention gallons, Millstone sub-watershed, tier ≥2"), never across them. Sponsors make **contribution claims**, never neutrality or offset claims, consistent with VCMI's prerequisites for offset claims [PROG] ([VCMI Claims Code 2025](https://vcmintegrity.org/wp-content/uploads/2025/08/VCMI-Claims-Code_2025_Update.pdf)) and the FTC Green Guides' "competent and reliable" substantiation and no-double-counting principles. The Guides were last revised in 2012 and the 2022 review has produced no final revision in the sources found [PROG] ([Harvard EELP 2026](https://eelp.law.harvard.edu/wp-content/uploads/2026/09/Carbon-Reduction-Commitments-and-Greenwashing-Liability.pdf)). Under P.L. 2026, c. 25, transferring a credit tied to a host's precise location could itself be a "sale" of sensitive data. Attestations should reference coarse cells and hashed IDs only.

---

## 17. Run money through an adult-administered entity, and fund the programme, never the data

### Settlement design

The pilot settlement flow [PROP] is:
1. **Sponsor commitment.** A sponsor commits funds or vouchers restricted to "Biophilia Stewardship Campaign 1." A letter covers purpose, permitted claim language, refund or redirect of unspent funds, and **"no data is provided as consideration."**
2. **Public registry entry.** The campaign is published as versioned JSON in a public Git repository, with its hash logged before enrolment. It states eligibility, evidence standard, sampling rate, tiers, persistence bonus, dispute window, insider policy and caps.
3. **Enrolment.** An adult homeowner or guardian signs participant terms covering consent, liability waiver, data and tax notice. The EI recommendation (model version plus input hash) is attached so the recommendation itself is auditable.
4. **Evidence.** In-app capture and receipts are collected; raw media stay off-chain.
5. **Verification.** An independent verifier (for example, a nursery staffer, conservation volunteer or teacher) issues a signed attestation with conflicts recorded.
6. **Authorisation.** Two of three named authorisers (student lead, adult advisor, independent verifier) authorise the reward. Caps are checked automatically.
7. **Settlement.** Settlement is by **sponsor-direct fulfilment** (the nursery redeems its own voucher) or by the fiscal sponsor buying in-kind materials.
8. **Disputes and reporting.** A 14-day dispute window leads to a two-person appeal panel. A monthly public report covers funds, fees, reserved, paid and returned amounts, rejections with reasons, sample rates and the log root.

Sponsor-direct fulfilment keeps Biophilia out of money flows entirely. Two statutory exclusions support this, both requiring professional confirmation:
- the NJ Money Transmitters Act's "payment instrument" excludes instruments redeemable by the issuer for goods or services [PROG] ([N.J.S.A. 17:15C-2](https://law.justia.com/codes/new-jersey/title-17/section-17-15c-2/));
- the NJ gift-card statute excludes promotional cards distributed by the issuer without consideration [PROG] ([N.J.S.A. 56:8-110](https://law.justia.com/codes/new-jersey/title-56/section-56-8-110/)).

### Fiscal sponsorship, private benefit and in-kind rewards

HCB (The Hack Foundation, a 501(c)(3)) offers teen-led fiscal sponsorship for a flat 7% fee, with optional public "Transparency Mode" [PROG] ([HCB](https://hcb.hackclub.com/llms.txt)). It **excludes "activities primarily benefiting private individuals"** [PROG] ([HCB eligibility](https://help.hcb.hackclub.com/en/articles/14451842-who-can-apply-for-fiscal-sponsorship)).

Charitable payments to private homeowners must serve a charitable purpose, with private benefit that is incidental both qualitatively and quantitatively. A conservation charity lost its status partly over private benefit to a landowner [EMP] ([PLR 201110020 summary](https://landtrustalliance.org/resources/learn/explore/irs-private-letter-ruling-201110020)). Features that support a defensible design:
- open, criteria-based eligibility (a charitable class);
- public environmental benefits;
- small in-kind rewards that only offset costs;
- **exclusion or disclosed capping of team members' households**;
- public reporting.

In-kind native plants on private land still benefit the owner. The **design question for HCB and counsel** is whether a stewardship reward programme under written guidelines is a permitted programme activity. Ask in writing before taking sponsor money.

Alternatives exist. A school-club or PTO account avoids the 7% fee but is slower. ioby closed in 2024 and Open Collective Foundation dissolved on 31 December 2024 [PROG] ([Wikipedia: ioby](https://en.wikipedia.org/wiki/Ioby); [Open Collective](https://blog.opencollective.com/open-collective-official-statement-ocf-dissolution/)).

### Data law

**NJ P.L. 2026, c. 25** (A5328, approved 30 June 2026, effective immediately) amends the NJ Data Privacy Act so that a controller shall "not sell sensitive data," applying "regardless of the number of consumers." It adds a standalone ban on data brokers and collectors selling or licensing sensitive data [PROG] ([chapter text](https://pub.njleg.gov/bills/2026/PL26/25_.HTM)). The key features:
- "Sale" means transferring personal data "for monetary or other valuable consideration," with no exclusion list.
- Sensitive data includes **precise geolocation within 1,750 feet** and **all personal data collected from a known child**.
- The penalty is **$50,000 per record sold, offered for sale or licensed**.
- There is no consent exception, no nonprofit exemption, and no research exemption beyond federally regulated human-subjects research.
- "License" is undefined. The Division's registration period is reported as April–June 2027 [PROG-secondary] ([Hunton](https://www.hunton.com/privacy-and-cybersecurity-law-blog/new-jersey-adopts-new-data-broker-registration-regime-and-sensitive-data-sale-and-licensing-restrictions)).
- Law firms report the drafting was rushed, and an enforcement pause pending amendment was rumoured [PROG-secondary] ([Faegre Drinker](https://www.faegredrinker.com/en/insights/publications/2026/7/new-jersey-enacts-sweeping-data-broker-and-data-collector-registration-law)).

The finance implications:
- (i) **No data-sale or data-marketplace revenue** built on host-linked coordinates, account-linked observation locations or children's data. A pitch alone ("offered for sale") can violate the law. At pilot scale, 50 host records equals $2.5 million of theoretical exposure [CALC].
- (ii) **Fund the programme, not the data.** Sponsors receive aggregate impact reports only. In-kind hardware, cloud credits or reciprocal data access tied to data delivery could count as "other valuable consideration."
- (iii) **Scientific sharing** should be free and non-personal by construction:
  - coarsen to H3 resolution 7 (~5 km² cells) or coarser, and suppress cells with fewer than ~5 contributors;
  - share precise data only under a no-fee data use agreement with a university under IRB or "similar independent oversight." The NJ Data Privacy Act's public-interest research clause (56:8-166.15(a)(10)) may cover this, but whether it shields research sharing from the sale ban is uncertain.
- (iv) **Daniel's Law**: never display host pins publicly, and run a fast takedown process. After *Atlas v. We Inform* (12 August 2026), actual-damages claims need no mental state [PROG-secondary] ([Clark Hill](https://www.clarkhill.com/news-events/news/nj-supreme-court-daniels-law-atlas-data-privacy-decision/)).
- (v) **Minors:** hosts and contracting parties are adults; under-13 data is never transferred; COPPA's amended rule applies to child-directed features [PROG] ([Davis Polk](https://www.davispolk.com/insights/client-update/ftc-prioritizes-coppa-enforcement-new-compliance-obligations-take-effect)).

The Product R&D register's caution applies here: k-anonymity or edge filtering does not by itself guarantee compliance.

### Other regulatory points

- **Tax:** the 1099-NEC/MISC threshold is $2,000 for payments in tax year 2026 [PROG] ([CPA Practice Advisor](https://cpapracticeadvisor.com/2025/07/30/one-big-beautiful-bill-act-changes-1099-thresholds/165863/)). Pilot rewards fall below it, though recipients may still owe tax.
- **Prepaid access:** closed-loop prepaid access up to $2,000 per day is excluded from FinCEN's prepaid-access rules [PROG] ([FinCEN FAQ](https://www.fincen.gov/resources/statutes-regulations/guidance/frequently-asked-questions-regarding-prepaid-access)).
- **Crypto:** the CLARITY Act failed cloture 49–50 on 15 September 2026 [PROG] ([Orrick](https://www.orrick.com/en/Insights/2026/10/The-CLARITY-Act-Stalls-in-the-Senate-Whats-Next-for-Digital-Asset-Regulation)), so tokens remain a legal-uncertainty sink.
- **Sweepstakes:** avoid random rewards. NJ P.L. 2025, c.128 penalises sweepstakes without free entry [PROG-secondary] ([Gleam FAQ](https://gleam.io/faq/legal-and-compliance/new-jersey-contest-and-sweepstakes-laws)).
- **Liability:** work on private property needs adult consent, waivers and no hazardous tasks for minors.

### Questions for professionals [OPEN]

1. Will HCB, or another fiscal sponsor, run rewards to private households under written guidelines? What insider rules apply?
2. How are rewards characterised for tax (compensation, prize or charitable benefit)? What W-9 policy should apply, and how are minors treated?
3. Is any flow money transmission or prepaid access, especially any stored balance?
4. What NJ gift-card and escheat rules apply to sponsor-funded cards issued by third parties?
5. Should the sponsor agreement be treated as a gift or a qualified sponsorship payment? What claim language and data clauses should it contain?
6. Which c. 25 "sale" definition governs? Who is the "controller" (the student team or the fiscal sponsor)? Is a fixed probe's location "of an individual"? Does a no-fee data use agreement or CC0 release count as "licensing"? Can location-tagged attestations be "sold"?
7. What participant terms, guardian consent, property-owner consent and insurance are needed?
8. What legal review is needed before any future token or transferable credit (securities, commodities, state licensing)?
9. Do Earth Prize funds carry restrictions on regranting or paying individuals?

---

## 18. Seven synthetic experiments show where sophistication pays and where it does not

All seven experiments were executed and are reproducible in the accompanying code package. **All are synthetic.** Tests pass in both packages (19 and 28). Re-runs during this synthesis reproduced the verification and foundations outputs exactly.

| Exp | Method | Headline result [SIM] | Downside risk | Where simple wins |
|---|---|---|---|---|
| **A** Comparative allocation | 11 mechanisms; 100 parcels; 2 interventions; $40k; 60 test seeds; tuned on disjoint seeds and 3 training benefit structures; 4 held out | Adaptive joint optimisation was best in all 7 structures: +8–10% vs adaptive cost-effectiveness (additive), +31% (strong), +49% (threshold). Held-out pooled: 16.88 (P10 9.04) vs 14.36 (P10 5.85). Fixed-price participation-aware targeting (the EI approach) was 11–12% *worse* than simple ecological targeting on additive benefits | P10 roughly half the mean for every mechanism; Gini of payments 0.78–0.90 | One-shot joint ≈ adaptive cost-effectiveness in 4 of 7 structures; at $10k, auction 6.65 ≈ re-tuned cost-effectiveness 6.62 ≈ joint 6.68 |
| **B** Participation uncertainty | 13 belief and behaviour conditions: oracle, calibrated, unknown population with pilot, misspecified, spatially correlated, peer effects, low completion, maintenance 0.6 | Strong connectivity: adaptive joint stayed ahead in all 13 (+2.2 to +5.4 points). Known probabilities inflated the advantage 40–90% | Chance-constrained budgeting overran 17–42% of the time vs a 1% target | Additive: advantage vanished with pilot learning (+0.28 [−0.34, 0.92]), unmodelled peer effects and low completion |
| **C** Spatial structures | Complementarity λ 0.3–1.0; thresholds k = 1–3; species dispersal; misspecified ecology | Gain grows with complementarity, about 3× at k = 3 (5.63 vs 1.91, low base) | **Planner assumes connectivity, truth additive: −1.29 [−1.95, −0.65]** | Additive or weak complementarity: benefit per dollar captures most value |
| **D** Strategic behaviour | 40 parcels; 4 data-generating processes; 9 mechanisms; 6 behaviour regimes (truthful, equilibrium-approx, learning, rings, lowball, lowball + re-auction); non-additional share 10–60% | Strategic regimes recover 3–27% of oracle for every mechanism; truthful pay-as-bid's 86% is an artefact; non-additional share decides rankings | Pilot budget (~$500): P(zero additional benefit) 0.25–0.93 | Benefit-screened posted price or receipt reimbursement: maximin-best in 20 of 24 cells |
| **E** Verification economics | 24 regimes × 400 draws × 2,000 agents; 11 scenarios | Automated screen + escalation near-optimal; pre-registration +22% (paired); hardware identity eliminates spoof farms | Rings: 16–21% fraud; P95 fraud 16.7% | Auto + escalate beats random or full audits in most draws |
| **F** Funding and sustainability | Monte Carlo campaign cost (50 seeds × 400 draws) for pilot, municipal and foundation scenarios; pool sweep; 5-year continuity; probe monitoring; co-funding; quadratic funding sybil test | Pilot $57 cash / $602 economic per action; municipal $273 / $403; conversion rate is the dominant driver (pilot $2,027 vs $273 per action at 1% vs 10% conversion) | P(funded in year 3): pilot 0.16, municipal 0.49; year 5: 0.03 / 0.24 | Bundled actions and existing networks beat any mechanism change |
| **G** Collective allocation | Corridor games n = 5–12, 50 seeds; 6 rules; core, prenucleolus, Nash stability, manipulation, runtime | No rule is budget-balanced, manipulation-proof, stable and efficient; Shapley in core for connectivity games but stable only 28–43% (convex and connectivity); coordination failure dominates | Empty coalition Nash-stable in 99% of convex corridors | Assurance contract + receipts beat any division rule |

**Joint ecological–financial optimisation meaningfully improves on existing approaches only when three conditions hold together:**
- there is good ecological evidence for strong complementarities or thresholds;
- the programme runs several sequential rounds;
- budgets are large enough to fund many interventions.

At the pilot's few-thousand-dollar scale, re-tuned simple targeting and auctions matched it.

---

## 19. Four original contributions are defensible; the rest is useful integration

Combining disciplines is not novelty. A prior-art map shows every pair of ingredients already exists:
- spatial objective + private willingness to accept + payment policy ([Lewis et al. 2011](https://sites.science.oregonstate.edu/~lewisda/REE_Lewis_EtAl_11_OA.pdf));
- payment-dependent participation in spatial prioritisation ([Adams et al. 2014](https://researchonline.jcu.edu.au/33554/1/EstimatingLandholders.pdf));
- flexible cost-aligned payments, which raised efficiency 63–105% ([Wünscher et al. 2008](https://institucional.ufrrj.br/portalcpda/files/2015/05/Wuenscher-et-al-Targeting-EE-PES-2008.pdf));
- adaptive selection under stochastic availability ([Golovin et al. 2011](https://authors.library.caltech.edu/records/asr3k-r7k78));
- network-complement pricing ([Candogan et al.](https://www.arxiv.org/abs/1101.5617));
- spatial auctions ([Banerjee et al. 2021](https://business.purdue.edu/research/working-papers-series/2021/1327.pdf); [Liu et al. 2026](https://eprints.gla.ac.uk/391559/1/391559.pdf)).

The defensible gap, as far as this search found (not exhaustive), is narrower: **adaptive, budget-feasible, published-tier offer policies for supermodular spatial objectives, with estimated acceptance models, in thin residential markets, evaluated rigorously.**

| Candidate | State of the art | Unresolved problem | Approach | Baselines | Data needed | Evidence that would establish it | Type |
|---|---|---|---|---|---|---|---|
| **1. Published-tier adaptive offers for supermodular objectives** | Constant-factor guarantees only for submodular value [THEORY]; joint optimisation +8–49% in simulation [SIM] | No guarantees or field evidence for complements; fairness-constrained version untested | Restrict offers to 3 published tiers; Lagrangian scoring; cluster moves; Bayesian round updates; bounded-supermodularity analysis | Adaptive cost-effectiveness rule (tuned), uniform payment, multi-round auction, agglomeration bonus | Real acceptance by tier, completion, persistence; parcel geometry; species-specific connectivity | Out-of-sample beat of tuned baselines on real acceptance data; or an approximation result parameterised by graph degree or submodularity ratio | **Scientific** |
| **2. Assurance-backed agglomeration payments** ("paid only if ≥ m contiguous neighbours complete," with sponsor refund bonus) | Agglomeration bonus and payment theory; dominant assurance contracts; Swiss field null | Fusing coordination and payment for residential clusters; behavioural uptake | Group-contingent contract with flexible pledges; field randomisation of cluster vs individual offers | Individual offers; open bonus | Cluster formation rates, completion, cost | Randomised spring trial showing higher connected area per dollar | **Scientific + empirical** |
| **3. Verification-budgeted MRV using sensor-informed risk scores** | Proportional audit rules (EU), deterrence theory, DePIN quality scores | Optimal audit allocation when some claims have probe corroboration and others do not | Risk scores from orthophoto, probe and history; acceptance sampling for sponsor assurance | Auto + escalate; random audits | Audit outcomes on random samples (59-claim batches) | Lower fraud and wrongful rejection at equal cost on real claims | Scientific / engineering |
| **4. Persistence-verification layer for existing cost-share programmes** | L2L and RainScapes verify installation only | No programme verifies persistence or outcomes at low cost | Repeat in-app photos, orthophoto change, probe archives, bee and bird protocols | Programme self-reports | Partner sites (Jersey-Friendly Yards, township programmes) | Measured persistence rates and cost per verified persisting action | **Engineering + empirical** (high practical value; not theoretical novelty) |
| 5. Hosting-contract design (recognition vs uptime-gated stipend vs maintenance support) | No head-to-head study found | What keeps residential sensors up? | Randomise recognition-only vs small USD uptime credit, with maintenance constant | — | Uptime by arm | Descriptive at n = 30–40 (low power) | Empirical |
| 6. Multi-sponsor attribution without monetisation | Shadow prices, multi-criteria analysis | Co-funded actions without double claims | Attribution shares in the registry; reported shadow prices | — | Sponsor objectives | Adoption by real sponsors | Engineering |
| 7. Beneficiary-aware stormwater co-funding | Rutgers/NJWSA, DC Price Lock | Small-town payers without a utility | Avoided-cost contracts with p_cf disclosed | — | Municipal plans | A signed municipal pilot | Institutional |

Candidates 1 and 2 are the strongest scientific bets. Candidate 4 is the strongest practical bet. **None is established until it beats tuned simple baselines on real acceptance data.**

---

## 20. January 2027: a real, small, end-to-end workflow beats a simulated grand system

With about one month left, the objective is to demonstrate the **workflow**, not measurable additional ecological impact. At a $200–500 pool every simulated mechanism had a high chance of zero additional benefit, and expected verified actions were **6.8 (P10 3, P90 11)** [SIM].

**Funding (real source).** Ask local nurseries and hardware stores for **sponsor-issued vouchers or in-kind kits**: nest boxes with predator guards, native plants for spring pickup, or shields and motion sensors. The sponsor fulfils directly on Biophilia's signed verification, so Biophilia holds no money. In parallel:
- ask HCB in writing whether a stewardship reward programme is permitted, before accepting cash;
- line up a teacher-led Sustainable Jersey for Schools $2,000 application for 8 March 2027 (spring phase).

If nothing is secured by deployment, run the identical workflow and **label every reward "SIMULATED"** in the app and reports.

**Campaigns (winter-feasible; pick one or two).**
- **(A) "Boxes before February."** Nest-box installation, which NestWatch advises "well before the breeding season" [PROG] ([NestWatch](https://nestwatch.org/learn/all-about-birdhouses/nest-box-placement/)). It is Class 2P with pre-registration, a box ID tag, in-app photos and NestWatch registration. A spring occupancy and persistence check earns a recognition bonus. It aligns with the Preserve's past bluebird-box adoptions.
- **(B) NJ Salt Watch.** Chloride readings after salt events: a data contribution with free strips, relevant to MS4 reporting, and no payment needed beyond recognition.
- **(C) Spring pre-registration.** Native-planting and light-reduction pre-registration for spring fulfilment. Baseline photos taken now are the additionality screen. Light reduction stays a **nudge, not a cash campaign**: retrofits are mostly privately profitable (93% "no subsidy needed" [SIM]), and the EI register keeps ALAN as "candidate only."

Bird-safe window tape is applied outside the glass, and minimum application temperatures were not found [PROG] ([FLAP](https://flap.org/how-to-install-feather-friendly-tape-to-prevent-bird-window-collisions/)). Pilot it only on mild days, if at all.

**Eligibility and EI.** EI supplies feasibility gates (tenure, season, safety) and a priority score. Allocation uses **published flat tiers with priority-weighted access** for cluster or corridor locations, following L2L. The allocation is not individualised.

**Monitoring (Class 1).** A written hosting agreement covers site, power, Wi-Fi, access within 7 days and privacy. The host gets in-kind value (private yard feed, free data export), recognition and Biophilia-owned maintenance with daily heartbeats. **No cash stipend.** Compute the quality score and record it.

**Verification.** In-app capture only. Remote review of every claim, which is feasible at this n. Site visits for a random ~25% plus all flags, combined with probe installation trips. This is a learning investment at pilot scale, not a scalable regime. Two-of-three authorisation and a 14-day dispute window.

**Records and transparency.** Campaign registry in a public repository; signed attestations; an append-only log; a monthly public ledger (HCB Transparency Mode if HCB is used). Coarse public locations only; no host pins.

**Documentation.** Report cash and economic cost separately (volunteer hours valued at the NJ rate of $38.59/h [PROG] ([Independent Sector 2026](https://independentsector.org/wp-content/uploads/2026/04/Value-of-Volunteer-Time-2026-Report.pdf))), plus rejections, disputes and uptime with a defined "active."

**Data to collect from the first contact.**
- the outreach-to-sign-up conversion rate by channel (the dominant cost driver);
- the already-done share at sign-up;
- stated costs and actual receipts;
- acceptance by tier;
- completion and persistence;
- time per review and visit;
- audit-detected fraud in random samples;
- device uptime and failure causes;
- host retention;
- reasons for refusal.

**Earth Prize budget (illustrative [PROP]; prize rules on eligible uses unverified).**
- ~$4,000 stewardship cost-share: in-kind, spring, cluster-priority;
- ~$1,500 maintenance spares and repairs for ~35 probes;
- ~$1,000 verification and outreach operations;
- ~$700 fiscal-sponsor fee (7%);
- ~$1,000 professional legal, accounting and privacy review (seek pro bono first);
- ~$800 printing and signage;
- ~$1,000 escrowed persistence bonuses and contingency.

The rationale: in simulation, cash needs at municipal scale were about 1.7× the reward pool [SIM]. The largest technical risk to the scientific design is probe attrition, not reward size.

---

## 21. Three horizons: workflow, then targeting, then outcome finance

**Horizon 1 (December 2026 – spring 2027): operating pilot.**
- **Mechanism:** benefit-screened, published-tier cost-share paid on verified completion, plus a persistence bonus.
- **Classes:** 1 (unpaid service agreement), 2R and 2P.
- **Architecture:** A + B.
- **Funding:** sponsor vouchers, school grant (March) and in-kind.
- **Evaluation:** randomised reward tiers and messenger arms by block or wave (descriptive at this n); a 59-claim audit sample once claim volume allows.
- **Minimum infrastructure:** a registry, an attestation schema, a ledger, an evidence app and a dispute process. Programmatic build is estimated in the project's own notes at about a week once the protocol is defined.

**Horizon 2 (summer 2027 – 2028): community implementation.**
- Adaptive cost-effectiveness rounds; empirical acceptance models from Horizon 1 data.
- A **randomised street-level cluster trial** comparing assurance-backed cluster offers with individual offers (candidate 2).
- Maintenance verification at 12 months.
- A contracted verification or administration role with a township or MS4 partner; a Rutgers-style rebate co-funded by a water-supply or municipal beneficiary.
- First Class 3 designs at ≥10 sites (stepped-wedge, pre-registered) for light and shade, reported to funders, not paid per household.
- A small multi-round tender only if acceptance data suggest heterogeneity worth eliciting.
- Optional C-module escrow if several independent funders appear.

**Horizon 3 (2028+): outcome-based finance where justified.**
- Cohort-level outcome contracts with municipalities for stormwater (modelled-then-measured retention) under a two-sided environmental-impact-bond-style structure.
- Biodiversity outcomes only through multi-year standardised monitoring, as contribution claims.
- Transferable units **only if all five market conditions appear** (for example, a NJ stormwater utility that accepts off-site credits).
- Joint optimisation with published tiers, once validated against real data.

The decentralised finance ambition is preserved. Its credible route runs through evidence integrity and multi-funder accountability first, and through money and markets only where institutions create demand.

---

## 22. What remains uncertain, what was rejected, and what the self-audit changed

### Limitations and uncertainties

Every behavioural, cost, additionality, verification and ecological-response parameter in the simulations is an assumption or a transfer from different contexts: farms, developing-country PES, solar, lab games. The **most important missing calibrations** are:
- residential incentive-response curves;
- outreach conversion rates;
- already-done shares;
- persistence of residential plantings;
- real neighbour effects for yard actions;
- species-specific connectivity responses in suburban New Jersey.

The ecological benefit functions are stylised, and the joint-optimisation ecology is deterministic given the configuration. Outcome uncertainty enters only through completion and maintenance. Field evidence for residential auctions, agglomeration payments and hosting stipends is absent.

Legal readings are research notes. The c. 25 drafting is contested, and HCB's position on resident rewards is unknown. Several municipal facts are unverified:
- Plainsboro's and West Windsor's Tier A status and stormwater coordinators;
- Plainsboro's current Sustainable Jersey status;
- the Preserve article's year.

### Rejected alternatives

| Alternative | Reason for rejection |
|---|---|
| Speculative or utility token | Token prices carried no environmental information; host compensation collapses with the token; securities uncertainty |
| Transferable biodiversity or carbon credits | None of the five market conditions hold; residential carbon is too small to cover verification |
| Data marketplace or sale | Banned for personal precise data under c. 25 |
| DAO governance | Adds no legitimacy over a written charter with named adults |
| Quadratic funding for money | Sybil-sensitive |
| Open agglomeration bonuses | Simulation rank 8–11; Swiss field null |
| Dominant-strategy auctions without commitment | Collapse under lowball-and-withdraw |
| Pay-per-detection monitoring rewards | Baiting and proxy gaming |
| Host-measured Class 3 payouts | Conflict of interest |
| Paid monitoring stipends in January | Do not pay for themselves; WeatherXM evidence |
| Individualised willingness-to-accept pricing | Fairness and ratchet problems |
| Chance-constrained "honour all" budgeting | 17–42% overruns |
| Satellite night-lights for household verification | 742 m pixels; documented opposite sign |
| Per-property neighbourhood-cooling or bird-count outcome claims | Not detectable per property |

### Self-audit

This report checked its own work against the brief's list:
- **Baselines.** Every simple mechanism was tuned on the same grids. The calibration sensitivity re-tuned simple mechanisms *ex post* on test seeds, favouring them, while the joint optimiser was given calibrated beliefs, favouring it. Both biases are disclosed.
- **Information unavailable in deployment.** Oracle probabilities were shown to inflate gains by 40–90%. Calibrated beliefs still assume known population means.
- **Budget accounting.** Payment ≤ budget is test-enforced, and sponsor payments are reported separately from implementation cost and participant net transfers.
- **Double counting and value vs revenue.** Separate accounts are kept, and i-Tree-type values are never presented as revenue.
- **Incentive compatibility.** IC properties are tested: Singer critical payments, near-IC of uniform pricing, and non-IC of pay-as-bid.
- **Novelty.** Claims are limited to the narrow gap in §19.

**Corrections made during the audit:**
- The verification model's pre-registration and holdback comparisons originally set 200-draw scenarios against the 400-draw main mean. Paired on the same 200 draws, pre-registration is +22% (not +28%). The compensated holdback is −2% (not +2.4%) on benefit per dollar.
- The foundations, verification, posted-price and architecture scripts were re-run and reproduced their cited numbers. The verification script's absolute output paths were made portable, and its outputs re-verified as identical.
- The behavioural-calibration sensitivity was executed for the first time (102 s).
- Product-report errors noted and not carried forward:
  - "c. 258" for c. 25;
  - the Cornell partnership month (June, not July 2026);
  - the "mission-aligned" WeatherXM partner;
  - CoCoRaHS "retention";
  - the Rode et al. overstatement;
  - the omission of WeatherXM's finding that mission-driven institutions did no better.
- A prior note's statement that the pilot was below NJ Data Privacy Act thresholds was superseded for the sale ban.

**Untested and flagged:**
- a three-tier published-menu variant of the joint optimiser;
- deposits and withdrawal penalties;
- multi-period reputation dynamics;
- verifier collusion;
- flexible-amount assurance pledges.

---

## 23. Prioritized synthesis

**What is the most promising economic model?** A **sponsor- and beneficiary-funded procurement programme for verified actions**. EI screens eligibility and priority. Published tier prices are paid on verified completion, with escrowed persistence bonuses. Records are non-transferable and evidence-linked. Biophilia's institutional revenue comes from contracted verification and administration for public and utility payers, not from tokens, credits or data sales. Outcome payments are added at cohort level where domain designs attribute them.

**Which contributions should receive rewards?**
- **2P prospective verified actions** with low private benefit and high additionality: native habitat replacing lawn, bird-safe treatments of high-risk windows, nest boxes, and stormwater practices where a municipality has a binding need.
- **Class 1 hosting**, paid in kind and with maintenance support.
- **2R recognition** of existing stewardship, explicitly without impact claims.

Light retrofits and other privately profitable actions get nudges, not cash. Per-property biodiversity outcomes get no payment.

**Who would realistically fund them?**
- **Now:** nurseries and local businesses in kind; a school green-team grant in spring.
- **Next:** MS4 municipalities and water-supply beneficiaries for stormwater, and research partners paying for monitoring access.
- **Later:** foundations through multi-partner bids.

No identified payer exists yet for residential biodiversity or light outcomes.

**Which mechanisms fit which scale?**
- **Pilot (<$1k):** flat published tiers, priority-weighted access, sponsor-direct fulfilment, assurance-style sponsor match.
- **Community ($10k–50k):** adaptive cost-effectiveness rounds, cluster assurance offers, persistence bonuses, randomised tier learning.
- **Institutional:** adaptive joint optimisation with published tiers where complementarity evidence is strong, multi-round tenders if heterogeneity warrants, and cohort-level outcome contracts.

**Does joint ecological–financial optimisation meaningfully improve on existing approaches?** **Modestly and conditionally.** It adds +8–10% under additive benefits and +15–49% under strong connectivity or thresholds against tuned adaptive baselines [SIM]. About half comes from adaptivity. It loses when ecology is misspecified, and it is matched at pilot budgets. Real acceptance data must validate it before it guides real money.

**Which original contributions warrant development?** Published-tier adaptive offers for supermodular objectives, and assurance-backed agglomeration payments, are scientific. A low-cost persistence-verification layer for existing cost-share programmes is engineering and empirical work with high practical value.

**Which components genuinely benefit from decentralisation?**
- independently hosted devices with hardware identity;
- tamper-evident logs;
- verifier attestations under independent keys;
- portable credentials;
- published reward computations;
- later, multi-funder escrow.

Truth, money to individuals and governance do not benefit.

**Are transferable credits justified?** **Not now.** They become justified only with regulatory demand, a standardised engineering unit, an authoritative registry, time-limited third-party re-verification and price certainty. The plausible NJ trigger is a stormwater utility accepting off-site credits. Even then, a credit must not convey host-linked precise location.

**What to implement before January?**
- one or two pre-registered winter campaigns (nest boxes; Salt Watch) with sponsor-issued in-kind rewards or a clearly labelled simulation;
- a public campaign registry, attestation schema, ledger, dispute process and two-of-three authorisation;
- a written hosting agreement with Biophilia-owned maintenance;
- a "no sale of personal data" policy;
- written questions to HCB and counsel.

**What empirical information to collect immediately?**
- conversion by outreach channel;
- the already-done share;
- acceptance by tier, including a $0 arm;
- receipts vs stated costs;
- completion and persistence;
- verification minutes;
- random-audit fraud rates;
- device uptime and failure causes with a defined "active";
- host retention;
- refusal reasons.

**What to defer?** Tokens, transferable credits, data monetisation, auctions, agglomeration bonuses, individualised pricing, on-chain settlement, Class 3 payments, and any outcome claim from bird detections or uncontrolled temperature differences.

**Greatest unresolved risks.**
- **Scientific:** weak or wrong complementarity assumptions; modelled benefits overstating realised ones; low statistical power at n = 10–40.
- **Economic:** no durable payer for non-stormwater benefits; non-additional payments; per-action transaction costs; grant cliffs (pilot P(funded in year 3) ≈ 0.16 [SIM]).
- **Operational:** probe attrition without fast local maintenance; volunteer-hour bottlenecks; fiscal-sponsor and private-benefit constraints; c. 25 exposure from any careless data flow to sponsors.

---

## Conclusion

The investigation inverts a common assumption about environmental finance. The scarce input is not a clever payment rule or a ledger. It is trustworthy evidence that a specific, additional action happened and persisted, produced at a cost well below the reward it justifies. That is where Biophilia's distributed sensing, historical imagery and signed records offer something existing residential programmes lack: Lawns to Legumes verifies installation but not persistence, and RainScapes did not inspect most sites within three years. The finance system therefore succeeds by becoming the cheapest credible verifier and coordinator in its watershed. Money then follows from those who already have reasons to pay: municipalities facing MS4 obligations, water suppliers, nurseries seeking customers, and researchers wanting verified sites.

The joint optimisation the brief hoped for is real but secondary. It earns its complexity only after Biophilia has measured how its neighbours actually respond to published offers, and only where ecology genuinely rewards connected configurations. The most valuable thing the January pilot can produce is therefore the first local dataset on conversion, additionality and persistence, gathered under rules strict enough that every later mechanism, decentralised or not, can be built on it.
