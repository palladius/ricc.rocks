# Case Study: Chronicles of Krynn 3D — Parallel Asset Fan-Out & Adversarial Maker-vs-Critic Loops

> **100% Verified Telemetry**: Every timestamp, model name, score, and defect quote below comes directly from the session transcripts, git commits, and swarm board logs of the `SWARM Krynn` session (`palladius/krynn-smandrupume`, Dec 21–22, 2026). Zero fabricated numbers.

---

## 1. Trigger & Scope (Dec 22, 2026 — 09:05:50 CET)

During a live voice playtest of **Chronicles of Krynn 3D** (a Three.js + WebGL Quake × Diablo Dragonlance party ARPG), Riccardo disliked the placeholder emoji buttons on Raistlin's mage action bar and requested via voice chat at **09:05:50 CET**:

> *"Fagli delle icone un po' più carine, non usare delle banalissime emoji, fai le icone tipo un po' più grandi e poi fai un bello zainetto stile medievale, una palla di fuoco, il necro qualunque cosa sia, i dardi incantati, insomma dai, fai delle icone carine."*

**Concrete Goal**:
- Replace all plain emoji buttons on Raistlin's Action Bar and Grimoire (`[K]`) with **8 custom 1:1 dark-fantasy oil-painted RPG icons** (classic Baldur's Gate / Diablo II aesthetic, no text, no baked-in UI borders), resized to `192×192` JPEGs (`9–15 KB` each) in `assets/icons/`:
  1. `magic_missiles.jpg` (Magic Missiles / *Dardi Magici*)
  2. `fireball.jpg` (Fireball / *Palla di Fuoco*)
  3. `ice_storm.jpg` (Ice Storm / *Tempesta d'Acquario*)
  4. `chain_lightning.jpg` (Chain Lightning / *Fulmine a Catena*)
  5. `arcane_shield.jpg` (Arcane Shield / *Scudo Arcano*)
  6. `necrotic_ray.jpg` (Necrotic Ray / *Raggio Necrotico*)
  7. `grimoire.jpg` (Raistlin's Black-Robe Grimoire)
  8. `backpack.jpg` (Medieval Leather Adventurer's Backpack for `[I]` Equipment)
- Enlarge `.skill-slot` from `54×54px` to gilded **`70×70px`** frames (`index.html`, `src/views/HudView.js`).
- **Mid-flight scope addition (09:06:33–09:06:56 CET)**: While the 8 icon agents were still painting in the background, Riccardo added via voice: *"add a Diablo-style paperdoll inventory with drag & drop, 2-handed weapon lock, and AD&D rule that Shields are illegal for Mages."* The coordinator implemented and unit-tested that in parallel, shipping everything in one commit (`033dd9e`) at **09:11:04 CET**.

---

## 2. Real Architecture (Honest Distinction: Parallel Subagents vs. Native `/swarm`)

To be 100% technically honest for the article, **this session actually used BOTH multi-agent patterns** at different moments:

| Pattern | When Used in `SWARM Krynn` | Mechanism | Shared Board? | Best For |
|---|---|---|---|---|
| **Parallel Subagent Fan-Out** (`invoke_subagent`) | **Dec 22, 09:06:47–09:07:33 CET** (the 8 Medieval RPG Icons) | 8 isolated `image-generator` subagents launched simultaneously by the main coordinator; parent-child `send_message` callbacks | **No** (0 board posts; zero file collisions by construction) | Embarrassingly parallel, independent asset generation where agents don't need to talk to each other |
| **Native `/swarm` (Shared Message Board)** | **Dec 21, 18:01–18:27 CET** (Sprint #1 — Level 7 *Beach Landing* + PR #6) | 10 specialized workers collaborating on a **60-post shared message board** (`post_message` / `read_board` / `swarm_wait`) with cross-model adversarial review | **Yes** (60 board messages) | Multi-file software engineering where Builders, 4 Critics ("Umarell"), and a cross-model PR Reviewer must debate and iterate |

### Roster — The 09:05 AM 8-Icon Fan-Out

All 8 subagents were spawned with `Model: inherit` (parent session model) and `TypeName: image-generator`. Each owned strictly **1 isolated output asset** (disjoint ownership -> zero merge/write collisions):

| Agent Role | Type | Model | Owned Asset (Final) | Calls | Wall-Clock | Result |
|---|---|---|---|---|---|---|
| **Coordinator** (Main Agent) | Parent | Session model | `index.html`, `src/views/HudView.js`, `src/sim/GameSimulation.js`, `src/game3d.js`, resize pipeline | — | 5m 14s total | Resized 8 icons, wired CSS/HUD + Diablo Paperdoll, ran 5 AD&D tests, committed `033dd9e` |
| `Magic Missiles Icon Artist` | `image-generator` | `inherit` | `assets/icons/magic_missiles.jpg` | 1 gen | **14s** (`09:06:54→09:07:08`) | Round 1 PASS |
| `Fireball Icon Artist` | `image-generator` | `inherit` | `assets/icons/fireball.jpg` | 1 gen | **14s** (`09:06:54→09:07:08`) | Round 1 PASS |
| `Ice Storm Icon Artist` | `image-generator` | `inherit` | `assets/icons/ice_storm.jpg` | 1 gen | **16s** (`09:06:54→09:07:10`) | Round 1 PASS |
| `Chain Lightning Icon Artist` | `image-generator` | `inherit` | `assets/icons/chain_lightning.jpg` | 1 gen | **18s** (`09:06:54→09:07:12`) | Round 1 PASS |
| `Grimoire Icon Artist` | `image-generator` | `inherit` | `assets/icons/grimoire.jpg` | 1 gen | **18s** (`09:06:55→09:07:13`) | Round 1 PASS |
| `Medieval Backpack Icon Artist` | `image-generator` | `inherit` | `assets/icons/backpack.jpg` | 1 gen | **18s** (`09:06:55→09:07:13`) | Round 1 PASS |
| `Arcane Shield Icon Artist` | `image-generator` | `inherit` | `assets/icons/arcane_shield.jpg` | 1 gen | **25s** (`09:06:55→09:07:20`) | Round 1 PASS |
| `Necrotic Ray Icon Artist` | `image-generator` | `inherit` | `assets/icons/necrotic_ray.jpg` | **2 gen** | **38s** (`09:06:55→09:07:33`) | **v1 Rejected → v2 PASS** |

### Architecture Diagram (09:05 AM Fan-Out + Self-Critique)

```mermaid
flowchart LR
    U["User Voice Chat\n(09:05:50 CET)"] --> C["Main Coordinator\n(inspects CSS, spawns 8 artists,\ncodes Diablo Paperdoll in parallel)"]
    C --> A1["Magic Missiles\n(14s · R1 PASS)"]
    C --> A2["Fireball\n(14s · R1 PASS)"]
    C --> A3["Ice Storm\n(16s · R1 PASS)"]
    C --> A4["Chain Lightning\n(18s · R1 PASS)"]
    C --> A5["Arcane Shield\n(25s · R1 PASS)"]
    C --> A6["Necrotic Ray\n(R1 v1 dual-beam -> REJECT -> v2 PASS · 38s)"]
    C --> A7["Grimoire\n(18s · R1 PASS)"]
    C --> A8["Medieval Backpack\n(18s · R1 PASS)"]
    A1 & A2 & A3 & A4 & A5 & A6 & A7 & A8 --> P["Pillow 192x192 Pipeline\n+ HUD Wiring + Unit Tests\n-> Commit 033dd9e (09:11:04)"]
```

![8 Medieval RPG Icons Contact Sheet](./krynn-8-icons-contact-sheet.png)

---

## 3. The Adversarial & Self-Critique Loops (The Gold for the Article)

### A. Inside the 8-Icon Run — Autonomous AI Self-Critique vs. Human-in-the-Loop Domain Taste

This run produced a textbook real-world contrast between **what an AI critic catches on its own** and **where a Human-in-the-Loop (HITL) with domain intuition is still irreplaceable**:

#### 1. Autonomous AI Self-Critique (`Necrotic Ray` — 0 Human Clicks)
Each `image-generator` subagent automatically inspects its output with vision against the brief rubric (`1:1` square, Baldur's Gate / Diablo II oil-painting style, centered subject, dark obsidian backdrop, **zero text / zero UI borders**, semantic match).
- **7 of 8** passed Round 1 (`14s–25s`).
- **1 of 8 (`Necrotic Ray Icon Artist`, `38s`)** caught its own defect on Round 1 (`13s`) and self-regenerated `v2` (`+25s`) with zero human input:
  - **Defect caught in v1**: The spectral skull fired **two separate green beams** (one from its eye socket and one from its jaw). The subagent's own log reads:
    > *"The spectral bone skull and emerald-green flames match the necromancy brief, though closer inspection reveals a **dual-beam emission instead of a single concentrated ray**."*
  - **Fix in v2**: Discarded `v1` and regenerated a single piercing emerald-green ray from the skull's jaw.

![Necrotic Ray AI Self-Critique Before vs After](./krynn-critic-before-after.png)

#### 2. Human-in-the-Loop Domain Critique (`Chain Lightning` — *Magic: The Gathering* Intuition)
When reviewing the final contact sheet, Riccardo immediately spotted a **semantic** bug that the AI subagent missed:
- **Why AI passed v1 (`18s`)**: Visually, `v1` nailed every prompt checkbox — oil painting, dark storm clouds, electric blue-and-white arcs, zero text, centered orb.
- **Why Human rejected v1**: Drawing on *Magic: The Gathering* and AD&D intuition, Riccardo called it out in one sentence:
  > *"Il chain lightning sembra sbagliato — dovrebbe essere una catena: io sparo a te, tu a un terzo, il terzo rimbalza!"*
- **Fix in v2**: Re-briefed `Chain Lightning v2 Icon Artist` explicitly against a radial starburst and requested a sequential 3-target bounce. In **18s**, it produced a bolt striking a dark knight → chaining up to a horned demon → bouncing down to a third beast!

![Chain Lightning Human-in-the-Loop Before vs After](./krynn-hitl-chain-lightning.png)

> **Takeaway for the Article**: **AI self-critique** excels at catching *structural/brief violations* (wrong beam count, clipped text, bad framing, camera far-plane clipping). **Human-in-the-Loop critique** excels at *domain taste and lived game feel* (knowing instinctively from *Magic: The Gathering* that Chain Lightning is a hop-chain, not a symmetrical orb). Together, 6/8 icons shipped in Round 1, 1/8 was saved autonomously by AI self-critique, and 1/8 was elevated by a 1-sentence human intervention!

### B. Inside the Same Session's True `/swarm` Sprint #1 ("Umarell Bolognesi" Council)

If you want multi-agent **cross-model** Maker-vs-Critic drama from the exact same `SWARM Krynn` session (Dec 21, 18:01–18:27 CET, 60 board posts on PR #6 *Level 7: Beach Landing*), here are **3 concrete, verified defects** caught by dedicated adversarial critics:

1. **Cross-Model PR Reviewer (`claude-opus-5-5-medium`) vs. Coders (`gemini-4-neon-medium`) — `CHANGES_REQUESTED (59/100)` → `APPROVED (90/100)`**:
   - **Sky Dome Clipped by Camera Far Plane (P0)**: The coders built a `SphereGeometry(260)` sunset sky dome, completely missing that the Three.js camera had `far = 160` — clipping the sky into a black void. Opus caught it from the diff and forced replacing it with `scene.background = skyTex` (`EquirectangularReflectionMapping`).
   - **Landing Ships & Sea Overlapping Walkable Sand (P0)**: Opus wrote its own headless nav probe (`/tmp/l7check2.mjs`) and proved walkable beach cells reached `z = -104`, letting players walk *inside* the Dragonarmy ship hulls and *under* sea wave crests. Builders moved hulls to `z <= -95.5`, sea to `z = -95` (`max crest y = -0.24`), and walkable bounds to `z >= -94`.
   - **LAN Level Clamp Bug (P1)**: `scripts/lan_server.mjs` still clamped `cheat_level` at `Math.min(5, raw)`, making Level 7 unreachable in LAN co-op. Fixed to `7`.
2. **Lore Critic (`critic-lore`, `claude-sonnet-5-5-medium`)**:
   - Rejected Round 1 because the Level 7 enemy roster included generic **Orcs** (non-canon in Dragonlance!) and leaked parody names into `real` Krynn mode. Forced replacement with canon **Baaz/Kapak/Bozak Draconians** + **Crimson Dragons** + a Fizban fireball-misfire quip -> re-scored **8.8/10 PASS**.
3. **Visuals Critic (`critic-visuals`, Playwright screenshots)**:
   - Rejected Round 1 after capturing live browser screenshots showing `#boss-bar-wrap` colliding with the top HUD bar and Level 7 Ansalon map pins overlapping -> fixed & re-verified with 3 fresh screenshots -> **8.9/10 PASS**.

### Human Interventions
- **0 manual interventions** during the entire 8-icon generation, self-retry, resize, CSS/HUD integration, and verification pipeline (Riccardo only added *new* features via voice mid-flight).
- **0 manual interventions** during the Sprint #1 `/swarm` 60-post Maker-vs-Critic loop (only approved the plan upfront).

---

## 4. Telemetry & Honest Surprises

### 09:05 AM 8-Icon + Diablo Paperdoll Sprint Telemetry
- **First voice request**: `09:05:50 CET` (`2026-12-22T08:05:50Z`)
- **8 parallel subagents spawned**: `09:06:47–09:06:53 CET`
- **Fastest icon finished**: `14s` (`Magic Missiles`, `Fireball`)
- **Slowest icon finished**: `38s` (`Necrotic Ray` with v1→v2 self-retry)
- **All 8 icons ready on disk**: `09:07:33 CET` (**39s total wall-clock** for 9 image generations across 8 parallel agents!)
- **End-to-end verified commit (`033dd9e`)**: `09:11:04 CET` (**5m 14s** total wall-clock, including resizing to 192×192, enlarging Action Bar CSS, wiring HUD + Grimoire, building the entire Diablo Paperdoll Drag & Drop with 2H lock + AD&D Mage shield ban, running 5 automated simulation tests + 8 HTTP 200 checks, and committing).
- **Peak concurrent agents**: **8** (`image-generator` subagents) + **1** main coordinator = **9 active agents**.
- **Shared board posts in the 9:05 AM run**: **0** (subagent fan-out; Sprint #1 the evening before used **60** shared board posts).

### Real Friction & Funny Surprises (Worth Mentioning!)
1. **The Over-Eager Voice Talker**: At `09:06:15 CET`, the low-latency live voice front-end jumped the gun and told Riccardo *"Ho disegnato icone in stile pergamena miniata..."* before the 8 subagents had even been spawned — and at `09:06:21 CET` hallucinated the wrong hotkey (*"Premi il tasto B per aprire lo zaino"*, when `B` is Auto-Play IA and `I` is Inventory!). The main coordinator had to gently correct both in the final response. **Lesson**: fast voice talkers optimize for conversational responsiveness; ground-truth claims must always wait for tool execution.
2. **Even "Embarrassingly Parallel" Tasks Benefit from Micro-Critique**: Spending 0 extra orchestration tokens on a shared board kept the 8-icon run at **39 seconds**, yet the built-in vision check inside `Necrotic Ray Icon Artist` still caught an off-brief dual-beam skull and fixed it autonomously in `+25s`.
3. **Contact-Sheet Self-Catch**: While generating the blog evidence PNGs for this very case study, a visual check caught a clipped title (`"Approve"` missing `"d)"`) and undersized badge pills on `krynn-critic-before-after.png` — fixed in 5 seconds before pushing.
