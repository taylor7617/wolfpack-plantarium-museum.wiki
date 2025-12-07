> “No one enters without GI. No world activates without Ledger entry.”

The **Ledger** is the sovereign record of the Wolfpack Planetarium.

It tracks:

- Who owns which world
- When worlds became active
- What changed, and why
- How responsibility moves over time

**Flight Papers** are the documents that prove this motion:  
**Scan Proof → Motion Proof → Custody Proof**.

---

## 1. Purpose of the Ledger

The Ledger exists so the Planetarium can always answer, for any world:

1. Who owns this world? (**GI**)
2. When did it become active?
3. What is this world supposed to do?
4. Who changed it last, and why?
5. Where is the proof of that change?

It is **not**:

- A marketing list  
- A CRM  
- A casual contact sheet  

It **is**:

- A **command log**  
- A **sovereignty record**  
- A **digital deployment journal**  

---

## 2. How a User Enters the Ledger

From the Planetarium UI:

1. The user clicks **JOIN LEDGER**.
2. A modal explains:
   - GI requirement
   - Basic rules
   - That the Ledger is a permanent record.
3. If they continue, their email client opens a **pre-filled message** to HQ (e.g. `taylor@theflightlinehq.com`).

Suggested template:

```text
Subject: Wolfpack Planetarium Ledger Entry

I want to be recorded on the Global Ledger.

GI (Google email):
World(s) of interest:
Intent (visit / build / operate / support):

I understand:
- GI is my identity in this system.
- Worlds are tracked by Ledger, not by private deals.

— Sent from Wolfpack Planetarium Museum
You then:

Review the request.

Decide whether this person:

Becomes a visitor only,

Receives a world to build,

Is assigned as support only,

Or is declined.

Email intake is intentional:

Easy to store (Gmail + labels)

Easy to forward to AI-76 DC

Easy to attach to other Flight Papers

Always human-readable

3. Flight Papers: Scan, Motion, Custody Proof

Once a Ledger entry leads to real involvement, it should generate Flight Papers.

3.1 Scan Proof

Shows that contact happened.

Examples:

QR scan logs (to DSX packs, maps, or ENTERNET gates)

Screenshots of a world’s map being used in a briefing

Time-stamped records that a user accessed a specific world via a link

Scan Proof answers:

“Did anyone actually see or touch this world?”

3.2 Motion Proof

Shows that something moved because of that world.

Examples:

A DSX pack purchase tied to a world

A route taken based on a world’s corridors

An internal operation triggered by a world’s layout

Motion Proof answers:

“Did this world cause real-world or digital motion?”

3.3 Custody Proof

Shows how responsibility shifted over time.

Examples:

Email chain transferring WORLD 0XX from GI A → GI B

Ledger note:

“2027-03-12 — WORLD 045 transferred from BTC Captain to ATC Captain for regional consolidation.”

Archive note:

“WORLD 031 retired; corridors migrated to WORLD 048; GI preserved.”

Custody Proof answers:

“Who owned this world, when, and how did that change?”

Together:

Scan → Contact

Motion → Impact

Custody → Responsibility

4. Ledger Chain for a World

For any given world (e.g. WORLD 013), the Ledger chain follows this pattern:

Initial Ledger Entry

GI asks for the world or is assigned it.

Entry is logged:

action: "assign"

world ID, GI, date, summary.

Activation

Map is created and set to “Anyone with link can view”.

worlds object updated:

status: "active"

url set to /view map link

note refined to match mission.

Ledger entry:

action: "activate"

Operation

World is used over time.

Scan & Motion Proof accumulate:

Training sessions

DSX flows

Outreach or internal mission usage.

Modification

Corridors, towers, or notes change.

Ledger entry:

action: "modify"

Explanation of what changed and why.

Transfer or Archive

GI changes, or world is retired.

Ledger entry:

action: "transfer" or action: "archive"

Custody Proof attached.

The Ledger chain makes a world auditable years later.

5. Minimal Fields for Each Ledger Entry

Each Ledger entry should at minimum store:

World ID: 0XX

World Name: current title

GI: Google email responsible

Status: active, secret, inactive, enternet

Date: ISO format, e.g. 2026-01-17

Action:

assign

activate

modify

transfer

archive

Summary:

1–3 sentences in plain language

Flight Paper References (optional but ideal):

e.g. FP-013-2027-01-SCAN, FP-013-2027-02-MOTION

This can be:

A row in a spreadsheet, or

A line in a markdown log file

6. Recommended Storage Approach

Use whatever is easiest to keep updated, but:

6.1 Option A — GitHub-Centric

Create a /ledger folder in the repo.

One file per world:

WORLD_001.md, WORLD_002.md, etc.

Each file contains:

Short header about the world

Chronological log of entries

6.2 Option B — Google Sheets + GitHub

Google Sheet:

Fast filtering & sorting (by GI, status, date, etc.)

GitHub:

README-level summaries and key snapshots

Pattern:

Use the Sheet for day-to-day ops.

Use GitHub for milestones, e.g.:

“World 016 activated”

“AI-76 plates 033–040 assigned to BTC”

In all cases:

Do not store sensitive personal information.

Stick to:

GI emails

Worlds

Actions

Dates

High-level reasons

7. Operator Workflow (Step-by-Step)
7.1 New Participant

Person clicks JOIN LEDGER.

Sends Ledger email with:

GI

Worlds of interest

Intent

Architect / AI-76 DC reviews their role:

Visitor, Builder, Operator, Captain, Support, etc.

7.2 Assignment & Activation

If approved:

Assign them to a world (existing or new).

Update:

MyMaps permissions

worlds data

Ledger (action: "assign")

Once map is ready:

Set status: "active" (or secret / inactive as needed)

Confirm link is /view

Log activate action

7.3 Ongoing Ops

Any significant map or mission change:

Log modify action with summary

Any handover or retirement:

Log transfer or archive with Custody Proof

Goal:

No world should ever “mysteriously” be the way it is.
There should always be a record.

8. Philosophy

The Ledger and Flight Papers are the spine of the Planetarium.

They ensure:

Accountability — worlds are never ownerless

Continuity — new operators can see what came before

Sovereignty — GI and worlds are tied by explicit consent, not hidden contracts

Auditability — if questioned, you can show the chain

FOLLOWME means:

“If someone wants to trace this world’s story,
they can follow the record all the way back to the first step.”