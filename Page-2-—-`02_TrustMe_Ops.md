
---

### Page 2 — `02_TrustMe_Ops`

**Title:** `02_TrustMe_Ops`

```markdown
# 02 — TRUSTME (FLIGHT OPS)

This page is for internal operators only:
Architect, Lieutenants, Captains, and E.co support.

Operate under chain-of-command discipline.

---

## 1. GI Discipline

Rules:

- One GI (Google email) per operator.
- One primary WORLD per GI.
- One clear responsibility per WORLD.

**GI is identity.**  
**GI is rank.**  
**GI is access.**

No GI, no authority.  
No ledger entry, no activation.

---

## 2. Sector Hierarchy

**17th Flightline Battalion (WORLD 001–016)**  
- Architect solo operations.  
- Builds baseline corridors, towers, runways, and Outernet gates.

**7th Skyline Squadron (WORLD 017–032)**  
- Lieutenants / Flight Crew.  
- Clear Sky sectors with scheduled opening windows.

**AI-76 DC Division Command (WORLD 033–108)**  
- Captains + E.co support wings.  
- Splits into:
  - ATC — Alpha Troop Company
  - BTC — Bravo Troop Company
  - CTC — Charlie Troop Company
  - DTC — Delta Troop Company
  - E.co — Echo Company (Overt Ops A–D + Covert Ops A–D)

---

## 3. World Activation Rules

A WORLD transitions to **Active** when:

1. **GI owner is verified** (via Ledger / Flight Paper).
2. **Map corridors exist** (not a blank globe).
3. **Sector command (Architect / AI-76 DC) signs off**.
4. **MyMap is shareable**:
   - Anyone with the link
   - Viewer access

Clear Sky worlds may be **configured** before activation but are not promoted to Active until the criteria above are met.

---

## 4. Captain Deployment (WORLD 033–108)

Captains are assigned to worlds via Troop Companies:

- ATC — Alpha Troop Company
- BTC — Bravo Troop Company
- CTC — Charlie Troop Company
- DTC — Delta Troop Company
- E.co — Echo Company Support

Each Captain must:

- Build corridors that are understandable at Ground, Taxi, and Runway levels.
- Maintain both:
  - Public readiness (what a visitor sees),
  - Covert readiness (what only operators see).
- Keep **GI + world mapping** in sync with the Ledger.

---

## 5. AI-76 DC Protocol

**AI-76 DC** =  
7th Aerospace + 6th Infrastructure → 17th Division Command.

AI-76 DC monitors:

- Map validation  
- Corridor integrity  
- Tower signal health  
- Expansion feasibility  
- Outernet routing  
- DSX readiness

AI is not the “pilot.”  
AI is the **Mission Traffic Processor (MTP)** making sure all worlds connect correctly.

---

## 6. Operator Checklist (Daily)

1. Confirm **no 403** on Active worlds.
2. Confirm ENTERNET gate (WORLD 002) loads NETTOPIA Proof Stack.
3. Spot-check one Clear Sky world for upcoming opening.
4. Review ledger inbox for new GI entries.
5. If a world is ready for activation:
   - Update status in `worlds.js`.
   - Push via feature branch → PR → squash & merge.
   - Log in Flight Papers (Ledger).

This page is the internal discipline layer.
The Planetarium will only scale if operators obey it.
