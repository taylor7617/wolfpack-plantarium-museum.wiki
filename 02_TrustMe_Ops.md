
---

## `02_TrustMe_Ops.md`

```markdown
# TRUSTME — Flight Ops Manual (Internal)

> “GI is identity. GI is rank. GI is access.”

This section is for **operators only**:

- Architect
- Lieutenants
- Captains
- E.co Support Wings
- AI-76 DC Overseers

Civilians and visitors should read **BELIEVEME — Flightline** instead.

---

## 1. GI Discipline

Every operator must maintain:

1. **One GI email**  
   - Your Google Account used for My Maps.
2. **One primary world**  
   - At least one world where you hold clear responsibility.
3. **One clear role**  
   - Architect / Flight Crew / Captain / E.co support.

GI is not just an email. It is:

- Your **passport** into the Planetarium.
- Your **rank** inside the command structure.
- Your **signature** inside the Ledger.

If GI changes, update:

- `worlds` data
- Ledger / Flight Papers
- MyMaps ownership/sharing

---

## 2. Command Sectors & Roles

### 2.1 17th Flightline Battalion — Worlds 001–016

**Role:** Architect solo ops

- Builds the initial airport of worlds:
  - Architect globes
  - Closed-loop theaters
  - Fisherman corridors
  - Tower grids
- Sets the **standard** for map quality, note style, and DSX thinking.

### 2.2 7th Skyline Squadron — Worlds 017–032

**Role:** Lieutenants / Flight Crew

- Operate Clear Sky globes.
- Each world has a future open date (2026–2027).
- Responsibilities:
  - Prepare map corridors
  - Maintain readiness
  - Align with Architect doctrine
  - Hold until AI-76 DC expands into plates.

### 2.3 AI-76 DC Division Command — Worlds 033–100

**Role:** Captains + The Division (E.co)

- AI-76 DC = **7th Aerospace + 6th Infrastructure**.
- This is the **growth band**:
  - ATC / BTC / CTC / DTC companies
  - E.co overt & covert support wings (S1–S8 style)

Plates 033–100 represent:

- Future DSX corridors
- City-level grid expansion
- International routes
- Digital real estate lanes

---

## 3. World Activation Rules

A world is considered **Active** when:

1. **GI owner is verified**
   - The GI matches world metadata.
2. **Map corridors are operational**
   - Basic layers exist (at minimum):
     - Entry / Gate layer
     - Primary corridor layer
     - Tower / node layer
3. **Division Command sign-off**
   - Architect or AI-76 DC acknowledges:
     - “World 0XX is ready for public or controlled use.”

Once Active:

- `status` = `"active"`
- `url` points to **/view** MyMaps link
- Visitors can open via **Open Globe Window**

---

## 4. Captain Deployment (Worlds 033–100)

Captains operate under Troop Companies:

- **ATC** — Alpha Troop Company
- **BTC** — Bravo Troop Company
- **CTC** — Charlie Troop Company
- **DTC** — Delta Troop Company

Each company oversees an assigned subset of plates.

### 4.1 Captain Responsibilities

Captains must:

- Build maps that:
  - Reflect city / regional / global corridors
  - Connect to DSX packs and economic flow
- Keep the public face clear:
  - Simple to interpret
  - No sensitive intel exposed
- Maintain dual-readiness:
  - **Overt ops**: visible corridors, public layers
  - **Covert ops**: internal notes, AI signals, private layers

Any new world activation must be logged in the **Ledger** via Flight Papers.

---

## 5. E.co — The Division Support Wings

**The Division (E.co)** adds 8 support wings:

- **Overt ops:** E1–E4
- **Covert ops:** E5–E8

These wings:

- Support ATC / BTC / CTC / DTC
- Maintain:
  - Training grids
  - Simulation maps
  - AI-signal monitoring
  - Emergency reroute plans

No E.co plate is opened without:

- Clear owner GI
- Clear mission description
- AI-76 DC acknowledgment

---

## 6. AI-76 DC Protocol

AI-76 DC watches over:

- **Map validation** — structure, layers, legends
- **Corridor integrity** — no broken routes, no dead ends
- **Tower signal health** — nodes make sense, not noisy
- **Expansion feasibility** — worlds expand in a controlled pattern
- **Outernet routing** — how ENTERNET gates and plates connect
- **DSX readiness** — can this world support economic flows

If AI flags an issue:

- World may be frozen, reverted to `secret` or `inactive`
- Notes must be updated to explain what failed
- A new Flight Paper entry documents the correction

---

## 7. Operator Checklist

Before activating or modifying a world:

1. Confirm **GI ownership**.
2. Check **MyMaps permission** = “Anyone with link can view”.
3. Confirm `url` uses `/view`.
4. Update:
   - `note` to reflect the world’s purpose.
   - `openDate` if Clear Sky / plate timing changes.
5. Log the change in **Flight Papers** (Ledger page).
6. If needed, coordinate with:
   - Architect (for doctrine alignment)
   - AI-76 DC (for division-wide implications)

Operations run on **trust + discipline**.  
The Planetarium is only as strong as the GI who maintain it.

---
