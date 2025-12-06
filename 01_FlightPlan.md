# 01 — FLIGHT PLAN (TECHNICAL BLUEPRINT)

This page is for engineers, devs, and future maintainers of the Wolfpack Planetarium Museum.

The Planetarium is not a website.
It is a planet-scale operating grid.

It runs on:

- **GI (Google Identification)** — email as identity, rank, and responsibility.
- **MyMaps corridors** — each WORLD has its own operational globe.
- **DSX circulation** — value, motion, and access credits.
- **Outernet access windows** — ENTERNET gateways such as WORLD 002.
- **Ledger-based sovereignty** — Flight Papers instead of logins.

---

## 1. World Object Structure

All worlds are stored as simple JSON objects:

```js
{
  id: 2,
  name: "Googol Globe 2/HZ",
  gi: "qrfcodeveterans@gmail.com",
  status: "enternet", // or: active, clearSky, plate
  note: "Access Outernet from the FlightLine — primary Memphis DC ENTERNET gate into NETTOPIA.",
  url: "https://taylor7617.github.io/flightline-memphisdc/#proof-stack",
  openDate: "Jan 2026" // optional, mainly for Clear Sky & plates
}
