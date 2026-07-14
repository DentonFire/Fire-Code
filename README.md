# Denton Fire Code Lookup

A single-page, mobile-first web tool that tells a resident the **open burning, grill, and fireworks rules** that apply at their address, and shows the **live Denton County burn ban status**. Built for the Denton Fire Department, Community Risk Reduction Division.

The resident types a street address, the tool figures out whether they are inside the City of Denton, in unincorporated Denton County, or in another city, and returns the matching rules in plain language with code citations. No login, no data collection, works on any phone.

**Live tool:** https://dentonfire.github.io/fire-code-lookup/ *(update if the repo slug changes)*

---

## What it does

- **Address autocomplete** as the resident types, constrained to the Denton County area.
- **Automatic jurisdiction detection** — the tool tells the resident where they are; it does not ask them (many people genuinely do not know if they are inside the city limits).
- **Rules by category** — open burning, grills / open-flame cooking, and fireworks, each with a plain-language summary, a status badge, and the code citation.
- **Live county burn ban** — for unincorporated addresses, pulls the current Denton County status from the Texas A&M Forest Service feed, with a graceful fallback to the official county page if the feed is unavailable.
- **QR share button** — a floating button generates a scannable QR code of the tool URL so firefighters can share it in the field.

---

## How it works

Everything runs in the browser. There is no backend and no build step; it is one static `index.html`.

| Function | Service | Why / notes |
|---|---|---|
| Address suggestions | [Photon](https://photon.komoot.io/) (primary), [Nominatim / OpenStreetMap](https://nominatim.org/) (fallback) | Both are free, keyless, and CORS-enabled. Requests are bounded to a Denton County bounding box; results are also re-checked client-side. |
| Jurisdiction (city vs. county) | [U.S. Census Geocoder](https://geocoding.geo.census.gov/) | Authoritative incorporated-place and county boundaries. The Census geocoder does **not** support CORS, so it is called via **JSONP**. The selected address is resolved to coordinates first, then the coordinates are looked up — this avoids the geocoder's strict address-matching failures. |
| Live burn ban | [Texas A&M Forest Service](https://tfsweb.tamu.edu/) ArcGIS layer | Best-effort live fetch; falls back to the official Denton County outdoor-burning page if the service is down or blocks the request. |
| QR code | [qrcodejs](https://cdnjs.com/libraries/qrcodejs) (cdnjs), with an `api.qrserver.com` image fallback | Generated on the device; encodes the current page URL. |

### The lookup flow
1. Resident types → debounced Photon request (falls back to Nominatim) → suggestions filtered to the Denton County bounding box.
2. Resident picks a suggestion (or types a full address and taps the button).
3. The address is resolved to latitude/longitude.
4. Those coordinates are sent to the Census geocoder (JSONP) → returns the incorporated place and county.
5. The tool classifies the result:
   - `Denton city` → **Inside the City of Denton** (city rules)
   - another place name → **In the City of [X]** (city-style rules + a "confirm with that city" note)
   - no place → **Unincorporated [County]** (county rules + live burn ban)
6. If geocoding fails, it shows both rule sets and links to the City of Denton GIS map.

---

## Deploying (GitHub Pages)

1. Create a repo, e.g. `fire-code-lookup`, under the `dentonfire` GitHub organization.
2. Add `index.html` (and optionally this `README.md`) to the repo root.
3. In **Settings → Pages**, set the source to the `main` branch, root folder.
4. The tool will be live at `https://dentonfire.github.io/fire-code-lookup/`.

The QR code encodes `window.location.href` automatically, so once it is live the QR always points to the real URL. If you host it at a different slug, no code change is needed. (In local preview it falls back to the `DEFAULT_URL` constant.)

---

## Configuration

All settings are constants near the top of the `<script>` block in `index.html`:

| Constant | Purpose |
|---|---|
| `DEFAULT_URL` | URL the QR code uses in local preview (production uses the live URL automatically). |
| `DENTON` | Map-bias center point (Denton City Hall). |
| `BBOX` | Denton County bounding box for suggestions. Widen this to include neighboring counties. |
| `COUNTY_BURN_PAGE` | Official Denton County outdoor-burning page (burn-ban fallback link). |
| `TFS_BURNBAN_QUERY` | Texas A&M Forest Service burn-ban query endpoint. |
| `CITY_RULES` / `COUNTY_RULES` | The rule cards. Edit these when ordinances change. |

---

## Maintaining the content

The rules are hard-coded in `CITY_RULES` and `COUNTY_RULES` and are current as of **July 2026**, based on the City of Denton adopted **2021 International Fire Code (Ordinance 22-663)**:

- Open burning / recreational fires: prohibited in the city — IFC §307.4, §307.4.1, §307.4.2
- Grills / open-flame cooking: 10 ft from combustible construction, not on combustible balconies — IFC §308.1.4 (one- and two-family dwellings exempt)
- Fireworks: prohibited in the city — IFC §5601.1.3
- Unincorporated county burning: Texas outdoor burning rules (30 TAC §111.209) + current Commissioners Court burn ban

**Review annually**, or whenever the city adopts a new code edition or the county changes its orders. Update the text and citations directly in the two `*_RULES` arrays.

---

## Accessibility

- Keyboard-navigable suggestions (arrow keys, Enter, Escape).
- ARIA `combobox`/`listbox` roles on the address field.
- Focus moves to the modal's Close button when the QR dialog opens; Escape closes it.
- Touch targets sized for mobile; respects `prefers-reduced-motion`.

---

## Known limitations

- **Jurisdiction is approximate near city limits.** It uses U.S. Census boundaries, which are accurate but not parcel-perfect. The tool says as much and links to the City of Denton GIS map.
- **Addresses just outside Denton County will not autocomplete** (by design). A full typed address still resolves and is correctly flagged as outside the county.
- **The live burn ban feed can be intermittent.** The Texas A&M Forest Service is occasionally down; when that happens, the tool clearly says the live status is unavailable and links to the official county page.
- **This is a resident guide, not legal advice.** Every screen directs users to confirm with the Fire Marshal's Office before burning, building, or grilling near a structure.

---

## Credits

Built for the **Denton Fire Department — Community Risk Reduction Division**.
Data: U.S. Census Bureau, Texas A&M Forest Service, OpenStreetMap contributors.
Contact: (940) 349-8840 · https://dentonfire.com
