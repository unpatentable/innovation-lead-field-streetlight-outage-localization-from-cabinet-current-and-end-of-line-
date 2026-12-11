# Lead-Field Streetlight Outage Localization from Cabinet Current and End-of-Line Voltage

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Smart City Platforms](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=smart-city-platforms)

---

### Why We Invented This Technology
Most cities only learn that a streetlight is dark when a resident files a complaint, because the large majority of the world's roughly 300 million streetlights (my estimate from memory, not checked in this run) have no remote monitoring. Lamps therefore stay dark for weeks or months where people report least, often poorer neighbourhoods, and pedestrians, night-shift workers, women and older people bear the fear, falls and exposure to crime and traffic. Two recent advances open a window: a review of SDGSAT-1 night imagery (Journal of Remote Sensing, September 2026) shows 10 m panchromatic and 40 m colour data make street-level lighting diagnosis feasible, and NightLight (CHI 2025) showed pedestrians' phones can passively map sidewalk illumination. Neither has been turned into outage detection: the satellite use is only floated as a possibility, and a Fall 2026 student analysis of NYC outages and night-time pedestrian crashes found no effect but could only count lamps someone had complained about. If nothing changes, cities keep paying for lighting that is not delivered and repair crews keep following complaints rather than need.

### The Innovation
## Abstract
Most streetlights hang on dedicated low-voltage circuits fed from a street cabinet. This disclosure locates each dark lamp on such a circuit from two ground-level measurement points: a cabinet unit measuring per-phase current and voltage, and one end-of-line unit in the last pole base measuring voltage. A failed lamp removes its current from the cabinet total (zeroth moment) and its current-times-upstream-resistance from the end-of-line voltage drop (first moment). The ratio of the two, normalised by a loop resistance measured continuously with a switched reference load, gives the lamp's position as a temperature-independent fraction of the circuit. The same reference load is the telemetry transmitter. No pole-top hardware is required.

## Background & Prior Work
Per-lamp networked controllers report outages but need a device and a bucket-truck visit at every pole. Cabinet ("segment") monitors infer how many lamps failed from the current deficit, not which. US 8,451,005 notes that group averaging hides a single lamp. Earlier localisation patents put a detection device at each lamp (US 4,580,099), use power-line signalling over the feeder (US 5,095,502), or address series constant-current loops (EP0448358A2). Vehicle-mounted photometry (Kumar et al., 2016) requires night traversal of every street.

In adjacent fields, voltage-profile methods localise electricity theft using meters at many feeder nodes, and single-ended impedance methods localise short-circuit faults. This concept differs in four ways. It uses two terminals only. It targets tens-of-watt negative load steps. It self-calibrates against conductor temperature and inter-device gain drift. It reuses the calibration stimulus as the data link.

## Competitive Landscape & Strategic Edge
Central-management vendors sell one node per luminaire, so residential back-streets are networked last. Imagery approaches (fleet cameras, drones, night satellites) depend on traversal, weather and tree canopy. The blind spot is that the industry treats the lighting cable as a wire, not a sensor. Its resistance gradient already gives every pole a unique electrical address, readable from the two ends. The edge here is roughly two devices per 30–100 lamps, installed by an electrician at ground level in the cabinet and one pole-base compartment. The system reports nightly, independently of complaints, driving patterns or cloud. It also yields energy audit, high-resistance-joint detection and cable-theft localisation at no added hardware cost.

## Core Concept
**Architecture.** A cabinet unit (CU) sits downstream of the existing contactor or photocell. It samples per-phase voltage V_c and current I_c with an energy-metering front end (24-bit sigma-delta, ≥4 kS/s, class-0.5 current transformers) and has an LTE-M/NB-IoT uplink. An end-of-line unit (EU) in the base compartment of the last pole samples the phase-to-neutral voltages V_e with an identical front end. Both use matched thin-film dividers (≤5 ppm/K). The EU contains a 10 W resistive reference load (about 5.3 kΩ at 230 V, 43 mA), a zero-cross-switched triac, a microcontroller and a supercapacitor (about 1 F) that keeps a sleep-mode wake comparator alive through the unenergised day. The EU has no radio, because steel column bases shield RF poorly.

**Lead-field model.** For a radial circuit with cumulative loop resistance R(x) from the cabinet to a tap at x, the magnitude drop is D = |V_c| − |V_e| ≈ Σ_k I_k·R(x_k). Cables of 6–25 mm² are resistance-dominated, so magnitudes suffice and no sub-microsecond phase synchronisation is needed. Define the electrical address ξ_k = R(x_k)/R_L, with R_L = R(L) the full loop resistance. LED drivers are near constant-power, so two voltage-invariant moments follow:

- M0 = P_c = Σ P_k (cabinet active power)
- M1 = D·V̄/R_L ≈ Σ P_k·ξ_k

A lamp j that goes dark gives ξ_j = ΔM1/ΔM0, independent of lamp wattage. In three-phase four-wire circuits with equal conductors (resistance r′ per metre), a failure on phase p changes the three end voltages in the pattern (+2, −½, −½)·I_j·r′·x_j. This identifies the phase and rejects grid fluctuations, which lack that pattern. For branched circuits, each EU s contributes one row of a shared-resistance matrix R_sh(s,k), the resistance common to the paths cabinet→lamp k and cabinet→EU s. A failure is identified by matching Δd/ΔI to the nearest column.

**Self-calibration.** Three mechanisms make ppm-level differencing practical.

1. *Zero-load gain null.* On contactor circuits, the interval between energisation and LED-driver start-up (typically a few hundred milliseconds) carries almost no load current, so |V_e| = |V_c| apart from a constant capacitive offset. Both units record cycle-RMS values over cycles 3–10 and the CU computes the per-phase gain ratio g. On always-energised, individually photocelled circuits the whole day is the null.
2. *Indicator-load normalisation.* The EU keys its reference load at zero crossings. The CU sees the same chips in I_c and regresses D on the chip sequence to obtain R_L = ΔD_ref/ΔI_ref at the present conductor temperature. For 600 m of 16 mm² aluminium (about 1.91 Ω/km per conductor, 2.3 Ω loop) the reference step is about 100 mV. Aluminium's roughly 0.4 %/K resistance drift cancels in ξ.
3. *Shared timebase.* Chips are locked to zero crossings, so CU and EU windows align to the exact mains cycle without GNSS.

**Load-modulation telemetry.** The reference chips are Manchester-coded on-off keying, one chip per half-cycle (50 bit/s at 50 Hz). They carry delta-coded 1-s RMS values of V_e per phase. The CU subtracts the known contribution R_L·Ī_ref from D. Mean dissipation is about 5 W.

**Inference procedure.**

1. Null the gain in the pre-ignition window.
2. Estimate R_L from the chips.
3. Compute M0 and M1 over a fixed window (60–600 s after ignition) and compare with the previous night's values. If ΔM0 exceeds half the smallest lamp power on the circuit, compute ξ_j.
4. Map ξ_j to the pole whose GIS chainage (cumulative resistance fraction, per phase) is nearest, using a Gaussian likelihood. Issue a work order if the posterior exceeds 0.9; otherwise list the top two poles.
5. During the night, any coincident step in P_c and D gives ξ directly from ΔD/(ΔI·R_L). This is immune to slow drift and also locates cycling lamps and partial-module failures.
6. On photocelled circuits, the dusk and dawn switching staircases give a twice-daily roll-call. Each lamp's step yields its ξ, and a lamp absent for three consecutive roll-calls is flagged.
7. Staggered driver start-up after contactor closure provides a partial roll-call where steps are resolvable.

**Resolution.** Position uncertainty is σ_x = σ_D/(2r′·I_j). For 16 mm² aluminium (3.82 mΩ/m loop) and a 40 W lamp (about 0.18 A), adjacent poles 30 m apart differ by about 21 mV, or 90 ppm of 230 V. A design target of σ_D = 4 mV gives σ_x ≈ 6 m (estimate). With three-phase rotation, same-phase candidates are 90 m apart. Heavier cable or lower-wattage lamps degrade resolution proportionally, in which case the output is a ranked two-pole shortlist. Two same-phase failures in one night return ΔM0 ≈ 2P and a centroid; candidate pairs are listed, or a second EU is added.

**Side diagnostics and optional embodiment.** A slow rise of R_L, or a shift in the ξ of lamps beyond a given point, localises a degrading joint. A positive unexplained step localises an unauthorised tap. Loss of the EU carrier bounds a cable break or theft. As an optional embodiment, the same moment equations are applied at the third harmonic, where the common-mode voltage is about 100 times smaller and gain mismatch matters less. The risk is that driver harmonic currents vary with supply distortion.

**Digital-health synthesis.** Three clinical measurement ideas are transferred:

- Electrocardiographic lead-field theory: each remote voltage "lead" measures a projection of the source vector.
- Ankle–brachial and segmental pressure indices: distal-versus-proximal comparison localises an occlusion.
- Indicator dilution: a known injected quantity calibrates the pathway.

## Physics & Logical Feasibility
The method uses only Ohm's and Kirchhoff's laws and superposition on a resistive radial network. Each lamp current flows through the conductors upstream of its tap, so the end-of-line drop is the resistance-weighted sum of lamp currents. Converter white noise is not limiting: about 36 µV/√Hz line-referred (estimate from 100 dB SNR over 4 kHz and a 660:1 divider) averages to microvolts over minutes. The limiting errors are differential gain drift, bounded by the nightly null and by comparing identical post-ignition windows, and non-uniform lamp-power drift. For 0.2 % per-lamp variation over 20 lamps the latter is about 1.5 mV (estimate).

Critical assumptions:

- The lamps are on a dedicated radial lighting circuit with accessible ends.
- Cable route and cross-section records are approximate; the reference load and the first roll-calls refine them.
- The load is predominantly LED. Magnetic-ballast HID lamps lack the pre-ignition null and constant-power behaviour and need an empirically fitted voltage exponent.

## Implementation Readiness & Key Constraints
All components are commodity parts: metering front ends, triacs, supercapacitors and LPWAN modems.

- **Months 0–4:** bench validation on a resistor-ladder cable emulator with 20–30 commercial LED drivers. Measure σ_D, pre-ignition window length and step-collision statistics.
- **Months 4–12:** pilot on about 10 circuits covering single-phase, three-phase and branched layouts, with ground-truth patrols.
- **Months 12–24:** firmware hardening, IEC 61010 measurement-category compliance, and export to asset and work-order systems (TALQ-compatible management software, Open311).

Constraints:

- EU wake-up must occur within a few mains cycles.
- Driver start-up timing varies across models.
- GIS cable records are of uneven quality.
- Lamps tapped individually from utility secondaries, common on North American wood poles, are out of scope without further sensing.
- Installation needs a qualified electrician but no aerial lift.

## Utility & Purpose
The system gives lighting owners a nightly, complaint-independent list of dark lamps by pole number. This removes the reporting bias that leaves outages longest where residents report least. Beneficiaries are municipalities and utilities with un-networked legacy circuits, maintenance contractors who can skip scouting patrols and dispatch directly, and residents of under-reporting districts. Immediate use cases are outage dispatch, verification of repair completion (the lamp's step reappears), performance-contract auditing, and early warning of joint degradation and cable theft. Because it reads electrical behaviour, not imagery, it collects no personal data.

## Potential Applications & Impact
The two-terminal moment method generalises to any radial string of small constant-power loads. Examples are tunnel and car-park lighting, parallel-fed airfield and port lighting, illuminated signage, catenary and festoon systems, EV-charger strings and rural LV spurs. As an enabling technology it gives each un-networked luminaire an electrical address, so asset inventories can be reconciled against reality ("ghost" and unrecorded lamps appear as missing or extra steps). It also provides per-lamp wattage for unmetered-supply billing. In research, circuit-level longitudinal data would support lamp-survival and driver-reliability studies and equity audits of outage duration. In the longer term, the load-modulation channel and lead-field formalism could turn other passive LV cables into distributed sensors without communications hardware at every load.

## Market/Adoption Feasibility (If Applicable)
Estimated hardware cost is €150–300 for the CU and €30–60 for the EU. For a 50-lamp circuit that is under €10 per lamp installed (estimate), far below per-pole controllers plus lift time. Adoption is path-compatible: nothing changes at luminaires, photocells or contactors, and outputs feed existing work-order systems. Barriers are inconsistent cable records, mixed HID/LED circuits during conversion, and procurement habits oriented to per-node platforms. Enablers are the near-complete LED conversions under way, cheap metering chips, LPWAN coverage and regulatory pressure for outage-response reporting. Open publication lets any manufacturer of cabinet monitors add the end-of-line unit.

## Risk & Counterarguments
The weakest claim is ppm-level differential stability in field enclosures. If σ_D exceeds about 10 mV, localisation degrades to ±1–2 poles on single-phase circuits with heavy cable. Other risks:

- Drivers with negligible start-up delay remove the nightly null.
- Near-simultaneous photocell steps merge.
- Multi-branch trees need extra EUs.
- Corroded joints or neutral faults distort ξ, although this is itself diagnostic.
- Adaptive dimming alters the moments outside the reference window.
- The reference load adds about 20 kWh per year per circuit and some heat in the pole base.

A critic may call this theft-location mathematics applied to lighting. The reply lies in the two-terminal self-calibrating instrumentation and the tens-of-watt sensitivity. Safety and metrology approvals apply.

## Open Questions & Future Research Directions
- Measured distributions of driver start-up delay and residual pre-ignition current across commercial models.
- Achievable σ_D over seasons.
- Optimal EU placement on trees, as an observability problem on R_sh.
- Bayesian fusion of roll-call, event and night-to-night evidence.
- Field validation of the harmonic lead-field channel.
- Robustness to autonomous dimming schedules.
- Extension to lamps fed from shared utility secondaries, using smart meters as additional voltage leads.
- Whether reference-load chips can carry downlink-free firmware-less configuration.
- Open datasets pairing ξ estimates with patrol ground truth, for benchmarking.

## Novelty Threshold Justification
**Medium Novelty.** The closest art is of four kinds: cabinet monitors that count failures (the limitation is stated in US 8,451,005), per-lamp-module localisation (US 4,580,099), multi-meter voltage-profile theft localisation (https://www.researchgate.net/publication/316549348_Power_Theft_Localization_using_Voltage_Measurements_from_Distribution_Feeder_Nodes), and single-ended fault location. The three searches run found no disclosure of the following for lamp outages:

1. Zeroth and first current-moment localisation from one cabinet unit and one end-of-line voltage unit.
2. Pre-ignition zero-load gain nulling.
3. Ratiometric position normalised by a switched reference load.
4. That same load serving as the zero-cross load-modulation telemetry link.
5. Dusk-staircase roll-call.

Voltage-drop load localisation in general is known; the novelty resides in this specific combination.

## References & Prior Art Checks
- US 4,580,099: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4580099
- US 5,095,502: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5095502
- US 8,451,005: https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8451005
- EP0448358A2: https://patents.google.com/patent/EP0448358A2/en
- Single-end fault-location overview: https://www.researchgate.net/publication/228728337_An_Overview_to_Fault_Location_Methods_in_Distribution_System_Based_on_Single_End_Measures_of_Voltage_an_Current
- Kumar et al., "Urban Street Lighting Infrastructure Monitoring Using a Mobile Sensor Platform," IEEE Sensors Journal, 2016 (recall).
- Malmivuo & Plonsey, *Bioelectromagnetism*, 1995 (recall).

**Prior art searched:**
1. "street lighting circuit locate individual failed lamp from feeder pillar using end-of-line voltage drop and feeder current change patent". Used: US 4,580,099; EP0448358A2.
2. "streetlight outage detection group cabinet current monitoring identify which lamp failed without per-lamp controller non-intrusive load monitoring". Used: US 8,451,005; US 5,095,502.
3. "locating load or theft position along low-voltage feeder from ratio of end-of-line voltage step to feeder current step, reference load injection, public lighting circuit lamp failure localization". Used: the theft-localisation paper and the fault-location overview.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/lead-field-streetlight-outage-localization-from-cabinet-current-and-end-of-line-voltage)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-lead-field-streetlight-outage-localization-from-cabinet-current-and-end-of-line-voltage)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-lead-field-streetlight-outage-localization-from-cabinet-current-and-end-of-line-voltage)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Lead-Field-Streetlight-Outage-Localization-from-Cabinet-Current-and-End-of-Line-Voltage.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Lead-Field-Streetlight-Outage-Localization-from-Cabinet-Current-and-En.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Lead-Field-Streetlight-Outage-Localization-from-Cabinet-Current-and-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/QR4nBzjscMLhBEOLNHlVViQdypcjZ_XdrZSirzzJUJc)
- [View Implementation Guide on Arweave](https://arweave.net/r9EDdQuQE_ks166DPzGOeOjiDmrMw35m5MBCcwvPnDA)

**Suggested Citation:**
> Unpatentable.org (2026). *Lead-Field Streetlight Outage Localization from Cabinet Current and End-of-Line Voltage.* Defensive Publication Series.
> https://unpatentable.org/innovation/lead-field-streetlight-outage-localization-from-cabinet-current-and-end-of-line-voltage

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Smart City Platforms",
  "published": "2026-12-11",
  "arweave_main_tx": "QR4nBzjscMLhBEOLNHlVViQdypcjZ_XdrZSirzzJUJc",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "r9EDdQuQE_ks166DPzGOeOjiDmrMw35m5MBCcwvPnDA",
  "value_unlocked": "$14B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
