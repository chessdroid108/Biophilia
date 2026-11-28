# Biophilia Investigation 4 — Targeted Engineering Opportunity and Prior-Art Analysis

## Evidence base and what changed after reading Investigations 1–3

The three supplied reports are now usable as cumulative context. Investigation 1 established the essential distinction between surface temperature, air temperature, radiant comfort, building energy, cooling power and neighborhood effects; Investigation 2 moved toward real-world performance and showed that conventional technologies remain important baselines; Investigation 3 correctly shifted the search away from “make something that gets cold” toward delivered heat rejection, seasonal compatibility, durability, geometry, integration and economics. fileciteturn1file0 fileciteturn1file1 fileciteturn1file4

The most important correction to the earlier continuity problem is that Investigation 3's broad conclusion holds even after the missing earlier reports are restored: **the strongest opportunity space is predominantly at the system and practical-engineering layer, not at the proof-of-physics layer.** Daytime radiative cooling, high-reflectance paints, thermochromic switching, atmospheric-water hydrogels, retroreflection and phase-change storage have all already been demonstrated. The difficult questions are whether they remove enough *useful* heat, under realistic climatic and geometric conditions, for long enough and cheaply enough to matter. fileciteturn1file1 fileciteturn1file7

New Jersey makes this an especially demanding test case. The state spans IECC 4A and 5A climates; Newark's 1991–2020 normals contain about 4,701 heating-degree-days and 1,270 cooling-degree-days on a 65°F basis. Static “always-cool” technologies therefore face a genuine annual-performance question even when their summer physics is excellent. citeturn182317search6turn182317search2turn182317search3

Across the six directions, the evidence now points to a hierarchy that differs somewhat from simply ranking material performance. **Passive HVAC integration, passive adaptive switching, directional optics, and durable/repairable surfaces deserve the strongest immediate engineering attention.** Thermal storage and passive transport are unusually important as enabling technologies. Atmospheric-moisture cooling remains scientifically intriguing but needs a much harder water-budget test before it should move toward invention design.

## Passive HVAC assistance and alternative heat rejection

The most convincing real-world passive-cooling result in the entire research program remains the SkyCool refrigeration deployment because the measured outcome was not simply a cold surface: it was **heat removed from an operating refrigeration cycle**. At a Red Bluff, California supermarket, an 80-panel array provided roughly 30–45 kW of additional heat rejection, reduced compressor discharge pressure by about 50 psi, reduced maximum refrigeration energy use by up to 15%, and cut peak demand by 5–7 kW. At a second supermarket in Milpitas, a 60-panel system alternated between subcooling and condenser precooling; it provided 10–25°F of subcooling in one mode, 25–30 kW of additional condenser capacity in the other, and the project reported nearly 20 MWh of electricity savings. citeturn296318search0turn442666search1

That is substantially more consequential than the superficially similar idea of simply making the roof around an air-conditioner cooler. Six LBNL field experiments found that the air entering a rooftop condenser over a conventional dark roof was only about 0.3°C warmer during peak solar periods than reference outdoor air. Eliminating this difference with a cool roof implied only about 0.3–0.6% additional RTU energy savings through the condenser-inlet-temperature mechanism. citeturn376376search3

This distinction matters enormously:

\[
\text{weak concept: } \text{cool nearby air slightly}
\]

versus

\[
\text{strong concept: } \text{insert an additional heat sink directly into the refrigeration heat path}.
\]

The latter changes refrigerant or secondary-fluid thermodynamics; the former may barely change condenser entering conditions.

SkyCool's architecture is already surrounded by significant prior art. A current SkyCool patent family, with priority dating to 2019, covers radiative-cooling panel and fluid-system architectures, while a newer application with 2024 priority explicitly addresses precooling incoming air and fluids. This does not make all HVAC-assistance work unavailable, but it means “radiative panel connected to an HVAC system” is plainly not a novel starting point. citeturn188643search7turn188643search8

The remaining engineering space is nevertheless large because the delivered performance of a heat-rejection system can be approximated by

\[
\dot Q_{\rm useful}=
\dot m c_p(T_{\rm in}-T_{\rm out})
\]

and the real net benefit is closer to

\[
\dot Q_{\rm net}=
\dot Q_{\rm useful}
-
P_{\rm pump}
-
P_{\rm fan}
-
P_{\rm controls}
-
\text{thermal losses}.
\]

Radiative surface performance is only one term. Heat exchanger approach temperature, fluid flow rate, pipe losses, pump head, roof area, condensation, freeze protection, operating temperature, control strategy and timing all matter. The CEC deployment demonstrates that this systems problem is tractable, but it does not establish comparable performance or economics in New Jersey's colder and more humid climate. citeturn296318search4turn182317search1

The most promising residual questions are therefore **retrofit architecture and heat-path optimization**, not the creation of another radiative coating. Particularly interesting subproblems include low-cost secondary loops, thermosyphon-assisted heat rejection, passive or near-passive subcooling, automatic bypass when sky conditions are unfavorable, and coupling passive heat rejection with storage so that radiative availability need not coincide exactly with peak compressor load.

This area is accessible experimentally. A team-scale rig could use a small recirculating water/glycol loop, insulated reservoir, commercial plate heat exchanger, flowmeter, inlet/outlet temperature sensing, electrical pump-power measurement and interchangeable heat-rejection panels. The relevant quantity would be delivered watts of heat rejection per square metre and net watts after parasitic power, not simply surface temperature.

**Assessment:** one of the strongest opportunities. The underlying science is established, commercial precedent proves value, but low-cost retrofit integration remains an engineering problem with room for meaningful work.

## Intelligent seasonal regulation and passive thermal switching

Seasonal adaptation remains one of the most intellectually promising directions, but Investigation 4 reveals that the main opportunity may not be “invent a better thermochromic material.”

Berkeley's temperature-adaptive radiative coating uses tungsten-doped VO₂ and photonic structure to switch sky-window emissivity roughly from 0.20 to 0.90 around a selected transition temperature. Its associated patent family covers microstructured W\(_x\)V\(_{1-x}\)O₂ elements embedded above a metallic reflector, and a later scalable family proposes roll-to-roll fabrication, flexible substrates and tunable solar absorption. citeturn376376search1turn376376search0turn376376search4

A different 2025 approach used cellulose nanofibres, amorphous CaCO₃ structures and thermochromic microparticles in a sprayable coating. It reported approximately 92% solar reflectivity and 93% thermal emissivity in its hot state, while a 0.9 × 0.9 m coated fabric served as an outdoor demonstration. Building-energy results in that work were modelled rather than measured at building scale. citeturn376376search2

The most important recent result, however, is a **full-year 2026 thermochromic-window field study in Eindhoven**. The outer glass temperature controlled switching. During cold but sunny spring and autumn periods, solar heating drove the glass roughly 20°C above outdoor air temperature and pushed the window into its IR-blocking state even when that state was undesirable. The researchers concluded that the switching temperature should instead be designed around the actual glass temperature and suggested roughly 35–40°C for that system. citeturn532490search0turn532490search1

That exposes a deeper control problem:

\[
T_{\rm surface} \neq \text{thermal demand}.
\]

A passive material can be **perfectly responsive to the wrong variable**.

This may be more important than improving emissivity contrast. Building demand depends on outdoor temperature, indoor temperature, solar irradiance, occupancy, insulation, thermal mass, time of day and season. A single surface-temperature threshold compresses all of that information into one signal.

A particularly important adjacent approach already exists: a 2023 passively adaptive radiative switch used expansion of phase-change material to mechanically actuate louvers. The louvers exposed either a black solar-absorbing state or a white IR-emitting state and switched through a temperature span below 3°C. In the authors' outdoor controlled-load test, the adaptive device reduced cooling energy demand by a factor of 3.1 and heating demand by 2.6 relative to non-switching comparison states. citeturn421201search0

That result changes the opportunity landscape. **Mechanical adaptation may be more accessible to Biophilia than advanced thermochromic chemistry.** Passive actuators can potentially separate the sensing mechanism from the optical surface. A wax actuator, bimetal element, PCM expansion device or other temperature-responsive mechanism could physically expose, rotate or cover materials with different solar/IR properties. The optical materials themselves could then be conventional.

But there is substantial prior art around passive switching, thermochromism, rotating glazing and radiative switching; therefore the opportunity is not “a panel that flips between black and white.” The interesting design questions are narrower: switch on a more appropriate state variable, incorporate hysteresis deliberately, reduce cycling fatigue, make actuation repairable, or permit one physical surface to respond differently to solar input and thermal demand.

For New Jersey, annual performance matters especially strongly. Thermochromic simulations have found climate-specific optimal transition ranges and can even yield negative benefit in unsuitable climates, while full-year field results now directly demonstrate transition-season errors. citeturn532490search6turn532490search0

**Assessment:** extremely promising as an engineering design space, particularly for mechanical or multi-variable passive control. Prior art is dense, so originality will require a sharply defined control or reliability problem.

## Directional optical cooling and retroreflection

Directional optics deserves to remain independent from ordinary high-albedo cooling.

A conventional diffuse reflector answers:

\[
\text{How much sunlight is reflected?}
\]

A directional surface adds:

\[
\text{Where does the reflected radiation go?}
\]

That distinction becomes important in urban canyons, where high-albedo surfaces can send solar radiation toward pedestrians or neighboring façades rather than out of the urban geometry.

The strongest recent study is a 2024 Nature Cities modeling investigation. Optimized retroreflective walls and pavements produced modelled surface-temperature reductions as large as 20°C and canyon-air reductions as large as 2.6°C in selected scenarios; the model also predicted reductions in human net radiant gain of up to 153 W/m². These are **modeled upper-end outcomes**, not city-scale measured deployment results. citeturn296318search1

Older experiments provide useful constraints. Side-by-side building-block experiments using commercial glass-bead retroreflective material found lower wall temperatures than diffuse-reflective comparison surfaces during sunny conditions, but little advantage under cloud and loss of retroreflective behavior when incident angle exceeded roughly 40°. citeturn188643search3

Glass-bead façade experiments further show that optical design is not trivial. Samples using beads with refractive index around 1.9 produced much stronger retroreflection than samples around 1.5, and commercial prism and capsule retroreflective sheets already provide comparison architectures. citeturn188643search5

Prior art is also old enough to prevent simplistic novelty claims. A patent family published more than a decade ago explicitly describes retroreflective coverings intended to reduce building heat gains by returning incident sunlight toward its source; newer patent filings also propose retroreflective structures for roofs, pavement, buildings and vehicles. citeturn988860search3turn988860search4

What remains unresolved is **context-appropriate directional reflection**, especially when practical constraints are included. A useful urban optical surface must retain favorable angular scattering through daily and seasonal solar-angle changes, avoid dangerous glare, survive dirt and abrasion, maintain traction if used on pavement, and outperform ordinary diffuse high-reflectance surfaces in the metric that actually matters.

Macroscopic 3D printing is useful here, but with an important caveat: a 3D-printed groove or corner structure does not automatically reproduce the broadband angular performance of microprisms or embedded glass beads. The solar spectrum spans roughly hundreds to thousands of nanometres, whereas a millimetre-scale printed structure primarily manipulates rays geometrically. That may still be useful, but it is a different optical regime.

A strong Biophilia experiment could compare diffuse white, commercial retroreflective sheeting, glass-bead surfaces and several coarse geometric structures under identical sunlight. Measurements should include surface temperature, reflected angular intensity, globe-temperature or radiant-flux proxy at pedestrian positions, and solar incidence angle. This can be done without laboratory nanofabrication.

An especially interesting direction is **partial directional control rather than perfect retroreflection**. A surface only needs to redirect enough radiation away from occupied or absorbing surfaces to produce a net advantage. That opens broader geometrical design space than perfect corner-cube replication.

**Assessment:** strong opportunity for experimentally accessible optical engineering, but any eventual novelty claim will require serious prior-art analysis because the underlying concept is established.

## Atmospheric-moisture radiative–evaporative hybrids

The 2023 sodium-polyacrylate result remains one of the most unusual findings in this research program. The material is compelling because one structure serves several functions: porous PAAS scatters sunlight, the polymer has strong mid-IR emission, and the hydrogel absorbs atmospheric moisture that can subsequently evaporate. The reported dry film had solar reflectance about 0.93 and mid-IR emittance about 0.99. citeturn296318search3

The work also contains much more useful engineering data than the earlier summaries conveyed. Water uptake ranged from approximately 0.05 g water per gram of dry material at 50% RH to 0.27 g/g at 90% RH. Under laboratory conditions, evaporation reached 1.75 kg m⁻² h⁻¹ at 23°C, 20% RH and 1 m/s wind, but under 60% RH with no wind it ranged roughly from 0.12 to 0.43 kg m⁻² h⁻¹ as irradiance increased. citeturn296318search3

In Buffalo outdoor testing, a dry radiative-only PAAS film reached about 3.7°C below ambient under approximately 400 W/m² sunlight in cool conditions. In a separate partly cloudy experiment around 800 W/m², the wet hybrid film reached about 5°C below ambient while the pure radiative comparison rose above ambient. citeturn296318search3

Those results are real, but the key engineering question remains unclosed: **can atmospheric uptake replenish enough water each night to sustain useful daytime cooling over meaningful area?**

The latent heat of vaporization used by the authors is about 2.43 MJ/kg, equivalent to about 0.675 kWh of thermal removal per kilogram of evaporated water. A sustained average evaporative contribution of only 50 W/m² for eight hours would therefore require about 0.4 kWh/m², or approximately **0.59 kg of water per square metre per day**. That calculation follows directly from the latent heat balance and does not include losses or incomplete evaporation. citeturn296318search3

This is the first quantitative threshold I would require any atmospheric-moisture concept to pass.

The paper reports water uptake per unit dry polymer mass, but that does not by itself establish a daily m²-scale self-sustaining water balance. Required dry-film mass, nighttime humidity trajectory, sorption kinetics, daytime evaporation timing and incomplete regeneration must all be connected. The fact that higher humidity improves overnight uptake but suppresses daytime evaporation is particularly important: humidity is simultaneously **the resource and the constraint**. citeturn296318search3

Prior art is now emerging directly around this exact implementation. A patent application claiming priority from July 2023 covers atmospheric-moisture-induced PAAS photonic hydrogel films for hybrid passive cooling. citeturn188643search9

That means simply recreating sodium-polyacrylate film is not a promising invention path. The interesting engineering opportunities lie elsewhere: controlling the timing of evaporation, exploiting rainfall in addition to atmospheric sorption, separating the moisture-harvesting surface from the cooling surface, improving freeze–thaw behavior, integrating capillary delivery, or using moisture only when radiative conditions deteriorate.

For a student team, the physics is unusually testable. Gravimetric water uptake, mass-loss curves, surface temperature, RH, wind and solar exposure can all be measured with modest equipment. The difficult part is not fabrication but establishing a credible closed-cycle water and energy balance.

**Assessment:** scientifically compelling but conditional. Do not advance to invention design until the New Jersey daily water budget is demonstrated or shown to be insufficient.

## Thermal storage and passive heat transport

Thermal storage is not a cooling source. It changes **when** cooling is available.

\[
Q_{\rm PCM}=mL
\]

and the useful system only works cyclically if the PCM can later reject that stored heat and reset.

This regenerative requirement is the major weakness of many PCM concepts. A room-scale PCM can absorb daytime heat extremely well and still become useless after several hot days if the night sink cannot fully resolidify it.

This explains why pairing storage with radiative cooling is attractive. A semi-arid building simulation coupling radiative cooling and PCM found that daytime radiative cooling could reduce the required PCM mass by about 12.3% while also reducing window load, although this was a modeled system rather than a sustained building deployment. citeturn915967search0

Other work has explicitly coupled PCM with radiative cooling and heat pipes. One design combines paraffin RT28HC, microchannel heat pipes and a sky-facing radiative surface so that heat absorbed in the wall can be transported outward and the PCM regenerated at night. citeturn915967search2

Recent 2026 outdoor evidence is particularly interesting: a thermal-mass-enhanced radiative cooler using both concrete and PCM was tested over summer and winter periods in Western Sydney. Relative to a conventional PDRC reference, the authors reported reduced winter nighttime overcooling and condensation risk while simultaneously improving hot-day temperature moderation. The study used 15 mm PCM layers selected around different seasonal phase transitions plus 50 mm concrete, illustrating that thermal mass can be used not merely to “store cold” but also to **stabilize an overly aggressive radiative cooler**. citeturn915967search8

Material economics are also less prohibitive than sometimes assumed. An NREL/OSTI analysis found many salt-hydrate PCMs in the approximate range of \$0.09–2.53/kg, with latent heats around 100–290 J/g and material-only energy-storage costs sometimes below \$40/kWh-thermal; generic paraffin systems were reported around \$7–30/kWh-thermal at material level. These figures exclude encapsulation, heat exchangers, containment, installation and cycling degradation. citeturn442666search8

Passive transport deserves equal attention. Heat pipes and thermosyphons can move heat through evaporation and condensation with very high effective conductivity and no mechanical compressor; a recent systematic review nevertheless found that full-scale building-envelope validation, transient modeling, alternative geometries and real-world applications remain sparse. citeturn915967search3

A particularly relevant hybrid study couples a loop thermosyphon to both evaporative and radiative heat sinks; the modeled system maintained roughly 398–506 W of heat exchange across tested boundary conditions. This is not a proof of commercial viability, but it demonstrates the system-level principle of giving the transported heat access to multiple sinks. citeturn915967search4

The opportunity here may therefore be less “new PCM” and more **thermal routing**:

\[
\text{load}
\rightarrow
\text{passive transport}
\rightarrow
\text{storage}
\rightarrow
\text{best available sink}.
\]

That architecture could complement HVAC assistance, seasonal switching and radiative cooling simultaneously.

Patent literature already covers PCM integrated with radiative cooling and rooftop storage, so obvious roof-plus-PCM concepts are not open territory. citeturn442666search3turn442666search5

For Biophilia, this is one of the easiest areas in which meaningful quantitative experiments could be performed. Commercial paraffin or salt-hydrate packs, copper heat pipes, thermosyphon loops, insulated reservoirs and inexpensive temperature sensors can establish regeneration fraction, heat-transfer rate and cycling stability. The correct comparison is not peak temperature reduction but cumulative heat shifted and percentage of storage regenerated each night.

**Assessment:** exceptionally valuable enabling technology. Less attractive as a standalone “invention,” stronger as a component that solves timing and transport limitations of other directions.

## Durable and maintainable cooling surfaces

This direction initially appeared less novel than the others, but Investigation 4 strengthens its practical importance.

Conventional cool roofs already provide a brutally strong baseline. CRRC's current standard measures initial and aged solar reflectance and thermal emittance, and product ratings ultimately rely on specimens exposed outdoors for **three years** before final aged values are assigned. citeturn988860search0turn988860search1turn988860search6

That is a very different evidentiary standard from an academic coating measured for hours or weeks.

Academic PDRC materials can now reach extremely strong optical performance, but durability is often the limiting step because even a few percentage points of added solar absorption can consume a large fraction of available daytime radiative-cooling power.

A particularly informative durability study created a binder-free porous coating from hydrophobic rutile TiO₂ nanoparticles. It achieved roughly 0.93 solar reflectance, 0.97 long-wave IR emissivity and around 85–95 W/m² measured cooling power under strong sun. After more than six months of outdoor exposure, an unwashed commercial white paint comparison fell from 0.832 to 0.725 solar reflectance, whereas the experimental coating fell from 0.931 to about 0.915. citeturn988860search2

This is impressive, but it also illustrates the trade-offs. The coating relies on hierarchical nanoparticle morphology and fluorinated surface treatment. That improves self-cleaning but introduces lifecycle, abrasion and materials questions. Optical aging is therefore not isolated from environmental chemistry or mechanical durability. citeturn988860search2

There is also a potentially important design alternative to coatings altogether. A 2026 field experiment replaced asphalt mineral fractions with highly reflective ground calcium carbonate aggregate; across seven real-world test sections, increasing albedo reduced peak pavement surface temperature, with reductions up to about 5°C relative to conventional asphalt. Embedding the optical property into the wearing course may avoid some delamination and coating-wear problems. citeturn188643search1

That hints at a broader principle: **make cooling performance structurally renewable or inherently distributed through the material rather than confined to a delicate top layer.**

Economically, mature cool-roof coatings remain difficult to beat. DOE guidance historically placed many cool-roof premiums around zero to roughly \$1/ft² for new construction, while restorative cool coatings on existing dark roofs could add roughly \$1–3/ft² depending on roof condition and system. These are older national estimates and should not be treated as current New Jersey contractor quotes, but they establish the order of magnitude that a new coating must compete against. citeturn442666search6turn442666search7

That is a crucial reality check. A novel material that improves reflectance from 0.90 to 0.97 but costs five times as much, requires specialized preparation and cannot survive abrasion may be environmentally and economically inferior to periodic application of an ordinary commercial coating.

The strongest opportunity therefore appears to be **performance retention per dollar-year**, not initial reflectance:

\[
\text{useful metric}
\sim
\frac{\int_0^{L} \Delta Q_{\rm useful}(t)\,dt}
{\text{installed cost + maintenance + replacement burden}}
\]

where \(L\) is service life.

Repairability, sacrificial layers, inexpensive recoating, dirt release, abrasion resistance and structural incorporation may matter more than the final percentage point of laboratory reflectance.

**Assessment:** highly practical and experimentally accessible, but originality will come from maintenance architecture or lifecycle improvement rather than from merely producing another very white paint.

## Cross-technology opportunities and Investigation 5 priorities

The six directions are not independent. The most promising design space emerging from this investigation is a set of **systems that manage when, where and how heat is rejected**, rather than one isolated miracle material.

| Opportunity space | Why it is interesting | Evidence confidence | Team accessibility | Main obstacle |
|---|---|---:|---:|---|
| Passive heat rejection + storage + passive transport | Separates cooling availability from compressor/load timing | High | High | Cost, area, hydraulics, winter operation |
| Mechanical seasonal switching | Avoids expensive smart-material chemistry and can expose conventional optical surfaces | Moderate–high | Very high | Control variable, fatigue, hysteresis, prior art |
| Directional optical surfaces | Addresses radiant-exposure problem ordinary albedo cannot | Moderate | High | Angle dependence, aging, glare, prior art |
| Durable/repairable cooling surfaces | Solves a demonstrated field-degradation problem | High | Very high | Mature commercial competition |
| Radiative–evaporative hybrids | Can compensate for weak sky radiation | Moderate | High | Daily water balance and regeneration |
| Advanced thermochromic coatings | Strong scientific performance | High material-level, lower deployment-level | Low–moderate | Fabrication, durability, prior art |

Three combinations now stand out particularly strongly.

**First, heat rejection + storage + passive transport.** Radiative cooling has limited instantaneous flux, but storage can accumulate cooling when environmental conditions are favorable, and heat pipes or thermosyphons can connect a load to that sink without continuous high pumping power. Existing literature already explores pieces of this combination, so the opportunity is not simply combining them; it is finding a materially simpler or economically better architecture. citeturn915967search2turn915967search4turn442666search3

**Second, adaptive mechanics + ordinary materials.** Rather than inventing expensive thermochromic chemistry, a passive actuator can physically choose between ordinary high-absorptance and high-reflectance surfaces. The existing PCM-driven louver study proves the mechanism, while the Eindhoven study proves why naïve temperature triggering can fail. A meaningful contribution could emerge from better switching logic, geometry, hysteresis or serviceability rather than exotic materials. citeturn421201search0turn532490search0

**Third, directional optics + durability architecture.** Retroreflective effects are useful only if they survive incident-angle variation, contamination and abrasion. The urban-optics problem and the durability problem therefore intersect naturally. The key question is not “can we make a retroreflector?” but whether an inexpensive surface can retain a useful angular reflection distribution after realistic weathering and still improve human radiant comfort relative to a good diffuse cool coating. citeturn296318search1turn188643search3turn188643search5

The atmospheric-moisture direction should undergo one decisive quantitative test before further invention effort: **close the 24-hour water balance under measured New Jersey humidity and temperature.** If a practical film cannot recover enough water overnight to provide a meaningful daytime latent flux, then atmospheric harvesting should be demoted and rainwater/capillary storage should replace it as the water source. The underlying hybrid radiative–evaporative physics would remain useful. citeturn296318search3

The strongest recommendation for Investigation 5 is therefore **not another broad literature survey**. It should become a set of narrow engineering challenges with kill criteria:

A passive-HVAC concept should be abandoned if net annual heat rejection after pumps, area, freeze protection and heat-exchanger losses is negligible relative to an ordinary dry cooler or conventional efficiency upgrade. An adaptive system should be abandoned if a cheap manual or seasonal cover achieves nearly the same annual benefit. A directional optical design should be abandoned if it fails to improve pedestrian radiant exposure relative to an aged commercial cool surface. A hybrid hydrogel should be abandoned as a self-replenishing system if its measured overnight water uptake cannot support a useful daily latent budget. A PCM system should be abandoned if it cannot reliably regenerate through realistic multi-day hot weather. A novel coating should be abandoned if its lifecycle performance per installed dollar does not outperform established cool-roof products.

The cumulative evidence therefore supports **four directions for active invention/preliminary design work in Investigation 5**: passive heat-rejection architecture; mechanical seasonal/adaptive regulation; directional optical engineering; and durable/repairable cooling surfaces. Thermal storage and passive transport should be treated as enabling modules available to all four. Atmospheric-moisture cooling should remain alive, but behind a quantitative water-budget gate.

None of these directions is presently certified novel. Patent families already occupy substantial portions of every obvious design space, and a later opportunity-specific search will need claim-level analysis before any invention is represented as original. The encouraging result is different: **there are still several technically significant problems whose best existing solution is not obviously cheap, simple, durable, climate-robust and retrofit-friendly at the same time.** That is the design space in which Biophilia has the best chance of making a worthwhile contribution.