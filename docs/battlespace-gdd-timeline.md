---
title: Lean GDD Timeline - Month 11 to Early Access
layout: default
---

# BATTLESPACE - LEAN GDD TIMELINE: MONTH 11 TO EARLY ACCESS
**Version 3.0 · Dec 2026 · Source: Master GDD deck (94 slides) + [Lean GDD]({{ site.baseurl }}/docs/battlespace-lean-gdd)**

The Master Roadmap reaches Early Access at **Month 32 (Oct 2028)**. This lean version gets there at **Month 25 (Mar 2028)**, seven months sooner. It does that in four ways:

1. **Assets are already done.** Most models and animations exist, so art doesn't hold up the schedule. Content work becomes data entry: wiring existing meshes and animations into data assets.
2. **Three parallel tracks.** Netcode, MDO systems and Protocol/feature work run side by side instead of one after another.
3. **AI writes the boilerplate.** AI scaffolds the C++ systems, automation tests, data tables, UI widgets and load-test bots. People own the netcode architecture, game feel and balance.
4. **A smaller Early Access.** EA ships MDO in full plus **Protocol Lite**: extraction, stash, credits and unlocks. Helicopters, the flea market, hideout, crafting, deadly respiratory (Stage B) and 100+ per side become post-launch updates.

---

## CURRENT STATE (END OF MONTH 10)

Assumed from the Lean GDD roadmap. **Update the Status column before Month 11 starts.**

| Area | Status | Notes |
| --- | --- | --- |
| SKG Framework + Terminal Ballistics | Done | Ballistics work in M12 is validation, not a new build |
| Movement, shooting, damage | Done | Lean M1-2 |
| Grid capture + tickets | Done | Becomes the base for the town node in M12 |
| 6 core roles + 6-player squads + SL spawn | Done | Lean M5-6 |
| 32v32 on AWS GameLift, lag compensation | Done | Lean M7-8; Replication Graph not in yet |
| Launch map art, audio, lighting pass | In progress | Lean M9-10 (this month) |
| Models (weapons, vehicles, characters, props) | Mostly done | Audited in M11 (see Track C) |
| Animations (1P/3P locomotion, weapons, interactions) | Mostly done | Audited in M11 |
| Replication Graph, ledger, persistence | Not started | M11 |
| Logistics, Supplies, Commander, FOBs | Not started | M12 to M15 |
| Inventory, medical, extraction, progression | Not started | M13 to M19 |

---

## LEAN RULES

1. **One goal per month.** If a DoD item fails, it carries over and the next month drops its **cut-line** task to make room.
2. **Every system ships with an automation test.** AI writes the first draft of the test from the DoD; a person reviews it.
3. **Playtest every Friday,** 30 minutes minimum, on a dedicated server. Log the KPIs below.
4. **Nothing new goes in until after EA.** New ideas go to the post-EA backlog.
5. **The server is authoritative** for hits, medical, seats, town and link state, Supplies, spawns and rewards (slide 65). Clients only predict and reconcile.
6. **Every reward and transaction is keyed by one ID.** That covers purchases, deliveries, builds, extractions and trades.

### Three Tracks (Team of 2 to 3 + AI)

| Track | Owner | Scope |
| --- | --- | --- |
| **N: Netcode & Persistence** | Technical Director | Replication Graph, authority, ledger, backend, load tests, reconnect |
| **G: MDO Systems** | Gameplay programmer | Logistics, Supplies, construction, Commander, spawns, vehicles, win conditions |
| **C: Content & Protocol** | Gameplay/UI + AI | Asset wiring, weapons, inventory, medical, UI, maps, progression data |

On a team of 2, Track N and Track G share one person, and Track C hands its cut-line tasks over first.

---

## TIMELINE AT A GLANCE

| Phase | Months | Dates | Gate (red diamond) |
| --- | --- | --- | --- |
| 0 · Lean wrap-up | M10 | Dec 2026 | Baseline build tagged |
| 1 · Foundation | M11-M12 | Jan-Feb 2027 | **G1 Prototype:** links drive spawns on a dedicated server |
| 2 · MDO Vertical Slice | M13-M15 | Mar-May 2027 | **G2 Slice:** slide 61 loop + failure test pass |
| 3 · Alpha | M16-M20 | Jun-Oct 2027 | **G3 Alpha:** 50v50 load test + settlement tests |
| 4 · Beta | M21-M23 | Nov 2027-Jan 2028 | **G4 Beta:** open beta weekend + 48 h soak |
| 5 · Early Access | M24-M25 | Feb-Mar 2028 | **G5 Launch:** live on Steam |
| 6 · Post-EA updates | M26+ | Apr 2028+ | One update every 6 to 8 weeks |

| Month | Track N: Netcode | Track G: MDO | Track C: Content & Protocol |
| --- | --- | --- | --- |
| M11 Jan | Replication Graph, load harness | Ledger, authority matrix | Asset audit → data assets |
| M12 Feb | Persistence backend | Logistics graph, towns, spawns | Weapon customization |
| M13 Mar | Retry/idempotency tests | Supply trucks + generation | Grid inventory backend |
| M14 Apr | Placement validation | Construction radial + FOB | Inventory UI |
| M15 May | Reconnect convergence | Commander, tactical map v1 | First-deploy screen, onboarding |
| M16 Jun | Medical replication | Territory command axes | Medical core + radial |
| M17 Jul | Spawn scaling | Full spawns + structures | TCCC actions + feedback |
| M18 Aug | 32v32 vehicle load test | T1 vehicles + win conditions | Match entry flow |
| M19 Sep | Extraction settlement | Stat tracking hooks | Progression engine |
| M20 Oct | 50v50 load test | Ledger abuse tests | Closed alpha build |
| M21 Nov | World Partition streaming | Full launch map logic | Unlock trees, tactical map |
| M22 Dec | Perf + soak tooling | Balance pass | Protocol Lite economy, VFX/audio |
| M23 Jan | EAC, 48 h soak | Onboarding fixes | Open beta weekend |
| M24 Feb | Release candidate | Bug fixing | Steam page, trailer, keys |
| M25 Mar | Day-one patch | Launch | Launch |

---

## KPI DASHBOARD (MEASURED EVERY FRIDAY PLAYTEST)

Slide 65 leaves the thresholds open. These are the working targets; confirm them after the M11 baseline run.

| KPI | Target | Gate |
| --- | --- | --- |
| Client FPS (64 players, min spec) | ≥ 60 FPS | Every gate |
| Server frame time | avg ≤ 16.7 ms, p95 ≤ 25 ms | G1 onward |
| Bandwidth per client (down) | ≤ 64 KB/s at 32v32, ≤ 96 KB/s at 50v50 | G2 onward |
| Average latency | < 80 ms | Every gate |
| Packet loss tolerated without desync | 2% | G3 onward |
| Crash rate per session | < 2% | Every gate |
| Load time | < 90 s | G4 |
| Ledger reconciliation errors | 0 | Every gate |
| Duplicated rewards (any source) | 0 | G3 onward |
| Reconnect state convergence | ≤ 5 s | G2 onward |
| First-time testers who can explain a disabled spawn | ≥ 80% | G2, G4 |
| Soak stability | 48 h, 0 server failures | G4 |

---

## PHASE 0: LEAN WRAP-UP

### MONTH 10 (Dec 2026): MAP & POLISH WRAP-UP (current)
**Goal:** Close the Lean GDD with one finished map and a frozen baseline.

- Finish the art, audio, lighting and performance pass on the launch map
- Fix crashes and blockers from the beta weekend
- Tag the lean baseline in Perforce
- Freeze the EA scope against this document (slide 8)

**Deliverable:** Tagged baseline build; signed-off EA scope.
**DoD:** 60+ FPS with 64 players; under 2% crash rate; EA scope frozen until the G2 review.

---

## PHASE 1: FOUNDATION (M11-M12)

### MONTH 11 (Jan 2027): NETWORK, LEDGER & ASSET AUDIT
**Goal:** The server backbone both modes depend on, plus a full picture of the assets that already exist.

**Objectives**
- **N:** Integrate Replication Graph with nodes for players (spatial grid), vehicles, dynamic structures and always-relevant team state (slide 64)
- **N:** Load-test harness: headless bot clients (`-nullrhi`), CSV Profiler + Networking Insights capture, scripted 64-bot run (slide 65)
- **G:** Write the server-authority matrix: hits, medical, seats, town/link, Supplies, spawns (slide 65)
- **G:** `UBSLedgerSubsystem` for Money and Supplies with idempotent transaction IDs and an append-only log (slides 10, 18)
- **G:** Pick the persistence backend in **week 1**. Lean pick: a REST service + Postgres on the existing AWS account, where every write carries an idempotency key. Define the stash, credits and unlocks schema (slide 5)
- **C:** Asset audit. Catalogue every model and animation in a manifest (status, sockets, collision, Nanite, LODs). An AI-written editor Python script generates `UBSItemDefinition` / `UBSVehicleDefinition` Primary Data Assets from the manifest
- **Cut line:** Bandwidth breakdown per actor class (moves to M12)

**Deliverable:** Dedicated server on Replication Graph, writing to the ledger and saving a stash; asset manifest.

**Measurables / DoD**
- [ ] 10,000 randomized retried purchases in an automation test, every one charged exactly once
- [ ] 100 of 100 stash save → server restart → load cycles return identical data
- [ ] One 64-bot load run recorded: hardware, server frame time avg/p95, KB/s per client
- [ ] 100% of existing assets catalogued; ≥ 80% wired to data assets

```cpp
// Core contract for M11: every economy write goes through this.
USTRUCT()
struct FBSLedgerTxn
{
    GENERATED_BODY()
    UPROPERTY() FGuid TxnId;            // Client-generated, reused on retry
    UPROPERTY() EBSWallet Wallet;       // Money (player) | Supplies (team)
    UPROPERTY() FUniqueNetIdRepl Owner; // Player or team owner
    UPROPERTY() int64 Delta = 0;
    UPROPERTY() FGameplayTag Reason;    // Purchase.FOB, Delivery.Supply, ...
};

UCLASS()
class UBSLedgerSubsystem : public UWorldSubsystem
{
    GENERATED_BODY()
public:
    // Server only. Returns the original result when TxnId was already applied.
    EBSLedgerResult Apply(const FBSLedgerTxn& Txn);
private:
    TMap<FGuid, EBSLedgerResult> Applied; // Idempotency table, persisted with the log
    TArray<FBSLedgerTxn> Log;             // Append-only, used for reconciliation
};
```

### MONTH 12 (Feb 2027): TERRITORY & LOGISTICS GRAPH (GATE 1: PROTOTYPE)
**Goal:** Towns and the links between them exist and decide where players can spawn.

**Objectives**
- **G:** `UBSLogisticsGraphSubsystem`: nodes, links, path to Main HQ, downstream nodes offline on a broken link (slide 13)
- **G:** `ABSTownNode`: AI-held state, Power + Comms, hold volume, capture rules. Extends the existing grid capture (slides 6, 15)
- **G:** Spawn eligibility service with a reason enum for disabled spawns (slide 19)
- **G:** Commander vote + role as `UBSRestrictionRule` data assets (slide 58)
- **N:** Persistence backend live; stash save/load wired to the dedicated server
- **C:** Graybox slice map: Main HQ, one town, one route (slide 61)
- **C:** Weapon customization on existing attachment models: sockets, compatibility table, live stats, presets (slides 23, 87)
- **C:** Validate Terminal Ballistics against G1/G7 reference tables (slide 59)
- **Cut line:** Weapon presets (moves to M14)

**Deliverable:** G1 prototype playtest, 8v8 on a dedicated server.

**Measurables / DoD**
- [ ] A town captures only when AI is cleared **and** Power **and** Comms are restored (automation test covering all 8 combinations)
- [ ] Cutting a link disables the town's spawn on every client within 1 s
- [ ] Every disabled spawn shows a reason; 0 spawns are disabled without one
- [ ] Bullet drop within ±5% of reference tables at 100/300/600 m
- [ ] **Decision point:** if Replication Graph or the ledger is unstable, push the slice back one month

---

## PHASE 2: MDO VERTICAL SLICE (M13-M15)

### MONTH 13 (Mar 2027): SUPPLY LOOP + INVENTORY BACKEND
**Goal:** Supplies flow from towns to the team.

**Objectives**
- **G:** Supply truck (Chaos vehicle, existing model) with pickup → delivery (slide 13)
- **G:** AI truck driving connected routes on spline paths with a behaviour tree (Mass Entity waits until post-EA)
- **G:** Supply generation from online towns that stops on the same tick a link breaks (slide 10)
- **G:** HUD alerts for supply, spawn and capture; delivery confirmation (slide 9)
- **C:** Grid inventory backend: equipment slots, weight, volume, quick slots, secure container (slide 22)
- **Cut line:** Overweight slowdown (moves to M14)

**Deliverable:** Internal test where trucks deliver Supplies to HQ.

**Measurables / DoD**
- [ ] 1,000 of 1,000 deliveries under a forced retry each credit exactly once
- [ ] Generation stops within 1 server tick of a link break
- [ ] AI truck completes 20 of 20 route runs, never stuck for more than 10 s
- [ ] Inventory stacks round-trip through save/load with 0 differences

### MONTH 14 (Apr 2027): CONSTRUCTION & FOB + INVENTORY UI
**Goal:** Supplies turn into a forward spawn.

**Objectives**
- **G:** Construction radial: hold middle mouse, yellow highlight, role gate, greyed options (slides 20, 73, 74)
- **G:** Placement ghost, 30 to 40 m range, server validation (slide 21)
- **G:** FOB: authorize, debit Supplies once, becomes a spawn (slide 19)
- **N:** Purchase check at commit: role, authorization, prerequisites, balance (slide 18)
- **C:** Inventory UI: loadout silhouette, 10 × 5 grid, details panel, loot container, hotbar 1 to 6 (slides 83 to 89)
- **Cut line:** Loot container UI (moves to M19)

**Deliverable:** Players build a FOB and respawn at it; the inventory matches the mockups.

**Measurables / DoD**
- [ ] Only Commander, SL, Engineer and TL can open the radial (role test covers all 6 core roles)
- [ ] A rejected purchase changes 0 balances and shows a reason
- [ ] A FOB build debits exactly once under a forced retry
- [ ] Inventory feedback under 100 ms; transitions within the slide 91 timing ranges; 60 FPS on the low-end PC

### MONTH 15 (May 2027): COMMAND, ONBOARDING & GATE 2 (VERTICAL SLICE)
**Goal:** Pass the slide 61 exit criteria.

**Objectives**
- **G:** Commander spending authority and delegation to SLs and Engineers (slide 18)
- **G:** Tactical map v1: M to toggle, contour view, pan, zoom, squad, objectives (slides 75, 76)
- **C:** First-deployment screen: squad, role, eligible spawns, disabled-spawn reasons (slide 9)
- **N:** Reconnect convergence for town, balance and spawn state (slide 61)
- **All:** Full-loop playtest (deploy → capture → restore Power + Comms → deliver → build FOB → respawn) and failure test (break link → check supply/spawn → reconnect a client)
- **N:** 16v16 squad-scale traffic test (slide 65)
- **All:** Close the four open Protocol decisions now, so M19 starts from a spec (slide 4)

**Deliverable:** Vertical slice build; 16v16 playtest with outside testers.

**Measurables / DoD (G2)**
- [ ] Loop completed in 3 of 3 sessions
- [ ] 100% of clients show the same town and spawn state
- [ ] Reconnect converges in ≤ 5 s
- [ ] ≥ 80% of first-time testers can say why a spawn is disabled
- [ ] Go/no-go decision written down
- [ ] **Decision point:** if the slice fails, cut dynamic capture points and reduce territory command to 3 axes (Supply, Defense, Reinforcement)

---

## PHASE 3: ALPHA (M16-M20)

### MONTH 16 (Jun 2027): TERRITORY COMMAND + MEDICAL CORE
**Goal:** The Commander shapes the war, and wounds matter.

**Objectives**
- **G:** Five allocation axes per town, summing to 100%, with a 30 to 90 s interruptible transition, implemented as data-table multipliers (slides 14, 16, 17)
- **G:** SL Money boost for one axis, e.g. +20% Repair for 3 min (slide 17)
- **G:** 30/70 objective income split plus performance bonuses (slide 12)
- **C:** ACE-style trauma: per-body-part damage, bleeding, pain, fractures (slide 38)
- **C:** Medical radial + body diagram + torso submenu from the existing mockups; give it a new key, since M is the map (slides 42 to 49, 75)
- **N:** Respiratory Stage A: SpO₂ visible, no lethality (slide 41)
- **Cut line:** Dynamic capture points (become post-EA if they slip)

**Measurables / DoD**
- [ ] An allocation change applies after its delay (±1 s) and stops on Power/Comms loss in 100% of tests
- [ ] Payouts reconcile with the ledger with 0 discrepancies
- [ ] Wound state is identical on all clients in an 8-client test

### MONTH 17 (Jul 2027): FULL SPAWNS & STRUCTURES + TCCC
**Goal:** Every EA spawn type and structure works, and medics have their full kit.

**Objectives**
- **G:** Rally points (SL, Radio Man), Engineer FOBs, vehicle spawns (slide 19)
- **G:** Comms Tower, Power Station, Mobile Power, Armory, Field Hospital, Motor Pool, built on existing models. Helipad and Research are deferred (slide 20)
- **G:** Trenching spline tool, foxholes, Engineer prefabs (3 to 8 s build, soft limit 8 to 12) (slide 21)
- **C:** TCCC MARCH actions: care under fire, tactical field care, medic-only evacuation care (slides 39, 40)
- **C:** Progress overlay, failure states, damage vignette, audio cues (slides 50 to 54)
- **Cut line:** Trenching machine (post-EA)

**Measurables / DoD**
- [ ] Each structure debits Supplies exactly once; each spawn type honours its link and limits
- [ ] An interrupted treatment consumes the item; a rejected selection does not
- [ ] Only medics can perform evacuation care

### MONTH 18 (Aug 2027): T1 VEHICLES & WIN CONDITIONS
**Goal:** Full MDO matches with ground vehicles.

**Objectives**
- **G:** T1 ground vehicles on existing models: cargo truck/Humvee, wheeled APC, IFV, older MBT (slides 35 to 37)
- **G:** Vehicle anti-griefing: Commander approval + performance-based access tiers
- **G:** The three win conditions: 80% of grids for 20 min, Main HQ destroyed, enemy Supplies at 0 for 15 min (slide 58)
- **C:** Match entry flow: faction, squad, role, loadout (slide 4)
- **N:** 32v32 load test with 12 vehicles and full projectile traffic (slide 65)

**Measurables / DoD**
- [ ] Each win condition ends a match in an automated test (timers accelerated)
- [ ] 0 seat desyncs in a test of 100 scripted seat swaps
- [ ] 32v32 + 12 vehicles stays within the server frame-time KPI

### MONTH 19 (Sep 2027): PROTOCOL EXTRACTION & PROGRESSION ENGINE
**Goal:** Protocol Lite can start and end a raid, and every unlock is driven by stats.

**Objectives**
- **N:** Extraction zones, extraction ID, save on confirm, Save pending retry, death forfeits exposed loot, secure container (slide 5)
- **C:** Loot containers + loot UI (from the M14 cut line)
- **C:** Stat tracking: weapon minutes, kills, assists, grenade kills, wins, matches, hours (slide 26)
- **C:** Weapon score formula, tier thresholds and category adjustments as DataTables (slides 26 to 29)
- **C:** Rank gate, challenges (Silent Operator), country and role restrictions (slide 24)

**Measurables / DoD**
- [ ] 1,000 retried extractions, 0 duplicated items or credits
- [ ] Score formula unit tests match slide 26 exactly
- [ ] A Rank 1 player gets exactly the starter set: Glock 19 / Sig P320, M4A1/AK, Remington 870

### MONTH 20 (Oct 2027): GATE 3 (ALPHA)
**Goal:** Prove the systems hold up at alpha scale.

**Objectives**
- **N:** 50v50 load test with recorded hardware and results (slide 65)
- **N:** Settlement tests: extraction, death, disconnect/rejoin, match end (slides 4, 5)
- **G:** Ledger abuse tests: unauthorized spending, simultaneous purchases, stale approvals, duplicate requests (slide 18)
- **All:** Closed Founders alpha

**Measurables / DoD (G3)**
- [ ] 50v50 meets the frame time, bandwidth and 2% loss KPIs
- [ ] Every reward settles exactly once; ledger and placed structures reconcile
- [ ] **Decision point:** if 50v50 fails, launch at 32v32 and drop the 100+ test

---

## PHASE 4: BETA (M21-M23)

### MONTH 21 (Nov 2027): UNLOCK TREES + FULL LAUNCH MAP
**Goal:** Everything that has a model is unlockable, on the full-size map.

**Objectives**
- **C:** AI converts slides 31 to 37 into CSV → DataTables: rifle, pistol, SMG, sniper, LMG/HMG, shotgun, knife, grenade launcher, shared attachments, vehicle tiers 1 to 2
- **C:** Time-to-unlock playtest before values are locked (slide 27)
- **N/G:** Full launch map on World Partition + HLODs with several towns and routes (slide 68)
- **C:** Tactical map: satellite + contours, logistics overlay, 9-marker radial, chest tablet (slides 76 to 82)

**Measurables / DoD**
- [ ] 0 hard-coded unlocks (enforced by a data validator in the editor)
- [ ] No streaming hitch over 50 ms during a 30-minute flythrough
- [ ] Tuned thresholds written down

### MONTH 22 (Dec 2027): PROTOCOL LITE ECONOMY + PRESENTATION
**Goal:** The full Protocol Lite loop, and the game looks and sounds right.

**Objectives**
- **C:** Match cash, persistent credits, tickets, and credit purchases for weapon unlocks (slide 11)
- **C:** Niagara VFX + MetaSounds pass: weapons, explosions, radio chatter (slide 69)
- **N:** Nanite, software Lumen and VSM profiling in dense combat (slide 67)
- **G:** Balance pass on both modes

**Measurables / DoD**
- [ ] Deploy → loot → extract → reconnect → correct stash → spend credits works with 0 duplicates
- [ ] 60 FPS on min spec in the densest town fight

### MONTH 23 (Jan 2028): GATE 4 (BETA)
**Goal:** Ship-quality beta.

**Objectives**
- EAC integration
- First-session onboarding playtest against the M15 baseline (slide 9)
- Open beta weekend
- 48-hour soak test

**Measurables / DoD (G4)**
- [ ] Every KPI in the dashboard at target
- [ ] 48 h soak with 0 server failures
- [ ] ≥ 80% of new players deploy, find their objective and explain a disabled spawn

---

## PHASE 5: EARLY ACCESS (M24-M25)

### MONTH 24 (Feb 2028): CONTENT LOCK & RELEASE CANDIDATE
- Feature freeze, bug-fix sprint, release candidate
- Steam page refresh with a release date, launch trailer, press kit, streamer keys

**DoD:** 0 open feature tickets; 0 critical bugs. **Decision point:** if critical bugs remain, delay one to two months at most.

### MONTH 25 (Mar 2028): EARLY ACCESS LAUNCH
- Launch MDO (32v32, ground vehicles) and Protocol Lite on Steam
- Day-one patch; publish the post-launch roadmap

**DoD:** Both modes playable on release servers; patch pipeline proven by the day-one patch.

**Business KPIs (from the Lean GDD):** 5,000 units in week 1 · 40% weekly retention at month 1 · 500+ peak CCU · 70%+ positive reviews.

---

## PHASE 6: POST-EA UPDATES (ONE EVERY 6 TO 8 WEEKS)

| Update | Target | Content | Done when |
| --- | --- | --- | --- |
| U1 · Air | May 2028 | Helicopter flight model, pilot/crewman, helipad, UH-60, CH-47, Mi-8, Mi-17 + one attack helo per side (slide 60) | Passengers ride with 0 desync |
| U2 · Protocol Economy | Jul 2028 | Found-in-raid resources, hideout, crafting, flea market with server trade settlement (slide 11) | A trade settles fully or not at all |
| U3 · Advanced Medical | Sep 2028 | Respiratory Stage B: hypoxia at 85/75/65%, chest seal, needle decompression (slide 41) | Treatments clear their conditions |
| U4 · Scale | Nov 2028 | Mass Entity AI trucks + background AI; 100+ per side evaluation (slides 65, 69) | Capacity decision cites recorded numbers |
| U5 · Armor & Prestige | Jan 2029 | IFV with APS, modern/advanced MBTs, AA, recovery vehicles, prestige tiers (slides 27, 36, 37) | Tiers 3 to 5 live |
| U6 · Second Map | Mar 2029 | Greyhook Coast in both modes (slide 79); dynamic capture points if cut earlier | Map live in both modes |
| Eval · Console | Apr 2029 | Console port go/no-go (slide 2) | Decision written down |

---

## EA SCOPE: IN VS DEFERRED

| In EA (M25) | Deferred (post-EA) |
| --- | --- |
| MDO: towns, Power + Comms, logistics graph, Supplies, AI + player trucks | Mass Entity AI trucks |
| Commander, delegation, 5 allocation axes, SL boosts | Dynamic capture points (if cut at G2) |
| FOBs, rally points, vehicle spawns, 6 structures, prefabs, trench spline, foxholes | Helipad/Hangar, Research, trenching machine |
| T1 ground vehicles + 3 win conditions | Helicopters, upper vehicle tiers |
| Ballistics, weapon customization, presets | — |
| Grid inventory, secure container, durability, weight | Hydration/energy tuning beyond basic |
| ACE trauma, TCCC, medical radial, Respiratory Stage A | Respiratory Stage B |
| Protocol Lite: extraction, stash, credits, tickets, unlocks | Hideout, crafting, flea market |
| Full progression trees (T1-T4) | Prestige tiers |
| 32v32 (50v50 if G3 passes) | 100+ per side |
| One full launch map | Greyhook Coast |

---

## AI WORKFLOW (HOW EACH TASK GETS BUILT)

1. **Spec:** paste the month's objective and DoD from this page into the prompt.
2. **Scaffold:** AI generates the C++ class, `UPROPERTY` replication setup and an automation test (`IMPLEMENT_SIMPLE_AUTOMATION_TEST`) that encodes the DoD.
3. **Review:** a person checks the authority, replication conditions and RPC validation. Netcode is never merged on AI output alone.
4. **Data:** AI turns deck tables (slides 26 to 37, 91) into CSV → DataTables and generates data assets from the asset manifest.
5. **Test:** the automation test runs in CI; the Friday playtest logs the KPIs.

| AI does most of it | People own it |
| --- | --- |
| System scaffolding, boilerplate, UMG widgets | Replication Graph layout, authority, prediction |
| Automation tests and load-test bots | Game feel: weapons, vehicles, movement |
| DataTables from the deck, data assets from the manifest | Balance and economy tuning |
| Editor Python for asset wiring | Gate reviews and cut decisions |
| Docs, patch notes, Steam copy drafts | Final art direction and audio mix |

---

## HIGHEST RISKS

| Risk | Mitigation | Checked |
| --- | --- | --- |
| Network load from players, projectiles and vehicles together | Replication Graph from M11; load test at every gate | M11, M15, M18, M20, M23 |
| Protocol duplication exploits | One ID per reward; 1,000-retry tests; 48 h soak | M13, M19, M20, M23 |
| Scope creep | Frozen EA scope; cut line every month; new ideas go to the post-EA backlog | Every month |
| Team of 2 can't run 3 tracks | Track C cut lines go first; Protocol Lite can slip to U1 | G2 review |
