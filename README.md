# Props for Profit

Companion app for the **Props for Profit** board game. It builds the island map, moves the Cloud and does the flight arithmetic. The game itself, including all money, stays on the table.

**Play:** https://llewfran.github.io/Props-for-Profit/

## Rules
- **Rule book (printable PDF, 24 A5 pages):** [rules/Props-for-Profit-Rule-Book.pdf](rules/Props-for-Profit-Rule-Book.pdf)
- **Full rules (Word):** [rules/Props-for-Profit-Rules.docx](rules/Props-for-Profit-Rules.docx)
- **Full rules (text):** [rules/Props-for-Profit-Rules.md](rules/Props-for-Profit-Rules.md)

The rule book can also be read page by page in the app (Rules tab), with a download link for the PDF.

## Install on a phone or tablet
1. Open the address above in Safari (iPhone/iPad) or Chrome (Android).
2. iPhone/iPad: Share, then Add to Home Screen. Android: menu, then Install app.
3. Open it once while online. After that it also works offline.

## Starting a game
- One player taps **New Game** and reads out the 6-character **Game Code**.
- Everyone else taps **Join Game** and types the same code. Every phone then shows the same map and the same Cloud path.
- Each player chooses their airline. The airline's office becomes the phone's background and its Special Ability stays on screen.
- Lay out the map cards as shown: Map Compass, Aurelia City, Breakwater Bay and the Turn Counter (white marker on 1) in the left column.

## What the app does
- **Turn helper:** the seven steps, ability reminders, maintenance when the marker is on 4, **Move the Cloud** in Step 6, the final-turn button and the turn-marker reminder in Step 7.
- **Flight calculator:** choose the plane (card image shown), High Maintenance, Pax or Freight for Combi planes, Departure, Arrival and printed Demand. Shows the Charter Distance, the cheapest legal route with hops, the operating expense and the income for 0–4 rival airlines, with the Pax comfort bonuses. Warns about landing icons, the Cloud, Range and Impossible Directs.
- **Reposition calculator:** route and expense only.
- **Connecting flight:** lists every connecting airport where both planes can land, cheapest first, and applies the Impossible Direct rule (Charter Distance = distance actually flown).
- **Fleet:** record the planes on your three Tarmac cards, see your maintenance bill, and review the last 20 calculations.
- **Rules:** the full rules as one scrolling page made for phones, with a section picker, search and text size. The illustrated rule book is linked as a PDF.

The app keeps no money totals. Game data is stored on each device only.

## Inviting players
The start page, the Game Code page and the Turn page (Invite players) show the app address and the Game Code, with **Share invite** and **Copy invite** buttons, so whoever opens the app first can bring everyone else in.

## Releasing an update
Change `VERSION` in `sw.js`, upload the changed files, then open the app online twice on each device.

## Version 1 (21 Nov 2026)
Rules: Rules v2 with the rulings of 21 Nov 2026 ($100 start, Charter 6 = Pax 4, Charter 7 = Cargo 1, Connecting Flights, Impossible Direct = actual distance flown, Combi Planes #32–#36, draw 2 / may buy 1 / all unbought to the bottom).

## Version 2 (21 Nov 2026)
- Invite panel with the app address, install steps and the Game Code, plus Share / Copy buttons.

## Version 3 (21 Nov 2026)
- Step 1: everyone procures at the same time; if two airlines want the same 50% pool plane, the one with the lowest cash gets it (tie: fewest engines, then draw lots). Rule book pages updated.

## Version 4 (22 Nov 2026)
- Charter 7 is now Cargo 2. On a Wing and a Prayer pays $5 per engine for Maintenance (50% off). App calculations and rule book pages updated.

## Version 5 (22 Nov 2026)
- Extra Tarmac: an airline may buy Tarmac 4 for $100 in Step 1 (once per game). Fleet page has a fourth Tarmac. Rule book now shows the real Tarmac card art with the plane overlapping it.

## Version 6 (22 Nov 2026)
- Plane cards now show their Ref # in the top-left corner. Rule book shows the real Charter Accepted, Aircraft Booked and Tarmac cards.

## Version 7 (22 Nov 2026)
- Connecting flight calculator simplified: Departure, Hub, Arrival, then the plane for Sector 1 and Sector 2 (both planes already repositioned in Step 3).
- Clear button on the flight, reposition and connecting calculators.
- On a Wing and a Prayer office art now reads "Pay only $5 per engine for maintenance (50% off)".
- Rules folder: printable rule book PDF and full rules; download link in the app's Rules tab.

## Version 8 (22 Nov 2026)
- Company discounts apply only to full-price planes; a 50% pool plane never gets a discount and never counts as your "first" plane. Rules, rule book and app updated.

## Version 9 (22 Nov 2026)
- Poorest airline: from turn 2, an airline with outright the least cash may draw 3 Plane cards and buy up to 2.

## Advanced Options (Version 10–11)
Turn on **Advanced Options** when you start or join a game (or on the Fleet screen) to add Plane #37 Amphibian and #38 Flying Boat to the calculators. The Flying Boat's sea hops, one-rival Pax bonus and Pax + Freight flights are calculated for you. Rules: `rules/Props-for-Profit-Advanced-Options.md`.
Version 11 adds the five **Opportunity cards** (Fleet screen), an Exclusive Contract tick in the calculators, the Bank Promotion $100 ERI reminder in Step 7, and the card list in the Rules tab.

## Version 17 (24 Nov 2026)
- **Route map:** the Flight calculator (charter and reposition) and the Connecting calculator now draw the route on the island map: Departure (green), hubs (gold), Arrival (red), the leg distances, and the Cloud.
- **Range warning and hub choice:** if the plane cannot fly the trip non-stop (distance, including any detour round the Cloud, is more than its Range), the app warns the player and asks them to choose a hub. Only hubs the plane can land at and reach are offered, with their distances; a ✓ marks hubs from which the Arrival is in Range. Add more hubs if needed, undo, or tap **Suggested** for the cheapest route. The app says if a cheaper route exists.

## Version 18 (25 Dec 2026)
- **Scan to join:** the invite panel (start page, Game Code page and Turn page > Invite players) shows a QR code. Scanning it with a phone's camera opens the app already in the game, on the same turn, step, Cloud position and Advanced Options setting; the player only chooses an airline. Tap the QR code to fill the screen (for example on an iPad for the whole table). Before a game is started, the QR code just opens the app.
- Any player's device can show the QR code. It is drawn on the device, so showing it works offline; the scanning phone needs the internet if it has never opened the app.
- A device already in another game is asked before it switches. The Game Code still works as before.

## Version 19 (25 Dec 2026)
- **Rules made for phones:** the Rules tab is now real text on one scrolling page instead of pictures of the book's pages. The bar at the top always shows the section you are in; tap it to jump to any section by name.
- **Search** (magnifying glass) finds a word anywhere in the rules and jumps to it. **Text size** is at the bottom of the section list.
- **Rules for Step X** button on the Turn page opens the rules for that step. The Rules tab reopens where you left it.
- Each plane, Headline and Opportunity card is listed with its picture. The page pictures are gone, so the app is about 1 MB smaller; the printable PDF is unchanged.
