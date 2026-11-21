# Newcol vs the open-source Colonizations — visual & menu review (2026-11-20)

Follow-up to `original-mechanics.md` (systems). This pass compares **look, feel and menus**
against the open-source Colonization versions, using captured media in `shots/review/`.
Goal stays: *similar in spirit, deliberately not a copy* — FreeCol is GPL-2.0, its art is
theirs; we borrow **interaction patterns**, never assets or code.

## What we compared against

| Reference | What it is | Evidence |
|---|---|---|
| **FreeCol** (freecol.org, GPL-2.0, active) | the flagship open-source Colonization | `freecol-mapboard.jpg` (map + unit panel + minimap, 0.5.2), `freecol-095-03.jpg` (colony screen, 0.9.5) — screenshots via Wikipedia/Wikimedia Commons |
| **cc94** (institution/cc94) | 1994 remake, browser | README: keyboard-driven (B build colony, O clear forest, Enter end turn), drag-drop cargo. Can't screenshot: requires the proprietary 1994 assets — which itself tells us *asset ownership* matters; our all-original low-poly art is legally clean and our identity. |
| jColonization | once the second open-source Col | project site/GitHub now gone — noted, nothing to compare. |

## Newcol as it stood (before)

`ours-01-intro.png` … `ours-08-town-bottom.png`, video `before-menus.mp4`.

Findings, most painful first:

1. **The town panel is a 2,400 px wall.** Stores + workshops + shipping + buying + training +
   roads + 13 improvements stacked in one 300 px sidebar — 3.3 screens of scroll to reach
   "Build". FreeCol splits the same information into a purpose-built colony screen with a
   goods strip, building grid and button row.
2. **Top bar had no hierarchy.** Save / Research / ⚙ / Diplomacy / New Game / End Turn all
   equal-weight; **New Game sat next to End Turn and fired instantly**, no confirm.
3. **No keyboard story.** The originals are keyboard-first (cc94's whole interface is keys;
   FreeCol has menu accelerators). Ours needed the mouse for everything; panels couldn't
   even be closed with Esc, and Close buttons sat at the *bottom* of scrolling content.
4. **No help/encyclopedia.** FreeCol ships the Colonizopedia in-game; a lost Newcol player
   had only first-turn hints and the README.
5. **First-impression camera.** The game opened with the colony cradle in the far corner
   pointing at dark fog (`ours-02-map-early.png`) — the map's own label clipped off-screen.
6. Modals had no header/close affordance and stacked (town panel + settings visible at once,
   `ours-08-town-bottom.png`).

## What we changed (after)

`after-00-intro.png` … `after-06-newgame-confirm.png`, video `after-menus.mp4`.
All patterns adapted *structurally* — names, wording and chrome stay Newcol's own.

| Change | Borrowed pattern (from where) | Where |
|---|---|---|
| Town panel → **Overview / Trade / Build / Train tabs** under a sticky town header; panel widened 300→380 px so store rows fit on one line; Trade tab shows load badge `n/12` | FreeCol's colony screen sections | `ui.ts townHtml`, `styles.css .ctx-tabs` |
| Top bar: **Learning + Diplomacy stay; Save / Load / How to play / Settings / New game fold into a ☰ colony menu**; End Turn becomes the only primary button and moves to the far right | FreeCol's menu-bar (Game/View/Orders) vs our one-button-per-verb bar | `ui.ts TEMPLATE` |
| **New game asks first** — "Abandon this colony?" two-step in-menu | standard destructive-action pattern | `ui.ts` sys-menu |
| **Hotkeys**: E end turn, R learning, D diplomacy, H help, M menu, S save, L load, Esc closes anything | cc94's keyboard-first interface | `ui.ts onKey`, documented in help |
| **"How to play" panel** (season / map / colony / trade / causes / keys) | FreeCol's Colonizopedia, distilled to one screen | `ui.ts helpHtml` |
| **Modal chrome**: sticky header with ✕, Esc closes, backdrop click closes (event choices stay modal) | any sane UI toolkit; fixes the bottom-Close problem | `ui.ts modalHead`, `styles.css .modal-head` |
| Learning panel → **Learning / Founders tabs** with insight balance surfaced at top | same sectioning logic as town tabs | `ui.ts researchHtml` |
| **Camera opens on the colony cradle**, not the map centre; ships label no longer off-screen | FreeCol's map framing (camera near your first colony + unit panel bottom-right) | `scene.ts init` |
| Tooltips with key hints on every top-bar control | FreeCol menu accelerators | `title=` attrs |

## What stays deliberately different (the "not a copy" ledger)

- **Low-poly 3D hex map with orbit/zoom/pan** vs FreeCol's 2D isometric sprite board. Our
  art is generated in code — zero external assets, zero licensing exposure.
- **Hexes vs squares**, seasons vs annual turns, three victory causes vs bells-only,
  roaming hunt nations vs fixed villages, hotseat governors, colony codes (no equivalent in
  any open-source version).
- No parchment/VGA chrome: our panels are the same dark glass everywhere; FreeCol's look is
  its own period homage, ours is a modernist counter-take on the same subject.

## Backlog — all five done same day (2026-11-20)

1. **Europe market screen** ✓ — `Market` button / `W`: sell price + trend arrow, a
   *market's memory* bar per good (starved ↔ glutted, from `supply[o][g]`), import buy prices.
   Rivals' markets stay hidden (each crown has its own; your trades move yours). `after-08-market.png`.
2. **Minimap** ✓ — canvas top-left: fog truth, roads, towns (own outlined), your units,
   selection ring; click jumps the camera (`scene.ts drawMini`). `after-07-minimap.png`.
3. **Unit report (Units / U)** ✓ — every land unit + frigates with place/state, Select jumps
   the camera and picks the unit; ships at sea list cargo, value and ETA (`unitsHtml`).
   `after-09-units.png`.
4. **Road readability** ✓ — an unlit wider dirt lane laid under the planks; reads at orbit
   distance, planks keep their slope-pitched detail up close. `after-10-road-zoomout.png`.
5. **Intro HUD** ✓ — buttons behind the crown-choice card are dimmed and inert until Begin
   (`#hud.intro-off`).

6. **Icon top bar + text diet** ✓ — Learning/Diplomacy/Market/Units/Menu are compact icon
   buttons (active screen lights gold; Units gets a gold chip while men still have moves);
   End Turn keeps its label as the one primary CTA. Every learned counter lives in a tooltip
   (`title`), and the long tutorial paragraphs in the town/Learning/Market/Diplo panels became
   dotted-underline **ⓘ tooltips**; the Build tab is now a clean name → cost list. The
   full-screen `How to play` panel remains the single place that spells things out in prose.
   `after-11-icons-build.png`.

Bonus from the FreeCol deep-verification (see original-mechanics.md "Deep verification"):
the war now ends the FreeCol way — **break all five expeditions and the King makes peace
early** instead of waiting out the 48-season ledger ("The King Makes His Peace" victory).

## Reproducing the evidence

```
npm run dev   # then capture shots/review/* as done in this session
```
Reference JPEGs were pulled from Wikipedia image endpoints (fair-use review copies kept in
`shots/review/`, not shipped with the app).
