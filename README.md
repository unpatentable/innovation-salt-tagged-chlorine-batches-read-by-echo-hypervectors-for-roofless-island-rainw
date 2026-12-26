# Salt-Tagged Chlorine Batches Read by Echo Hypervectors for Roofless Island Rainwater Storage

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Disaster-Resistant Construction](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=disaster-resistant-construction)

---

### Why We Invented This Technology
Docket: open problem #12421 from the problem list (no invention yet). Multi sibling 3/3.

### The Innovation
## Abstract
Rainwater systems normally try to keep the roof and tank clean. This design assumes neither can be trusted and instead proves each small batch of water at the tap. A removable sheet catches rain above an unsuitable roof or lane and fills eight slim fabric columns along a wall. Each batch is dosed with a tablet combining chlorine and a known mass of table salt. A two-wire line in the column detects the salt, and hyperdimensional computing (HDC) checks that a full dose arrived, spread and stood long enough before the tap unlocks. Estimated parts and freight are US$483 per household. The sheet stows before a cyclone, while about 1,300 L stays sealed ashore.

## Background & Prior Work
Known pieces exist separately. [US 6553723](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6553723) stores roof water in slim wall units with first-flush removal. [US 3276949](https://patents.google.com/patent/US3276949A/en) combines hypochlorite with sodium sulfate in a tablet. Ireland's [EPA disinfection manual](https://www.epa.ie/publications/compliance--enforcement/drinking-water/advice--guidance/Disinfection2_web.pdf) lists salt with conductivity readings as a contact-time tracer. From recall, Nalco's TRASAR co-feeds inert fluorescent tracers with industrial treatment chemicals, and time-domain reflectometry (TDR) probes measure level and conductivity.

None of these, as far as I found, uses an edible tracer fixed to a household chlorine dose to control release of a standing batch. The differences here are the before-and-after salt signature, its reading along the column's depth, and its use as an HDC transition code that unlocks the tap.

## Competitive Landscape & Strategic Edge
Slim rigid tanks already save space, but one [1,000 L UK wall unit](https://www.freeflush.co.uk/products/1-000-litre-rainwater-harvesting-modular-wall-system) costs £999 before freight. Low-cost rainwater bags, known from recall, reduce shipping volume but keep all the water in one vessel and still need a good roof. Chlorine tablets are cheap, yet nothing shows whether a household added one, mixed it or waited. The blind spot is treating safety as a property of the catchment. Moving proof to the batch allows cheap, removable catchment and thin-walled storage. Dividing the store into eight also limits a puncture, bad fill or dosing error to about 172 L.

## Core Concept
**Catchment.** The sheet is 12 m² (3 × 4 m) of potable-contact, polyethylene-coated fabric at about 200 g/m². It is hauled over the ridge from the ground on two rope loops and held about 100 mm above the unsuitable roof by foam-filled pipe battens. It drains to its own gutter, so roof runoff never enters. Where the roof cannot carry the ropes, the same sheet spans a lane or wall-side path between posts. Edge toggles release at about 0.6 kN each, limiting load on weak buildings. A capped 100 mm riser takes the first 20 L (1.7 mm of rain), followed by a 500 µm screen.

**Storage.** Eight columns stand in a 3.2 × 0.4 m strip. Each has a food-grade polyethylene lay-flat liner (540 mm flat width, 200 µm) inside an opaque, UV-stabilised woven polypropylene sleeve. The filled diameter is 0.34 m and the water depth 1.9 m, giving 172 L. Food-grade pails clamped at each end form the sump and collar. Wall tension is about 3.2 kN/m, against roughly 30 kN/m typical of this fabric (estimate). A sloped header fills columns in turn, and a float ball closes each full inlet.

**Dose plug.** Raw water waits undosed. When a column is needed, the user pushes a plug into its inlet. The plug carries the tablet and physically blocks new rain until the column is empty. Each tablet contains 10.3 g sodium chloride and about 0.75 g sodium dichloroisocyanurate (NaDCC). These give 60 mg/L salt and about 2.5 mg/L free chlorine. The salt raises electrical conductivity by about 130 µS/cm at 25 °C and adds 36 mg/L chloride, far below the usual 250 mg/L taste guideline. The user then bubbles air from the column base with a foot pump for at least five minutes, because undisturbed brine would settle.

**Echo line.** Two 1 mm type 316 stainless wires, 12 mm apart, run the full depth. Their impedance is about 380 Ω in air and 43 Ω in water. Short polyethylene sleeves at 0.30, 0.65, 1.05 and 1.50 m act as unevenly spaced reflectors, so echoes return from several depths. In the working band, attenuation is approximately:

α = (σ/2)√(µ/ε) ≈ 21σ Np/m, with σ in S/m

One full dose therefore multiplies the bottom echo by exp(−2 × 21 × 0.013 × 1.9) ≈ 0.35, largely regardless of the starting conductivity. Total salt mainly sets the bottom echo, while the intermediate echoes and layer reflections reveal strong layering.

**One-bit reader.** A clock chip such as the Si5351 drives the line at 512 frequencies from 10 to 137.75 MHz. A second output, in phase or shifted 90°, clocks a flip-flop that records only whether the line voltage exceeds a threshold. Eight thresholds give 512 × 2 × 8 = 8,192 bits. This one-kilobyte string is used directly as a hypervector, a long binary vector compared by counting differing bits. A bus switch connects the eight columns to one reader. The line resolves only about 14 depth cells, so the extra bits provide noise and fault tolerance, not finer detail.

**HDC release rule.**
1. Compare the scan with stored patterns for empty, falling level, damaged line and uniform water in 40 µS/cm classes C0 to C7, corrected by a thermistor. Reject any scan too far from every pattern as unmixed or faulty.
2. Accept raw water only in C0 to C3 (below 160 µS/cm). Saltier batches, including spray-affected or ash-affected ones, become wash water.
3. Assign each class a random 8,192-bit symbol S. When the plug is inserted, save the raw symbol Sᵢ. After pumping, form q = Sᵢ ⊕ ρ(Sⱼ), where ⊕ is XOR and ρ is a one-bit rotation that preserves order.
4. Compare q with memory M, the bitwise majority of the eight valid transitions (j = i + 3 or i + 4) plus one random tie-breaker.
5. Release if the differing fraction is below 0.43 and the state stays uniform for 60 minutes. Any level rise, plug removal or failed scan revokes release. Release expires after 10 days.

The transition is essential because clean rain after dosing can have the same conductivity as undosed brackish rain. A single reading cannot separate them, but the ordered pair can. For random symbols, a valid pair differs from M by 0.363 on average and an invalid pair by 0.500. The standard deviation is about 0.0055, so the threshold sits about 12 deviations from each. This margin covers memory matching only, not errors in assigning echoes to classes. A half dose moves only one or two classes and fails. The weakest passing dose is about 1.5 mg/L, assuming correct classification.

**Tap interlock.** Column outlets are self-closing couplers. The household has one draw hose with one direct-acting latching valve. A magnet on the hose closes a reed switch identifying the connected column, and the valve opens only for a released batch. An infrared turbidity eye blocks visibly cloudy water. Power loss leaves the valve shut; a plumber-sealed bypass serves emergencies, with boiling or fresh chlorination.

**Role of HDC.** HDC neither catches nor disinfects water. It lets a very cheap, uncalibrated reader make the release decision that this low-cost hardware depends on.

## Physics & Logical Feasibility
At an assumed 1,600 mm/year and 80% capture, the sheet yields 15.4 m³/year, or 42 L/day. A 20 L/day drinking and cooking demand balances at about 62 mm of rain per month. Usable storage of roughly 1,300 L covers 65 rainless days. Longer droughts require rationing, more columns or a second sheet.

At a 70 m/s gust, dynamic pressure is about 3.0 kPa. Eight exposed columns could receive about 20 kN (force coefficient 1.2), while their water weighs 13.5 kN. Weight alone is insufficient, so two rails share the load across eight wall or ground anchors, about 2.5 kN each before safety factors. Estimated electronics use is 130 J/day, giving roughly nine months from three AA alkaline cells.

## Implementation Readiness & Key Constraints
A plausible 30-month programme costs about US$2.5 million (both estimates):
- **Months 0–9:** validate echoes across salinity, temperature, layering, fouling and partial doses; qualify tablets and liners.
- **Months 6–15:** test wind anchorage, leakage, sheet release and disinfection against indicator organisms.
- **Months 15–30:** pilot in Ha'apai and Vava'u with Tongan health authorities, plumbers and schools.

Lines and pails must be made in jigs so factory patterns transfer between columns. At installation, the plumber checks the first dosed batches with a conductivity pen and chlorine strips. Confirmed scans are added to that column's stored patterns by majority vote. The main dependency is reliable class separation using the one-bit reader. If this fails, a conventional calibrated conductivity probe at two depths is the fallback.

## Utility & Purpose
The design serves households whose roof is thatched, rusted, asbestos-based or otherwise unsuitable, and those without room for a round tank. It needs about 1.3 m² of wall-side ground. Users see one lamp per column: raw, treating, ready or wash-only. A small school using 60 L/day would need roughly three sheets and three racks, each rack with its own reader. In smoky or ash-affected areas, the sheet stays furled between rains, the riser removes the first wash, and an optional carbon cartridge treats water after the hose. The system supplies drinking and cooking water, not all domestic use.

## Potential Applications & Impact
Before a cyclone, residents fill the columns, seal the inlets, lower the sheet and store it indoors. Empty sleeves are lashed flat. Capture stops during the storm, when spray would probably contaminate it, but the household keeps its sealed reserve. The sheet can be re-rigged from the ground afterwards, or replaced with any clean potable-contact fabric.

The dose-and-proof unit could also serve relief bladders, clinic tanks and trucked-water containers, provided their geometry and water volume are fixed. More broadly, tagged treatment offers a way to record that a low-cost process happened. The one-bit echo method may suit other tasks where recognising a change matters more than precise measurement, such as detecting leaks or saltwater intrusion.

## Market/Adoption Feasibility (If Applicable)
Estimated volume costs are:

| Item | US$ |
|---|---:|
| Sheet, ropes, toggles | 70 |
| Gutter, riser, header | 55 |
| Eight columns | 136 |
| Echo lines | 24 |
| Rack and anchors | 70 |
| Reader and batteries | 30 |
| Hose, valve, couplers | 35 |
| Pump and first-year tablets | 13 |
| Outer-island freight | 50 |
| **Total** | **483** |

Labour is extra unless households or programmes provide it. The columns pack flat, and plumbers use familiar clamps, pipe and threaded fittings. At 20 L/day, a household needs about 42 tablets annually, estimated at US$8. Adoption depends on reliable tablet supply, spare liners and approval of the electronics as an aid to existing water-safety practice.

## Risk & Counterarguments
The salt proves tablet delivery and mixing, not chlorine strength. Expired tablets or high organic demand could produce a false pass, so sealed dated foil packs and monthly chlorine strips are mandatory. Mild layering may be hard to detect, hence the fixed pumping time. Chlorine does not reliably control *Cryptosporidium*, nor does it remove lead or many organic pollutants; at-risk sites need a suitable filter. Biofilm may shift echoes, rodents may puncture liners, and debris may destroy columns. The tensioned sheet could injure people if released carelessly. Local engineers must verify anchors, and potable-contact, chemical and product-safety approvals remain necessary.

## Open Questions & Future Research Directions
Key questions are how accurately one-bit scans separate 40 µS/cm classes, how fouling changes them, and which reflector spacing best exposes layering. Trials should compare HDC with simple attenuation fitting; HDC should be retained only if it improves fault tolerance or cost. Tablet work must confirm that salt and chlorine dissolve together and remain stable in tropical humidity. Field studies should measure whether people pump, wait and return plugs correctly. An optional future version could squeeze or bubble the column automatically, but added power and moving parts would raise cost and failure risk. Local tablet pressing and liner recycling also merit study.

## Novelty Threshold Justification
**Medium Novelty.** Flexible storage, chlorine tablets, salt tracers, TDR and HDC are individually known. The closest tablet found, US 3276949, includes a salt but, in the search excerpt, no measurement of it. [ECHA test guidance](https://echa.europa.eu/documents/10162/23047722/vol_ii_b_pt1-5_appendix6_en.pdf/fb5b7d28-cc68-4c9f-b35d-3ebd9dff850f) uses salt pulses to time test rigs, with salt dosed separately from disinfectant. The apparently new mechanism has three linked parts: a fixed edible tag in the disinfectant, an inlet-blocking plug that starts a before-and-after record, and an ordered HDC transition code that controls release. The searches found no such combination, but only excerpts were reviewed, so a full patent search is still needed.

## References & Prior Art Checks
- Found by search: US 6553723, US 3276949, EPA Ireland manual, ECHA Appendix 6 and Freeflush (linked above); [WO1996032194](https://patents.google.com/patent/WO1996032194A1/en), chlorine-coagulant tablet; [Ge and Parhi](https://arxiv.org/pdf/2004.11204), HDC classification review; [HDC particle sensing](https://www.nature.com/articles/s41598-026-44705-z).
- From recall, not checked: Nalco TRASAR; TDR probes; low-cost rainwater bags.
- Supplied brief: Tonga Technology Needs Assessment.

**Prior art searched:**
1. Query: "hyperdimensional computing hypervector time-domain reflectometry OR impedance spectrum one-bit sampling liquid water sensing classification". Used: Ge and Parhi; HDC particle sensing. No water-echo HDC match appeared.
2. Query: "patent inert salt tracer combined with chlorine disinfectant tablet conductivity measurement verify dose mixing contact time drinking water batch container". Used: US 3276949, WO1996032194, EPA Ireland, ECHA.
3. Query: "low-cost household rainwater storage flexible bag tube modular wall-mounted vertical columns batch chlorination first flush no roof catchment sheet". Used: US 6553723, Freeflush.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/salt-tagged-chlorine-batches-read-by-echo-hypervectors-for-roofless-island-rainwater-storage)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-salt-tagged-chlorine-batches-read-by-echo-hypervectors-for-roofless-island-rainwater-storage)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-salt-tagged-chlorine-batches-read-by-echo-hypervectors-for-roofless-island-rainwater-storage)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Salt-Tagged-Chlorine-Batches-Read-by-Echo-Hypervectors-for-Roofless-Island-Rainwater-Storage.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Salt-Tagged-Chlorine-Batches-Read-by-Echo-Hypervectors-for-Roofless-Is.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Salt-Tagged-Chlorine-Batches-Read-by-Echo-Hypervectors-for-Roofless-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/RoKCXDrcKIH8dgJ3cCcyxlYOFemqFqHIPyawoVFA_58)
- [View Implementation Guide on Arweave](https://arweave.net/HJAwaNUtW47n7-LlcxwSksJk2o5_IHCqgPaQh8RqZ5Q)

**Suggested Citation:**
> Unpatentable.org (2026). *Salt-Tagged Chlorine Batches Read by Echo Hypervectors for Roofless Island Rainwater Storage.* Defensive Publication Series.
> https://unpatentable.org/innovation/salt-tagged-chlorine-batches-read-by-echo-hypervectors-for-roofless-island-rainwater-storage

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Disaster-Resistant Construction",
  "published": "2026-12-26",
  "arweave_main_tx": "RoKCXDrcKIH8dgJ3cCcyxlYOFemqFqHIPyawoVFA_58",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "HJAwaNUtW47n7-LlcxwSksJk2o5_IHCqgPaQh8RqZ5Q",
  "value_unlocked": "$1.6B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
