> “This repository is not code. It’s a navigation instrument for a digital civilization.”

The Wolfpack Planetarium is the first **militarized digital planetarium** on Earth.

It runs on:

- **GI (Google Identification)** — every operator has one GI
- **Google My Maps corridors** — every world is anchored on a custom map
- **DSX circulation** — economic and motion flows around those maps
- **Outernet access windows** — special gates like WORLD 002
- **Ledger-based sovereignty** — Flight Papers and historical record
- **Military flight doctrine** — 17th FlightLine, 7th Skyline, AI-76 DC

This document is for:

- Engineers
- Devs
- Future maintainers

It explains **how the system hangs together technically**.

---

## 1. World Data Model

Every world in the Planetarium is represented as a JavaScript object:

```js
{
  id: 1,
  name: "Googol Globe 1/HZ",
  gi: "keithdtaylorsr1@gmail.com",
  status: "active",        // active | secret | inactive | enternet
  note: "Primary architect globe and Memphis DC anchor.",
  url: "https://www.google.com/maps/d/view?mid=...",
  openDate: "Jan 2026"     // used for secret/inactive worlds
}
