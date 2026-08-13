# What the February 2026 Starcloud orbital data center filing discloses, and what it does not

A field-by-field read of Starcloud's FCC application for a constellation of up to 88,000 satellites, with the arithmetic that follows from the numbers the company disclosed.

**Filing:** SAT-LOA-20260202-00073, call sign S00803
**Applicant:** Starcloud, Inc., Redmond, Washington
**Filed:** February 4, 2026. Accepted for filing March 13, 2026.
**Documents reviewed:** Narrative, Technical Attachment (Attachment A), Orbital Debris Assessment Report (Attachment B), Waiver Requests, Schedule S

---

## Summary

Three things came out of reading the filing.

**1. The filing never states satellite mass or power.** Not in the narrative, not in the technical attachment, not in the ODAR, not in Schedule S. The only quantitative statement about the physical spacecraft anywhere in the application is an area-to-mass ratio of 0.221 m²/kg. A constellation intended to host large-scale AI compute is described without disclosing how much mass or how much power that involves.

**2. Starcloud asked to be released from the deployment milestones and the surety bond.** The waiver requests seek relief from Section 25.164, which requires 50% deployment within six years and 100% within nine, and from Section 25.165, the surety bond that enforces those deadlines and caps at $5 million. The argument is that the company seeks its license outside a processing round, disclaims priority status, and therefore cannot warehouse anything.

**3. At the disposal reliability Starcloud commits to, the failed satellite population is a fleet, not an exception.** The ODAR commits to a disposal success probability of at least 0.99 per satellite. Across 88,000 satellites that implies roughly 880 that do not dispose successfully. The ODAR states that a failed satellite at the top of the requested altitude range decays passively in 16.2 years. Schedule S gives an operational lifetime of 5 years. A satellite that fails at 850 km therefore remains in orbit as junk which needs to be avoided by other satellite's roughly three times longer than it was designed to work.

---

## What the filing proposes

Starcloud is asking to launch and operate a constellation of up to 88,000 satellites acting as a distributed data center for AI training and inference. The satellites would fly in sun-synchronous orbits between 600 and 850 km, in shells spanning up to 50 km each, with a nominal 06:00 crossing time. A 06:00 crossing puts the constellation along the day-night terminator, in near-continuous sunlight with almost no eclipse. The Technical Attachment states plainly that without the near-continuous sunlight of these orbits the system is not economically viable at scale.

Communications are almost entirely optical. Starcloud plans to route traffic over laser links to third-party constellations including Starlink, Amazon LEO, Terrawave and Kepler, subject to commercial arrangements, and those networks would carry the traffic to the ground. The Ka-band spectrum the filing actually requests, 18.8 to 19.3 GHz downlink and 28.6 to 29.1 GHz uplink, is for backup telemetry, tracking and command only, on a non-interference and unprotected basis.

## What the filing discloses about the spacecraft

Very little, and this is a function of the rules rather than an oversight. Part 25 governs spectrum. The application is thorough about antenna gain, EIRP density, power flux density limits and beam contours, because those are what the Commission requires. Physical spacecraft parameters are largely outside that scope.

The full set of quantitative spacecraft disclosures in the application:

| Field | Value | Source |
|---|---|---|
| Operational lifetime | 5 years | Schedule S, S1c |
| Area-to-mass ratio after disposal | 0.221 m²/kg | ODAR |
| Passive decay time, failed satellite at 850 km | 16.2 years (DAS v3.2.6) | ODAR |
| Disposal success probability | at least 0.99, design target above 0.999 | ODAR |
| Collision probability with large objects | below 0.001 over mission lifetime | ODAR |
| Loss of control from small debris or meteoroids | below 0.01 per satellite | ODAR |
| Reentry casualty risk | below 1e-4 per spacecraft | ODAR |
| Surviving component kinetic energy | none above 15 joules | ODAR |
| Smallest spacecraft dimension | greater than 10 cm | ODAR |
| Ka-band transmit antenna gain | 40 dBi at boresight | Technical Attachment |
| Minimum elevation angle | 30 degrees | Technical Attachment |

Fields absent from the entire application: dry mass, power per satellite, radiator area, solar array area, payload compute capacity, deployment schedule, and satellites per launch.

The absence of mass is worth attention, because the ODAR states that the area-to-mass ratio was calculated using the dry mass of the vehicle and its average cross-sectional area per NASA-STD-8719.14C. Starcloud computed the ratio from a mass figure it holds and did not publish. The ratio is the constraint that remains: estimate one side and the other follows.

## The waiver requests

Starcloud asks for three waivers. Together they are the most informative document in the filing, because they show which obligations the company considers inapplicable and why.

**Processing round procedures.** Sections 25.156 and 25.157 ordinarily route NGSO-like applications through a modified processing round, which exists to keep one operator from foreclosing later entrants in a frequency band. Starcloud asks to skip it, arguing that a system relying primarily on optical links has minimal RF demand and accepts non-interference, non-protected status, so it cannot preclude anyone. The filing cites Iridium, O3b, Space Imaging and Lockheed Martin as precedent for waiving processing round requirements where entry is not foreclosed.

**Milestones and surety bond.** Section 25.164 sets a six-year deadline for 50% deployment and a nine-year deadline for 100%. Section 25.165 enforces this with an escalating bond capping at $5 million. Starcloud asks to be released from both. The reasoning: because it seeks a license outside a processing round, it explicitly disclaims priority status, so the warehousing concern the rules address is not implicated. The filing also points to the Commission's own recent observation that there is little benefit to bonding systems that receive no particular priority, and to its proposal to exempt non-processing-round systems from bonds and milestones entirely.

**Schedule S formatting.** Starcloud states that the Schedule S software cannot accommodate its design, specifically that it prevents entry of uplink and downlink beam channels, and that documenting every combination of orbital plane and antenna gain would produce an unmanageably large dataset. In place of an exhaustive list it supplies two representative orbital planes bounding the operational range, TX1 at 600 km and TX2 at 850 km.

That third waiver explains the satellite counts in Schedule S. Section S3 reports 2 simultaneously operating satellites, 2 deployed during the license term, and 2 orbital planes, with an orbit epoch of April 1, 2024. Those figures are not an undisclosed inconsistency with the 88,000 in the narrative. They are the two representative planes the waiver describes, and the company requested permission for exactly this treatment.

What remains worth recording is narrower. The structured, machine-readable record for a proposed 88,000-satellite system contains the number 2, and the applicant had to request a waiver because the form cannot represent a constellation of this size. Anyone reading Schedule S data without also reading the waiver attachment would draw the wrong conclusion about this system, and any automated process consuming that field could do the same.

## The disposal arithmetic

The ODAR treats a failed satellite as a single-satellite contingency and illustrates it with a decay chart for one spacecraft. At the constellation scale the application requests, the contingency is a standing population.

| Disposal success rate | Failed satellites out of 88,000 |
|---|---|
| 0.99 (committed floor) | 880 |
| 0.999 (stated design target) | 88 |

Each of those, at the worst-case altitude in the requested range, stays in orbit for about 16.2 years without the ability to maneuver. Operators of nearby satellites carry the avoidance burden for the full duration.

Failed satellites are not a ground hazard. The ODAR commits to design for demise, with no surviving component reaching the surface above 15 joules and casualty risk below 1 in 10,000. The concern is orbital congestion, not reentry.

Three pieces of context are important to interpreting the filiing.

The 16.2 year figure is the worst case at 850 km. Starcloud requested a range from 600 to 850 km, and atmospheric density at the bottom of that range is high enough that decay is considerably faster. The filing does not say how the constellation splits across shells, so the population cannot be weighted.

The 880 figure uses the floor Starcloud commits to rather than the target it states. At the target the number is 88.

88,000 is an upper bound the company requested, not a deployment plan.

## Open questions

**Does disclaiming spectrum priority address the scarcity that matters here?** Starcloud's waiver argument rests on minimal RF demand and non-protected status. That speaks to spectrum. The resource this system depends on is a narrow band of dawn-dusk sun-synchronous shells between 600 and 850 km, which the filing itself identifies as necessary for viability. Whether the processing round framework is the right instrument for that, and whether anything else is, is not addressed in the filing and is not resolved here.

**What is the deployment path?** The company had one satellite in orbit at the time of filing, Starcloud-1, launched November 2025. The application cites $13.1 billion in letters of interest from hyperscale cloud operators and points to the speed of the Starcloud-1 mission as evidence of execution. No deployment schedule, launch cadence, or satellites-per-launch figure appears in any reviewed document, and the filing seeks release from the milestone deadlines that would otherwise impose one.

## What this is not

The method here is not new. Taking an operator's stated failure rate and extrapolating it across a proposed constellation is standard practice in FCC oppositions. Viasat ran the same calculation against SpaceX in 2021, deriving a 22.8 percent lifetime failure rate from an observed 1.9 percent, and Viasat, Kepler, Kuiper and Pacific Dataport all objected on orbital debris grounds in that proceeding. Payload published a comparison of the Starcloud and SpaceX orbital data center filings in February 2026.

What this repository adds is a field-level record of one filing, with the arithmetic shown and the source of every number identified, for a filing that is still pending.

## Method

Anyone can reproduce this in about an hour.

FCC space station applications live in ICFS, which is separate from CORES, the registration system, and from ECFS, which holds rulemaking comments. ICFS quick search is not full text, so searching by topic returns nothing. Search by file number or applicant name instead, and get the file number from trade press coverage.

The application summary page lists every attachment. The narrative, technical attachment, ODAR and waiver requests are PDFs. Schedule S has an HTML view that renders in the browser and is worth reading closely, because it is the structured record.

Read the waiver requests before drawing conclusions from anything else. Waivers name the rules the applicant considers inapplicable, and they frequently explain anomalies elsewhere in the filing. The satellite counts in this Schedule S look like a contradiction until the third waiver explains them.

## Sources

All primary documents are attachments to SAT-LOA-20260202-00073 in the FCC International Communications Filing System.

- Orbital Data Center LOA - Narrative.pdf
- Orbital Data Center LOA - Technical Attachment.pdf
- Orbital Data Center LOA - ODAR.pdf
- Orbital Data Center LOA - Waiver Requests.pdf
- Schedule S - DRAFT-SAT-LOA-20260202-00073

Secondary references for context on the Viasat precedent and on coverage of the filing are listed in [`sources.md`](sources.md).

## Data

[`data/starcloud-disclosed-fields.csv`](data/starcloud-disclosed-fields.csv) contains every quantitative field found in the application, the value, the source document, and whether the field was disclosed or absent.

---

Compiled by Logan Lee, August 2026. Corrections welcome via issue.
