# FLIGHT PLAN — Wolfpack Planetarium System Blueprint

> “This repository is not code. It’s a navigation instrument for a digital civilization.”

The Wolfpack Planetarium is the first militarized digital planetarium on Earth.

It runs on:

- **GI (Google Identification)** — every operator = 1 GI
- **MyMaps Corridors** — every world = 1 custom map
- **DSX Circulation** — economic motion around those maps
- **Outernet Windows** — access points like WORLD 002 (NETTOPIA gate)
- **Ledger-Based Sovereignty** — Flight Papers and persistent records
- **Military Flight Doctrine** — battalion, squadron, division structure

This document is the **technical blueprint** for engineers, devs, and future maintainers.

---

## 1. World Data Model

Every world is represented as a JSON-like object in the front-end script:

```js
{
  id: 1,
  name: "Googol Globe 1/HZ",
  gi: "keithdtaylorsr1@gmail.com",
  status: "active",        // active | secret | inactive | enternet
  note: "Primary architect globe and Memphis DC anchor.",
  url: "https://www.google.com/maps/d/view?mid=...",
  openDate: "Jan 2026"     // only used for secret/inactive worlds
}
