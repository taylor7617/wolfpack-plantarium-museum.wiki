<h3 data-start="1602" data-end="1622" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">1.1 Status Types</h3><div class="TyagGW_tableContainer" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
Status | Meaning | UI / Frame Behaviour
-- | -- | --
active | Live, architect-built operational globe | “Open Globe Window” → active frame / tab
secret | Clear Sky Flight Crew world (future operations) | Purple styling, “Clear Sky” label
inactive | Reserved plate under AI-76 DC (Coming Soon) | Grey styling, “Coming Soon” + open date
enternet | NETTOPIA / ENTERNET gateway (WORLD 002 only) | Gold styling, “EnterNET” button

</div></div><p data-start="5585" data-end="5667" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">If you later add a field like<span class="Apple-converted-space"> </span><code data-start="5615" data-end="5631">company: "ATC"</code><span class="Apple-converted-space"> </span>or<span class="Apple-converted-space"> </span><code data-start="5635" data-end="5651">company: "DTC"</code>, you can drive:</p><ul data-start="5669" data-end="5735" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li data-start="5669" data-end="5683"><p data-start="5671" data-end="5683">Color coding</p></li><li data-start="5684" data-end="5693"><p data-start="5686" data-end="5693">Sorting</p></li><li data-start="5694" data-end="5735"><p data-start="5696" data-end="5735">Filters like<span class="Apple-converted-space"> </span><strong data-start="5709" data-end="5735">“Show ATC Worlds Only”</strong></p></li></ul> 5. World Card Format (UI Spec)

Each WORLD card uses a common structure, with styling based on status.

5.1 Required Fields in UI

For every world card, show:

Title: WORLD 0XX

Status label:

ACTIVE GLOBE

NETTOPIA ENTERNET GATE

CLEAR SKY

COMING SOON

World name: e.g. Googol Globe 1/HZ

GI: GI: <email>

Note: short mission / description

Optional: Opens: <Month Year> for secret/inactive worlds

5.2 Buttons & Interactions

status: "active"

Button: Open Globe Window

Action: window.open(world.url, "_blank")
or via frame-active.html?url=...

status: "enternet"

Button: EnterNET

Action: open Outernet Proof Stack url in new tab

status: "secret"

No primary button

Card may link to frame-secret.html if you want a special message

status: "inactive"

No primary button

Card may link to frame-inactive.html or just display Opens: …

6. World Map Links (Avoiding 403 Errors)

To prevent the 403 problem on worlds 001–016:

In Google My Maps, for each world:

Set sharing to: “Anyone with the link” → Viewer

Use the /view link, not /edit

Confirm in the worlds data that:

url is only the map link

gi stays as email only

Example:

GOOD:
https://www.google.com/maps/d/view?mid=...

BAD:
https://www.google.com/maps/d/edit?mid=...


GI is never in url.

GI stays in the gi field only.

7. Rendering Logic (Filters & Frames)
7.1 Filters

Top filter bar behaviour:

ALL → show all worlds.

ACTIVE → worlds with status === "active" || status === "enternet".

CLEAR SKY → worlds with status === "secret".

COMING SOON → worlds with status === "inactive".

TOWER GUARD WORLD → worlds with status === "enternet" only.

7.2 Frames (Optional)

If you use /frames:

frame-active.html

Accepts ?url=<encoded> and embeds map.

frame-secret.html

Shows “Clear Sky / Future Operations” message.

frame-inactive.html

Shows “Coming Soon / AI-76 Plate” message.

If you choose not to use frames:

Just call window.open(world.url, "_blank") for active and enternet.

8. Future Expansion

When you add new behaviour:

New sectors (beyond 100 worlds)

New special worlds (e.g. regional gates)

New fields (company tags, DSX links, city, etc.)