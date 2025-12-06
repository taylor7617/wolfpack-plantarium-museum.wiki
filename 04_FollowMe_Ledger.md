# 04 — FOLLOWME (FLIGHT PAPER & LEDGER)

This page defines how the Planetarium keeps its record of who owns what.

---

## 1. Purpose of the Ledger

The Ledger is the **sovereign record** of:

- GI identity (who you are)
- WORLD responsibility (what you guard)
- Activation history (when it turned on)
- Transfers (who handed off to whom)
- Proof of engagement (who actually moved)

It replaces:
- Logins,
- Forms,
- Username/password systems.

Instead, it runs on **GI + Flight Papers**.

---

## 2. How a User Enters the Ledger

Process:

1. Visitor clicks **Join Ledger**.
2. A modal explains:
   - GI = identity.
   - World(s) of interest.
   - Intent (explore, learn, build, guard).
3. A pre-filled email opens addressed to HQ:
   - Subject: Wolfpack Planetarium Ledger Entry
   - Body:
     - GI (Google email)
     - Worlds of interest
     - Intent
4. Operator reads, validates, and records the entry.

No one enters without GI.
No world activates without a Ledger record.

---

## 3. Flight Papers (Proof Stack)

Each ledger entry creates a chain:

1. **Scan Proof**  
   - Someone scanned, clicked, or opened a WORLD or ENTERNET gate.

2. **Motion Proof**  
   - They moved through corridors, completed a mission, or performed an action.

3. **Custody Proof**  
   - They took responsibility for a WORLD, route, or corridor.

Together, these form the **Flight Papers** for that GI.

---

## 4. Operator Workflow for Ledger Events

When a new Ledger email arrives:

1. Verify GI is a valid email.
2. Verify the world(s) mentioned actually exist.
3. Decide the correct lane:
   - Visitor
   - Trainee
   - Operator candidate
4. Update:
   - Internal ledger (spreadsheet, doc, or DSX board)
   - If activation is approved:
     - Update `worlds.js` status.
     - Push via feature branch → PR → squash & merge.
5. Record a short note:
   - Date
   - GI
   - WORLD
   - Decision (approved/holding/declined)

---

## 5. When a WORLD Changes Hands

If a WORLD transfers from one GI to another:

1. Old GI submits release request via Ledger mail.
2. New GI submits acceptance via Ledger mail.
3. Operator:
   - Confirms both messages.
   - Updates `gi` field in `worlds.js`.
   - Commits and merges the change.
   - Logs the transfer in the Flight Papers.

There is no hidden transfer.
Every change must be auditable.

---

## 6. Failure Safety

If a WORLD fails (map breaks, wrong sharing, corrupted layout):

1. Mark status as **plate** / **inactive** temporarily.
2. Fix map or revert corridors.
3. Confirm sharing (Anyone with the link → Viewer).
4. Reactivate in `worlds.js` and via Ledger note.

The Ledger is the protection.

If something goes wrong, Flight Papers show where and when it broke,
and who is responsible for recovery.

---

This page is the FOLLOWME layer:
who you follow, how records are kept, and how the sky stays honest.
