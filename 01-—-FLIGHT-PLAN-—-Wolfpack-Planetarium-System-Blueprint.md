The Wolfpack Planetarium is the first **militarized digital planetarium** on Earth.

It runs on:

- **GI (Google Identification)**
- **Google My Maps corridors**
- **DSX circulation**
- **Outernet access windows**
- **Ledger-based sovereignty**
- **Military flight doctrine (17th FlightLine, 7th Skyline, AI-76 DC)**

This page is the **system blueprint** for engineers, devs, and future maintainers.

---

## 1. World Data Model

Every world in the Planetarium is represented in code as a JavaScript object:

```js
{
  id: 1,
  name: "Googol Globe 1/HZ",
  gi: "keithdtaylorsr1@gmail.com",
  status: "active",        // active | secret | inactive | enternet
  note: "Primary architect globe and Memphis DC anchor.",
  url: "https://www.google.com/maps/d/view?mid=...",
  openDate: "Jan 2026"     // used only for secret/inactive worlds
}
