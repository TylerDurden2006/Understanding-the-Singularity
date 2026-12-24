---
title: Grid, Electricity & Internet Shutdown: Consolidated
aliases:
  - Grid Consolidated
  - Blackout Consolidated
  - Electricity and Internet Shutdown Reference
tags:
  - blackout
  - grid-failure
  - internet-shutdown
  - telecom
  - emp
  - off-grid
  - consolidated
created: 2026-11-25
status: consolidated-reference
consolidated_from:
  - "01-Productivity/1-Strategy/What's-Coming/GRID FAILURE & INTERNET SHUTDOWN — MASTER PREPAREDNESS PLAYBOOK.md"
  - "03-Knowledge/4-Sovereignty-and-Endgame/BLACKOUT - Complete Vault Dossier.md"
  - "01-Productivity/1-Strategy/What's-Coming/BLACKOUT — SOLO SOVEREIGN PREPAREDNESS PLAN.md"
  - "01-Productivity/1-Strategy/What's-Coming/DoD-DoW-FORTRESS-90-Day-Blackout-Preparedness.md"
  - "01-Productivity/1-Strategy/What's-Coming/INTERNET SHUTDOWN, OFFLINE ARK & LOW-TECH SELF-RELIANCE PLAN.md"
---

# GRID, ELECTRICITY & INTERNET SHUTDOWN: CONSOLIDATED

This file merges five vault documents on electricity loss, grid collapse, telecom shutdown and EMP into one reference. It keeps the engineering numbers and the operating procedures from the originals, and it names which source each part came from. Where the sources disagree, both positions are shown rather than averaged.

**Scope boundary.** Electricity, grid physics, internet and telecom shutdown, EMP and CME, offline knowledge, and the power side of household survival. Bank runs, capital controls and cyber attacks on payment rails live in `CYBER ATTACKS ON BANKS — CONSOLIDATED.md`. Riots, crowd dynamics and martial law live in `CIVIL UNREST — CONSOLIDATED.md`. Water, calories and medical depth stay in `FAMINE — SOLO SOVEREIGN PREPAREDNESS PLAN.md`.

---

## How to read the claim tags

Every load-bearing claim carries one tag.

| Tag | Meaning |
|---|---|
| `[V]` | Verified against a primary or official source |
| `[A]` | Asserted by a named author or outlet, not independently verified |
| `[S]` | Scenario postulate. Treated as a planning assumption, with no probability claim |

Two stances exist in the source corpus and both are preserved here.

- **Literal-scenario stance.** The `SOVEREIGN SURVIVAL & POWER — MASTER INDEX` declares that every documented threat is treated as an inevitable upcoming phase and that probability is not debated. Material written from that stance is marked `[S]`.
- **Calibrated stance.** The `ECONOMIC SOVEREIGNTY — MASTER INDEX` records that ten of eleven checkable dated forecasts in the corpus failed, and the `WAR & COLLAPSE FORECAST` separates what is evidenced from what is asserted. Material from that stance is marked `[V]` or `[A]`.

§10 holds the conflicts in the open. Read it before acting on any date or probability.

---

## §0. One-page answer

A grid outage is a water outage, a communications outage, and a cash outage arriving together. The order is predictable.

1. **Power disappears first.** Lighting, lifts, traffic signals, petrol pumps and card terminals.
2. **Water follows within hours.** Municipal booster pumps lose head pressure. Upper floors lose supply and toilets stop flushing.
3. **Cellular dies in four to eight hours** in Indian cities once tower batteries and diesel run out.
4. **Cash and payment rails fail** when ATMs and UPI switches lose power or connectivity.
5. **Spoiled food, sewage, and heat or cold** cause most of the harm after the first three days.

The countermeasures that matter, in order of life-safety per rupee:

- Water storage and a way to treat water
- Light that does not burn, and a radio that receives
- Power for a phone, a lamp and a medical device
- Cash in small notes
- A plan for heat and for cold
- A dry toilet that does not poison the room

Everything else, including 90-day stockpiles, is depth built on top of those six.

`[S]` planning assumption: a multi-week wide-area outage is possible and cannot be ruled out. `[V]` calibration: the realistic distribution is hours to weeks, with a small tail of multi-week events. Build in tiers and do not invert the order.

---

## §1. Threat model: five interlocking vectors

> **Source:** `GRID FAILURE & INTERNET SHUTDOWN — MASTER PREPAREDNESS PLAYBOOK §1` (primary)
> **Stance:** literal-scenario · **Claim class:** `[S]` for mechanisms, `[A]` for attributed reporting

The four infrastructure archetypes below are not alternatives. They arrive together, and a plan that handles one and not the others fails.

```
┌──────────────────┬──────────────────┬───────────────────┬────────────────────┐
│ ELECTRICAL GRID  │ TELECOM/INTERNET │ FOOD & LOGISTICS  │ CIVIL ORDER /      │
│    BLACKOUT      │     BLACKOUT     │     BLACKOUT      │  CROWD BLACKOUT    │
├──────────────────┼──────────────────┼───────────────────┼────────────────────┤
│ Transmission     │ State censorship,│ JIT 72h supply-   │ Collapse of social │
│ trip cascades,   │ Section 144, cut │ chain failure,    │ deterrence, looting│
│ freeze, EMP/CME, │ fiber, 4–8h BTS  │ ammonia/cold-chain│ behind the veil of │
│ SCADA/substation │ battery drain,   │ loss, municipal   │ urban darkness     │
│ destruction      │ UPI/cloud drop   │ pump stoppage     │                    │
└──────────────────┴──────────────────┴───────────────────┴────────────────────┘
```

### Vector 1: SCADA intrusion and cloud collapse

December 2015 in Ukraine is the working precedent: a coordinated intrusion opened distribution breakers and bricked serial-to-Ethernet converters. By 2024–2026, FBI briefings reported hostile actors pre-positioned inside civilian power and water SCADA networks, waiting rather than stealing. Separately, centralized cloud and authentication outages paralyse banking switches, airline dispatch, petrol pump terminals and hospital records within minutes. `[A]`

Cascade timing in an Indian city `[S]`:

| Time | Event |
|---|---|
| T+0 min | HVAC, lifts, traffic lights, petrol pumps, UPI and ATM settlement switch off |
| T+2–6 h | Cell tower UPS batteries deplete. Data collapses first, then voice. Booster pumps lose head. Taps run dry |
| T+24–72 h | Hospital and telecom diesel tanks empty. Refrigeration fails. Sewage lift stations back up |

### Vector 2: FORTRESS and the civilian abandonment asymmetry

The DoD/DoW **FORTRESS** program (*Federal Operations for Resilience, Troop Resources, Energy Supply and Survivability*) was established by memorandum from the Secretary of War on 2026-09-30. `[V]` Five pillars: energy independence; supply-chain and defence-industrial resilience; strategic defence reserve; installation hardening with cyber and counter-drone resilience; resilience in space, spectrum, comms and GPS-denied navigation.

Reported 90-day requirement: internal documents reviewed by Fox News Digital on 2026-10-25 state that every major CONUS installation should sustain essential operations independently for at least 90 days. `[A]` The figure was **not** in the public 30 September announcement. No public signatory, budget, or compliance date exists. Overseas bases are excluded. A senior official said needs are still being assessed across roughly 500 bases. *Air & Space Forces Magazine* noted full execution could take decades. `[V]`

The asymmetry is the operational point. A base holds 90 days. The town outside the gate holds about three days of diesel. Commercial ports and rail are explicitly outside FORTRESS protection. `[A]`

### Vector 3: EMP, CME and directed energy

Three mechanisms produce the same outcome through different physics:

- A Carrington-scale X-class solar flare or coronal mass ejection
- A high-altitude nuclear EMP
- Covert directed-energy or scalar surges

Extra-high-voltage transformers suffer irreversible winding burnout. Replacement EHV step-up transformers are custom-fabricated overseas and take 12 to 24 months or more. At that point the outage stops being a 72-hour inconvenience and enters the *One Second After* curve, where unshielded solid-state electronics fail and urban mortality climbs over twelve months. `[S]` citing `[A]` fiction.

Soviet Pamir magnetohydrodynamic generators, documented in vault entry `5.35-Part-03-PF-736`, burn solid rocket propellant seeded with cesium or potassium salts through magnetic fields to produce 15 to 100 MW pulses. Coupled to high-power microwave horns, portable MHD systems induce kilovolt transients in overhead lines, burning transformer coils with no kinetic signature. `[A]`

### Vector 4: Regional kinetic trigger

`[A]` News18 Punjab reported a state-wide blackout and air-raid mock drill scheduled for 27 November at 20:00 across every district, managed by DC offices, civil defence, fire and rescue, and traffic police. Protocol: a two-minute air-raid siren, mandatory lights-out paired with backend substation cutoffs, police traffic halts, and casualty and shelter routing.

Combined with Section 144 and the Temporary Suspension of Telecom Services Rules, Indian authorities routinely cut mobile data and power feeders during security escalations. A household plan must work through both a state-enforced drill and a real kinetic blackout.

### Vector 5: Emergency seizure and smart-meter control

Under declared emergencies the state asserts legal monopoly over grid power, fuel and broadcast media, via instruments such as EO 10995 (communications) and EO 10997 (electric power, petroleum, gas). `[A]` citing Rivera, *Final Warning*, Ch. 9, pp. 449–450. Free analog appliances are replaced with IoT smart meters capable of throttling or disconnecting a household remotely. `[A]` citing Icke, *The Answer*.

The countermeasure is physical independence: circuits that do not depend on the meter at all. See §6.5.

---

## §2. Grid physics and cascade mechanics

> **Source:** `GRID FAILURE §2` and `BLACKOUT - Complete Vault Dossier §2, §4, §5` (corroborating)
> **Stance:** calibrated · **Claim class:** `[V]` for the physics and the cited reports

### 2.1 The laws that govern the system

- **Energy cannot be queued.** Unlike internet traffic, electrical energy is not buffered or packet-switched. It flows over all available parallel paths in inverse proportion to impedance, so losing one line instantly redistributes current to its neighbours. (Kirchhoff's current and voltage laws.)
- **Instantaneous equilibrium.** Generation must equal consumption plus losses every fraction of a second. Frequency stays locked at 50 Hz in India and Eurasia, 60 Hz in North America. A deviation of 0.5 Hz trips automated protective relays to save turbines from mechanical destruction.
- **N-1 criterion.** A grid must stay within emergency limits after losing its single most important element. Single faults rarely black out a city. Cascades need two or more near-simultaneous outages, or a compound stress condition that trips protection in sequence.
- **Power-law tail.** Large-blackout frequency follows a power law, not a Gaussian (Dobson, Hines, Carreras). Economic pressure pushes utilities to run near critical margins. Mitigating small blackouts can mask stress and raise the tail risk of a catastrophic one. `[V]`

### 2.2 What actually causes large blackouts

- **Weather dominates.** NERC's 2025 State of Reliability names hurricanes, ice and wind storms, and extreme heat as the leading cause of large, long outages. `[V]`
- **Non-weather causes are about one third.** Human error, equipment failure, supply shortage, vegetation contact, software error, and rarely deliberate attack. `[V]`
- **The 2003 Northeast Blackout** is the canonical compound failure: tree contact plus inadequate vegetation management plus software alarms that failed. It took down 508 generating units and cut power to 50 million people. The FERC/NERC report repeatedly cites "inadequate system understanding". `[V]`
- **Emerging risks.** Data-centre load growth, inverter-based resource ride-through instability, and geomagnetically induced currents during solar storms. NERC recorded elevated GIC and harmonics during 2024 storms. The 1989 Hydro-Québec collapse is the historical precedent. `[V]`

### 2.3 Two-stage cascade

| Stage | Duration | Mechanics | Human control |
|---|---|---|---|
| Fast transient | Milliseconds to tens of seconds | Transient instability, line overload, low voltage and frequency, phase-angle divergence, loss of synchronism, islanding, relay propagation | **None.** Pure physics and relays. Operators cannot intervene in time |
| Slow operator | Minutes to hours | Manual and automatic load shedding, island stabilisation, redispatch, black-start attempts | Operators try to save generators and prevent total collapse |

### 2.4 The 53% utilisation paradox

The grid runs at roughly **53% average asset utilisation** because transmission lines use static worst-case thermal ratings, typically 95°F ambient with zero wind. `[V]` citing Ben Hilborn of Elastic Energy and a Duke Energy multi-year study.

High current causes I²R heating. Conductors expand, sag toward the ground, and arc into unpruned trees. That is the exact 2003 Ohio trigger. **Dynamic Line Rating** uses edge sensors tracking real-time wind, ambient temperature and sag, and can roughly double capacity on existing corridors without new permitting. `[V]`

### 2.5 Winter Storm Uri: the anatomy of edge blindness

February 2021, Texas. `[V]`

- More than **20 GW** of un-winterised gas, thermal and wind generation was knocked out.
- ERCOT came within **4 minutes 37 seconds** of frequency collapse below **59.4 Hz**. A full trip would have required weeks to months of black-start recovery.
- Lacking granular edge visibility, utilities could not drop circuits containing hospitals or water plants. They failed to rotate 45-minute rolling outages, leaving non-exempt neighbourhoods dark for **20 to 70 continuous hours**.
- Sub-freezing cold burst plumbing, disabled municipal water for millions, and caused **more than 200 civilian hypothermia deaths**.

### 2.6 Unified dependency cascade

```
[T+0 to 4 h — Initial drop]
  Lighting, HVAC, traffic signals, lifts, petrol pumps, UPI/POS fail
  Fridge warming begins (safe under 4 h if closed)
  Cell towers on battery (2–8 h; urban India often 4–6 h)
  Overhead water towers hold gravity pressure; depletion starts

[4 to 24 h — Pressure and signal loss]
  Refrigerators exceed 4°C; meat and dairy begin spoiling
  Tower batteries exhaust; diesel backup fails or cannot refuel under curfew
  Booster pumps lose power; upper floors lose water and flush

[Days 1 to 3 — Panic phase, cash and water cliff]
  Freezers thaw (half-full ~24 h; packed full ~48 h)
  ATMs, card rails, underground fuel pumps go dark
  Hospital and telecom 72-hour diesel tanks run dry
  Grocery shelves stripped; highway jams
  THE 72-HOUR MISSED MEAL THRESHOLD: populations deviate sharply
    after three consecutive days without food

[Days 3 to 14 — Systemic failure]
  Municipal water collapses; untreated sewage overflows lift stations
  Boil-water orders become universal
  Refrigerated medicines degrade
  Thermal exposure dominates mortality
  Days 8–14: urban food gone; police stop responding to property crime

[Weeks 2 to 8 — Extreme scarcity]
  JIT food logistics freeze; refineries and pipeline compressors stall
  Days 14–21+: starvation dynamics, black markets, severe disorder

[Beyond 8 weeks — Tail risk]
  Permanent de-industrialisation risk if EHV transformers are destroyed
  Replacement fabrication: 12–24+ months
```

---

## §3. FORTRESS, civilian benchmarks and confidence calibration

> **Source:** `GRID FAILURE §3` (primary) · `DoD-DoW-FORTRESS-90-Day-Blackout-Preparedness` (corroborating)
> **Stance:** calibrated · **Claim class:** `[V]` for published guidance, `[A]` for reporting

**Calibrated bottom line.** For most households the realistic threat is an outage lasting hours to weeks, with a small non-zero tail of multi-week wide-area events. Strategy must be tiered and reversible: cheap high-leverage basics first, then depth, then community. The 90-day tier mirrors the reported US military base standard. It is **not** an official household mandate. `[V]`

### 3.1 Official civilian benchmarks

| Source | Recommendation | Operational notes |
|---|---|---|
| Ready.gov (power outages) | Inventory electric-dependent needs; alternate power and batteries; one flashlight per person; generator outdoors at least 20 ft; food-safety rules; medical-device plan | "Several days" baseline; heavy emphasis on CO poisoning prevention |
| CDC (water emergency) | At least 1 gal per person per day for 3 days, aim for 2 weeks; boil 1 min (3 min above 6,500 ft) or disinfect | Cannot treat fuel, toxic or radioactive water |
| American Red Cross | Kit, plan, alerts; store food and water for at least 2 weeks; medical and pet planning; thermal plan; surge protection | Most actionable federal-adjacent household framing |
| DoD Military OneSource | Five-question plan and kit for a minimum of 72 hours: 1 gal/day water, 3-day food, meds, radio, flashlight, mask, sheeting, documents, cash | Written for service members and families |
| Oregon OEM "2 Weeks Ready" | Self-sufficient for at least 2 weeks; 1 gal/person/day split 0.5 drinking, 0.25 cooking, 0.25 hygiene | Jurisdictional benchmark past 72 hours |
| CNA civil defence report (Aug 2026) | Household self-sufficiency of 14 days; 72 hours judged inadequate | Names nation-state and hybrid threats; cites Sweden, Finland, Switzerland, Singapore, Taiwan; warns telecom lacks robust backup |

### 3.2 Household risk matrix

| Scenario | Likelihood | Impact | Reversibility | Implication |
|---|---|---|---|---|
| Short outage, hours to 1 day | High | Low | High | Covered by Tier 1 |
| Multi-day outage, 2–7 days | Moderate | Moderate | Moderate | Standard design case |
| 1–2 week regional outage | Low–Moderate | High | Low | **Minimum serious civilian target (Tier 2)** |
| Multi-week wide-area outage | Low | Very High | Very Low | Tail risk; 90-day depth has diminishing return per dollar |
| Water contamination without power loss | Moderate | Moderate | Moderate | Boil-water advisories correlate with blackouts |

The marginal life-safety value of the first two weeks far exceeds weeks three to twelve. Do not chase 90-day depth before a solid 72-hour and 14-day baseline exists.

### 3.3 Key judgments and what would flip them

| Judgment | Confidence | Flip condition |
|---|---|---|
| DoD 90-day posture is a systemic-risk signal, not a household mandate | High | A DoD/DHS directive explicitly advising households to stock 90 days |
| 2-week supply is the right civilian baseline | High | Federal guidance shifting to 30+ days, or credible evidence of rising multi-week probability |
| Water is the binding constraint ahead of food | High | Evidence of universal backup power and treatment redundancy in municipal water |
| Build Tier 1 → Tier 2 → Tier 3 strictly in order | High | A credible imminent threat of a long-duration event in your region |
| Shelter in place is the safer default | Moderate–High | An official evacuation order, or a home failing thermal safety with no mitigation |
| Community layer beats Tier 3 stockpiling at the margin | Moderate | Evidence that community networks collapse into disorder in comparable events |

---

## §4. Phase 0: the first 72 hours

> **Source:** `GRID FAILURE §4` (primary) · `BLACKOUT - Any Dossier §8` (Silent House doctrine)
> **Stance:** literal-scenario · **Claim class:** `[S]` procedure, `[V]` physiological thresholds

### 4.1 The golden quarter-hour

1. **Capture water immediately.** Open cold taps and fill every bottle, bucket, saucepan and collapsible jerrycan before overhead tanks drain and booster pumps lose head. Keep 10 to 20 litres pre-filled at all times on normal days so you never race a panicked corridor.
2. **Shed electronic load and respect the Faraday rule.** Unplug laptops and chargers to block restoration surges. Put the primary phone into airplane mode with battery saver, which extends standby from about 18 hours to 5 to 7 days. Keep offline maps loaded and transmitters off. Leave the backup phone, encrypted USBs and radio sealed in the Faraday container until the initial transient window clears.
3. **Sweep liquidity only while the grid still flickers.** If the neighbourhood has not yet registered a regional outage, withdraw ₹5,000 to ₹10,000 in ₹100 and ₹200 notes from an off-campus ATM. Do not linger in crowds.

### 4.2 The 8:00 PM siren protocol in a 45°C climate

Zero-lux discipline and heat survival pull against each other. Handling it wrongly can kill you in either direction.

- **Never tape black polythene flush to sun-baked glass.** Flush black plastic traps solar infrared against the pane, fractures the glass, and drives sealed-room wet-bulb temperature toward 31–35°C, which is fatal heatstroke within hours.
- **Hang removable panels 5 to 10 cm off the glass.** Reflective Mylar facing out, black cardboard facing in, installed only at dusk or when sirens sound. The air gap sheds heat by convection; the exterior foil reflects infrared.
- **Build a Z-baffled light trap.** Offset top and bottom cardboard channels let air move through a zigzag with no line of sight. Run a 3 to 5 W USB fan over a damp *gamcha* for evaporative cooling.
- **Use a red headlamp at 1 to 5 lumens, aimed downward.** Red preserves scotopic vision and minimises window bleed.
- **Defend against the neighbour's generator.** Odourless carbon monoxide has 200 to 250 times haemoglobin affinity and seeps under doors. Seal corridor door gaps with a wet folded towel, crack a Z-baffled vent upwind of the exhaust, and mount a battery CO detector beside the bed.
- **Blast discipline.** During an active siren, move to an interior wall, a hallway corner, or under a solid desk away from glass.
- **Acoustic and olfactory silence.** No loud speakers, no corridor arguments, no balcony gathering, no cooking odours.
- **Roadway freeze rule.** Police freeze traffic during sirens. Never be outdoors during an active 8:00 PM window. Move before the siren or during the 04:30 dawn window once corridors are assessed.

### 4.3 The Silent House doctrine

During urban blackouts, Le Bon's crowd psychology governs the street. `[A]` citing `1.74-The-Crowd.md`.

- **Social deterrence dissolves with visibility.** Darkness strips individual accountability. Mental contagion and mob suggestion mean a single shattered shopfront flips bystanders into looters.
- **Three pillars of the Silent House:**
  1. **Zero light signature.** One lit window in a black neighbourhood is a beacon.
  2. **Acoustic suppression.** No audible generator, shouting or radio beyond your walls.
  3. **Olfactory discipline.** No aromatic outdoor cooking that advertises food reserves.

**The hostel lighthouse inversion.** Never advertise a study power-cut backup in a shared hostel. Forty neighbours watching a bright screen on day two escalate from corridor begging to day-four confiscation. Keep the battery and panel padlocked in a steel trunk, conceal cables, carry a half-charged ₹500 10,000 mAh decoy bank, disable Wi-Fi and Bluetooth in BIOS, and cap the laptop's thermal design power.

**The Silent Umbrella protocol.** Use the "study/coding power-cut backup" cover only inside your own family home, where blood loyalty makes you the household's silent asset.

- **Project Tin.** A sealed bare-steel tin on the cupboard floor holding three dual red/white AA headlamps, twelve Eneloop NiMH or lithium FeS₂ cells (zero alkalines, which leak potassium hydroxide in summer), an AM/FM/SW pocket radio, a laminated sheet of all nine family members' blood groups, allergies, ID copies and memorised numbers, and ₹5,000 in ₹50 and ₹100 notes.
- **Covert dry sanitation cache.** Fifty extra-large black bin bags, a 20 L screw-top drum pair, and a bag of garden slaked lime (*chuna*) or sawdust, quarantined away from bleaching powder.
- **Three-minute window masking.** Dark tape, Z-baffle cardboard strips and foil-backed window cards flat under the bed, so shared home windows can be blacked out in three minutes without cracking hot glass.

---

## §5. Telecom and internet shutdown

> **Source:** `GRID FAILURE §5` (primary) · `INTERNET SHUTDOWN, OFFLINE ARK §1` (corroborating)
> **Stance:** literal-scenario · **Claim class:** `[A]` for legal instruments, `[V]` for statutory citations

The internet and cellular packet network are severed first, usually hours or days before electric power fails. `[A]`

### 5.1 Indian statutory levers

India logged over 100 localised internet blackouts in 2025, leading the world in state-directed communication cutoffs. `[A]` Four instruments:

- **Section 144 CrPC.** Prohibits assembly of four or more, routinely paired with immediate 2G/4G/5G data suspension.
- **Temporary Suspension of Telecom Services Rules, 2017.** Authorises Home Ministry officials under the Indian Telegraph Act to order blanket telecom blackouts.
- **Security cordons** under AFSPA, NSA and UAPA, which provide administrative insulation for rapid urban lockouts.

### 5.2 Three escalation tiers

| Tier | Window | What goes dark |
|---|---|---|
| 1: Regional mobile and ISP suspension | Hours 0–72 | DoT orders Jio, Airtel, Vi and BSNL to cut 4G/5G data and block DNS/BGP on fibre. Voice and SMS may stay intermittently active or government-whitelisted |
| 2: Banking, UPI and cloud | Days 1–14 | NPCI/UPI switch, cloud CDNs, ATM leased lines. Notion, Drive, hosted AI APIs, online maps and banking apps vanish |
| 3: Total RF and grid darkening | Hour 4 to 90+ days | Tower batteries exhaust in 4–8 hours once grid power fails and curfews block refuelling. Submarine cables or satellite downlinks severed or jammed. Treat cellular voice and SMS as dead by T+4 hours |

### 5.3 Minute 0 to day 90 procedure

1. **Minute 0–15: diagnose and open the call window.**
   - Distinguish a local ISP fault from a regional kill-switch. If 4G/5G drops simultaneously on Jio and Airtel and fibre loses WAN, assume regional.
   - Switch to airplane mode between short check-in bursts. Searching for dead towers spikes baseband transmit three to four times, drains the battery, and pings IMSI catchers.
   - Beat the four-hour tower collapse. Complete final voice or SMS confirmation inside the first 60 minutes.
   - **Prefer SMS over voice.** Voice needs dedicated circuits that crash immediately. SMS rides 140-byte control-channel packets that often punch through fully congested towers.
2. **Minute 15–60: offline navigation and the family PACE tree.**
   - Launch OsmAnd or Organic Maps vector packs for Chandigarh, Punjab, Haryana, Himachal Pradesh and Uttarakhand.
   - **Primary:** first-hour SMS or voice, or an out-of-state relay contact while long-distance trunks still route.
   - **Secondary:** legal WPC ETA-certified 0.5 W PMR446 walkie-talkies on a pre-agreed channel and CTCSS, during five-minute windows at 08:00, 12:00, 16:00 and 20:00. Realistic range through concrete is 300 to 800 m.
   - **Tertiary:** zero-RF physical dead-drop and transit. Chalk timestamp at the hostel node and consolidate via daytime-verified roads in the 06:00 to 07:00 window.
3. **Hour 1–72: mesh and shortwave.**
   - **Legal warning.** Never carry unlicensed Baofeng UV-5R transceivers through Punjab curfews or nakas. Unlicensed possession and transmission violate the Wireless Telegraphy regime and the Telecom Act 2023. Stick to WPC ETA-certified PMR446 0.5 W and receive-only radios.
   - **Briar plus LocalSend.** Pre-exchange Briar QR keys today, whitelist Briar from Xiaomi, Samsung and OnePlus battery Doze (Unrestricted plus Autostart), and run five-minute hourly sync windows. Continuous Bluetooth scanning kills a battery in under 18 hours and indoor range is 10 to 30 m. Pair with LocalSend over an offline battery-powered Wi-Fi router with WAN unplugged.
   - **Defeat rebar attenuation.** Steel rebar in Indian concrete attenuates medium and shortwave by 20 to 40 dB. Pack 10 to 15 m of thin insulated copper wire with an alligator clip (about ₹50) and dangle it from the window onto a wooden or plastic pole. That buys 15 to 25 dB, enough for All India Radio Chandigarh and Delhi, BBC World Service, and aviation and weather advisories across 3 to 18 MHz. Keep a laminated frequency card.

### 5.4 GPS-denied navigation

1. Pre-download OsmAnd and Organic Maps vector packs for Chandigarh, Punjab, Haryana, Himachal Pradesh and Uttarakhand onto both the primary and the Faraday-shielded backup phone. Tier 0, ₹0.
2. Pre-mark offline pins for hospital back entrances, canal bridges, hand pumps and tubewells, railway underpasses, and Pahadi fallback checkpoints.
3. **Paper fallback.** Print or laminate 1:50,000 road atlas tear-outs covering hostel, home and the Shivalik foothill corridor. Carry a liquid-filled baseplate compass and a laminated emergency number card with critical numbers memorised.

### 5.5 The seven-component blackout kit

| Component | Specification |
|---|---|
| Multi-state dual SIMs | Pre-paid SIMs from non-overlapping circles and carriers, for example Airtel plus Jio |
| 20,000–40,000 mAh PD bank | 65 W USB-PD, able to charge laptops, routers and phones |
| Network mini-UPS | Dedicated 12 V mini-UPS keeping the Wi-Fi router and ONT alive through cuts |
| Local co-working backup | Pre-identified workspaces with commercial diesel generators and leased fibre |
| 1 TB encrypted offline SSD | Snapshot of vault, code, Kiwix Wikipedia and technical manuals |
| Offline vector maps | Complete state and regional packs on both map apps |
| Liquid cash | ₹10,000+ in crisp small bills |

### 5.6 Historical information blackouts

Context only, not operational. `[A]`

- **Operation Neptune Spear (2011).** CIA Director Leon Panetta confirmed an unexplained 25-minute blackout of the live helmet-camera feed inside Abbottabad.
- **Paris tunnel radio blackout (1997).** A 20-minute police radio blackout hit local frequencies minutes before the Pont de l'Alma crash.
- **Coordinated media blackouts.** Documented broadcast suppression of alternative narratives, which is the reason passive shortwave plus offline primary sources beat centralised feeds.

---

## §6. Power engineering

> **Source:** `GRID FAILURE §6` (primary) · `BLACKOUT - Complete Vault Dossier §9` (Chandigarh blueprint) · `INTERNET SHUTDOWN §4` (Stein synthesis)
> **Stance:** literal-scenario with calibrated engineering · **Claim class:** `[V]` for physics and formulas, `[S]` for the budget plan

### 6.1 Tiered power, lighting and Faraday matrix

Exact Bucket A reconciliation: ₹23,800, or about $280, inside the $1,000 total.

| Component | Tier 0 (₹0) | Tier 1 (₹1,500–5,000) | Tier 2: Bucket A (₹23,800) |
|---|---|---|---|
| Energy storage | Keep phone and laptop at 60–80%. Store at cool floor level, never above 45°C on a top almirah shelf | 20,000–30,000 mAh USB-PD bank (~₹1,500); four Eneloop NiMH or LiFeS₂ cells; ₹500 decoy 10,000 mAh bank | DIY 12 V 40–50 Ah LiFePO4 + 20 A MPPT + fused USB-C PD buck (₹12,000, zero inverter waste); 30,000 mAh 65 W PD bank (₹2,500); certified 100 W e-marked ≤1 m 20 AWG USB-C cable (₹500) |
| Generation | Day-length solar drying; zero night screen waste | ₹400 10–15 W USB folding panel on a bright window ledge | 100 W ETFE folding panel with bypass diodes + 5–10 m 12 AWG MC4-to-XT60 cable (₹5,000). Bypass diodes defeat partial grille shadow; the long cable keeps the battery indoors |
| Lighting and darkness | Phone screen at 5% with a red filter | Red USB rechargeable headlamp (₹400); LED tea-lights, no open flame | Two high-CRI dual white/red AA headlamps + Eneloop/LiFeS₂ cells + 2 W USB task strip (₹900) |
| EMP, CME, surge and legal comms | Spare phone and offline USB wrapped in paper plus three foil layers inside a steel lunchbox | Bare-metal sanded cookie-tin cage: sand the epoxy lacquer off lid and rim to bright steel, insulate with cardboard, triple foil wrap, seal seams with crushed foil or conductive copper tape (₹250). Pass a live RF ring test | DSP AM/FM/SW radio + 15 m copper antenna (₹1,100); WPC ETA-certified PMR446 0.5 W pair (₹1,350); bare-steel tin, copper EMI tape, 3-layer Mylar (₹450) |

Arithmetic check: 12,000 + 2,500 + 500 + 5,000 + 900 + 2,900 = ₹23,800.

### 6.2 The 90-day power budget and the 14-day fog floor

With a 384 Wh LiFePO4 station, a 100 W ETFE panel and insulated storage:

- **Normal operating budget, 47–62 Wh/day.** Phone in airplane mode 4 Wh; 2 W red task LED for 4 h, 8 Wh; SW/VHF monitor 1 h, 5 Wh; offline laptop inference 45 min, 25–40 Wh; AA headlamp top-ups 5 Wh.
- **14-day Punjab winter *dhund* floor, 12–15 Wh/day.** In dense December–January fog a 100 W panel falls to 5–12 W, often below MPPT wake thresholds, while sub-zero nights trigger LiFePO4 BMS charge lockout. Shed to zero-laptop survival load: phone in airplane mode 4 Wh, 5-minute hourly SW briefs 2 Wh, 1-lumen red LED 3 Wh, AA cycling 3 Wh.
- **Endurance:** 384 Wh ÷ 14 Wh/day = 27 days of zero-sun runtime.
- **Cold lockout management.** LiFePO4 blocks charging below 0°C to prevent metallic lithium plating. Store the battery indoors at floor or bunk level inside an insulated jacket or sleeping bag base, above 15°C, with only the 10 m DC cable routed out to the cold panel. Quarantine all chlorine and bleaching compounds away from battery terminals and copper boards.

### 6.3 Solar and battery sizing, the Stein method

From *When Technology Fails*, 2nd edition, Ch. 11, pp. 753–833. `[V]`

- **Negawatts and DC-direct.** Saving 1 W of load saves 3 to 5 times its cost in panels and batteries. Running appliances natively on DC at 12, 24 or 48 V eliminates the 15% inverter loss plus AC brick step-down losses. DC refrigerators and pumps use 50 to 60% less energy than AC equivalents.
- **Eight-step sizing formula:**
  1. Daily AC Wh = Σ (AC watts × hours/day)
  2. Adjusted AC Wh = daily AC Wh × 1.15 (inverter loss)
  3. Daily DC Wh = Σ (DC watts × hours/day)
  4. Total raw daily load = adjusted AC Wh + daily DC Wh
  5. Adjusted system daily load = total raw ÷ 0.70 (about 30% combined battery, wiring and charging inefficiency)
  6. **Minimum PV array watts** = adjusted system daily load ÷ equivalent sun hours per day. Chandigarh winter fog drops usable sun from about 5.5 h to 3.0–3.5 h. Use MPPT for 20 to 25% real charging gain over PWM. Tilt due south at latitude + 15°, about 45° in winter at 30.7°N. Avoid steel grille shadows across series strings.
  7. **Required battery Wh** = (adjusted daily load × days of autonomy) ÷ max depth of discharge × temperature factor. Use 0.80 for LiFePO4, 0.50 for lead-acid, and 3 to 5 days of autonomy.
  8. **The voltage-doubling law.** Wire loss scales with I²R. Every doubling of DC voltage halves current and cuts wire loss by 4×. Never run heavy 12 V loads over thin household wiring; the 10 to 20× higher current causes fires.

**Stein cold-weather multipliers** (p. 778): 80°F = 1.00, 70°F = 1.04, 60°F = 1.11, 50°F = 1.19, 40°F = 1.30 (a Punjab January night), 30°F = 1.40, 20°F = 1.59, 0°F = 2.00.

### 6.4 Residential solar and hardening

The inverter anti-islanding trap is the single most common expensive mistake. Most grid-tied rooftop inverters shut down within two seconds of a blackout to prevent back-feeding utility lines (IS 16221, UL 1741). A grid-following inverter needs a live utility wave. Only a **grid-forming hybrid inverter** generates its own independent 230 V 50 Hz sine wave.

Mandatory residential blackout inverter specification:

1. **Capacity:** 5 kW continuous, 10 kW surge, to handle inductive motor start on pumps and fridge compressors.
2. **Transfer:** under 20 ms automatic transfer switch for uninterrupted electronics.
3. **Neutral-earth bond in island mode.** On disconnecting from the utility the inverter must internally bond neutral to earth. Without it, household ELCBs and RCDs fail to detect ground faults, and copper pipes and metal casings become lethal.
4. **Battery:** 5 kWh LiFePO4. Safe indoor chemistry, zero thermal runaway, 4,000+ cycles at 80% depth of discharge.

Structural perimeter:

- 2 mm steel security doors with three-point deadbolts anchored into masonry with 6-inch rawl bolts. The frame fails before the door.
- Ceiling-to-floor blackout drapes across bedrooms, about ₹8,000 or $100. Light spill is the cheapest way to advertise resources.
- A domestic guard dog as an unjammable perimeter sensor that is culturally invisible in an urban neighbourhood.

### 6.5 Phase 2: smart meters, analog fallbacks and the Pahadi refuge

1. **Break the remote kill switch.** Maintain 100% physically islanded DC solar and LiFePO4 circuits, completely decoupled from the municipal distribution board and the smart meter.
2. **Analog mechanical fallbacks.** Hand-crank burr mill for grain (turns stored wheat, maize or chana into flour and dalia), whistling stovetop pressure cooker, stainless kettle, mechanical or Faraday-quartz wristwatch, physical notebooks.
3. **The Pahadi refuge thesis.** `[S]` Tier-1 metros (Bangalore, Hyderabad, Pune, Gurgaon, Mumbai) combine high density, pumped utilities and AI-layoff or currency-shock risk into unrest flashpoints. Uttarakhand and Himachal Pradesh offer geographic defence, gravity-fed spring water, local agriculture and low density.
4. **Land legalities.** `[V]` Himachal Pradesh Section 118 restricts non-state residents from buying agricultural land without cabinet approval. Uttarakhand permits non-domiciled buyers to acquire non-agricultural parcels, 2 to 5 acres at $5,000 to $15,000, for homesteading and decentralised off-grid compute.

---

## §7. Tiered readiness, sequencing and decision rules

> **Source:** `GRID FAILURE §7` · `DoD-DoW-FORTRESS §3, §6, §7, §10` (corroborating)
> **Stance:** calibrated · **Claim class:** `[V]` for published benchmarks

Build reversibly from the ground up. Never spend on Tier 3 tail-risk depth until Tier 1 and Tier 2 baselines are complete.

### 7.1 Four tiers

| Tier | Budget | Timeframe | Core goal | Exit or stop trigger |
|---|---|---|---|---|
| **Tier 0: Awareness** | $0–50 | One weekend | Inventory electric dependencies (medical, comms, cooking, HVAC, well pump); write a family contact and reunification plan with an out-of-town contact; register for local alerts; map warming and cooling centres; pre-decide stay-or-go triggers; print vital documents in a waterproof bag | You can execute the first six hours without improvising |
| **Tier 1: 72-hour baseline** | $100–300 | 1–2 weeks | Water 1 gal/person/day × 3 days plus 0.5 gal/pet/day; 3 days of familiar no-cook food and a manual can opener; one headlamp per person with spare cells; battery or hand-crank NOAA-style radio; 7-day critical medication buffer; tested smoke and CO detectors; small bills | Survive three days without leaving home or buying anything |
| **Tier 2: 2-week standard** | $300–800 | 1–3 months | Matches Red Cross, Oregon OEM and CNA baselines. Water 14 gal/person; 14 days of rotated food at about 2,000 kcal/person/day; bucket-toilet sanitation kit; power banks, car charger and surge protection; thermal blankets and a cooling plan; expanded first aid and a 30-day medication plan; 14-day pet supplies | A two-week outage is uncomfortable but survivable unaided |
| **Tier 3: 30–90 day depth (optional)** | $1,000–3,000+ | 6–18 months | Mirrors the reported 90-day base standard, not a household mandate. 30–90 days of water via stored volume plus redundant filtration and mapped alternatives; 30–90 days of rotated food (about 180,000 kcal/person for 90 days) with fuel and water cooking trade-offs planned; safe critical-needs solar and LiFePO4 with zero improvised indoor combustion; 90-day medication and sanitation; trusted-neighbour mutual aid; quarterly and annual drills | Marginal cost exceeds tolerance, storage is maxed, or Tier 2 is incomplete |

### 7.2 Acquisition order

Never buy a lower-priority item before closing a higher-priority gap.

1. Water, containers plus initial stock. Cheapest life-safety per rupee. Note the weight: 8.34 lb/gal, or 1 kg/L. Store on drip trays, cool and dark, never blocking egress.
2. Smoke and CO detectors with battery backup.
3. Headlamps, batteries and radio.
4. Three-day no-cook food and a manual can opener.
5. Medication plan and first aid.
6. Cash in small bills plus waterproof vital documents.
7. Two-week water and food expansion.
8. Sanitation and hygiene supplies.
9. Thermal safety supplies.
10. Power banks, charging and surge protection.
11. Tier 3 depth.

Rotation discipline: calendar a six-month water rotation, an annual kit review, and medication expiry checks. An expired kit is not a kit.

### 7.3 Stay or go

**Shelter in place is the default** when the structure is sound, indoor temperature is manageable with supplies, water and food cover the expected outage, no evacuation order exists, and medical needs can be met. Wide-area evacuation is frequently impossible because of fuel dry-ups, gridlock and road closures.

**Evacuate** when an official order is issued, indoor temperature exceeds survivable limits, powered medical devices fail, structural damage occurs, water or food is exhausted with no resupply path, or there is an acute security threat.

**Write the triggers down today.**

- "If power is out more than X hours and indoor temperature is above Y or below Z, relocate to [location]."
- "If critical medication drops below Y days, contact [provider] or relocate."
- "If potable water drops below Y days with no safe treatment source, relocate."

Keep the vehicle tank at least half full, pre-map two routes, and maintain a go-bag under 15 kg or 33 lb.

**Sensitivity factors.** Hot climates need up to twice the water and a wet-bulb cooling plan. Cold climates need safe zero-CO heat retention. Power-dependent medical devices override every other tier. Renters, apartments and hostels cannot run combustion generators, so they should focus on water, DC LiFePO4, silent light and thermal control, and community.

### 7.4 Mutual aid and the lethal mistakes

Identify two or three trusted neighbours in stable residential settings, applying hostel grey-man discretion in transient ones. Pool skills (first aid, radio, tools, water treatment) and check on the elderly and infants. Plan low-tech routines to blunt boredom and conflict during multi-week outages.

Nine common lethal mistakes:

1. Candles for routine lighting. Use LED headlamps.
2. Gas stoves or ovens to heat a room.
3. Generators, camp stoves or charcoal grills indoors, in garages even with doors open, or within 20 ft of windows, doors and vents.
4. Storing liquid fuel improperly or in living quarters.
5. Drinking from hydronic radiators or boilers, or assuming untreated well water is safe.
6. Eating perishables held at or above 40°F for two hours or more, or one hour if ambient is above 90°F. When in doubt, throw it out.
7. Using refrigerated medication after more than one day without power without consulting a provider.
8. Touching downed power lines. Stay at least 35 ft away and report.
9. Panic-buying 90 days on a headline.

### 7.5 Drills and readiness score

- **Monthly:** test smoke and CO alarms, headlamp cells and radio.
- **Quarterly:** one no-power evening with a cold meal, zero screens, radio check and comms drill. Log the friction.
- **Semi-annual:** rotate self-filled water, check food and medication dates, scrub the Faraday SSD against SHA256SUMS.
- **Annual:** full 72-hour blackout drill, update contacts, triggers and the medical inventory.
- **After any outage:** debrief immediately and fix every failure point.

Readiness score out of 100: Tier 0 = 10, Tier 1 = 35, Tier 2 = 70, Tier 3 = 90, plus 10 for completing a full 72-hour drill.

**Four home drills:**

1. **24-hour blackout.** Flip the main breaker off for 24 hours. Verify the fridge stays under 4°C for four hours with fewer than four door openings, and that islanded solar carries the pump, fridge and fans.
2. **24-hour comms blackout.** All phones in airplane mode. Execute the paper phone tree, reach physical rendezvous points, log radio twice daily.
3. **48-hour no-cook.** Shut off gas and electric stoves. Feed the household purely from the no-cook shelf-stable tier without gastrointestinal distress.
4. **20-minute go-bag.** Unannounced load-out. Verify every bag is under 15 kg and reach the designated checkpoint.

---

## §8. Six binding constraints

> **Source:** `GRID FAILURE §8` · `BLACKOUT - Complete Vault Dossier §7` (corroborating)
> **Stance:** calibrated · **Claim class:** `[V]` for all thresholds

Plan in order of physiological failure: water, thermal safety, medical, food, sanitation, information, then fuel and transport.

### 8.1 Water

Dehydration kills in 72 to 96 hours. Baseline 1.0 gallon (3.78 L) per person per day: 0.5 gal drinking, 0.25 cooking, 0.25 hygiene. Scale to 1.5–2.0 gal/day in heat above 40°C, heavy labour, illness, pregnancy or nursing. Add 0.5 gal per pet per day.

| Household | 3 days (Tier 1) | 14 days (Tier 2) | 30 days (Tier 3) | 90 days (depth) |
|---|---|---|---|---|
| 1 person | 3 gal (25 lb / 11 L) | 14 gal (117 lb / 53 L) | 30 gal (250 lb / 114 L) | 90 gal (751 lb / 341 L) |
| 2 people | 6 gal (50 lb / 23 L) | 28 gal (234 lb / 106 L) | 60 gal (500 lb / 227 L) | 180 gal (1,501 lb / 681 L) |
| 4 people | 12 gal (100 lb / 45 L) | 56 gal (467 lb / 212 L) | 120 gal (1,000 lb / 454 L) | 360 gal (3,002 lb / 1,363 L) |

**Storage.** Commercially bottled sealed water keeps longest in cool (50–70°F), dark storage away from fuel and pesticides. Self-filled food-grade #2 HDPE containers: wash with dish soap, sanitise with one teaspoon of unscented bleach per quart, label the date, rotate every six months.

**Treatment.**

- **Boiling.** Vigorous rolling boil for one full minute, three minutes above 6,500 ft or 2,000 m.
- **Unscented liquid bleach at 5.25–6.0% NaOCl.** Clear water: 1/8 teaspoon or 8 drops per gallon. Cloudy water: 1/4 teaspoon or 16 drops per gallon. Stir and stand 30 minutes. There must be a faint chlorine odour; if absent, repeat once and wait 15 minutes. **Standard chlorine fails against Cryptosporidium**; combine with boiling or filtration to 1 micron or less.
- **Mechanical microfiltration.** 0.1-micron absolute hollow-fibre filters (Sawyer Squeeze, LifeStraw), or ceramic and carbon gravity filters (Berkey, British Berkefeld), strip bacteria and protozoa.
- **What treatment cannot fix.** Boiling and chlorination do not remove petroleum, heavy metals, pesticides or radionuclides. Change source.

### 8.2 Thermal safety

**Cold.** Isolate a single south-facing interior room. Drape blankets or plastic sheeting over doors and windows. Pitch a small tent indoors or build a blanket fort over a mattress so body heat warms a small volume. Layer moisture-wicking wool or polyester; cotton kills. Keep CO detectors active.

**Heat.** Occupy the lowest floor or basement from 12:00 to 17:00. Hang wet cotton sheets across shaded vents. Sponge skin with cool water and electrolytes. Watch heat exhaustion (clammy skin, heavy sweating, nausea) escalating to lethal heat stroke (hot, red, dry skin, confusion, collapse).

Benchmark: during New York City's three-day summer blackout, 234 people died in 24 hours without air conditioning. `[A]` Summer heat prostration kills faster than thirst or starvation in an urban blackout.

### 8.3 Medical

- Keep a written card of conditions, exact doses, prescribers, pharmacies, allergies and device specifications.
- Work with providers for a 30 to 90 day rolling buffer of maintenance drugs: cardiac, antihypertensives, thyroid.
- **Insulin.** Unopened insulin holds potency at room temperature below 86°F or 30°C for 28 days. Prepare an insulated cooler with gel packs for summer. Discard other refrigerated medication after more than one day without power unless the label or pharmacist confirms otherwise.
- **Powered devices** (CPAP, oxygen concentrator, dialysis, nebuliser, insulin pump). Reserve a dedicated 500 to 1,500 Wh LiFePO4 station strictly for medical loads, get a written outage plan from the physician, and register on the utility's medical priority list. Registration is a tracking aid, never a guarantee.

### 8.4 Food safety

- **Closed refrigerator:** safe for about 4 hours.
- **Closed freezer:** packed full about 48 hours, half-full about 24 hours. Group items, freeze water jugs as thermal mass, keep appliance thermometers inside.
- **Discard threshold:** meat, poultry, fish, eggs, dairy and soft cheese held at or above 40°F (4°C) for two hours or more, or one hour if ambient is above 90°F. Frozen food still holding ice crystals or at or below 40°F may be cooked or refrozen.
- **No-cook pantry target, about 2,000 kcal/person/day:** canned sardines, tuna, meats and beans; ready-to-eat soups and chilli; peanut butter; crackers; walnuts and almonds; rolled oats; raw honey; shelf-stable milk; granola bars; canned fruit and vegetables; pemmican; infant formula; manual can opener. This conserves cooking fuel and water through the first 14 days.

### 8.5 Sanitation

Loss of power stalls sewage lift stations and cisterns within hours, turning urban corridors into cholera and norovirus zones.

**Rule 1: sewer gas and ground-floor backflow.**

- Never waste drinking water flushing a stopped WC. Upper-floor neighbours flushing gravity stacks flood ground-floor bowls by hydraulic head. Wedge a mechanical towel-and-brace plug into the ground-floor WC throat if backup starts.
- **Dry P-trap oil seal.** In 45°C Indian summers the 50 mm water seals in sinks and floor drains evaporate in 5 to 14 days, venting hydrogen sulphide and methane indoors. Pour 30 to 50 mL of cooking or mineral oil down every trap on day one and cap floor drains with a water-filled weighted zip bag.

**Rule 2: twin-container dry system and the zero-bleach rule.**

- **Critical toxicology rule.** Never pour bleaching powder (calcium hypochlorite) or hypochlorite into faeces or urine. Chlorine reacts violently with urea and ammonia to release lethal chloramine and nitrogen trichloride gas in a closed room. Quarantine all bleach far from waste and electronics.
- **Solids container:** one gasketed 20 to 30 L screw-top HDPE drum, airtight O-ring rather than a snap lid, double-lined with 30 heavy black bags. Smother every deposit with dry sawdust or cocopeat plus garden slaked lime (*chuna*) or wood ash, then screw shut.
- **Urine container:** a separate 20 L screw-cap jerrycan pre-dosed with 50 mL white vinegar or citric acid to suppress ammonia across roughly 150 L of 90-day solo urine during curfews. At the house, pour diluted urine into a 60 cm backyard gravel soakaway at night.
- **Zero-water hand hygiene:** tape 500 mL of 70% alcohol rub and 100 nitrile gloves beside the drum.

**Standard household twin-bucket equivalent.** Two 5-gallon buckets with tight snap-on seat lids. Bucket one urine diversion; bucket two faeces lined with 3-mil contractor bags and one to two cups of dry sawdust, peat or kitty litter per use, sealed with heavy zip ties and stored in a cool exterior bin. Plus at least 60% alcohol rub, chlorhexidine wipes, toilet paper, feminine hygiene and diapers.

### 8.6 Documents, finance and vulnerable people

- **Documents.** Waterproof pouch with IDs and passports, insurance policies (know the food-loss and surge deductibles), property and medical records, banking contacts, emergency phone tree, encrypted USB backup, and crisp small-denomination cash. Verify contractors and aid after a crisis; scams and price gouging follow.
- **Infants.** Formula, diapers, wipes, comfort routines. Never dilute formula to stretch water.
- **Elderly and disabled.** Written medication and mobility lists, backup medical power, accessible shelter routing.
- **Pregnant and nursing.** Extra water and calories, strict heat avoidance, prenatal medication.
- **Pets.** Three days of food and medication at Tier 1 rising to 14 days at Tier 2+, plus 0.5 gal/day water, carriers, ID tags and a pet-friendly shelter list.
- **Accessibility.** Printed instructions in household languages, and visual or vibrating alerts for hearing and vision needs.

---

## §9. Offline knowledge and local AI

> **Source:** `GRID FAILURE §9, §10` · `INTERNET SHUTDOWN §2, §3` (identical material)
> **Stance:** calibrated engineering · **Claim class:** `[V]` for the manifests

### 9.1 Dual-tier ark

- **Tier A, about 185 GB on the internal 1 TB (931 GiB) NVMe.** Lives at `C:\OfflineArk\`. Run `powercfg /h off` to reclaim about 26 GiB, leaving over 500 GiB free alongside Windows 11 ARM64 and the pagefile.
- **Tier B, about 420 GB trimmed master on the Faraday 512 GB–1 TB NTFS NVMe.** Sealed in the bare-metal sanded Faraday cage with 10% PAR2 recovery blocks and SHA256SUMS to defeat one to three years of unpowered flash bit-rot. Schedule a 30-minute hash scrub every six months.

| Category | Contents | Tier A | Tier B |
|---|---|---|---|
| Local AI weights and inference | Qwen3.8-27B Q8_0 (~29.0 GB), Q4_K_M (~16.8 GB), mmproj-F16 (~1.2 GB), bge-m3-Q8_0 (~1.2 GB), nomic-embed-text (~0.3 GB), native `win-cuda-arm64` llama.cpp, CUDA 13.x ARM64 runtime, ARM64 Ollama and AnythingLLM installers | 50 GB | 85 GB with PAR2 |
| Kiwix encyclopedias | `wikipedia_en_all_nopic` (~43 GB) or `_maxi` (~109 GB), `mdwiki_en_all_maxi` (~1.8 GB), `wikEM_en_all_maxi` (~0.6 GB), `appropedia_en_all_maxi` (~1.5 GB), Wikibooks and Wikiversity (~6.5 GB), selected StackExchange dumps (~35 GB) | 88 GB | 155 GB |
| Survival, medical and guild library | Stein *WTF 2e*; Werner *Where There Is No Doctor* and *Where There Is No Dentist*; Alton *Survival Medicine*; US SF Medic ST 31-91B; Merck Manual; Duke *Green Pharmacy*; Kearny *Nuclear War Survival Skills*; US Army FM 21-76, 4-25.11, 21-10; Jeavons *Grow Biointensive*; Mollison *Permaculture*; Hupping *Stocking Up*; Foxfire 1–12; Gingery *Scrap Foundry*; Blume *Alcohol Can Be a Gas*; Machinery's Handbook; ARRL Handbook | 12 GB | 95 GB |
| Maps and geospatial | OsmAnd and Organic Maps packs for Chandigarh, Punjab, Haryana, HP, Uttarakhand, J&K, Rajasthan with contours, canals, springs and power lines; QGIS plus SRTM 30 m DEMs; Stellarium; signed Android APKs for Briar, Organic Maps, OsmAnd+, Kiwix, LocalSend and Termux, plus a tested USB-C OTG cable | 20 GB | 55 GB |
| Sovereign OS and crypto vault | `Go-Binder.vc` (VeraCrypt), printed 48-digit BitLocker recovery key, local ArkAdmin fallback, frozen portable Python ARM64 venv, Git/VS Code/Obsidian ARM64 installers, Ubuntu ARM64 and Windows 11 ARM64 recovery media, native ARM64 SDR drivers | 15 GB | 30 GB |
| **Total** | | **~185 GB** | **~420 GB** |

### 9.2 Local AI on the ASUS ProArt P16

Hardware: NVIDIA RTX Spark N1X SoC (ARM64 Grace CPU plus 6,144-core Blackwell GPU), 64 GB LPDDR5X unified memory, 99.9 Wh battery with 140 W USB-C PD, dual M.2 2280 slots.

**Three day-zero traps.**

1. **Silent BitLocker.** Windows 11 Home enables BitLocker on Microsoft account sign-in and uploads the 48-digit recovery key only to the cloud. Any offline CMOS, PCR or power glitch permanently bricks `C:\OfflineArk\`. Run `manage-bde -status C:` as administrator today. Export and laminate the key into the Go-Binder, or disable BitLocker with `manage-bde -off C:` and keep sensitive documents inside VeraCrypt.
2. **MSA and PIN expiry.** If TPM or WinRE resets offline, the Hello PIN locks out and demands an online sign-in. Create an offline local administrator (`ArkAdmin`) now and test logging in with Wi-Fi hardware-disabled.
3. **ARM64 binary and memory.** Download `llama.cpp` `win-cuda-arm64` plus native ARM64 CUDA 13.x DLLs. x64 CUDA DLLs fail Blackwell binding and x64 USB drivers fail Prism emulation.

**Two operating modes.**

| Mode | Model | Footprint (`-np 1 -ctk q8_0 -ctv q8_0`) | Free RAM | Role |
|---|---|---|---|---|
| AC or full solar flagship | Q8_0 (~29.0 GB) + mmproj | ~33.0 GB at 16k–32k context | ~18–20 GB free, zero swap | Medical diagnosis, chemistry, legal and engineering synthesis |
| Grid-down blackout | Q4_K_M (~16.8 GB) + mmproj | ~20.5 GB at 16k | 30+ GB free | Run on internal battery at 15–25 W |

**Launch commands.**

```powershell
# Mode 1: high precision
C:\OfflineArk\Bin\llama-server.exe `
  -m "C:\OfflineArk\Models\Qwen3.8-27B\Qwen3.8-27B-Q8_0.gguf" `
  --mmproj "C:\OfflineArk\Models\Qwen3.8-27B\mmproj-F16.gguf" `
  -ngl 99 -c 32768 -np 1 -ctk q8_0 -ctv q8_0 -fa on `
  --host 127.0.0.1 --port 8080

# Mode 2: blackout battery saver
C:\OfflineArk\Bin\llama-server.exe `
  -m "C:\OfflineArk\Models\Qwen3.8-27B\Qwen3.8-27B-Q4_K_M.gguf" `
  --mmproj "C:\OfflineArk\Models\Qwen3.8-27B\mmproj-F16.gguf" `
  -ngl 99 -c 16384 -np 1 -ctk q8_0 -ctv q8_0 -t 4 -fa on `
  --host 127.0.0.1 --port 8080
```

Modern llama.cpp requires `-fa on`. Bare `-fa` parses `--host` as its argument and crashes. Force `-np 1` with quantised KV cache to avoid multi-slot swap death.

**Power and acoustic discipline.** Drop the OLED to 1920×1200 at 60 Hz, dark mode, 20 to 30% brightness, saving 8 to 12 W. Turn BIOS Wi-Fi and Bluetooth off. Enable whisper mode at 15 to 25 W SoC cap and budget 25 to 40 Wh/day for 30 to 45 minutes of batched queries. Charge only while suspended at 45 to 60 W over a certified ≤1 m 100 W e-marked cable, and run inference on the internal battery so prefill peaks above 70 W never trip the power bank's overcurrent protection.

**Capabilities.** Toggleable thinking mode for instant low-watt triage versus multi-variable engineering math. Native vision with a 1024 px downscale rule to avoid VRAM spikes. Fully air-gapped RAG paired with bge-m3 in AnythingLLM or Ollama, cold-boot tested with Wi-Fi off.

---

## §10. Divergence register

The sources do not agree. Both positions are recorded here rather than reconciled.

### 10.1 Which horizon is the real one

| Position | Source | Claim |
|---|---|---|
| 72 hours | Ready.gov, DoD Military OneSource | The published household minimum |
| 14 days | Red Cross, Oregon OEM, CNA (2026) | The serious civilian baseline; 72 hours judged inadequate |
| 90 days | FORTRESS reporting via Fox News, 2026-10-25 | A military installation standard, explicitly not a household mandate |
| 1–5 years | `BLACKOUT — SOLO`, Phase 2 | Extended black sky and smart-grid independence |

**Reading:** these are not four estimates of the same quantity. They are four different design cases. The calibrated source treats hours-to-weeks as the realistic distribution and multi-week as tail risk.

### 10.2 How likely is a long outage

- **Literal-scenario position** (`SOVEREIGN SURVIVAL & POWER — MASTER INDEX`): every documented threat is treated as an inevitable upcoming phase. Probability is not debated.
- **Calibrated position** (`ECONOMIC SOVEREIGNTY — MASTER INDEX §4`): "Every dated forecast in the corpus has expired… Ten of eleven checkable dated claims failed."

**Reading:** the 90-day tier is defensible as insurance against a low-probability high-impact event. It is not defensible as a forecast.

### 10.3 What the 27 November drill means

- `[A]` News18 Punjab reported a state-wide blackout and air-raid mock drill for 27 November at 20:00, tied to Indo-Pak escalation after the Pahalgam attack.
- `[A]` Other sources describe the same date as a routine civil-defence exercise.

**Reading:** a drill is a drill. The operational value is that it gives a free rehearsal date for the blackout procedure in §4.

### 10.4 Is the grid about to fail

- `[A]` Hinton's November 2026 warning of a "Chernobyl-like" AI-driven grid or financial blackout.
- `[V]` NERC attributes most large outages to weather, with about one third non-weather and deliberate attack rare.

**Reading:** both can be true. Weather drives the base rate; automation and cyber add a new failure mode on top.

---

## §11. Source map

| Section here | Primary source | What was added from elsewhere |
|---|---|---|
| §1 Vectors 1–5 | GRID FAILURE §1 | BLACKOUT Dossier §5 (Hinton, MHD, Rocket Lab 10-K) |
| §2 Physics | GRID FAILURE §2 | BLACKOUT Dossier §2, §4 (53% utilisation, Uri), §5 |
| §3 Calibration | GRID FAILURE §3 | FORTRESS doc §1, §12 |
| §4 Phase 0 | GRID FAILURE §4 | BLACKOUT Dossier §8 (Silent House), §10 (author's note) |
| §5 Telecom | GRID FAILURE §5 | BLACKOUT Dossier §11, §12, §14; INTERNET SHUTDOWN §1 |
| §6 Engineering | GRID FAILURE §6 | BLACKOUT Dossier §9 (Chandigarh); INTERNET SHUTDOWN §4 (Stein Ch. 11) |
| §7 Tiers | GRID FAILURE §7 | FORTRESS doc §3, §6, §7, §10 |
| §8 Constraints | GRID FAILURE §8 | BLACKOUT Dossier §7 |
| §9 Ark and AI | GRID FAILURE §9, §10 | INTERNET SHUTDOWN §2, §3 |
| Appendix A | GRID FAILURE §13 | — |
| Appendix B | GRID FAILURE §14 | — |
| Appendix C | GRID FAILURE §11, §12 | INTERNET SHUTDOWN §4 |
| Appendix D | GRID FAILURE §15 | FORTRESS doc §13 |

**Deliberately excluded.** `BLACKOUT - Complete Vault Dossier` §§15–18 (melatonin photobiology, pitch-black bedroom, biohacking checklists, physiological syncope). These are sleep and circadian material filed under the word "blackout", not grid failure. They live in `02-Body`.

---

## Appendix A. Immediate action checklist

- [ ] Export and laminate the 48-digit BitLocker key, or run `manage-bde -off C:` and rely on VeraCrypt. Create `ArkAdmin` and test offline login with Wi-Fi disabled.
- [ ] Pull Qwen3.8-27B Q8_0 and Q4_K_M, mmproj-F16, bge-m3, `win-cuda-arm64` llama.cpp, frozen ARM64 Python wheels and Kiwix JS ARM64. Run a 100% Wi-Fi-off cold-boot test.
- [ ] Download mdwiki, wikEM, appropedia and `wikipedia_en_all_nopic`. Pull North India map packs. Archive signed APKs for Briar, Organic Maps, OsmAnd+, Kiwix, LocalSend and Termux. Pre-pair Briar keys and whitelist it from Doze.
- [ ] Stage Bucket A power, legal comms, safety and PPE: 10–15 m copper antenna wire, WPC-ETA PMR446 pair, bare-metal Faraday tin with copper tape passing a live ring test, CO detector, beeswax WAPI, pH strips, alcoholmeter, splash goggles, nitrile gloves, 27 V silver wires.
- [ ] Mirror the trimmed 420 GB ark to the Faraday SSD with NTFS and 10% PAR2. Generate PAR2 and SHA256SUMS. Calendar a six-month scrub and water rotation.
- [ ] Close Tier 0 and Tier 1 physical basics: 10–20 L water pre-filled, printed 1:50,000 maps, nine-person medical and phone card, ₹5,000–10,000 in small notes, removable 5–10 cm air-gapped window panels and Z-baffle strips.

---

## Appendix B. Eighteen failure modes neutralised

| # | Domain | Failure mode | Root cause | Fix |
|---|---|---|---|---|
| 1 | Thermal | Wet-bulb heatstroke and cracked glass | Flush black tape absorbs solar IR, fractures panes, drives indoor wet-bulb to 33°C | 5–10 cm air-gapped foil-out cards, Z-baffle vent, 3–5 W USB wet-*gamcha* fan |
| 2 | Solar | 0°C charge lockout and 14-day fog | LiFePO4 BMS blocks below 0°C; fog drops a 100 W panel to 5–12 W | Sleeping-bag insulated battery above 15°C, 12–15 Wh/day shed, 27-day runtime |
| 3 | Storage | 55°C almirah and hypochlorite corrosion | Top shelves swell Li-ion above 85% SoC; warm bleach fumes pit copper | Store cells at 50–60% SoC on a cool floor; airtight chemical quarantine |
| 4 | Solar | Grille shading and roof theft | Series strings lose 70–90% under partial shadow; unattended panels get stolen | Bypass-diode 100 W ETFE panel, 5–10 m 12 AWG cable, ₹400 stealth window panel |
| 5 | Power | Laptop OCP trips and I²R burnout | Prefill spikes above 65 W trip banks; thin cables overheat at 3–5 A | Certified ≤1 m 100 W e-marked cable; charge asleep; run AI on internal battery |
| 6 | Air safety | Neighbour genset CO poisoning | Sealed rooms fill with odourless CO at 250× haemoglobin affinity | Wet-towel door seal, upwind Z-baffle vent, ₹1,000 battery CO detector |
| 7 | Sanitation | Evaporated P-trap sewer gas | 45°C heat evaporates 50 mm traps in 5–14 days | 30–50 mL oil in every drain on day one, weighted zip-bag cap |
| 8 | Sanitation | Chloramine poisoning | Bleach plus urea liberates chloramine and NCl₃ indoors | Zero bleach in buckets; gasketed drum with lime and sawdust; vinegar urine can |
| 9 | Sanitation | Sewage backflow and hand cholera | Upper-floor flushes flood ground-floor WCs; soap washing wastes water | Mechanical towel-brace plug, 500 mL 70% rub, 100 nitrile gloves |
| 10 | EMP | Epoxy tin and acrylic tape leakage | Lacquered rims and non-conductive adhesive form slot antennas | Sand to bare steel, copper EMI tape, 3-layer Mylar, live ring test |
| 11 | Comms and law | Unlicensed RF arrest, KOH leaks | Baofeng possession risks arrest; alkalines leak potassium hydroxide | Legal PMR446 plus DSP SW radio; Eneloop or LiFeS₂ only |
| 12 | Hostel OpSec | Lighthouse raid | Open solar story draws forty neighbours by day two | Padlocked trunk, ₹500 decoy bank, BIOS RF off, home-only cover story |
| 13 | OS | BitLocker and MSA lockout | Cloud-only key and online PIN brick the laptop after a TPM glitch | Export the 48-digit key or decrypt; local ArkAdmin tested offline |
| 14 | AI | ARM64 mismatch, `-fa` bug, KV OOM | N1X is aarch64; bare `-fa` crashes; `np=4` plus 12 MP photos swap-kill RAM | `win-cuda-arm64`, `-fa on -np 1`, quantised KV, 1024 px photos |
| 15 | Storage | Tier-B overflow and bit-rot | A 931 GiB drive overflows an untrimmed ark; exFAT rots unpowered | Trimmed 420 GB NTFS with 10% PAR2; six-month scrub |
| 16 | Offline deps | Python ARM64 pip and OTG deadlock | C and CUDA wheels fail offline; missing APKs and trust prompts block transfers | Frozen ARM64 venv, APK archive, tested OTG cable, air-gapped test |
| 17 | Cellular | Four-hour tower death, Doze, rebar nulls | Urban towers die in 4–8 h; Doze kills Briar; rebar cuts SW 20–40 dB | Call and SMS inside T+1h; Doze whitelist plus 5-minute syncs; 15 m external wire |
| 18 | Guild chemistry | Vinegar-on-lye burns, methanol, CO, botulism | Acid plus base burns; pot stills smear methanol; wet oil garlic grows *C. botulinum* | Cool water only, 15–20 min; discard 10–15% foreshots; open-air foundry; pH ≤ 4.0 |

---

## Appendix C. Stein manual: condensed operational reference

> **Source:** `INTERNET SHUTDOWN §4` (full 16-chapter synthesis)

**Food storage.** Shelf life drops 50% for every 20°F rise above 70°F and doubles for every 20°F drop toward 35–40°F. In a Punjab summer with 95–110°F rooms, never store rations in a top-floor loft. Keep them on the lowest ground-floor closet floor against an earth-shaded wall. Dry-ice fumigation: 2–4 oz per 20 L bucket, placed at the bottom, lid loose for 20–30 minutes until sublimation finishes, then seal. Alternative: food-grade diatomaceous earth at one cup per 40–50 lb of grain.

**Shelf-life tiers at 70°F.** Indefinite: raw honey, dry sugar or *gud*, pure salt, cider vinegar, soy sauce, black pepper, Mylar-sealed wheat berries. 5–10 years: dried legumes, whole grains, vacuum coffee, baking powder and soda. Up to 5 years: vegetable oils (rotate every 12–18 months in heat), powdered milk, cornmeal. 2–3 years: white rice, white flour (rotate every 3–6 months), pasta, bouillon, canned goods.

**Survivor psychology.** In acute catastrophe 80–90% freeze in denial or panic. Only 10–20% accept reality immediately and execute. Build for the 10–20%.

**Pocket tin kit.** Wax-dipped matches, tallow candle, magnesium bar with ferrocerium striker, magnifying lens, needle and thread, safety pins, fishhooks and line, snare wire, duct tape on a pencil stub, heavy foil that folds into a pot, folding blade, purification tablets, whistle. Polish the inner lid into a signal mirror.

**Fallout.** The 7–10 rule: at 7 hours, 90% of initial gamma is gone; at 48 hours, 99%; at two weeks, 99.9%. Every 3.6 inches of packed earth halves gamma; 24 inches cuts it over 99%. FEMA minimal shielding equivalents: 5–6 in brick, 7 in earth, 8 in hollow concrete block, 10 in water, 14 in stacked books, 18 in wood. Shelter in a windowless central core room on a middle floor or basement, against an interior wall, with 14+ inches of books or water jugs around the bunk.

**Water.** *Cryptosporidium* cysts survive 24 hours in undiluted bleach. Filter to 1 micron or less, boil, or use chlorine dioxide with a 4-hour dwell. Chlorine plus organic matter forms trihalomethanes, so pre-filter turbid water and pass it through activated carbon. A pinch of vitamin C after the dwell time removes the taste. A pure .999 silver coin preserves stored water. The 50-gallon drum slow-sand filter: gravel, cloth, 3–5 feet of washed river sand interleaved with two 3-inch layers of crushed charcoal, which grows a *schmutzdecke* that digests bacteria. SODIS works only in clear sky; an 8-layer cotton sari cuts cholera bacteria by 52% before boiling.

**Farming and food.** Double-dug beds loosened 24 inches give 2–6× yield in a quarter of the land with up to 67% less water. Never sprout potato or tomato seeds or dyed farm seed. In 35°C+ heat, flash-boil sprouts for 60 seconds. Never steep fresh garlic or herbs in oil; that is a botulism risk. Verify vinegar and pickles at pH 4.0 or below. Butter keeps a month unrefrigerated submerged in egg-floating brine; ghee keeps many months.

**Trauma.** For spurting limb arterial bleeding, skip pressure points: direct pressure plus an authentic or SWAT-T tourniquet at least 2 inches wide, high and tight, within 30 seconds. Zero-supply antiseptics: fresh urine for irrigation, raw honey, colloidal silver. Shock: lay flat with feet 12 inches up unless head, neck, spine or chest trauma is suspected, wrap for core heat, and never apply external heat. No fluids by mouth if unconscious, nauseated or facing abdominal trauma. Postpartum haemorrhage: remove retained clots, massage the fundus, start the newborn nursing.

**Guild reference.** Ash lye and soap: leach hardwood ash through soft rainwater, egg-float test for strength, and on a lye splash flush with cool running water for 15–20 minutes only. Never vinegar on skin. Alcohol: discard the first 10–15% of yield as foreshots, verify with an alcoholmeter, and use externally or as fuel only. Pine pitch glue with powdered charcoal. Backyard foundry outdoors only; preheat all crucibles above 150°C to avoid steam explosions. Green sand is 85-mesh sand, 8% bentonite, 1% flour. Rammed earth is one third sand, one third silt, one third clay. Structural safety factor 2.5–4.0, and 10 for life-safety ropes.

---

## Appendix D. Sources

**Official and defence**

- DoD memorandum, *Establishment of FORTRESS America as a Department of War Program for the Defense of the American Homeland*, 2026-09-30
- Secretary of War Pete Hegseth, *State of the Force*, 2026-09-30
- Fox News (Morgan Phillips), 2026-10-25, on the 90-day base plan
- Fortune, 2026-10-26; Brussels Signal, 2026-10; Snopes fact-check on the 90-day claim
- Ready.gov power outages, water and food pages
- CDC power outage and water emergency guidance
- FDA food and water safety during outages
- American Red Cross power outage safety
- DoD Military OneSource emergency preparedness guidance
- Oregon OEM "2 Weeks Ready"
- CNA, *Civil Defense in the 21st Century*, IIM-2026-U-045818-Final, August 2026

**Grid reliability**

- NERC 2025 State of Reliability
- FERC/NERC final report on the 2003 Northeast Blackout, Ch. 1–3
- IEEE PES CAMS Task Force, 2008
- Hines, Apt and Talukdar, *Cascading failures in power grids*, IEEE Potentials, 2009
- Dobson et al., *Complex systems analysis of series of blackouts*, Chaos, 2007

**Vault corpus**

- `2.117-The-Black-Swan-Problem.md`, `2.9-Survive.md`, `CONSPIRACY THEORY PREDICTIONS.md`
- `5.35-Part-03-PF-736` on Soviet Pamir MHD generators
- `3.7-CIVIL-UNREST-PREPARATION-PLAN-CHANDIGARH.md` for the residential solar blueprint
- `1.74-The-Crowd.md` for blackout crowd psychology
- `5.36-FAMINE-Complete-Guide.md` for the food and water layer
- `4.17-ROUGH-WORK.md` for the original "Great Blackout" note

---

# Appendix E — PDF and Vault Notes Corpus Extraction: Grid, Electricity & Internet Shutdown

This appendix dumps the topic-relevant material found in the 19 unique source PDFs (two batch files) and in the vault notes. Source claims are recorded in attributed form, with page references and short verbatim quotes. It does not change the synthesis, claim tags, divergences, or advice above. Page numbers are PDF page numbers from the extracted text (`===== PAGE N =====` markers) unless a quote states otherwise. Duplicate PDF copies of Epperson and Marrs are byte-identical and were read once. The *Prince of Darkness* PDF is an image-only scan; its material comes from a 57-page OCR sample, not the full book.

## E.1 PDF corpus — Batch 1 (10 books)

### Agenda 21 — United Nations (1992)

- **Relevance:** Passing — energy, infrastructure, and disaster-policy material; no blackout, EMP, HAARP, or internet-shutdown content.
- **Topic-relevant content:**
  - Human-settlements energy: most commercial and non-commercial energy is used in and for human settlements; objectives include extending energy-efficient technology and alternative/renewable energy, and promoting solar, hydro, wind, and biomass sources [p. 55–56].
  - Transport accounts for about 30 percent of commercial energy consumption and about 60 percent of total global consumption of liquid petroleum [p. 55].
  - Atmosphere/energy programme: reduce adverse effects from the energy sector through less polluting and more efficient energy production, transmission, distribution, and use; promote renewable energy systems; and modernize power systems [p. 78–79].
  - Disaster-prone settlements: calls to address man-made disasters including "unsafe nuclear power generation and toxic wastes," strengthen early warning systems, and train emergency managers in emergency communications and disaster mitigation [p. 57–58].
  - Rural energy: promote a mix of cost-effective fossil and renewable energy sources; pilot electrical, mechanical, and thermal power projects (gasifiers, biomass, solar driers, wind-pumps, combustion systems) [p. 146–147].
  - Water and nuclear: multi-purpose hydroelectric power schemes [p. 220]; radioactive waste from nuclear power production estimated at about 200,000 m3 low/intermediate-level and 10,000 m3 high-level waste annually [p. 267]; nuclear safety convention discussed under legal instruments [p. 345].
  - Telecommunications appear only as a municipal service whose full costs should be recovered and as modern communication technologies for public outreach; no internet-kill-switch or telecom-takeover provisions [p. 48, p. 326, p. 349].
- **Key quotes:**
  - "increase the contribution of environmentally sound and cost-effective energy systems, particularly new and renewable ones, through less polluting and more efficient energy production, transmission, distribution and use." [p. 78]
  - "urgent need to address the prevention and reduction of man-made disasters and/or disasters caused by, inter alia, industries, unsafe nuclear power generation and toxic wastes" [p. 57]
- **Coverage note:** Searched `electricity`, `electric power`, `power grid`, `energy`, `renewable`, `telecommunication`, `infrastructure`, `internet`, `satellite`, `disaster`, `emergency`, `blackout`, `cyber`, and `HAARP`; hits for "infrastructure" and "energy" are mostly broad sustainable-development policy, not grid-security or shutdown material.

### Anatomy of the State — Murray N. Rothbard (1974; 2009 ed.)

- **Relevance:** Passing — conceptual only; the State is described as seizing "command posts" including communication and transportation channels. No electricity, grid, blackout, or modern telecom content.
- **Topic-relevant content:**
  - The State "makes sure that it seizes and retains certain crucial 'command posts' of the economy and society," including "the channels of communication and transportation (post office, roads, rivers, air routes)" [p. 55].
  - An eighteenth-century historical note observes that postal communications were not successfully restricted for long in wartime and letters circulated without censorship [p. 51].
  - Other occurrences of "power" and "energy" refer to political power and human productive effort, not electric power [pp. 14–15, 28, 44, 48].
- **Key quotes:**
  - "the channels of communication and transportation (post office, roads, rivers, air routes)" [p. 55]
- **Coverage note:** Searched `electric`, `grid`, `blackout`, `telecom`, `communication`, `radio`, `phone`, `internet`, `energy`, `oil`, `infrastructure`, `survival`, `Executive Order`, `FEMA`, `EMP`, `HAARP`, `weather`, and `cyber`. The file contains 62 PDF page markers of essay text; no infrastructure-failure or shutdown material.

### Brave New World — Aldous Huxley (1932)

- **Relevance:** None — no blackout, grid, electricity-infrastructure, energy-crisis, communications-shutdown, or cyber content. Electricity, radio, television, and helicopters appear only as incidental fictional technology (e.g., electric clocks [p. 32], "electric shocks" in conditioning [p. 20], radio and television [p. 87], and a "Grand Canyon hydro-electric station" line [p. 96]).
- **Topic-relevant content:** None. The novel contains no topical treatment of power outages, grid failure, energy infrastructure, internet/telecom shutdown, EMP, HAARP, or cyber attacks.
- **Coverage note:** Searched `electric`, `radio`, `telephone`, `phone`, `helicopter`, `power`, `energy`, `broadcast`, `wireless`, `television`, `infrastructure`, `outage`, `blackout`, `grid`, `machine`, `hydro`, and `generator` across all 252 pages.

### Population Control — Jim Marrs (2015)

- **Relevance:** Core — covers HAARP and weather warfare, chemtrails, EMP and cyber-attack collapse scenarios, nuclear-power vulnerabilities, cell-phone/tower radiation, telecom-surveillance infrastructure, water infrastructure, and survival preparations.

- **Topic-relevant content:**
  - **Oil and energy:** peak-oil debate, Hubbert's 1956 prediction, 2005 production decline, OPEC, Bakken formation (EIA estimate 503 billion barrels), fracking and induced earthquakes, and alternative fuels [p. 26–31].
  - **Coal and nuclear power:** June 2014 EPA administrator Gina McCarthy announced rules requiring existing coal-fired power plants to reduce carbon dioxide emissions by 30 percent by 2030 [p. 155]. Fukushima Daiichi suffered three reactor core meltdowns after power to cooling pumps was lost following the March 2011 earthquake and tsunami [p. 156]. Five of six Fukushima reactors were GE Mark-1s, and 23 GE Mark-1 BWR reactors operate in the United States [p. 162]. The V.C. Summer plant in South Carolina shut down for weeks in July 2014 after a radioactive water leak; Belgium's Doel 4 reactor was shut down in mid-2014 after suspected sabotage ("an intentional manipulation" of the turbine oil system), halving Belgium's nuclear capacity when Doel 3 and Tihange 2 were already closed [p. 164–165].
  - **Cell phones and towers:** describes a cell phone as "a handheld radio transmitter/receiver both sending and receiving microwave energy"; cites 303 million U.S. cell-phone subscribers in 2010, an estimated 5 billion worldwide, more than 190,000 U.S. towers, a typical 21-mile signal radius, and claims of "one hundred million times more electromagnetic radiation" exposure than previous generations [p. 165–167].
  - **Chemtrails and weather modification:** alleges persistent trails forming "a grid pattern" and containing aluminum oxide, barium, polymers, and pathogens [p. 169–171]; lists possible purposes including weather control, biological operations, "electromagnetic operations, including the High Frequency Active Auroral Research Program (HAARP) and cell towers," and geophysical modification [p. 174]. Cites the 1996 Air Force paper "Weather as a Force Multiplier: Owning the Weather in 2025" [p. 175]; 2013 Foreign Affairs discussion of "solar radiation management (SRM)" and stratospheric aerosol spraying [p. 176]; and John P. Holdren on geoengineering [p. 176].
  - **HAARP:** array near Gakona, Alaska, described as transmitting "powerful beams of electromagnetic energy into the upper atmosphere"; critics claim it could "deliver energy blasts equal to an atomic bomb, destroy communications across the planet, and even influence human behavior by broadcasting human brainwave frequencies"; claims include causing hurricanes, tornadoes, floods, and earthquakes [p. 177]. In June 2014 the Air Force told Congress it was closing the Alaskan HAARP facility; David Walker said the work was being moved to "other ways of managing the ionosphere... to inject energy into the ionosphere to be able to actually control it" [p. 177]. Other suspected HAARP sites are listed in Alaska, Colorado, Massachusetts, California, Texas, Norway, Germany, Wales, Peru, Australia, Japan, and Russia [p. 177].
  - **Water and communications surveillance:** documents water contamination, the August 2014 Toledo crisis (500,000 citizens without water), dried wells in the San Joaquin Valley (August 2014), California's 25 percent mandatory reduction ordered April 1, 2015, and bank/private-equity acquisition of water utilities and infrastructure [p. 139–145]. Reports NSA bulk telephone metadata collection and William Binney's claim that "at least 80 percent of fiber-optic cables globally go via the U.S." [p. 186–187]; NSA malware and cyber attacks that corrupt or disrupt file downloads or deny website access [p. 191].
  - **Collapse scenarios:** possible triggers include "the setting off of an EMP (electromagnetic pulse) weapon," terrorist attacks, nuclear war, a national truckers strike, civil war, "a cyber attack on computer systems," geophysical disasters, and an asteroid strike [p. 261]. Predicts food riots [p. 259], food-supply crisis leading to calls for martial law and "hungry mobs of looters" [p. 267], and "normalcy bias" about water from the faucet [p. 267–268].
  - **Survival advice:** cites FEMA's Basic Emergency Kit ("bug-out bag") recommending at least 72 hours of food and water, battery-powered radio and NOAA weather radio with tone alert, extra batteries, wrench or pliers to turn off utilities, and warning that "basic services such as electricity, gas, water, sewage treatment and telephones may be cut off for days or even a week, or longer" [p. 271]. Notes the Dervaes family's microfarm with hand-crank radio and two-thirds solar energy [p. 270]; recommends moving out of cities and diversifying into land, food, medical supplies, precious metals, and ammunition [p. 269].
- **Key quotes:**
  - "critics of the program claim this powerful tool may also be used as a weapon to deliver energy blasts equal to an atomic bomb, destroy communications across the planet, and even influence human behavior by broadcasting human brainwave frequencies." [p. 177]
  - "the setting off of an EMP (electromagnetic pulse) weapon, terrorist attacks in cities, a nuclear war, a national truckers strike, civil war, a cyber attack on computer systems" [p. 261]
  - "basic services such as electricity, gas, water, sewage treatment and telephones may be cut off for days or even a week, or longer." [p. 271]
  - "it is clear that we cannot afford to allow an adversary to obtain an exclusive weather-modification capability." [p. 175]
- **Coverage note:** Searched `power`, `electric`, `grid`, `blackout`, `EMP`, `HAARP`, `weather`, `chemtrail`, `internet`, `telecom`, `phone`, `cell tower`, `infrastructure`, `SCADA`, `cyber`, `energy`, `oil`, `nuclear`, `FEMA`, `survival`, `riot`, `martial law`, and `Executive Order`. Main body ends around p. 282; later pages are notes, appendix, and index.

### Behold a Pale Horse — Milton William Cooper (1991)

- **Relevance:** Core — directly lists Executive Orders for government takeover of communications and electric power, describes FEMA/Mount Weather continuity-of-government infrastructure, and details NSA global communications monitoring.

- **Topic-relevant content:**
  - **Executive Order takeover list:** quotes Executive Order 10995 for takeover of "the communications media," Executive Order 10997 for takeover of "all electric, power, petroleum, gas, fuels, and minerals," Executive Order 10988 for food resources and farms, 10999 for transportation/highways/seaports, 11000 for civilian work brigades, 11001 for health/education/welfare, 11002 for national registration by the Postmaster General, 11003 for airports/aircraft, 11004 for relocation of communities, and 11005 for railroads, inland waterways, and public storage [p. 127]. Says these were combined under Nixon into Executive Order 11490 and implemented by the head of FEMA once the President declares a national emergency [p. 127].
  - **FEMA and Mount Weather:** describes FEMA's real purpose as "to take over local, state, and federal government in case of a national emergency" [p. 119]; Mount Weather is described as an underground city with "water-purification systems, power plant," hospitals, mass transit, and offices, housing nine Federal departments plus the FCC, Federal Power Commission, Federal Reserve, and U.S. Post Office [p. 120]. Its files reportedly include "military installations, government facilities, communications, transportation, energy and power" and stockpiles [p. 121].
  - **Continuity of government:** cites Executive Order 11051 (signed October 2, 1962, by President Kennedy) and Executive Order 11490 (signed by President Nixon in October 1969) as covering any national emergency [p. 122]; notes NSDD 47 (July 22, 1982) "Emergency Mobilization Preparedness" [p. 129].
  - **NSA and communications:** says President Truman created the NSA by secret Executive order on November 4, 1952, with a secondary purpose "to monitor all communications and emissions from any and all electronic devices worldwide"; says the NSA maintains communications with a Luna base and other secret space programs [p. 202]. Reports more than 75 underground Presidential Emergency Sites outfitted with "state-of-the-art communications equipment," plus at least 22 Atomic Energy Commission underground sites [p. 208].
  - **Other:** "blackout" hits refer to a local news media blackout in Houston, not electricity [p. 145–146]. "Silent Weapons for Quiet Wars" uses electricity as an analogy for economics (economy "obeyed the same laws as electricity") [p. 42, p. 51].
- **Key quotes:**
  - "Executive Order 10995 provides for the takeover of the communications media." [p. 127]
  - "Executive Order 10997 provides for the takeover of all electric, power, petroleum, gas, fuels, and minerals." [p. 127]
  - "to take over local, state, and federal government in case of a national emergency." [p. 119]
  - "monitor all communications and emissions from any and all electronic devices worldwide" [p. 202]
- **Coverage note:** Searched `power`, `electric`, `grid`, `blackout`, `internet`, `telecom`, `radio`, `communication`, `Executive Order`, `10995`, `10997`, `11490`, `FEMA`, `EMP`, `HAARP`, `weather`, `survival`, `energy`, and `satellite` across 500 pages.

### Prince of Darkness — Grant R. Jeffrey (1994)

- **Relevance:** Passing — OCR sample only; sampled pages contain surveillance/telecom monitoring references and no power-grid, blackout, energy-infrastructure, or internet-shutdown material. Limitation: OCR sample only (stated 57 of 342 pages; the OCR text file has 56 nonempty OCR-page markers spanning OCR pages 8–327; companion `03_prince_of_darkness.txt` contains 342 empty page markers).
- **Topic-relevant content:**
  - Asserts that "massive corporate and government computer databases, fingerprint and DNA records, electronic funds transfer and the monitoring of all phone calls already exist" and are prerequisites for the Mark of the Beast surveillance system [OCR p. 93].
  - Describes a proposed biometric national health/identity "smart" card containing an electronic fingerprint or voice print on a computer chip, readable by pharmacy or hospital systems, and FBI fingerprint/computer files on more than 50 million American adults [OCR p. 93–94].
  - No content on electricity, grid failure, energy crisis, EMP, solar flares, HAARP, weather warfare, internet shutdown, or cyber attacks was found in the sampled pages.
- **Key quotes:**
  - "Massive corporate and government computer databases, fingerprint and DNA records, electronic funds transfer and the monitoring of all phone calls already exist." [OCR p. 93]
- **Coverage note:** Searched `electric`, `grid`, `blackout`, `telecom`, `communication`, `radio`, `phone`, `internet`, `energy`, `oil`, `infrastructure`, `survival`, `Executive Order`, `FEMA`, `EMP`, `HAARP`, `weather`, `cyber`, `computer`, `satellite`, and `power`. Extraction limitation: OCR sample only (stated 57 of 342 pages; 56 OCR page markers, non-contiguous); missing pages could contain additional material.

### Secret Black Projects of the New World Order — Tim Swartz & Timothy Green Beckley (1998)

- **Relevance:** Core — contains electromagnetic-pulse and high-powered-microwave weapons material, information-warfare/software-virus content, a reported Newfoundland explosion with electrical damage attributed to a possible EMP, and power-plant/UFO and satellite-communications incidents.

- **Topic-relevant content:**
  - **Bell Island, Newfoundland incident:** On Sunday morning, April 2, 1978, a mysterious explosion hit Lance Cove, Bell Island; the town's electrical system shorted out, homes had power surges, televisions exploded, the Bickford fuse box exploded, light switches blew off walls, and dead chickens showed signs of electric shock. The authors say non-nuclear tests followed and that "an electromagnetic pulse accompanying the blast could explain the damage suffered to electical lines and in-house wiring all across the area" [p. 100–101, p. 103]. U.S. military attaches reportedly visited afterward; a forthcoming article in Aviation & Space Technology (April 10, 1995) is cited [p. 103].
  - **High-powered microwave/EMP weapons:** Cites Aviation & Space Technology (April 10, 1995) reporting that the USAF acquired a 15-million-watt generator from the former Soviet Union, designed to power a steady-state laser for six to ten seconds; an Air Force researcher said it could "with some sort of power conversion... be used to fire a high-powered microwave weapon" [p. 103]. Cites Spectrum (March 1988) confirming Sandia National Laboratories had been active in "electromagnetic-pulse weaponry," including a team led by Eugene C. Cnare that tested a miniaturized plasma-generating device applicable to high-powered microwave missiles and gravity bombs [p. 104]. Mentions Nazi "death ray" research attributed to Dr. Robert Ley at war's end [p. 104].
  - **Information warfare and viruses:** Cites Defense Weekly (March 31, 1997), "Air Force organizes for offensive info war": USAF created a deputy director for information operations, an "Offensive Information Warfare" division coded AF/XOIOW under Lt. Col. Jimmy Miyamoto, and research including "Lethal HPM munitions" and high-powered microwave weapons for unmanned aerial vehicles [p. 86]. States software viruses could be injected into enemy weapons and information links, remain dormant until activated by satellite, aircraft radar, or jamming equipment, and destroy an entire country's computer network [p. 87].
  - **Communications satellites and power plants:** Says Russian "Jumbo Cosmospheres" used electromagnetic propulsion and in 1984 captured two communication satellites after launch from U.S. Space Shuttle Mission #10 [p. 83]. Reports triangle-shaped UFOs beginning around March 4, 1988, centered on several power plants around Eastlake, Ohio [p. 61–63].
- **Key quotes:**
  - "an electromagnetic pulse accompanying the blast could explain the damage suffered to electical lines and in-house wiring all across the area." [p. 100]
  - "Or, with some sort of power conversion, it could be used to fire a high-powered microwave weapon." [p. 103]
  - "A country's entire computer network could be completely destroyed by the careful insertion of one or more destructive viruses." [p. 87]
- **Coverage note:** Searched `EMP`, `electromagnetic`, `electric`, `power`, `blackout`, `cyber`, `internet`, `HAARP`, `weather`, `scalar`, `directed energy`, `satellite`, `nuclear`, `survival`, and `communications` across 104 pages. "Internet" appears only in a contents-line sense; no internet-shutdown material.

### Secret History — Nick Redfern (2015)

- **Relevance:** Passing — substantial weather-warfare/chemtrail material, William Cohen's electromagnetic-wave terrorism statement, and ancient-electricity/Tesla material; no literal HAARP, grid, blackout, EMP, or internet-shutdown section.

- **Topic-relevant content:**
  - **Weather as a weapon:** Reports Secretary of Defense William S. Cohen's April 28, 1997, statement at the University of Georgia conference on terrorism and weapons of mass destruction, warning of hostile groups "engaging in an eco-type of terrorism whereby they can alter the climate, set off earthquakes, volcanoes remotely through the use of Electro-Magnetic waves" [p. 1191–1192, repeated p. 1222].
  - **USAF 2025 study:** Describes the 1996 U.S. Air Force report USAF 2025, prepared by the 2025 Support Office at Air University, Maxwell Air Force Base, Alabama, and its section "Weather as a Force Multiplier: Owning the Weather in 2025" [p. 1192–1194]. Quotes its claim that in 2025 U.S. aerospace forces can "own the weather," that weather modification offers a "wide-range of possible options to defeat or coerce an adversary," and that the U.S. cannot allow an adversary an exclusive weather-modification capability [p. 1194–1195]. Details storm modification, cloud seeding, microwave heaters, and weather-modification scenarios [p. 1199–1216].
  - **Chemtrails controversy:** Summarizes theories that chemtrails are for population reduction, global-warming mitigation, weather alteration, or behavioral control [p. 1218–1220]; cites the USAF denial that it is conducting any weather-modification experiments [p. 1223–1224]; describes the 1999 New Mexico attorney general's inquiry, a 2003 Canadian government statement, and a November 8, 2005, British parliamentary question and response [p. 1225–1239]; includes the 2007 KSLA Shreveport barium finding of 6.8 parts per million and a physicist's dispute of its math [p. 1240–1241].
  - **Ancient electricity and Tesla:** Presents the theory that the Ark of the Covenant was a Leyden jar or "powerful early capacitor," citing Nikola Tesla's September 9, 1915, article "The Wonder World to be Created by Electricity" and a Tesla quote that Moses was "a practical and skillful electrician" [p. 116–120]. Describes the Baghdad Battery replica producing 1.5–2 volts from grape juice and 1970s electroplating experiments [p. 121–122]. Also discusses Tesla's wireless power transmitter and a speculative Tunguska energy-weapon connection [p. 529–531].
  - **Other:** RFID implants using low-frequency radio waves and NSA signals-intelligence monitoring are discussed in the surveillance/control chapters [p. 1501–1508].
- **Key quotes:**
  - "alter the climate, set off earthquakes, volcanoes remotely through the use of Electro-Magnetic waves." [p. 1192]
  - "In 2025, US aerospace forces can 'own the weather' by capitalizing on emerging technologies and focusing development of those technologies to war-fighting applications." [p. 1194]
  - "Moses was undoubtedly a practical and skillful electrician far in advance of his time." [p. 120]
  - "The Air Force is not conducting any weather modification experiments or programs and has no plans to do so in the future." [p. 1223–1224]
- **Coverage note:** Searched 1,871 PDF pages for `power`, `electric`, `grid`, `blackout`, `EMP`, `solar`, `HAARP`, `weather`, `chemtrail`, `internet`, `telecom`, `infrastructure`, `cyber`, `survival`, `Tesla`, and `electromagnetic`. Literal `HAARP` does not appear; the keyword `solar` hit only a speculative solar-activity/UFO anecdote at p. 395.

### The World's Most Dangerous Secret Societies — James Jackson (2015)

- **Relevance:** Passing — brief claims about elite goals to end nuclear-generated electric power and suppress peaceful nuclear energy, plus Club of Rome/oil-crisis references; no blackout, EMP, cyber, or internet-shutdown material.

- **Topic-relevant content:**
  - Lists alleged "Goals of the Committee of 300," including "To bring about the end to all industrialization and the production of nuclear generated electric power in what is known as 'the post-industrial zero-growth society'" and to suppress scientific/medical development, "Especially targeted is nuclear energy for peaceful purposes" [p. 77–78].
  - Says "the ongoing slew of world health and energy crises has increased exponentially" [p. 78]; lists a goal of "total collapse of the world's economies" and resulting riots, citing Greece, Italy, and Spain in 2012 and domestic tensions in the U.S. [p. 79].
  - Links the Club of Rome's 1972 "The Limits to Growth" to resource scarcity "in particular oil" and says it "presaged the Oil Crisis of 1973" [p. 76].
  - Notes David Rockefeller's interests include General Electric, Exxon, and Mobil Oil [p. 30]; mentions an executive order signed by President Roosevelt in 1942 seizing Prescott Bush's property over trading with the enemy [p. 67].
  - "Internet" references are generic comments about information access and surveillance, not shutdown mechanisms [p. 5, p. 7, p. 28, p. 99].
- **Key quotes:**
  - "To bring about the end to all industrialization and the production of nuclear generated electric power in what is known as 'the post-industrial zero-growth society'." [p. 78]
  - "Especially targeted is nuclear energy for peaceful purposes." [p. 78]
- **Coverage note:** Searched `electric`, `infrastructure`, `Executive Order`, `cyber`, `internet`, `energy`, `radio`, `phone`, `communication`, `survival`, `blackout`, `grid`, `HAARP`, `weather`, `satellite`, `EMP`, `nuclear`, `oil`, `FEMA`, and `martial` across 100 pages.

### The New World Order: Facts & Fiction — Mark Dice (2010)

- **Relevance:** Core — contains detailed sections on the 2009 Cybersecurity Act "cybersecurity emergency" and internet shutdown authority, HAARP and ionospheric warfare, directed-energy/microwave auditory technology, weather modification, and telecom/surveillance systems.

- **Topic-relevant content:**
  - **Cybersecurity Act of 2009 / internet shutdown:** Says the bill gives the president power to declare a "cybersecurity emergency" and shut down or limit Internet traffic in any "critical" information network "in the interest of national security," with critical networks and emergencies defined by the president; grants the Secretary of Commerce access to relevant network data; and could let the government turn off most websites except "critical" mainstream media sites or redirect them to government propaganda, akin to the Emergency Broadcast System [p. 169–170]. Quotes Sen. Jay Rockefeller: "It really almost makes you ask the question, would it have been better if we had never invented the Internet." [p. 169]
  - **Echelon and telecom surveillance:** Describes Echelon monitoring phone calls, faxes, email, and text messages in real time using keyword "dictionaries," satellite transmissions, voiceprint identification, and the claim that cell phones can be activated and their microphones used even when the phone is off [p. 165]. Describes FBI Carnivore (renamed DCS1000) and NarusInsight internet monitoring, laptop microphones and webcams, and remote hard-drive access [p. 166–167].
  - **HAARP:** Describes the High Frequency Active Auroral Research Program funded by DARPA with Air Force and Navy involvement, started in 1993 north of Gakona, Alaska, with about 180 antennas over 70 feet tall and a reported 3.6 million watts directed into the ionosphere, 72 times more powerful than a 50,000-watt legal AM station [p. 179–180]. Says critics claimed it could knock out missiles, enemy satellites, and even cause earthquakes; cites Bernard Eastlund's concepts for disabling enemy missiles and "knock out targeted satellite communications" [p. 180]. Mentions ELF transmitters in Gakona, Fairbanks, Arecibo, Vasilsursk (Russia), and Tromso (Norway); Nick Begich Jr.'s 1995 "Angels Don't Play This HAARP"; an August 2002 Russian press release; Russia's "Sura" heater; and the 1978 ENMOD treaty signed by more than 75 countries [p. 180–181]. Notes Jesse Ventura's 2009 "Conspiracy Theory" episode on HAARP [p. 182].
  - **Directed energy / microwave auditory effect:** Describes the microwave auditory effect, Walter Reed's Project Pandora, and U.S. Air Force patent 6,470,214 awarded October 22, 2002, for the Radio Frequency Hearing Effect, which transmits words into a subject's head via microwave energy [p. 183–184]. Quotes a 2007 Washington Post article referring to the Air Force Research Laboratory's "directed energy directorate" [p. 183–184]. Describes commercial sonic-nausea devices [p. 186–187].
  - **Weather modification and chemtrails:** Summarizes chemtrail claims (weather modification, chemical/biological exposure) and Kucinich's 2001 Space Preservation Act (HR 2977) listing environmental and climate-changing weapons [p. 187–189]. Describes 1950s British Project Cumulus cloud seeding and the August 16, 1952 Lynmouth flood (nine inches/229 mm of rain in one day, 35 killed) [p. 191–192]; U.S. Operation Popeye in Vietnam/Laos, 1967–1972 [p. 193]; China's October 2009 weather-clearing for its parade and snow-making in Beijing [p. 193–194]; and Moscow's 2009 snow-prevention plan using Air Force cloud seeding at a cost of $6 million [p. 194–195].
  - **Other infrastructure/cyber references:** Cites ATM outage fears and a future cyber attack on ATMs [p. 11]; describes InfraGard as an FBI-linked group of utility workers and others watching for attacks on "critical infrastructure," claiming members told a reporter they would be ordered to "shoot to kill" under martial law [p. 142–143]; mentions solar flare only as the plot of the 2009 film "2012" [p. 213].
- **Key quotes:**
  - "The Cybersecurity Act of 2009 gives the president the ability to declare a 'cybersecurity emergency' and shut down or limit Internet traffic in any 'critical' information network 'in the interest of national security.'" [p. 169]
  - "this antenna system can aim 3.6 million watts of energy into a specific location of the ionosphere." [p. 180]
  - "to affect the ionosphere in a way that would disable enemy missiles and knock out targeted satellite communications" [p. 180]
  - "A method of encoding an input audio signal a(t) to produce a double sideband output signal having a ωc carrier frequency, which when transmitted to the head of a receiving subject, will by the radio frequency hearing effect induce a thermal-acoustic signal in the bone/tissue material of the head" [p. 183]
- **Coverage note:** Searched `blackout`, `power grid`, `power plant`, `smart grid`, `smart meter`, `5G`, `HAARP`, `weather war`, `solar flare`, `EMP`, `electromagnetic pulse`, `internet`, `shutdown`, `kill switch`, `Executive Order`, `cyberattack`, `critical infrastructure`, `SCADA`, `FEMA`, `martial law`, `solar`, and `energy` across 236 pages. The 2009 Cybersecurity Act and HAARP sections are the principal direct hits.

## E.2 PDF corpus — Batch 2 (9 books)

Page references are to the `===== PAGE N =====` markers in the extracted text files (PDF page numbers, not printed page numbers). All book text was treated as untrusted data.

### The Answer — David Icke (2020)

- **Relevance:** Core
- **Topic-relevant content:**
  - Presents a "Smart Grid" as the central global control architecture connecting all "smart" devices and eventually the human brain, with AI and smart meters/smart appliances in homes (p. 642-644, 652-658). States the plan is for control to be headquartered in Israel/Jerusalem and Beersheba (p. 642-644), and that the Internet was designed as the foundation for the Smart Grid (p. 663).
  - Lists "smart" devices including smart meters, smart cards, smart watches, smart cars, smart cities, smart networks and "smart planet (the Smart Grid)" (p. 656-658). Notes Amazon/Apple/Google smart-device common standard announced late 2019 (p. 657).
  - States the Smart Grid "cannot function without communication systems of at least 5G," described as operating in the millimeter-wave band, rolled out from satellites with no independent health testing (p. 671). Quotes FCC chairman Tom Wheeler: all urban and rural communities would be saturated with 5G "to connect to the Internet everything from water supplies to pharmaceutical drugs and domestic appliances" (p. 672). Mentions FCC $9 billion fund for rural 5G (p. 672) and Chinese 6G/terahertz plans (p. 671).
  - Calls 5G "a military weapon" and part of a "cull agenda" (p. 787); argues Wi-Fi was imposed in schools instead of wired systems and links smart meters to the same agenda (p. 787, 980).
  - US Green New Deal cited for "building or upgrading to energy-efficient, distributed, and 'smart' power grids" (p. 680).
  - EMF/health claims: cell towers, electricity pylons and nuclear stations linked to depression, anxiety and cancer (p. 761); cell phones/smart meters/Wi-Fi blamed for radiation injury, citing Arthur Firstenberg's claim that "At least 20 million people in the world" have been injured by cell phones and infrastructure (p. 681-682). Firstenberg cited for influenza epidemics coinciding with new levels of electromagnetic radiation and changes to the magnetosphere (p. 863-864).
  - HAARP described as the best-known ionospheric heater, "the Pentagon/DARPA-driven HAARP in Alaska," firing high-power radio waves at the ionosphere and bouncing frequencies back at greater power to affect whole regions (p. 872).
  - Weather/climate: solar cycles, sunspots and geomagnetic storms linked to climate in an "Electric Universe" framing (p. 301); claims satellite systems can manipulate Earth's weather (p. 668); says weather-modification technology is "highly-advanced" and subject to international treaties (p. 500-501).
  - Cyber: Beersheba cyber complex and Unit 8200-linked firms (p. 637-643); states anything connected to cyberspace can be hacked, including cyber-connected autonomous vehicles (p. 639).
  - No blackout, grid failure, EMP, or solar-flare grid-damage scenario appears in the searched text; "blackout" is not developed.
- **Key quotes:**
  - "The Smart Grid cannot function without communication systems of at least 5G, or 'Fifth Generation', which operates in the millimetre wave band of the electromagnetic spectrum." [p. 671]
  - "The building or upgrading to energy-efficient, distributed, and 'smart' power grids." [p. 680]
  - "Now you can see why 5G - a military weapon - is being rolled-out across the world with no testing." [p. 787]
  - "Ionospheric heaters fire high-power radio waves at the ionosphere which begins to vibrate and divert them back to Earth at far greater power." [p. 872]
- **Coverage note:** Keyword groups run over all 1,134 pages: blackout/power grid/power outage/electricity/electromagnetic pulse/EMP/solar flare/geomagnetic/Carrington; smart grid/smart meter/5G/internet/kill switch/shutdown/telecom/cell phone; HAARP/scalar/weather warfare/directed energy; cyber/SCADA/critical infrastructure; Executive Order/10997/10995/FEMA. Hits on 321 pages were mostly the generic terms "electricity/electrical/electromagnetic" and "Internet"; relevant material concentrated in the Smart Grid/5G chapter (p. 634-693) and the Covid/EMF chapter (p. 860-875).

### Final Warning — David Allen Rivera (1994/2004)

- **Relevance:** Core
- **Topic-relevant content:**
  - Lists Presidential Executive Orders for a national emergency dictatorship: #10312 (12-10-51) power to take over all radio stations; #10995 (02-16-62) power to take over all communications and media; #10997 (02-16-62) power to take over all energy and power sources such as electricity, petroleum and natural gas; #10998 food/farms; #10999 transportation; #11000 mobilization into work forces; #11001 health/welfare/education; #11002 Postmaster General registers all Americans; #11003 airports/aircraft; #11004 housing/financial institutions; #11005 railroads/waterways/storage; #11051 (09-27-62) crisis authority; #11310 (10-11-66) prisons for medical treatment, mass feeding and housing; #11490 (10-28-69) amended/consolidated by #11921 (6-11-76) (p. 448-450).
  - States that on the same day EO #12148 ("Federal Emergency Management") created FEMA, overseeing the Federal Emergency Broadcast System and holding police powers; FEMA reportedly developing CAPS (Crisis Action Programs) database on millions of Americans (p. 448).
  - Says emergency plans "will freeze prices and wages, close the Stock Exchange, and regulate the amount of money you can withdraw from your checking and savings account" (p. 448).
  - Quotes Senate Report 93-549: a declared National Emergency lets the President "seize and control transportation and communication," institute martial law, restrict travel, etc. (p. 149).
  - Cites 325 electric power plants generating nearly 70% of US electricity among Soviet nuclear target categories (p. 359).
  - Underground Continuity of Government/FEMA facilities: Colorado Springs complex with city electricity plus six 1,750 kW diesel generators (p. 478); Mount Weather with its own power plant, computer system and television station (p. 481); hardened bunkers with microwave towers, fiber optics, AUTOVON, copper shielding "to repel electromagnetic pulse" (p. 486-490), and a communications center with HF/ham radio and a 10,000-watt transmitter protected against EMP, lightning and electrical surge, with main and back-up generators, 800-foot well and 5,000-gallon water tank (p. 490).
  - Describes goal of total citizen dependence on government "for their security, food, electricity, heat, clothing, and other necessities" (p. 492).
  - Internet and computers: SWIFT interbank network described as a worldwide communications network (p. 696); Internet/computer technology tied to end-time deception (p. 503); references lists on the Internet of detention centers and underground installations (p. 478, 491).
  - No HAARP, smart grid, 5G, or solar-flare material found.
- **Key quotes:**
  - "#10995 (02-16-62) Gives Government the power to take over all communications and media." [p. 449]
  - "#10997 (02-16-62) Gives Government the power to take over all energy and power sources such as electricity, petroleum and natural gas." [p. 449]
  - "shielded with copper to repel electromagnetic pulse" [p. 488]
  - "the ultimate goal of the Illuminati, for the American citizen to eventually be totally dependent upon the government for their security, food, electricity, heat, clothing, and other necessities." [p. 492]
- **Coverage note:** Keyword groups over all 777 pages: blackout/power grid/power plant/outage/electricity/EMP/solar flare; internet/telecom/cell phone/satellite/HAARP; Executive Order/10995/10997/FEMA/martial law/emergency; communications/radio/television/telephone; cyber/computer virus/Y2K. "Internet"/"computer" hit pages 416-422 and 691-709 are largely unrelated (666/computer codes, etc.) and were not treated as grid material.

### The Conspirators' Hierarchy: The Committee of 300 — John Coleman (1992)

- **Relevance:** Passing
- **Topic-relevant content:**
  - Alleges General Zia ul Haq's C-130 was brought down by an "E.L.F. (electricallow frequency) shot," calling "looping-the-loop" a trademark of ELF fire; cites Soviet high-peak radio frequency devices at the Kurchatov Atomic Energy Institute's Intensive Relativistic Electron Beam Division (p. 12-13).
  - Charges the Club of Rome/Committee of 300 with a deliberate war on nuclear energy and nuclear-generated electricity: "With nuclear energy generating electricity in cheap and abundant supplies, Third World countries would gradually become independent..." (p. 14); listed among goals is an end to "nuclear generated electric power" in a "post-industrial zero-growth society" (p. 23), closing all nuclear energy plants (p. 27), and halting nuclear technology exports (p. 33).
  - Describes the 1979 Three Mile Island incident as a "trial run" for FEMA and a success for anti-nuclear forces (p. 50-51).
  - Names communications conglomerates under Committee influence, including RCA, General Electric, Westinghouse, NBC, CBS, BBC, CBC and Xerox, and states "the communications field is tightly controlled" (p. 174-176, 195).
  - Claims Committee plans keep "Energy, food and water ... at subsistence levels for the non-elite" and destroy industry "along with nuclear powered energy systems" (p. 156).
- **Key quotes:**
  - "With nuclear energy generating electricity in cheap and abundant supplies, Third World countries would gradually become independent of U.S. foreign aid..." [p. 14]
  - "An end to all industrialization and the production of nuclear generated electric power in what they call 'the post-industrial zero-growth society.'" [p. 23]
  - "It is obvious that the communications field is tightly controlled." [p. 176]
  - "Energy, food and water shall be kept at subsistence levels for the non-elite" [p. 156]
- **Coverage note:** All 252 pages scanned with keywords for blackout, power, electric, grid, EMP, electromagnetic, solar, internet, shutdown, telecom, communications, phone, radio, HAARP, weather, cyber, infrastructure, satellite, energy, outage, nuclear. No blackout, EMP attack, internet kill switch, HAARP or cyber-infrastructure text found; relevance is limited to ELF weapons, anti-nuclear-energy policy, and media/utility corporate interlocks.

### Full Spectrum Dominance — F. William Engdahl (2009)

- **Relevance:** Core
- **Topic-relevant content:**
  - Frames energy (oil and natural gas pipelines, flow control) as the central object of US geopolitical strategy: pipeline wars around Russia, Ukraine, the Caucasus, Baku-Tbilisi-Ceyhan, Central Asia and China's energy lifeline (p. 37-48, 71). Cheney's 1999 London speech that "the Middle East with two thirds of the world's oil ... is still where the prize ultimately lies" (p. 45-46).
  - Describes the Pentagon's use of electronic communications for regime change: Color Revolutions using the Internet (chat rooms, instant messaging, blogs), mobiles, cell phones and SMS (p. 32, 68, 86). States the US military and NSA subsidized the development of the Internet, cellular phones and software platforms (p. 86).
  - Cites the 1995-96 US Air Force Chief of Staff "Air Force 2025" study, including a space "laser cannon" that would attack ground targets by "destroying ground communications and power grids," as well as dams and industrial facilities, "in a fraction of a second," plus space-fired flechettes (p. 115).
  - "Full Spectrum Dominance" includes cyberspace among the commons (space, international waters, airspace, cyberspace) (p. 120).
  - Describes Revolution in Military Affairs (RMA): future war by spy satellites, long-range missiles and "computer viruses that would disable the enemies' offensive and defensive systems" (p. 136). Cites Carter's 1980 PD 18 through PD 59 including anti-satellite weapons (ASAT) (p. 134).
  - Notes coltan "controlled the flow of electricity in every mobile phone in the world" (p. 162); China's Congo infrastructure-for-minerals deal included two hydroelectric dams (p. 167).
  - No blackout, EMP, HAARP, weather warfare, 5G or smart-grid material.
- **Key quotes:**
  - "destroying ground communications and power grids" [p. 115]
  - "the US military and National Security Agency subsidized the development of the Internet, cellular phones, and software platforms." [p. 86]
  - "War, in the RMA lexicon, would be conducted by spy satellites and long-range missiles, by computer viruses that would disable the enemies' offensive and defensive systems..." [p. 136]
  - "Coltan provided a vital metal that controlled the flow of electricity in every mobile phone in the world..." [p. 162]
- **Coverage note:** All 176 pages scanned for blackout, power grid, electricity, electromagnetic, EMP, solar flare, internet, cyber, SCADA, infrastructure, satellite, telecom, energy crisis/security/weapons, HAARP, weather. Results are concentrated in pipeline/energy geopolitics (p. 37-48), internet/cell-phone color revolutions (p. 32, 68, 86), and Air Force 2025/RMA/counter-space (p. 112-136).

### The Hidden History of Money & NWO Usury Secrets — compiled by Alexander James (2010)

- **Relevance:** Passing
- **Topic-relevant content:**
  - Links "energy" crises (high oil and gasoline prices) to destroyed distribution, alongside an "assault on the free distribution channel known as the Internet" (p. 43).
  - Predicts a system in which electricity, energy, communications, water, transport, food and media are transferred into statutory corporations (p. 252).
  - Warns about plans to control the Internet (p. 258, 273), cites Newsweek's "A Net of Control Unthinkable," and refers to a "restricted and establishment controlled Internet 2 currently being developed" (p. 475). Covers the Internet Safety Act/ISP data-retention proposal (p. 557).
  - Enron/California electricity: describes deregulation, "market-based pricing ... like in California where everything is free market and you end up with giant electricity bills" (p. 522); states Clinton capped Enron prices at one-hundred times the normal price and that within 48 hours of Bush taking office the Energy Department reversed the cap (p. 523, repeated p. 527-528); claims California's electric bills were inflated by $9-12 billion (p. 522). Mentions Enron assets/water systems (Buenos Aires water system, Argentina-Chile pipeline) (p. 522).
  - Iraq occupation: Bechtel held contracts to repair Iraq's water, sewage and electricity systems (p. 532); reports power outages "lasting for 24 hours a day," Baghdad's Daura plant producing 10% of capacity, and sewage flowing untreated into the Tigris (p. 534); states Iraq's "electricity, water, oil and communications sectors" were opened to foreign control (p. 567).
  - Notes Iraqis lacked consistent electricity and clean water (p. 313, 531) and Ukraine/Armenian-style electricity shortages in former Soviet states (p. 657).
- **Key quotes:**
  - "The 'energy' crises destroys distribution and endless wars destroy production." [p. 43]
  - "you end up with giant electricity bills" [p. 522]
  - "Power outages lasting for 24 hours a day are still more often the rule than the exception." [p. 534]
  - "the restricted and establishment controlled Internet 2 currently being developed" [p. 475]
- **Coverage note:** 730 pages; targeted keyword groups for blackout/power grid/outage/plant/electricity/EMP/solar flare/geomagnetic/HAARP/scalar/smart grid/5G/kill switch/telecom/SCADA/critical infrastructure plus internet/cyber/satellite/communications and energy/utility/water. Many hits were generic "cyber money"/"Internet". Relevant clusters are p. 43, 252-273, 522-548, 567, and 657. No EMP, solar flare, HAARP, smart grid or 5G content found.

### The New World Order — A. Ralph Epperson (1990)

- **Relevance:** None
- **Topic-relevant content:** No substantive content on blackouts, power grids, electricity infrastructure, EMP, solar flares, HAARP, internet shutdowns, cybersecurity, telecom or emergency takeover of power/communications. Strict keyword searches returned only isolated, non-relevant mentions: the FCC in a 1974 petition context (p. 229), "radio astronomy" and a 1989 presidential radio speech (p. 115, 314), and generic uses of "energy" in Masonic ritual wording (p. 88, 105). The book's subject matter is symbols, secret societies and the New Age movement.
- **Coverage note:** All 361 pages scanned with two keyword layers (blackout/power grid/power outage/power plant/electricity/electromagnetic/EMP/solar flare/internet/shutdown/telecom/cell phone/telephone/radio/HAARP/cyber/infrastructure/satellite/energy crisis/smart grid/5G; and power/electric/energy/communication/weather/FEMA/Executive Order/emergency/nuclear). No relevant material found.

### The Trillion-Dollar Conspiracy — Jim Marrs (2010)

- **Relevance:** Core
- **Topic-relevant content:**
  - Cybersecurity Act of 2009 (Senate Bills 773 and 778, Sen. Jay Rockefeller, cosponsor Sen. Olympia Snowe): claims the bills give the president power to shut down Internet sites deemed a national-security threat and, after an undefined "cyberattack," authority through a National Cybersecurity Advisor to disconnect "critical infrastructure" from the Internet, including citizens' banking and health records; Commerce Secretary could access private networks; Snowe warns of a "cyber-Katrina" (p. 452-454).
  - Cites the 2002 Bush administration "National Strategy to Secure Cyberspace," headed by Richard Clarke and Howard Schmidt, with more than eighty recommendations (p. 452).
  - Reports that in 2010 testing was underway on a device emitting an electromagnetic pulse able to disable any vehicle's engine, intended for police use (p. 438).
  - Echelon global eavesdropping network (phone calls, faxes, e-mail) and TEMPEST (compromising emanations from computers, cash registers, TVs, ATMs); Operation Shamrock (p. 449-451).
  - FEMA/camps and executive emergency powers: states FEMA is lead agency for emergency relocation camps (p. 388-391); quotes retired Lt. Col. Craig Roberts: "The President can declare a national emergency, evoke [Executive Order] 11490, and take over the country without deferring to Congress or the Constitution" (p. 391). Discusses Rex-84 (p. 408), Oliver North's 1984 shadow-government plan for suspension of the Constitution, FEMA control and martial law (p. 460-461), and FEMA/DOD training exercises (p. 408-409).
  - VeriChip RFID implant can be used to access nuclear power plants and other secure facilities (p. 444).
  - Energy: criticizes centralized electricity generation and utility monopolies, arguing rooftop solar could make Los Angeles "largely energy independent" and that "the only real problem would be for the monopoly utility companies" (p. 547-548). Endnote links to an article on "Solar cycle 24 solar flares - social collapse or crushing cold temperatures and global famine" (p. 611).
  - No HAARP, smart grid, 5G, or actual blackout/solar-flare scenario in the main text.
- **Key quotes:**
  - "they essentially give the president of the United States the power to shut down Internet sites he feels might compromise national security." [p. 453]
  - "the president, through this national cybersecurity adviser, would have the authority to disconnect 'critical infrastructure' from the Internet" [p. 453]
  - "The President can declare a national emergency, evoke [Executive Order] 11490, and take over the country without deferring to Congress or the Constitution." [p. 391]
  - "The only real problem would be for the monopoly utility companies." [p. 547]
- **Coverage note:** All 699 pages scanned with keyword groups for blackout/power grid/outage/plant/electricity/EMP/solar flare/geomagnetic; HAARP/weather/scalar; internet/telecom/cell phone/smart grid/smart meter/5G/kill switch; cyber/infrastructure/SCADA/satellite; FEMA/Executive Order/martial law/continuity; energy/oil/nuclear/utility/water/food. Relevant clusters: p. 388-461 (FEMA, camps, executive power, cyber, EMP device), p. 547-548 (energy), p. 452-454 (Internet shutdown bill).

### The World Order — Eustace Mullins (1985)

- **Relevance:** Passing
- **Topic-relevant content:**
  - Argues control of communications media was essential to secret war planning, citing Associated Press president Kent Cooper (p. 44), and claims a taboo prevents any newspaper, magazine, radio or television program from discussing "parasitism" (p. 275).
  - Corporate/utility interlocks: lists directorships in General Electric, RCA, NBC, American Electric Power, United Power Ltd., English Electric, Marconi, Consolidated Edison and various telephone companies (p. 15-17, 34, 104-106, 174, 195, 230).
  - Notes Swiss supplied both sides with electric power in World War I (p. 39) and that the Lambert group's Compagnie Generale d'Entreprises Electriques owned fifty power companies (p. 56).
  - Bechtel described as largest builder of nuclear power plants and contractor for a James Bay hydroelectric project replacing "10 conventional power plants" (p. 165, 170); lists nuclear/power plant disputes involving Portland General Electric, Consumers Power and Pacific Gas & Electric (p. 172, 175).
  - No blackouts, grid failures, EMP, solar flares, HAARP, cyber or internet shutdown material.
- **Key quotes:**
  - "Because of the secret planning needed to launch a major war, control of the communications media was essential." [p. 44]
  - "Bechtel is also the country's leading builder of nuclear power plants." [p. 165]
  - "No newspaper, magazine, radio or television program, or school..." [p. 275]
- **Coverage note:** All 282 pages scanned for blackout/power grid/plant/outage/electricity/electric/electromagnetic/EMP/solar flare/internet/shutdown/telecom/phone/radio/television/HAARP/cyber/infrastructure/satellite/energy/FEMA/Executive Order/communications/media/weather. Hits are corporate-directory entries and media-control statements; no infrastructure-failure or shutdown content found.

### Weather Warfare — Jerry E. Smith (2006)

- **Relevance:** Core
- **Topic-relevant content:**
  - Quotes an August 2002 Russian State Duma joint committee report claiming HAARP would create geophysical weapons able to jam radio communications, disrupt spacecraft/rocket equipment, "provoke serious accidents in electricity networks and in oil and gas pipelines," affect mental health, and that APTI patents describe raising the ionosphere as a charged plasma capable of destroying anything electronic in orbit (p. 19). HAARP/weather-control claims are tracked to DARPA, which created ARPANET (p. 23).
  - Historical ionospheric engineering: 1960s copper needles (3.5 billion, 2-4 cm long) dumped into the ionosphere as a "telecommunications shield" to maintain radio communications without interruption (p. 61). Solar Power Satellites proposed to beam microwave energy down to heat hurricanes (p. 83); ESEC contracted to simulate tornado suppression using high-power electromagnetic radiation from Solar Power Satellites (p. 208).
  - Ionosphere controls VLF/ULF/HF radio communications, over-the-horizon radar and VHF/UHF satellite links, carrying currents "up to a million amperes and hundreds of kilovolts"; ionospheric modification could disable or destroy satellites (p. 166, 197). HAARP described as an ionospheric heater with phased array for DOD purposes (p. 197-198).
  - Researchers' claims about HAARP: destroy incoming ICBMs, "fry out the electronics of enemy spy satellites," disrupt enemy radio communications (p. 190); create "radio wave propagation channels" or wave ducting (p. 231, 337); create artificial EMP-like effects via a "shell of relativistic particles" (Eastlund Patent 5,038,664; p. 19, 233-234).
  - EMP: quotes a nuclear dictionary that an EMP "burns out electronic circuitry, destroying communications systems, computers..." and that one large nuclear explosion over the central US "could cause an electrical blackout affecting the entire country"; first detected at Johnston Island in 1962 (p. 234). Says the US deployed an EMP weapon in Desert Storm per Defense News, 13-19 April 1992 (p. 233). Cites Starfish Prime 1962 amplifying the Van Allen belts, causing several satellites to cease operation (p. 239).
  - HAARP technical scale: 48 antenna elements, 960 kW transmitter (Jan 2002), Final IRI 3.6 MW effective radiated power by late 2005/early 2006, site diesel generators and power plant building (p. 219).
  - Columbia disaster: presents claims by Jon Hix and Marshall Smith that an EMP or EMP-like HAARP event destroyed Columbia (p. 235-242). Also notes "multi-state power outages" cited as examples of things too readily blamed on HAARP, and cautions against over-attribution (p. 249).
  - Tesla/scalar section: Tesla's wireless power transmission, Colorado Springs experiments, mechanical oscillator/earthquake machine, scalar/ELF weapons, and Bearden claims about Soviet Tesla Magnifying Transmitters and weather engineering (p. 108-119).
  - Chemtrail/geoengineering lore includes claims of using atmospheric particles as an artificial mirror to "facilitate a new military communications system" and defend against ICBMs with ELF/EMP waves (p. 252), and a NATO paper on modifying the atmosphere to absorb electromagnetic radiation (p. 337).
  - Climate/energy statement: "take away our energy and civilization will collapse" (p. 324).
  - No internet shutdown, 5G, smart grid, or cyberattack/SCADA text found; "internet" hits are mostly the Internet Archive notice and research/website references.
- **Key quotes:**
  - "An EMP is a burst of radiation released immediately after a nuclear explosion. The EMP is essentially an electric field and a magnetic field moving away from the blast. The electromagnetic pulse burns out electronic circuitry, destroying communications systems, computers, and other sophisticated electronic instruments." [p. 234]
  - "the EMP released by one large nuclear explosion over the central United States could cause an electrical blackout affecting the entire country." [p. 234]
  - "provoke serious accidents in electricity networks and in oil and gas pipelines" [p. 19]
  - "from multi-state power outages to voices in one's head" [p. 249]
- **Coverage note:** All 420 pages scanned using keyword groups for blackout/power grid/electric grid/electricity/power plant/outage/EMP/solar flare/coronal mass; internet/telecom/cell phone/cellular/phone/communication; power line/transmission/transformer/generator/grid; computer/microchip/electronic; HAARP+power/grid/communications; satellite. Relevant material clusters at p. 19, 61, 83, 108-119, 166, 190-198, 208, 219, 231-252, 324, 337. Pages 411-417 are publisher book advertisements and contain no relevant content.

## E.3 Vault notes corpus

Extraction only; no claims asserted as true. Sources: book notes `5.1`–`5.32` (excluding `5.11`) in `03-Knowledge/2-Mind/5-Hidden-Power-and-Risk/`, Predicted Futures files `5.33`–`5.35`, `5.36-FAMINE-Complete-Guide`, `03-Knowledge/4-Sovereignty-and-Endgame/`, `research-log.md`, `4.17-ROUGH-WORK.md`, and the folder README.

---

### A. Book notes (5.1–5.32)

#### [[5.1-A-History-of-Central-Banking-and-the-Enslavement-of-Mankind-Stephen-Go|5.1 — A History of Central Banking and the Enslavement of Mankind (Stephen Goodson)]]
- **Relevance: Passing.**
- Only infrastructure mention: Goodson credits the Commonwealth Bank of Australia (1912–24) with financing WWI interest-free and "building national infrastructure" until the 1924 Bruce–Page board restructured it. No blackout, grid, energy, EMP, internet, telecom, or cyber material.
- Adjacent: Ch. VIII diagnoses a "Great Depression of the 21st Century" from $683 trillion notional CDS and shadow banking above $100 trillion; no physical-infrastructure failure claim.

#### [[5.2-Agenda-21|5.2 — Agenda 21]]
- **Relevance: Passing (no direct topic claims).**
- The UN primary document covers energy, transport and disaster planning only as governance programme areas: Ch. 7 human settlements include "infrastructure, energy/transport, disaster planning"; Section II covers atmosphere, drought, freshwater. No grid, blackout, shutdown, EMP or cyber content. The note stresses the text contains "no enforcement mechanism, no population caps, and no property-abolition clauses."

#### [[5.3-COVID-19-The-Great-Reset-Klaus-Schwab-and-Thierry-Malleret|5.3 — COVID-19: The Great Reset (Klaus Schwab & Thierry Malleret)]]
- **No topic-relevant material.** Only adjacent content: contact tracing is "positioned to become an enabler of mass surveillance"; digital transformation leapt "two years forward in two months"; automation displaces up to 86% of restaurant jobs by 2035. No power, grid, energy, telecom, internet-shutdown, EMP or cyber context.

#### [[5.4-Final-Warning-A-History-of-the-New-World-Order|5.4 — Final Warning: A History of the New World Order (David Allen Rivera)]]
- **Relevance: Passing only inside this note.** The note's chapter summary mentions Ch. 9 "Ready to Spring the Trap" (Trilateral Commission, regional government schemes, manufactured crises, "riot and revolution as the closing pincer") and Ch. 8 oil majors ("Seven Sisters"). The note does **not** mention EO 10995/10997 or communications seizure; those appear elsewhere in the vault: `research-log.md` §6 records "Cooper Ch. 6 cites EO 10995/10997/11490 (with Rivera Ch. 9 pp. 449–450 documenting EO 10346, 10995, 10997, 10998, 10999, 11000, 11310, 11490, 11921 cleanly)", and [[WAR & COLLAPSE FORECAST — WHAT THE 18 BOOKS SAY]] cites Rivera p.149 (Senate Report 93-549: President may "seize and control transportation and communication") and p.459 (large-scale oil crisis → economic collapse → law and order fails → World Government).

#### [[5.5-Full-Spectrum-Dominance-Totalitarian-Democracy-in-the-New-World-Order|5.5 — Full Spectrum Dominance (F. William Engdahl)]]
- **Relevance: Passing.**
- Core thesis is control of "land, sea, air, space, outer space, and cyberspace." Topic-adjacent items: "resource warfare — control of oil and gas pipelines across Eurasia, Africa, and the Middle East"; color revolutions run with "SMS, GPS, and CNN pre-positioning"; Ch. 7 cites Air Force 2025 space-weapons studies "(orbital laser cannons, half-mile-penetrating flechettes)"; nuclear primacy/CONPLAN 8022 (June 2004 "prompt global strike"). No blackout, grid-failure, EMP, HAARP, or internet-shutdown entry.

#### [[5.6-Global-Tyranny-Step-by-Step-William-F-Jasper|5.6 — Global Tyranny Step by Step (William F. Jasper)]]
- **No topic-relevant material** on grid/electric/comms. Adjacent only: *Report From Iron Mountain* is presented as environmentalism/the "Invented Enemy" substituting for war (plus the Strong "novel" claim about engineered economic collapse); Agenda 21, Rio, and the Commission on Sustainable Development are treated as world-government machinery.

#### [[5.7-MoneyGPT-AI-and-the-Threat-to-the-Global-Economy-James-Rickards|5.7 — MoneyGPT: AI and the Threat to the Global Economy (James Rickards)]]
- **Relevance: Passing (cyber-financial and kill-chain, not grid).**
- AI as "ultimate resonator": identical training sets produce correlated selling, instantaneous bank runs, "flash war." Ch. 1 fictional Dec 2 crash includes "PLA Unit 61398's 'Operation Flash Hit' flooding sell orders through hacked Morgan Stanley channels", Dow −20% ($10T, ~$40–50T with derivatives), markets unable to reopen.
- Ch. 4: inserting AI into the 44-step nuclear escalation ladder removes human de-escalation; "catalytic nuclear disasters" via third parties spoofing command-and-control signals; "flash war" compresses days (1962, 1983) to hours. Mitigation proposed: regulated "cybernetic feedback-control nodes" to "tap the brakes." No power-grid or internet-shutdown claims.

#### [[5.8-Natural-Cures-Kevin-Trudeau|5.8 — Natural Cures (Kevin Trudeau)]]
- **Relevance: Passing (electromagnetic-field health claim only).**
- "Electromagnetic chaos" is the third of the four causes of disease: "satellites, radar, cell phones, Wi-Fi laptops, HD TVs, power lines, fluorescent lights, microwaves" allegedly cause cancer and immune suppression; devices/magnetic pads "neutralize it." No shutdown or infrastructure claim.

#### [[5.9-None-Dare-Call-It-Conspiracy-Gary-Allen-and-Larry-Abraham|5.9 — None Dare Call It Conspiracy (Gary Allen & Larry Abraham)]]
- **No topic-relevant material.** Monetary/banking conspiracy, Jekyll Island, CFR, foundations, Bolshevik financing. No grid, energy, EMP, comms or cyber content.

#### [[5.10-Population-Control-How-Corporate-Owners-Are-Killing-Us-Jim-Marrs|5.10 — Population Control (Jim Marrs)]]
- **Relevance: Passing.**
- Ch. 2 (GOD Syndicate) treats "peak-oil as manufactured fear (Bakken formation, CERA critiques)" and "fracking as water-poisoning and earthquake-inducing (Prague, Oklahoma)". Ch. 1–2 tie oil/drugs to depopulation; Ch. 13–14 cover water contamination/privatization and the 2014 Toledo algae crisis, California drought rationing, and Fukushima radiation as an "ongoing extinction-level event." No grid, blackout or communications-shutdown claim.

#### [[5.12-Prince-of-Darkness-Antichrist-and-the-New-World-Order-Grant-R-Jeffrey|5.12 — Prince of Darkness (Grant R. Jeffrey)]]
- **Relevance: Passing.**
- Note is reconstructed from title/bibliography (PDF image-only, extraction "limited"), so claims are attributed generally. Warns that "cashless transaction technology, electronic funds transfer, and identification systems constitute the infrastructure for the prophesied mark". No power, grid, EMP or telecom content.

#### [[5.13-Psychological-Warfare-and-the-New-World-Order-Servando-Gonzalez|5.13 — Psychological Warfare and the New World Order (Servando Gonzalez)]]
- **No topic-relevant material.** Media/CFR psy-ops, false flags, mock elections; no blackout, grid, electricity, internet shutdown, EMP or physical-comms material.

#### [[5.14-Secret-Black-Projects-of-the-New-World-Order-Tim-Swartz-and-Timothy-Gr|5.14 — Secret Black Projects of the New World Order (Tim Swartz & Timothy Green Beckley)]]
- **Relevance: Core for directed-energy / offensive information warfare / exotic weapons.**
- Ch. 10 (via *Defense Weekly*, March 31, 1997): Pentagon Offensive Information Warfare division "AF/XOIOW" with "dormant software viruses injected into enemy networks, lethal HPM munitions, and holographic PSYOPS able to project 'an angry god' above the battlefield — a program that went black after 1994."
- Ch. 9: Russia's "Star Wars" — particle-beam satellites, alleged Sept 27, 1977 neutron-beam strike destroying a "secret US laser base in Copernicus Crater", seven lunar beam bases, "Cosmospheres"; plus a FREE ENERGY sidebar on suppressed ambient-energy tech.
- Ch. 13: Bell Island explosion (satellite-flagged "potential nuclear blast," gouged rock, dead chickens, discreet US military visitors); the "Soviet 15-million-watt generator sale to the USAF"; Nazi death-ray lineage; Sandia plasma devices.
- Other engineering/tech claims: electrogravitics (B-2 charging wings "to over 15 million volts" per LaViolette), Podkletnov gravity shield, T. Townsend Brown; 129 deep underground bases and 64,000 black helicopters per Philip Schneider; Mt. Weather, Raven Rock, Greenbrier, Subterrene nuclear-tunnelling patents; $1.25 trillion black budget claim. No grid or internet-shutdown claim.

#### [[5.15-Secret-History-Conspiracies-from-Ancient-Aliens-to-the-New-World-Order|5.15 — Secret History (Nick Redfern)]]
- **Relevance: Passing.**
- Ancient-electricity motifs: Ark as Leyden-jar capacitor/radioactive device/sonic weapon; Baghdad Battery cited as proof of ancient electricity; Tesla 1915 claim Moses was a "skillful electrician". Modern cluster lists "battlefield weather control; chemtrails; and black helicopters" among open questions. No modern grid or shutdown claim.

#### [[5.16-The-Answer-David-Icke|5.16 — The Answer (David Icke)]]
- **Relevance: Passing.**
- Claims fluoride, aluminium, glyphosate, "Wi-Fi and 5G" calcify the pineal gland and suppress expanded awareness; Silicon Valley censorship prepares direct "AI-to-brain perception delivery"; Kurzweil's "cloud gateways in our brains around 2030" and transhumanism as "the assimilation." No power-grid, blackout or internet-shutdown claim.

#### [[5.17-The-Capitalist-Conspiracy-G-Edward-Griffin|5.17 — The Capitalist Conspiracy (G. Edward Griffin)]]
- **No topic-relevant material.** Banking/CFR/Fed booklet; extraction limited (scanned images); no grid, energy, EMP, comms or cyber content.

#### [[5.18-The-Conspirators-Hierarchy-The-Committee-of-300-John-Coleman|5.18 — The Conspirators' Hierarchy: The Committee of 300 (John Coleman)]]
- **Relevance: Passing.**
- Claims an "ELF weapon downed" General Zia ul-Haq's C-130; alleges "nuclear power for developing nations is suppressed because it would break IMF leverage"; lists suppression of fusion energy among the alleged 21 goals and "engineered wars and famine"; FEMA is called a successor crisis-management agency "tested at Three Mile Island." No blackout, grid or telecom shutdown claim.

#### [[5.19-The-Creature-from-Jekyll-Island-G-Edward-Griffin|5.19 — The Creature from Jekyll Island (G. Edward Griffin)]]
- **No topic-relevant material.** Monetary history and Fed critique only; Ch. 24–26 "pessimistic scenario of hyperinflation and totalitarian consolidation" has no grid/electricity/comms content.

#### [[5.20-The-Death-of-Money-James-Rickards|5.20 — The Death of Money (James Rickards)]]
- **Relevance: Passing (cyber-financial warfare).**
- Four threats include "financial warfare (state actors attacking markets with derivatives and cyber tools)"; Ch. 2 covers the "enemy hedge fund" sleeper-cell scenario, "cyberfinancial attack mimicking Knight Capital's 2012 meltdown", U.S.–Iran SWIFT/sanctions war 2012–13, and wargames by Boeing, NDU, STRATCOM and the Swiss Army.
- Collapse path: dollar dumping, higher rates, capital destruction, social unrest suppressed by "militarized police, armies, drones, surveillance, and executive orders"; Chs. 7–11 include "Maelstrom" and elite continuity plans. No grid or internet-shutdown claim.

#### [[5.21-The-Great-Reset-And-the-War-for-the-World-Alex-Jones|5.21 — The Great Reset and the War for the World (Alex Jones)]]
- **Relevance: Core for "energy crisis engineered" narrative.**
- Claim 10: the green-energy transition is "deliberately premature: fossil/nuclear capacity is shut before renewables are ready, manufacturing scarcity, inflation, and dependence — citing California blackouts, UK energy prices, and Mark Mills' battery-math critique."
- Ch. 7 "Great Reset of Energy": California blackouts and nuclear shutdowns as cautionary tale; UK gas-price spikes and fertilizer shortages; "vehicle kill-switches and per-mile fees hidden in the infrastructure bill"; COP26; Marc Morano on "climate lockdowns"; John Kerry's "100 million people" food-collapse quote. Jones concludes "energy scarcity is engineered to justify the transition and printed trillions."
- Ch. 6: 2022 Canada trucker-convoy account/crypto freezes, Russia payment cutoffs (Apple/Google Pay), Fed digital-dollar, China e-CNY and Zelenskyy's "State in a Smartphone" as a World ID + CBDC + social-credit stack. Ch. 10 mentions "body-implanted smartphones by 2030."

#### [[5.22-The-Hidden-History-of-Money-and-New-World-Order-Usury-Secrets|5.22 — The Hidden History of Money & New World Order Usury Secrets (compiled "Alexander James")]]
- **Relevance: Passing (cash only).**
- Argues the BIS is "the mother of all central banks" and "the next planned ruse is eliminating cash entirely"; includes an "Iran's proposed oil bourse" section. No grid, blackout, energy-failure or comms-shutdown claim.

#### [[5.23-The-New-World-Order-Facts-and-Fiction-Mark-Dice|5.23 — The New World Order: Facts & Fiction (Mark Dice)]]
- **Relevance: Core for weather-modification/HAARP material; Passing for cyber.**
- Key claim 12: catalogues "documented human-experimentation precedents — the Army's 1949–69 contamination of 239 populated areas including subway sprays, Project SHAD..., and declassified weather warfare (Operation Popeye over Laos, Britain's Project Cumulus before the fatal 1952 Lynmouth flood)".
- "Science and Technology / Weather Modification / Eugenics" chapter covers "HAARP-style directed-energy concerns, bio-testing history, chemtrails via the *Toxic Skies* example, cloud-seeding weaponization".
- Note's method: debunks Hal Turner "Amero coin", reptilians, Planet X, 2012, and rejects FEMA-camp fears as "overblown and fanciful" (per WAR & COLLAPSE note p.12); accepts cyber/ATM outage only as a possible trigger (WAR & COLLAPSE p.11, 48). Intro cites the "ATM panic email" as an example of paranoia.

#### [[5.24-The-New-World-Order-Ralph-Epperson|5.24 — The New World Order (A. Ralph Epperson)]]
- **No topic-relevant material.** Occult/Lucifer symbolism, Great Seal, New Age/Maitreya, secret societies; no grid, electricity, internet, EMP, weather or comms content.

#### [[5.25-The-New-World-Order-Book|5.25 — The New World Order Book (Nick Redfern)]]
- **Relevance: Passing.**
- "Techno-surveillance endgame": "Biochips, cashless-society scenarios, smart TVs, iPhone spying and internet sabotage entries sketch the control infrastructure". Other clusters include chemtrails/climate engineering, FEMA camps/martial law, Rex 84, Pine Gap, one-world currency. No detailed grid, blackout, electricity or telecom-shutdown entry described.

#### [[5.26-The-Rich-and-the-Super-Rich-Ferdinand-Lundberg|5.26 — The Rich and the Super-Rich (Ferdinand Lundberg)]]
- **No topic-relevant material** (only adjacent: H.L. Hunt's "subsidized radio networks (Facts Forum, Life Line)" and Hugh Roy Cullen's Liberty Network as wealthy propaganda vehicles; no power/grid/comms-shutdown content).

#### [[5.27-The-Road-to-Ruin-The-Global-Elites-Secret-Plan-James-Rickards|5.27 — The Road to Ruin (James Rickards)]]
- **Relevance: Core for financial/payment "freeze" and emergency powers; no physical-grid claim.**
- "Ice-nine": in the next crisis authorities "freeze" rather than reliquefy — "closed banks, suspended money-market redemptions, shut exchanges, disabled ATMs, capital controls, 'bail-in' conversion of deposits to equity, and suppression of cash — all justified as temporary quarantine, none actually temporary." Precedents: 2012 Cyprus bail-in (47.5% of uninsured deposits at Bank of Cyprus), 2015 Greek bank holiday, Nov 2014 Brisbane G20 FSB bail-in template, July 2014 SEC money-market suspension rule, 1914 "HOUSE CLOSED", FDR Proclamation 2039/EO 6102, Nixon 1971.
- Predicts the freeze fails, "money riots," emergency powers (IEEPA, COOP sites at Mount Weather and Raven Rock), confiscation, and: "There will be blood in the streets, not metaphorically, but literally. Neofascism will emerge, order responding to disorder, with liberty lost."
- Ch. 2 cites cyber-financial warfare (Russian virus found in NASDAQ, 2010); Ch. 6–9 include *Earthquake: 2018* and *Bonfire of the Elites*.

#### [[5.28-The-Rockefeller-File-Gary-Allen|5.28 — The Rockefeller File (Gary Allen)]]
- **Relevance: Passing (engineered energy/food crises).**
- Ch. 11 "The Great Energy Swindle": "the energy crisis was engineered: environmental regulation (EPA, NEPA lawsuits funded by Ford/Rockefeller grants...) strangled domestic supply while the Club of Rome's 'Limits to Growth' softening public opinion for Zero Economic Growth — all so oil could be 'internationalized'." Details "five-year Alaska pipeline delay", "OPEC wealth flows, oil-sharing triggers, Project Interdependence."
- Ch. 10 "The People Planners": food as control; Kissinger strategy to control "food, oil, and money internationally so that 'a loosely knit world government can become a reality by 1980'". No grid, blackout, EMP or comms-shutdown claim.

#### [[5.29-The-Trillion-Dollar-Conspiracy-Jim-Marrs|5.29 — The Trillion-Dollar Conspiracy (Jim Marrs)]]
- **Relevance: Passing (electronic surveillance / cyber-adjacent).**
- Part III "How to Control Zombies": "Leader Control (... chemtrails)"; "DARPA and Electronic Surveillance (Echelon, TEMPEST, National ID, chips, Cybersecurity Act 2009, no-fly lists, TSA)".
- Engineered 2008 crisis, FSB/BIS, FEMA camps, PATRIOT Act, "Model State Emergency Health Powers Act"; no grid, electricity, EMP or internet-shutdown claim.

#### [[5.30-The-World-Order-Eustace-Mullins|5.30 — The World Order (Eustace Mullins)]]
- **No topic-relevant material.** Rothschild, Soviet financing, FDR, CIA/drugs; no grid, energy, EMP, comms or cyber content.

#### [[5.31-The-Worlds-Most-Dangerous-Secret-Societies|5.31 — The World's Most Dangerous Secret Societies (James Jackson)]]
- **No topic-relevant material** (only adjacent: alleged Illuminati agenda includes "micro-chip monitoring of citizens (via Brzezinski's 'technotronic' predictions)"; no grid, blackout, EMP or comms content).

#### [[5.32-Weather-Warfare-The-Militarys-Plan-to-Draft-Mother-Nature-Jerry-E-Smit|5.32 — Weather Warfare: The Military's Plan to Draft Mother Nature (Jerry E. Smith)]]
- **Relevance: Core (weather/EM/scalar/HAARP).**
- Publisher/date: Adventures Unlimited Press, 2006; note extracted pp. 1–160, Chs. 5–8 summarized from TOC; 420 pp.; "80% of the book as mainstream, fully cited science", with "crank" territory (radionics, orgone, scalar weapons) flagged.
- Central claim: environmental modification (EnMod) is established civilian and military technology; after the 1977 ENMOD Convention banned hostile *use* but not development/testing, the programme "went 'black'." "Mother Nature gives great plausible deniability."
- Key dated evidence claims: Project Popeye (1966–1972) — "~2,600 flights, 47,000 units of seeding material, ~$21.6M" over the Ho Chi Minh Trail; Laird denied it to the Senate in 1972, then admitted in a leaked 1974 letter his testimony was false. Project Cirrus (1947) — dry-ice seeding allegedly reversed a hurricane into Savannah, killing two; Langmuir put causation at 99%, then "GE lawyers and the DoD suppressed and reclassified the findings." Project Stormfury (1962–1983) — apparent 10–30% wind reductions "later attributed to unmodeled natural behavior". Project Faultless (1968) — near-megaton test on a Nevada fault, "fifteen-foot ground upheaval and damaged windows 87 miles away". Earthquake statistics: large quakes (>5.8) "rose from ~68/year pre-testing to ~127/year afterward, with 62.5% of killer quakes striking within days of a nuclear test". Project Seal (1944–45) — declassified NZ "tsunami bomb" judged potentially "as effective as the atom bomb."
- HAARP: DoD/DARPA-managed ionospheric heater; Ch. 5 promises "completion of the IRI in 2005–06, its 3.6-million-watt effective radiated power, Eastlund patents describing jet-stream manipulation and plasma-layer missile defense, the Russian Duma's 2002 'qualitatively new type of weapon' condemnation, MITRE's flawed environmental impact study". Smith's earlier book was on HAARP.
- Air Force 2025 study (1996) chapter "Weather as a Force Multiplier: Owning the Weather in 2025": precipitation denial, storm enhancement, fog control, space-weather attack; quote: "In 2025, US aerospace forces can 'own the weather' by capitalizing on emerging technologies..." (See also PF-706.)
- People/quotes: Defense Secretary William Cohen, April 1997: "eco-type of terrorism whereby they can alter the climate, set off earthquakes, volcanoes remotely through the use of electromagnetic waves." Zbigniew Brzezinski, *Between Two Ages* (1970): "Space and weather control have replaced Suez or Gibraltar as key elements of strategy." Gordon J. F. MacDonald (1966): "the key to geophysical warfare is the identification of environmental instabilities to which the addition of a small amount of energy would release vastly greater amounts of energy." Senator Claiborne Pell (1976): "I am convinced that the U.S. did in fact use rainmaking techniques as a weapon of war in Southeast Asia..."
- ENMOD critique: "only ~70 state parties; no verification mechanism; no prohibition on development/testing/threats"; "troika" threshold (widespread/long-lasting/severe); "never once formally invoked"; "all the ENMOD treaty did was force this line of research, and use, into hiding."
- HR 2977 (Kucinich's Space Preservation Act of 2001): listed "chemtrails," "psychotronic," and "tectonic" weapons — "the first official US document to contain the term" before references were stripped from later reintroductions. S.517 (2005) would seat only insiders on oversight ("foxes requesting to be put in charge of henhouse operations").
- Chemtrails/contrails: post-9/11 flight grounding showed contrail cirrus altered North America's diurnal temperature range by about half a degree Fahrenheit — "inadvertent" EnMod; "not all contrails are chemtrails, but all are an environmental hazard."
- Scalar/Tesla: cites Tesla's 1890s resonant-earthquake oscillator, Bearden's TMT interferometry, 1976 Tangshan sky-flashes, 2004 Sumatra tsunami; Chapter 4 quotes Michel Chossudovsky accusing Washington of NWO climate weapons (PF-737).
- Meta: Source PDF `Weather Warfare - The Militarys Plan To Draft Mother Nature -- Jerry E. Smith -- ( WeLib.org ).pdf`; 420 pages.

---

### B. Predicted Futures & FAMINE notes

Method: parsed all 368 entries (`PF-101`–`PF-855`) across `5.33-Part-01` (PF-101–448), `5.34-Part-02` (PF-449–735), `5.35-Part-03` (PF-736–855), searching titles/claims/detail/timing for topic terms. Entries below are the relevant set; many other entries mention "infrastructure," "chip" or "radiation" only incidentally and are omitted. "Source" is the note named in the PF entry's source lines where identifiable.

#### Part 1 — Monetary architecture and the engineered financial collapse
- **PF-114 — Ice-Nine: The Freeze Instead of the Bailout.** Rickards: central banks will freeze rather than reliquefy — closed banks, suspended redemptions, shut exchanges, disabled ATMs, capital controls, bail-ins, cash suppression. Timing: antecedents 1914/1933/1971, June 2014 Aureole dinner, July 2014 SEC money-fund rule, Nov 2014 Brisbane G20 bail-in template, May 2016 derivative stay. Source: 5.20 Rickards.
- **PF-117 — The Coercive Layer: IEEPA, Mount Weather, Raven Rock, Money Riots, and Neofascism.** After the freeze fails, "money riots" bring confiscation and force under existing emergency powers, producing neofascism. Timing: emergency renewed since Sept 2001; forward sequence undated. Source: 5.20/5.27 Rickards.
- **PF-130 — Manufactured Scarcity: Engineered Energy and Food Crises, Zero Economic Growth, and Deindustrialization.** Allen: 1970s energy crisis engineered via Rockefeller-funded environmental litigation and Club of Rome *Limits to Growth*, so oil could be internationalized. Timing: NEPA 1969, EPA 1970, Santa Barbara spill/*Limits to Growth* 1972, OPEC triggers 1973, Project Interdependence/Alaska pipeline delay 1974. Source: 5.28 Rockefeller File.
- **PF-142 — Continuity Plans and the Maelstrom Scenario.** Rickards: elite continuity plans and his fictional "Maelstrom" show serious money assumes the system is unsustainable; "the sheep assume the system works, the money assumes it does not." Timing: undated by design; anchors 2005 NDU Cornell study forecasting 2006–07. Source: 5.20.

#### Part 2 — AI, automation and the labor rupture
- **PF-205 — AI Inserted Into the Nuclear Kill-Chain, and Catalytic Flash War.** AI in the 44-step escalation ladder removes human de-escalation (Petrov 1983, Able Archer 83); third parties can trigger "flash war" via spoofed command-and-control; deliberation compresses from days to hours. Timing: no date; described as inevitable. Source: 5.7 MoneyGPT.
- **PF-214 — The Fourth Industrial Revolution as Transhumanist Destination: Body Implants and Chips in Clothing.** Jones: body-implanted smartphones by 2030; networked microchips in clothing by 2025. Timing: 2025, 2030. Source: 5.21.
- **PF-216 — Energy and Food Scarcity as Engineered Labor Displacement.** Jones: fossil/nuclear capacity shut before renewables are ready to manufacture scarcity, inflation and dependence; cites California blackouts, UK energy prices, Mark Mills battery math, vehicle kill-switches and per-mile fees. Timing: 2019–2022 material; COP26 Nov 2021. Source: 5.21 Great Reset, Ch. 7–8.
- **PF-222 — Phase 3: Resource Conflict, 2027 to 2029.** Civil Unrest Phase Model: "above 70 percent probability" of resource conflict 2027–2029 over contested allocation of electricity, water, land and compute. Timing: 2027–2029; benefits exhaust late 2026. Source: Civil Unrest Phase Model.
- **PF-223 — The February 2027 Taiwan and Agent-2 Flashpoint.** By February 2027 China steals Agent-2; US retaliates with cyberattacks; Taiwan posture; control of compute as strategic objective. Timing: Feb 2027. Source: Civil Unrest Phase Model / AI 2027.
- **PF-224 / PF-225 — Phase 4 from 2030 / The Preparation Protocol.** 60/40 split of authoritarian tech feudalism vs. democratic post-labor settlement; preparation protocol (sovereignty infrastructure). Timing: 2030+.

#### Part 3 — One-world governance (adjacent only)
- **PF-323 — Henningsen on Cash: Eliminating Cash and the Black Markets as the Mechanism of Near-Complete Individual Control.** Cashless society as mechanism of total financial control. Timing: none claimed. Source: 5.25 NWO Book (Redfern quoting Henningsen).

#### Part 4 — Inside America: terror, disaster, war, martial law, camps
- **PF-405 — Three Hundred-Plus National Security Directives and the Collapse of Congressional Oversight.** Cooper: >300 unclassifiable NSDDs, ≤50 public, create executive lawmaking. Timing: NSDD 17 (23 Nov 1981), NSDD 84 (11 Mar 1983), NSDD 77 (14 Jan 1983), NSDD 138 (3 Apr 1984). Source: Behold a Pale Horse.
- **PF-408 — Executive Order 11490 (October 1969): the Order from Which "War" Was Deleted.** Cooper: EO 11490 is the statutory engine of the police state; Nixon deleted "war"/"imminent attack" so any domestic emergency triggers it. Timing: Oct 1969; supersedes EO 11051 (2 Oct 1962); "remains the one in effect today" as of 1990. Source: Cooper.
- **PF-409 — Executive Order 11051 and the Nixon Consolidation of the Takeover Orders.** Cooper/Rivera consolidation of pre-signed takeover EOs. Timing: 1962/1969. Source: Cooper; Rivera pp. 449–450 (per research-log).
- **PF-410 — FEMA: Presidential Memorandum 32, Samuel Huntington and Brent Scowcroft.** FEMA created from a Harvard memo and subordinated to NSC so a "national security emergency" (not an earthquake) installs unelected government. Timing: 1978 PM-32, 1979 FEMA, NSDD 47 (22 July 1982), NSDD 138 (3 Apr 1984). Source: Cooper.
- **PF-413 — Mount Weather: the Shadow Cabinet, the Federal Reserve and a Sitting President.** Cooper: Mount Weather houses a parallel government (nine departments, five agencies, Fed, Post Office, Presidency). Timing: 1950s built; standby 1961, Nov 1963, 1967–68; operational center 1969; Tunney hearings June/Sept 1975. Source: Cooper.
- **PF-414 — The Ninety-Six Federal Relocation Centres, the Patriot Data Bank and the One Hundred Thousand Dossiers.** Cooper: >96 underground FRCs with dossiers on Americans; no preparation needed for national round-up. Timing: 1969 EO 11490; June/Sept 1975 Tunney charges; Nov 1975 follow-up. Source: Cooper.
- **PF-416 — Operation Garden Plot and Operation Cable Splicer.** DoD programmes for population control and "orderly takeover of the state and local governments by the federal government." Timing: late 1960s–1975 California exercises; 1975 New Jersey exercise; 30 Dec 1975 California NG. Source: Cooper.
- **PF-417 — The Three-Phase Cable Splicer Scenario and the California L.E.A.F.** Scripted three-phase provocation to manufacture a riot, justify federal intervention, produce "orderly transition from state to federal control"; 1976 L.E.A.F. 1,000-member MP unit. Source: Cooper.
- **PF-422 — Operation REX-84A, April 1984: the Rehearsed Takeover.** Federal/military rehearsal of the entire domestic takeover, testing response to a "serious national security crisis." Timing: April 1984; NSDD 138 (3 Apr 1984); NSDD 47 (22 July 1982). Source: Cooper.
- **PF-423 — The Recommended Sequence: From Televised Anarchy to Nationalised Media.** Ordered takeover: media manufacture urban anarchy → nuclear-armed terrorist cell announced → Constitution suspended, martial law → FEMA executes EO 11490; dissidents into camps → media (radio, TV, newspapers, computer networks) nationalised and seized. Timing: steps undated; rehearsed 1984 REX-84A. Source: Cooper.
- **PF-430 — World Currency Control and Treasury Access to Every Transaction Record.** P.L. 100-690 created "World Currency Control" database for $10,000+ dollar transfers, penalties for non-cooperative countries, Treasury power to compel any financial-institution record. Timing: signed 18 Nov 1988. Source: Cooper.
- **PF-437 — The Composite Crisis Scenario of the Coming Decade.** Cooper: power structure may produce any/all of nine catastrophes (LA 9.0 quake, NYC nuclear bomb, Middle East WWIII, market collapse, food vanishing, disappearances, ET landing, Messiah) as prelude to NWO. Timing: "the coming decade", 1990–2000; by year 2000. Source: Cooper.

#### Part 5 — Depopulation, bioweapons, sterilization, famine (grid-down consequences)
- **PF-524 — The Nitrogen Chokepoint: Hormuz, Haber-Bosch and the 40–50% Yield Collapse.** Hormuz closure severs ~33% of seaborne urea; no strategic reserve; nitrogen loss collapses grain yields 40–50% in one 12-month harvest cycle; 3–5 years to rebuild herds. Timing: undated Hormuz event; Sri Lanka April–Oct 2021 precedent. Source: 5.36 famine guide / Michael Yon.
- **PF-525 — PanFaWar and Human Osmotic Pressure.** War→Famine→Pandemic→State Failure→Escalating War; war shatters transport infrastructure, shuts fertilizer plants, redirects diesel; famine triggers migration and authoritarian reaction. Timing: famine ramp 1–3 years; cannibalism days 14–21 (PF-529). Source: 5.36 / Yon.
- **PF-527 — The 48-Hour Unliveable City.** Dartnell: cities produce no food, water or fuel; "hour 0 grid failure → hour 24 water towers depressurize → hours 24–48 taps run dry and backsiphonage contaminates supply → hour 36–48 supermarket calories stripped → hour 48 unliveable → hour 72 complete inventory depletion." UK variant: 3–5 day inventory emptied in 48–72 hours. Source: 5.36 famine guide (Video 14).
- **PF-528 — The 14-Day Breakdown Sequence and the 72-Hour Threshold.** 72 hours of missed meals = behavioural threshold; Days 1–3 panic buying/store raids/fuel runs/cash exhaustion/gridlock → Days 4–7 water pressure failure, generator exhaustion, sewage backup, rolling blackouts, police non-response → Days 8–14 gangs scouting → Days 14–21 cannibalism. Source: 5.36 (Yon / Hanson).
- **PF-529 — Cannibalism at Days 14–21 and the Moral Horizon.** Terminal stage of famine; shifts "norms dissolve." Timing: days 14–21; precedents Leningrad 1941–42, Ukraine 1933, Great Leap Forward 1958–62, North Korea mid-1990s.
- **PF-530 — Minimum Viable Population 10,000 and Post-Collapse Reconstruction.** Rebuilding requires ~10,000 organised people; bottleneck is the all-metal screw-cutting lathe; wood gasification, quicklime, potash soap, SODIS. Timing: 1797 Maudslay lathe; WWII 500,000 European wood-gas vehicles. Source: Dartnell via 5.36.
- **PF-531 — The Six-Step Domino Chain, the Meat Void and the 11-Year Cold-Storage Lows.** Natural gas spike → ammonia/urea curtailment → fertilizer cost quadrupling → application cuts → corn substitution → feed surge → herd liquidation → cheap-meat glut → 3–5 years to rebuild; wartime variant up to 70% commercial food loss. Source: 5.36 / Pinball Preparedness.
- **PF-532 — "FOUR YEARS LEFT: How to Survive 2030."** Arayomi: collapse four years out; 2030 convergence of Agenda 2030, CBDC, digital ID, carbon tracking; wallet-restriction mechanisms (freeze, 5-mile radius, meat/fuel/travel bans); rural "Goshen" sanctuary. Timing: 2030. Source: 5.36 / Propheducation.

#### Part 6 — Surveillance, identity, psy-ops and mind control
- **PF-602 — The Transponder Mandate and the Motor-Vehicle Monitoring Device.** Cooper: P.L. 100-690 studies on aircraft transponders permitting tracking/interception and commercial-vehicle onboard monitoring ("speed, driving time"); Jones's vehicle kill-switch and per-mile-fee claim attaches to 2021–22 infrastructure bills. Timing: signed 18 Nov 1988 (studies); 2021–22. Source: Cooper / 5.21.
- **PF-607 — The Digital Gulag: Digital ID, Vaccine Passport, CBDC and Social Credit, and the Kill-Switch.** Jones: fused ID/passport/CBDC/social-credit stack lets money, movement, medicine, speech "be switched off"; remote vehicle kill-switches; Canada 2022 account freezes as "live pilot". Timing: 2020 framework; Canada Jan–Feb 2022; Russia payment cutoffs March 2022; no completion date. Source: 5.21 Great Reset, Ch. 6.
- **PF-608 — Echelon, TEMPEST, Carnivore, Real ID, No-Fly Lists, TSA and the Cybersecurity Act of 2009.** Marrs/Dice: continuous signals-intelligence and domestic surveillance apparatus assembled statute by statute. Timing: Echelon 1970s; Patriot Act Oct 2001; TSA Nov 2001; Real ID from 2005; Cybersecurity Act 2009. Source: 5.29 Marrs / 5.23 Dice / 5.25 Redfern.
- **PF-617 — The Media-Deactivation Sequence: Silent Washington, Then the Controlled Press, Then the Seizure.** Cooper: silence → press takeover via covert-propaganda directives → outright nationalisation of all media and computer networks. Timing: Treaty of Verona 22 Nov 1822; NSDD 17/77/84/138 (1981–84); REX-84A 1984; seizure undated. Source: Cooper.
- **PF-620 — The Trigger Sequence and the Kill-Switch: Media-Created Anarchy, a Nuclear Terrorist Claim, Suspended Constitution, Seized Media.** Cooper's four steps ending: "The media — radio, TV, newspapers, and computer networks — will be nationalized and seized. Anyone who resists will be taken or killed." Timing: EO 11051 (2 Oct 1962), EO 11490 (Oct 1969), NSDD 84 (11 Mar 1983), NSDD 138 (3 Apr 1984), REX-84A 1984. Source: *Behold a Pale Horse* Ch. 12.
- **PF-623 — Electromagnetic Chaos: Satellites, Radar, Cell Phones, Wi-Fi and Power Lines as the Third Cause of Cancer and Immune Suppression.** Trudeau: satellites, radar, cell phones, Wi-Fi laptops, HD TVs, power lines, fluorescent lights and microwaves cause cancer/immune suppression; devices can neutralize it. Timing: undated. Source: 5.8 Natural Cures.

#### Part 7 — Technology: implants, singularity, space and weather weapons, black budget
- **PF-705 — Continuity of Government: Mt. Weather, Raven Rock, the Greenbrier, Subterrene Patents and Molten Lunar Tunnels.** Swartz & Beckley: underground-base claims rest on verifiable construction stretched beyond the record. Timing: dates mostly unspecified; 1985 Sauder; 1989 Cooper MJ-12; 1995 Schneider; 2001 FOIA. Source: 5.14 Ch. 11.
- **PF-706 — Air Force 2025: "Owning the Weather by 2025" via Precipitation Denial, Storm Enhancement and Fog Control.** 1996 USAF study "Weather as a Force Multiplier: Owning the Weather in 2025" sets a 2025 matrix including space-weather attack (electromagnetic disruption of the ionosphere). Timing: 1996 study → 2025 target; Cohen April 1997 speech. Source: 5.32 Weather Warfare.
- **PF-707 — HAARP: Completion 2005–06 at 3.6 MW Effective Radiated Power, Jet-Stream and Plasma-Layer Patents, Russian Duma Condemnation 2002.** Smith: DoD/DARPA ionospheric heater completed 2005–06 at 3.6 million watts ERP; Eastlund patents; Duma called it "a qualitatively new type of weapon" (2002). Timing: patents 1985–1994; construction 1990s; 2002 Duma; 2005–06 IRI completion. Source: 5.32 Ch. 5.
- **PF-708 — HR 2977 Names "Chemtrails," "Psychotronic" and "Tectonic" Weapons; S.517 Seats Only Insiders.** Space Preservation Act of 2001 (Kucinich) named those exotic weapons, later stripped; S.517 (2005) insider-only oversight. Timing: 1967 Magnusson Bill → 1976 Act → 1977 ENMOD → 2001 HR 2977 → 2005 S.517; ENMOD never formally invoked. Source: 5.32.
- **PF-709 — Project Cirrus (1947) and Project Stormfury (1962–1983): Hurricane Weaponisation and Its Suppression.** Cirrus reversed a hurricane onto Savannah, killing two; Langmuir 99%; findings suppressed/reclassified; Stormfury 10–30% wind reductions attributed to natural variation. Timing: 1947; 1962–1983; 1966 Popeye; 1977 ENMOD; 1994 Hoffman NASA simulations. Source: 5.32 Ch. 2/3.
- **PF-710 — Project Popeye: 2,600 Flights Over the Ho Chi Minh Trail, Laird's Perjury, and ENMOD's Construction as Cover.** ~2,600 sorties, 47,000 units of seeding material, ~$21.6M; Laird denied it in 1972, admitted in leaked 1974 letter; ENMOD as cover. Timing: 1966–1972; 1974 letter; 1976 Pell hearing; 1977 ENMOD. Source: 5.32 Ch. 2/4.
- **PF-711 — Project Faultless (1968), Earthquake Statistics, ELF Biosensing, Tesla Telegeodynamics and Scalar Weapons.** Near-megaton test on a Nevada fault produced 15-ft upheaval, window damage 87 miles away; large quakes rose ~68/yr to ~127/yr, 62.5% of killer quakes within days of a test; remote EM triggering claimed but not demonstrated. Timing: 1890s Tesla; 1968 Faultless; 1992 Mojave quakes; 2004 Sumatra; undated Rauscher/Van Bise predictions. Source: 5.32 Ch. 3.
- **PF-712 — Project Seal's Tsunami Bomb, and Deep Shield / Welsbach Seeding as Denial or Escalation.** Declassified NZ files (1944–45) show a "tsunami bomb" judged potentially "as effective as the atom bomb"; Ch. 7 covers stratospheric Welsbach-seeding patents and "Deep Shield" testimony. Timing: 1944–45 Seal; 1952 Lynmouth (Project Cumulus, Dice); Ch. 7 dates per Smith. Source: 5.32.
- **PF-713 — Contrails as Inadvertent EnMod: The Post-9/11 Flight-Grounding Natural Experiment and the 1977 Funding Cut-Off.** Post-9/11 grounding showed contrail cirrus altered North America's diurnal temperature range by ~0.5°F; open military weather research disappears after 1977 (programme went black). Timing: 1977; Sept 2001; 2006 book. Source: 5.32 Ch. 6.
- **PF-716 — AF/XOIOW Offensive Information Warfare: Dormant Viruses, HPM Munitions and the Holographic "Angry God."** *Defense Weekly* (31 Mar 1997) reported dormant software viruses, lethal high-power-microwave munitions and holographic PSYOPS ("angry god"); programme went black after 1994. Timing: pre-1994 active; after 1994 black; 31 Mar 1997 report. Source: 5.14 Ch. 10.
- **PF-728 — RFID and the Mark of the Beast: VeriChip, the Cashless Transaction Database and Project Blue Beam.** Dice: RFID chips = mark; VeriChip implants tested on Barcelona clubgoers; cashless transaction database + one-world e-currency completes Revelation 13 infrastructure. Timing: 2001 Real ID; 2005 Crème; 2009 Kissinger/Rockefeller quotes. Source: 5.23.
- **PF-729 — Chips in Clothing by 2025, Body-Implanted Smartphones by 2030, and Mind Control by Sound.** Jones: ingestible "biological chip" pill (Pfizer 2018), chips in clothing 2025, body-implanted smartphones 2030; "own the weather" horizon 2025 (Schwab/Malleret's chapter wording per entry). Source: 5.21 Ch. 10.
- **PF-735 — Bell Island: A Satellite-Flagged "Potential Nuclear Blast," Gouged Rock, Dead Chickens, and the Discreet Military Visitors.** Swartz & Beckley present Bell Island as strike signature of a secret government: satellite flagged "potential nuclear blast", rock gouged, chickens dead, discreet US military visitors. Timing: none in source note. Source: 5.14 Ch. 13.
- **PF-736 — The Soviet Fifteen-Million-Watt Generator Sold to the USAF as Secret Directed-Energy Capability.** USSR sold a 15-million-watt generator to the USAF, framed as acquisition of a secret directed-energy capability; no date, seller, recipient programme or base stated. Source: 5.14 Ch. 13.
- **PF-737 — Michel Chossudovsky's Charge That Washington Operates New World Order Climate Weapons, the Anti-Globalisation Bridge.** Smith quotes Chossudovsky in Ch. 4 accusing Washington of NWO climate weapons; bears on the ENMOD legal gap. Timing: Ch. 4 legal sequence 1967→2005. Source: 5.32 Ch. 4.
- **PF-738 — Charles Hatfield's Fatal 1916 San Diego Flood and the Century-Long Legal Vacuum of Liability for Man-Made Rain.** (Companion rainmaking liability entry; no grid/electric content.)

#### Part 8 — Extraterrestrial contact, end-times, branches of the future
- **PF-831 — The Faked Nuclear-Terrorist Emergency: Suspension, Martial Law, the One-Mile Camps, and the "Batch Consignments."** Cooper's full sequence: media-conditioned urban anarchy → nuclear-device announcement → Constitution suspended, martial law, FEMA assumes government → camps → "media nationalized and seized; resistors taken or killed"; rehearsed REX-84A 1984. Timing: latter steps undated. Source: Cooper.
- **PF-843 — Smedley Butler's "War Is a Racket": Wars Financed for Elites While Civilian Supply Chains Are Stripped by Decree.** Wars strip civilian supply chains by decree; "diesel, fertilizer, raw grains and heavy equipment redirected by state decree"; "SCADA-level cyber sabotage as the modern vector; dark-start grids taking weeks or months to repair". Timing: any future broad conflict; 1932–33 Holodomor precedent. Source: 5.36 famine guide (Video 10).
- **PF-845 — Cold-Climate Thermal Survival: The Interior Tent Micro-Climate, Catalytic Propane Heating, and Trangia and Kelly Kettle Cooking.** Post-grid-failure winter: house reaches outdoor ambient within 24–48 hours; interior tent micro-climate, indoor-safe catalytic propane heaters on 20-lb tanks, butane/Trangia/Kelly Kettle, CO alarms. Timing: 24–48h ambient; first hours/days. Source: 5.36 (KingdomSaints-Rising, Charlie Survival).
- **PF-849 — The Vatican's World-Peace Computer, Sovereignty Signed Away by Satellite, and the New World Order Born in Secrecy on 19 January 1989.** (Satellite in title only; no grid/comms content.)

#### `5.36-FAMINE-Complete-Guide.md`
- **Part 6 — Blackouts.** 6.1 fact-check of the viral "Pentagon 90-day blackout preparation guideline": "**No such guideline exists.**"; what is real is "FORTRESS America, a Department of War program announced on 30 September 2026" with five pillars "energy resilience, water, communications, sustainment and logistics, and strategic reserves" and a 30-day program-office deadline; the "90" figure comes from a Fox News report of 25 October 2026 on a 90-day sustainment target for ~500 continental US bases during "a war or grid collapse"; Snopes rated the underlying claim "Mostly True" while the 90-day requirement was undetermined; Ready.gov says "several days," UK three days. Verdict: "the news is real, the framing is not."
- **6.2 Three kinds of blackout.** Grid blackout (generation/transmission/distribution fails; restoration "hours to months"); communications blackout ("mobile data, broadband, or voice is cut, by failure or by government order. India leads the world: 65 shutdowns in 2025, 84 in 2024, 116 in 2023, and 920 of 2,102 global shutdowns since 2016"); payments blackout (UPI carries ~84% of digital retail volume, ~60 crore transactions/day via NPCI; 12 April 2025 UPI failed five hours; four outages in three weeks). 2016 demonetisation as natural experiment: 86% of currency voided overnight, activity fell 2–3 percentage points; "no food crisis" because grain stocks/PDS sat outside cash; "the food system is more resilient than the payment system."
- **6.3 Failure timetable** (0–1h → 3 days–4 weeks): telecom towers on battery → congestion → sites drop → diesel runs dry → towers dark; water pumps stop → tank falling → tank empty → tankers/queues → borewell without pump; sewage pumps stop → surcharge → overflow → contamination; signals dead → gridlock → fuel queues → freight shortage; UPI fails → ATM queues → ATMs empty → cash premium; cold chain fridge 4h → insulin at risk → total spoilage; hospitals UPS 30 minutes → DG load → oxygen/dialysis risk. "The binding constraint in hours 6 to 72 is fuel, water, and information, not generating capacity."
- **6.4 India exposures.** Peak demand 250 GW FY25 → projected 335 GW by FY30; coal stock 86% of normative in Nov 2025 with 13 of 188 plants critical; renewables 46% of capacity but 11–14% of peak; Punjab hit 17,233 MW on 5 July 2025 vs ~6,560 MW own generation (62% imported), 14 lakh tubewells. Telecom: 824,000 towers, 3 million base stations, no battery-hour mandate, typical site 3–6 hours plus diesel; multi-day constraint is diesel resupply. Water: ~4% of national electricity but 30–60% of municipal energy bill; 48% of urban supply groundwater; Delhi 2012 treatment plants stopped because heavy pumps cannot run on diesel; tanks empty 24–48 hours. Cold chain: ice-lined refrigerator 5–10 days unopened but needs 8h/day recharge; 1,332 of 27,000 points get under 8 hours.
- **6.5 What to do.** Before: fill water, charge everything, know gas shut-off. First hour: "Cash if you do not already hold it. A battery radio, because mobile data goes first." First day: medicines/cold chain; which hospital has fuelled generator. First week: fuel, food, spare cylinder, hard-copy contact list with offline maps. "A full spare LPG cylinder. In India, the cooking fuel is more likely to run out than the grain."
- **5.7 Energy.** Nine people need 4–6 kWh/day; Punjab 1 kW panels → 4–5 kWh/day summer, 2–3 foggy winter; suggested 1.5–2 kW panels, 5–10 kWh battery, 3–5 kW inverter; tiers ₹18,000 / ₹55,000 / ₹1,00,000; "Turn off the mains for six hours. You will discover it is the water pump, not the lights."
- **5.9 Information.** Offline archive (~250 GB): Wikipedia/WikiMed/WikiHow/iFixit/Appropedia, medical, water/sanitation, food/agri, law, maps (OSM/Geofabrik, Organic Maps/OsmAnd, OpenTopoMap/Copernicus DEM), education; NAND flash loses charge unpowered and faster in heat — "Power and verify every quarter. Two copies in two places. Checksums. PAR2"; "paper layer" of ten laminated items including "the first-hour blackout card"; local AI is "a convenience, not a lifeline."
- **5.10 Communications.** Starlink holds a licence but not operating commercially as of Oct 2026; amateur radio: ASOC exam any citizen over 12 (₹100), restricted one-hour MCQ, general two hours + 8 wpm Morse, licence ₹1,000/20 years or ₹2,000/life; LoRa/Meshtastic legal in 865–868 MHz under 2021 exemption rules, few km city, further line-of-sight. "Towers run on battery for 3 to 6 hours, then diesel... Mobile data is usually cut before voice. UPI fails independently of both." Tiers: battery radio + 4 power banks + printed contact tree ₹4,000; two Meshtastic LoRa radios ₹12,000; ham licence + VHF handheld ₹25,000.
- **Part 4 / logistics.** Cyber and logistics table row: "Cyber and logistics | 0.05% | Days of disruption, not months"; "A thirty-day diesel shortage empties fair-price shops faster than any harvest failure" (line 352); "The binding constraint is cooking fuel, not grain."

---

### C. Sovereignty-and-Endgame notes

#### [[WAR & COLLAPSE FORECAST — WHAT THE 18 BOOKS SAY]]
- **Weather/EM/EMP keyword counts.** Fixed war/collapse lexicon included `electromagnetic pulse|EMP`. Weather Warfare: 29 hits on 16 distinct pages; Population Control 29/24; Secret Black Projects 8/6; Dice 22/18; Beale etc. Caveat: keyword counts are not prediction counts.
- **Only dated world-war claim** is Jeffrey's (attributed to *Intelligence Digest*): Russia/CIS–Muslim treaty to invade Israel "between 1995 and 1999," p.191; failed. 10 of 11 checkable dated claims failed.
- **Topic-relevant trigger quotes:** Dice accepts a possible "cyber/ATM outage" (p.11) as a trigger (Section 3 Stage 1, p.97); trigger list also includes oil shock, false-flag attack, terrorist nuclear device, market crash, major strike, Middle East war.
- **Rivera (Final Warning):** oil-crisis scenario — "a large-scale oil crisis... would cause an economic collapse. Law and order would not exist in this scenario, as the population would fight among themselves for the limited resources... thus making the perfect situation for a World Government to step in" (p.459); martial law (p.460); Red list (p.477). Legal machinery: Senate Report 93-549 quoted (p.149): "President may: ... institute Martial Law, seize and control transportation and communication..." (Section 4.4).
- **Weather Warfare entry:** "Capability exists; covert use probable but unproven. Its own dramatic collapse scenario appears only inside a quoted anonymous source"; author restricts himself to "anecdotal and circumstantial" proof (pp.11, 29–30, 314–317, 321–322). Evidenced item: "The Air Force 2025 study and its white paper 'Weather as a Force Multiplier: Owning the Weather in 2025' exist." (Smith, p.29–30).
- **Emergency powers:** evidenced that emergency-powers statutes exist and are broad (Senate Report 93-549, Rivera p.149).
- **Mullins:** "world war, world economic collapse, or both" (p.81); energy irrelevant.
- **Assessment section (labelled judgement):** "treat [war] as low-probability, high-impact, and unforecastable... the correct response is *insurance*, not *positioning*."

#### [[CONSPIRACY THEORY PREDICTIONS]]
- 368 entries keyed to PF-101–PF-855; each block has **Claim / References / Timing** with verbatim quotes and vault wikilinks. It duplicates the Predicted Futures catalogue at condensed length but adds line-level references and a distinct index. Topic-relevant entries (same PF IDs as section B; each has Claim, References, Timing):
  - **PF-130** (manufactured energy/food scarcity), **PF-142** (continuity plans/Maelstrom), **PF-216** (Great Reset of energy; California blackouts), **PF-222/223** (2027–29 resource conflict; Feb 2027 cyber retaliation).
  - **PF-408/409/410/413/414/416/417/422/423/430/437** (EO 11490/11051, Mount Weather, relocation centres, Garden Plot/Cable Splicer, REX-84A, media nationalisation sequence, World Currency Control).
  - **PF-524/525/527/528/529/530/531/532** (nitrogen/Hormuz, 48-hour unliveable city, 72-hour threshold, 14-day breakdown).
  - **PF-602/607/608/617/620/623** (transponder/kill switch, digital gulag, Echelon/Cybersecurity Act, media deactivation, Cooper kill-switch sequence, EM chaos).
  - **PF-705/706/707/708/709/710/711/712/713/716/729/735/736/737** (COG sites, Air Force 2025, HAARP, HR 2977, Cirrus/Stormfury, Popeye, Faultless/scalar, Seal/Welsbach, contrails, AF/XOIOW, implants, Bell Island, Soviet generator, Chossudovsky).
  - **PF-831/843/845** (faked nuclear-terrorist emergency; wartime redirection/SCADA sabotage/dark-start grids; cold-climate grid-failure survival).
- Representative verbatim references: PF-527 quotes "preparing for a famine, Video 14" ("Backsiphonage..."; "40 to 50 million food calories"; "stripped... in under 36 to 48 hours"); PF-620 quotes *Behold a Pale Horse* ch. 12 p.223 ("The Government will then suspend the Constitution and declare martial law."); PF-706 quotes 5.32 "In 2025, US aerospace forces can 'own the weather'..." and "Mother Nature gives great plausible deniability."

#### [[All 2929 Predictions]]
Topic-relevant lines (line numbers in that file):
- L224 **PF-222** — resource conflict 2027–2029 over electricity, water, land and compute (above 70%).
- L225 **PF-223** — Feb 2027 Taiwan/Agent-2 flashpoint; US retaliates with cyberattacks.
- L392 **PF-527** — 48-hour unliveable city after grid failure.
- L421 **FAM-8 — Municipal Water Grid Fragility: Tap Water Stops Within 24 to 48 Hours** — KingdomSaints-Rising: when power grids fail, tap water stops within 24–48h; municipal backup diesel generators carry 24–72 hours of fuel.
- L422 **FAM-9 — The 48-Hour Urban Unliveability Timeline and the Supermarket Calorie Paradox** — Dartnell: city unliveable within 48 hours of nationwide grid failure; supermarket 40–50M calories stripped in under 36–48 hours.
- L432 **FAM-19 — Wartime Redirection of Inputs and Cyber Sabotage of Critical Infrastructure** — major war restricts microchips/combine parts/fertilizer/diesel, cutting commercial food yields up to 70%; cyberattacks on SCADA industrial control systems as equivalent vector.
- L436 **FAM-23** — UK imports 48–50% of food, 3–5-day supermarket inventory, emptied in 48–72 hours.
- L494 **PF-707** — HAARP 3.6 MW ERP 2005–06.
- L554 **PF-829** — Ark as capacitor/electricity motif (not grid-relevant).
- L570 **PF-845** — cold-climate grid-failure survival.
- Energy/AI context rows: L81/L710/L888 **R1-074** — data centres 8–12% of US electricity by 2028 (from ~2.8% in 2026); L661 **R6-080 / R6-177** — energy as binding constraint; L2675 **CP-Economics-3** — "As of September 2026 the constraint on AI expansion is the electricity grid, not physics"; L2416 **SMT-Cosmology-6** — energy becomes compute ceiling, grid conflict including NY moratorium and 125+ protest sites by 2028; L2516 **SG-telecom-67** — telecom/internet access "survives" as toll rail; L1388 **[ADDED]-4** — IEA data-centre electricity 415 TWh (2024) → ~945 TWh (2030).

#### [[ELITE MONEY MECHANICS — THE DEEP PLAYBOOK]]
- **No direct grid/blackout/electricity/internet-shutdown content.** The playbook concerns the 26 wealth-preservation mechanisms and Indian tax execution layer. Only topic bridge: header links to "[[CYBER ATTACKS ON BANKS - CONSOLIDATED|ECONOMIC COLLAPSE & BANK FAILURE - CAPITAL PLAYBOOK]] — the survival layer: DICGC, cyber, banks, allocation"; mentions "electricity, water and society dues" only in SARFAESI due diligence and "collapse proof" courses in the what-not-to-do list.

#### [[ANATOMY OF THE STATE & MACHIAVELLIAN SOVEREIGNTY THESIS]]
- **Emergency takeover instruments:** cites Rivera (Final Warning Ch. 9 pp. 449–450) and Cooper (Behold a Pale Horse Ch. 6 & 11) cataloguing "pre-signed FEMA Executive Orders (EO 10346, 10995, 10997, 10998, 10999, 11000, 11310, 11490, 11921)" and REX-84A: any constitutional protection "vaporizes instantly upon a declared emergency, authorizing State confiscation of all power, farms, transport, media, and civilian labor."
- **Power blackouts as PRS/crisis trigger:** quotes Icke (*The Answer* p.233 & Ch. 6) "Problem-Reaction-Solution": create or allow "terror, plague, grid failure, financial panic" → terrified public → pre-prepared police-state/CBDC "Solution"; "Doctrine 1" notes "When power blackouts (`kKFzwhHwhnQ`), bank freezes (`-hnvMJIL8dc`), or riots strike, 98% of your peers collapse into Tavistock 'Future Shock' panic"; Phase A cover story: LiFePO4+solar framed as "Study/laptop backup for exams during summer power cuts"; Phase C "The Moment the Grid or Banks Freeze."
- **FORTRESS / grid asymmetry:** under DoD FORTRESS, "200+ military installations receive Janus nuclear microreactors and 90-day off-grid survival bunkers—while civilian cities, rail lines, ports, and hospitals immediately outside the gates are abandoned with 0 days of backup beyond 72 hours of diesel!"
- **Rothbard's 6 Strategic "Command Posts"** (p.54 fn.42): #3 Control of Money & Banking; #4 "Communication & Transportation Channels (post, highways, air, telecom switches)"; #5 "Irrigated Water & Public Land (Karl Wittfogel's Oriental Despotism — choke-point over survival)"; #6 Education & Information.
- **Offline/EMP resilience layer (Doctrine 4):** "Faraday 512GB–1TB NTFS+PAR2 Master SSD (~420 GB Ark) + 2x 64GB encrypted USB Go-Binders"; "Kiwix medical/engineering .zim archives"; "Air-Gapped BIP-39 Stamped Steel-Washer Seed Plate ... surviving fire, water, and EMPs"; offline dual-tier knowledge ark `185 GB` internal + `420 GB` Faraday SSD; AI export work from "Buckets A/D solar+power bank backup."
- **Other:** tax/regulatory-antigrain — "surveillance-grid," "tax, regulate, surveillance-grid" race; "water/farms/transport/media/air" seizure; Great Taking/CBDC lockouts heading; "pre-cut all federal payments" not grid related.

---

### D. Other vault notes

#### [[research-log|research-log.md]]
- **§6 — "28-Source Blackout, Civil Unrest, Famine, Internet Shutdown / Local AI & Rothbard/Sovereignty Synthesis (Nov 2026)"** (lines 85–95), dated 2026-11-15:
  - Sources: 15 Desktop PDFs (incl. Matthew Stein *When Technology Fails, 2e*, 1,101 pp.) + 13 YouTube blackout/preparedness transcripts (`EDwKsWRSU9w`, `U_d_OIgXNYU`, `kKFzwhHwhnQ`, `pk6AvkU-paQ`, `kgcEx8NgTUk`, `cAJ215NyRZo`, `1gN5FowYCho`, `-hnvMJIL8dc`, `jx0nvl3yODw`, `G715K79Tm8g`, `FwRkEd-MoLo`, `c6nbV0YC5uc`, `haoHenu3v5s`) + local offline AI on ASUS ProArt P16.
  - Stein extractions: 20°F shelf-life half-life rule; dry-ice CO2 fumigation (pp.161–165); nuclear fallout 7–10 gamma decay & FEMA halving thicknesses ("3.6 in earth / 14 in books"; p.233); Cryptosporidium/THM water chemistry, silver water preservation (0.05 ppm), 50-gal slow-sand + dual 3-in charcoal drum filters, SODIS (140°F half-black PET), 8-layer sari filtration (52% cholera reduction; pp.258–280); 24-in double-dug biointensive beds (p.320); 27V 9V-battery colloidal silver generator (pp.599–602); herbal substitutes (pp.607–610); Bob Beck protocol (pp.650–653); 8-step solar/MPPT/battery sizing math (pp.773–820); green-sand casting (p.854); wood-ash lye/soap (pp.918–928); 3-stage grain mashing & ethanol distillation (pp.932–941); pine-pitch/hide glue (pp.942–943).
  - Offline AI stack: ASUS ProArt P16 (`H7607BA-SE463WS`) — "NVIDIA RTX Spark N1X SoC (ARM64 Grace CPU + 6,144-core NVIDIA Blackwell RTX GPU)", 64GB LPDDR5X, 1TB NVMe; Qwen3.8-27B via `win-cuda-arm64 llama-server.exe` (`-np 1 -ctk q8_0 -ctv q8_0 -fa on`), Q8_0 ~29 GB AC / Q4_K_M ~16.8 GB battery-saver, `mmproj-F16.gguf`, `bge-m3` RAG over "~185 GB Internal Core Ark and trimmed ~420 GB (512GB–1TB NTFS+PAR2) Faraday Master Ark."
  - "4-Scenario First-Principles & Inversion Audit (Blackout, Famine, Civil Unrest, Internet Shutdown)": eliminated 40+ traps within $1,000 (~₹85,000): "air-gapped foil-out window cards & wet-bulb heatstroke defense"; "0°C LiFePO4 sleep-bag thermal insulation + 14-day fog load shedding (12–15 Wh/d)"; "oil-sealed P-traps & zero bleach in toilet buckets (chloramine prevention)"; "sanded bare-steel Faraday tins w/ copper EMI tape"; Haybox + butane + *Moong*/*Masoor* + Whole Milk Powder/Soy; Khapra-proof 15L steel tins; "60s flash-boiled sprouts"; solid NaDCC/DPD + Activated Alumina/Fe0 Punjab arsenic defense + 7-day refeeding ramp; hostel curfew pre-staging + "06:00 AM blend" + WPC-legal PMR446 ("10–15m SW antenna wire"); "2L foam room extinguisher + ABEK1/OV+P3 mask + CO alarm + verified aluminum/SWAT-T tourniquets"; "zero-indoor-fuel rule"; ARM64 `-fa on` + `ArkAdmin` BitLocker resilience; cool-water-only lye flush; 10–15% non-potable ethanol foreshot cut.
  - PDF verification: Full Spectrum Dominance covers RAND swarming, Color Revolutions, Georgia 08-08-08, Empire of Bases, nuclear/space dominance; Rivera Ch. 9 pp.449–450 documents EO 10346, 10995, 10997, 10998, 10999, 11000, 11310, 11490, 11921; Cooper Ch. 6 cites EO 10995/10997/11490.
  - YouTube signals: `kKFzwhHwhnQ` — "Nov 27 8:00 PM Punjab-wide air-raid siren & backend blackout mock drills post-Pahalgam"; `G715K79Tm8g` & `FwRkEd-MoLo` — "Pentagon FORTRESS 90-day off-grid base hardening (Janus nuclear microreactors, Cheyenne Mountain COG, unprotected commercial ports/rail, 0-day civilian hospital asymmetry)"; `jx0nvl3yODw` — aspirin hydrolysis + kidney bean rotation; `-hnvMJIL8dc` — *The Great Taking*, Go-Binder, small bills, junk silver; `haoHenu3v5s` — cognitive non-compliance, Stockholm syndrome, AI mastery vs. Luddite serfdom.
  - **Applied in:** SOVEREIGN SURVIVAL & POWER MASTER INDEX; [[GRID, ELECTRICITY & INTERNET SHUTDOWN — CONSOLIDATED|BLACKOUT — SOLO SOVEREIGN PREPAREDNESS PLAN]]; CIVIL UNREST; FAMINE; ANATOMY; [[GRID, ELECTRICITY & INTERNET SHUTDOWN — CONSOLIDATED|INTERNET SHUTDOWN, OFFLINE ARK & LOW-TECH SELF-RELIANCE PLAN]].
- **§5 (lines 73–79):** "Grid Interconnection Brokerage" — multi-year queue backlogs across PJM, ERCOT and CAISO make electrical interconnection (not GPUs alone) a decisive bottleneck for hyperscale compute and energy projects; behind-the-meter microgrid brokerage.

#### [[4.17-ROUGH-WORK|4.17-ROUGH-WORK.md]]
- **PART 4 — Geopolitics, 2027–2030 Crises & Preparedness (§5.1–5.3, lines 621–647):** 2027–2030 window (CBDC, biometric digital IDs); "Manufactured Crises"; "Conflict in key energy corridors risks triggering agricultural shocks"; "**Urban Fragility**: Modern metropolitan centers lack local food, water, and energy production. In major infrastructure disruptions, urban supply lines can experience severe shortages within 48 to 72 hours." §5.3 "Physical Anchors": "off-grid energy generation"; financial architecture with "physical cash reserves".
- **"# GREAT BLACKOUT" (lines 650–670):** "we don't have much time to prepare for the great blackout. It starts at 17 nov. Work hard because it is coming." Further bullets: "It is the end times"; billionaires building bunkers; permanent surveillance via phone/laptop/smart TV; "you should not be dependent on government... Don't depend on government for anything like food, water, community"; "**cyber attacks will increase in the coming times, starting 2027. prepare for it.**"
- **"Prepare for What Is Coming: Notes on Five Videos" (lines 673–1069):**
  - Summary table: Video 1 GTA V commentator — "Cyberattacks and AI will cause global disruption and government control"; advice "store food and water." Video 4 Mike Martins — "Elites engineer blackouts, bank failures, wars, and shortages for 2027 to 2030."
  - Video 1 details: cyberattacks "the largest threat of our lifetime" because payments, food, healthcare, GPS, banking depend on the internet; "If the internet stops, people will panic over three daily losses: no GPS, no food orders, and no access to bank accounts"; cites France accusing Iran of cyberattacks on supermarkets, a Vanderbilt University hack, attacks on refrigerators, healthcare, blood banks; argues incidents give governments a "clean slate" to "shut off the power grid or restrict technology 'for our protection'"; when an attack hits one country others take "preventive measures" and shut off grid/internet in a domino effect; Paraguay claim (half population lost bank-account access); predicts an AI/cyber crisis more than Middle East conflict.
  - Video 2 Carl Vernon: "repetitive fear stories" push next war/illness/blackout/cyberattack (line 819).
  - Video 4 Mike Martins (lines 909–990): on-screen sticky-note list "2027 is going [brutal], Rolling Blackouts, Dark Winter, Cyber Attacks, Bank Failures, AI-Robots, Food Water Shortages"; predicts "engineered quadrant blackouts from 2027 to 2029, tested in the U.S. Northeast (New York, Philadelphia, Pittsburgh, Boston)" compared to 1977 NYC blackout; says chaos will impose permanent martial law; urban apartments/condos "war zones" during outages ("residents cannot flush toilets for two weeks"); cyberattacks on banks, debit machines, soda machines, Starbucks, fast-food systems, Walmart AC; "Black Swan" bank holiday/bail-ins/digital ID cash conversion 30–50 day window; advises hold cash, gold, silver; water tip: fill 2L bottles/milk jugs to brush teeth and flush toilets; says he left Vancouver in 2016 for a "two-stoplight town."
  - Video 5 Rev. Chris Wickland: "Paraguay Bank Collapse" claim (~3 million without wages, pensions, savings) and "Government Emergency Warnings" about cyberattacks/war disrupting food and money.
- **"What to Do Instead" (lines 1047–1069):** frames the five videos as blending real worries with unverified claims; practical steps (kept as a content note only).
- **PART 6 — Mungermaxxing (lines 1188, 1217–1218):** "electric cars like tesla can be hacked... Never get a tesla"; "prepare for banks facing cyberattacks and digital money disappearing. This is all part of the script"; "**prepare for a blackout before christmas this year.**" Also line 148 (earlier Part): surplus into "physical-bottleneck funds (power grid, nuclear, copper...)".

#### [[03-Knowledge/2-Mind/5-Hidden-Power-and-Risk/README|5-Hidden-Power-and-Risk README]]
- Lists the 28-source synthesis (15 PDFs + 13 YouTube transcripts) under "Active Solo Execution Suite (Nov 2026)" within a Tier 0 (₹0) → Tier 1 (₹5,000) → Tier 2 ($1,000 / ~₹85,000) solo hostel/home footprint.
- Key linked plans: [[GRID, ELECTRICITY & INTERNET SHUTDOWN — CONSOLIDATED|BLACKOUT — SOLO SOVEREIGN PREPAREDNESS PLAN]]; same page linked as "INTERNET SHUTDOWN, OFFLINE ARK & LOW-TECH SELF-RELIANCE PLAN"; CIVIL UNREST — CONSOLIDATED; FAMINE — SOLO SOVEREIGN PREPAREDNESS PLAN; ANATOMY OF THE STATE; SOVEREIGN SURVIVAL & POWER — MASTER INDEX.
- File index (lines 28–93) covers `5.1`–`5.36`; `5.11` records the original Predicted Futures Master List was split into 3 parts on 2026-10-19 (each under 1 MB, 954 KB + 953 KB + 414 KB) to keep Obsidian fast; notes numbered 33–63 are the split PF part files, `5.36` is the FAMINE guide.

---

*Engineering and civil-defence synthesis. Not electrical, medical or legal advice. Verify local fuel, electrical and building codes, and confirm medical contingencies with a clinician. Reassess quarterly.*
