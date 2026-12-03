# Tiny Deity

A small god game for phones and tablets. Tend a tiny planet, bring sun and rain, strike boulders with lightning, and help your sprout-headed followers grow.

## Game modes

Choose in the menu (☰). Each mode keeps its own saved world, so you can switch any time.

- **Classic:** the original cosy god game on a 32-plot planet that grows to 64: powers, followers, buildings, decorations, visits.
- **Civilisation:** a 64-plot world that grows to over 200 plots, with knowledge, research, 7 eras, building improvements, pollution and space colonies. The planet also grows each time you enter a new era.

## What's in it

- **Civilisation:** followers who Study at a Story circle, Library or Research lab make knowledge. Spend it in the **Civ** menu on 22 technologies across 7 eras (Tribal, Bronze Age, Classical, Medieval, Industrial, Modern, Space Age). To advance to the next era, research every technology of your era and grow your population.
- **Roads:** lay them plot by plot in Build → Roads (tap or drag). Followers walk faster and tire less on roads, buildings on or next to a road work 20–40% better, and homes by a road make followers happier. Roads upgrade from dirt to stone to paved (with street lights) as your eras advance.
- **Building improvements:** almost every building has add-ons unlocked by research (gardens, pumps, irrigation, banks, printing presses, assembly lines, solar roofs and more). Tap a building to add them.
- **New buildings:** Story circle/Library/University, Workshop, Observatory, Factory, Power plant, Hospital, Research lab, Solar farm and Launch pad. Factories and power plants pollute; filters, scrubbers and solar farms clean up.
- **Colonies:** in the Space Age, build a colony rocket at your Launch pad, then tap an uncharted world in Space. 4 followers leave to found it. Colonies grow and send gold and knowledge every day; upgrade them in the Civ menu and visit them from Space.
- **Camera:** pinch, scroll or use the + / − / reset buttons on the right. Keep zooming out to fly into space.

- **Levels and XP (1–20):** earn XP from goals, using powers, earning gold, building and visiting. Each level raises your faith limit, brings a new follower, and unlocks buildings, decorations, powers, power tiers and planet expansions.
- **Gold:** followers earn it by harvesting. Markets sell spare food for more. Spend it on buildings, decorations and more land.
- **Followers:** tap one to choose Farm, Pray (fast faith at a shrine) or Rest (recover energy at a hot spring). They tire out from farming.
- **Powers (cost faith, get stronger with level):** Sun, Rain, Bolt, Terraform, Flood and Fire.
- **10 buildings, most with 3 levels:** Hut, Shrine, Well, Hot spring, Windmill, Market, Lodge, Bandstand, Granary and the Sky Spire wonder. Tap a building with Tend to upgrade or demolish it.
- **14 decorations** that cheer up nearby followers, and **4 planet expansions** (32 → 64 plots).
- **Space view:** tap Visit, pinch the planet or scroll the mouse wheel to zoom out and see your planet among its neighbours.
- **Tutorial:** a walkthrough for new players (17 steps in Classic, 20 in Civilisation) covering spinning, zooming, goals, powers, followers and jobs, tiredness, building, upgrading, soil, lightning, decorations and land, research and roads (Civilisation), levelling, space visits, the menu, settings and save codes. A tip also appears the first time each new feature unlocks or each danger appears. Replay it from the menu.
- **Neighbour planets:** fly to four neighbouring worlds and cheer their followers for gold, faith and XP, once an hour each.
- **Music and sound:** gentle music that changes for day, night and space, about 30 sound effects, and ambience (birdsong, crickets, wind, rain). It's all generated live in the browser, with no audio files.
- **Settings:** music, effects and ambience volumes, an on/off switch and preview button for every individual sound, plus switches for screen shake, floating numbers, particles, ambient life and vibration.
- **Ambient life:** butterflies, fireflies, flocks of birds, shooting stars, aurora, a little moon, rainbows after rain, and followers who show hearts and music notes when they're happy.
- **Planet growth:** Classic grows by 8 plots at 10, 16, 22 and 28 followers; Civilisation grows by 16 plots at 12, 18, 24, 30, 38 and 46 followers and by 8 plots each new era. You can also buy land early in Build → Land.
- **Consequences:** soil wears out from harvests and drought (worn soil grows slowly, barren soil grows nothing and upsets followers; tap a plot to check it). Lightning that hits a follower stuns them, costs faith and scares neighbours, and an unhappy follower may flee. Ignored locust swarms grow, raid food stores and damage soil. Very unhappy followers may leave at dawn.
- **Death and revival:** followers can die from lightning (if already stunned or exhausted), fire (if they can't run) or hunger, leaving a tombstone that saddens neighbours. The Revive power (level 6) brings them back; or tap the tombstone to lay them to rest.
- **Events:** locusts, visiting strangers and dry days. **20 goals** lead up to the Sky Spire.

## Run it

It's a static site, so there's no build step and nothing to install.

- **Locally:** open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
- **GitHub Pages:** push this folder to a repo, then go to Settings → Pages → Deploy from branch, pick your branch and the folder these files are in. Your game will be at `https://<your-username>.github.io/<repo>/`.

## Install on your phone

Open the hosted URL in Safari (iPhone/iPad) or Chrome (Android) and choose **Add to Home Screen**. It then launches full screen with its own icon.

## How the world keeps living

The game saves to the browser's local storage on each device. When you come back, it works out how long you were gone and plays that time out: followers farm, eat, are born or wander off, and faith builds up. Then it tells you what happened.

While you play, an in-game day lasts 90 seconds. While you're away, time runs slower: one in-game day per real hour, for up to a week (168 days). Change this in `catchUp()` in `index.html`.

Each device has its own world. Clearing the browser's site data erases it.

## Files

- `index.html` — the whole game (HTML, CSS and JavaScript in one file)
- `manifest.json` — lets phones install it as an app
- `icons/` — app icons: `icon-192/512.png` (standard), `icon-maskable-*.png` (Android adaptive shapes), `apple-touch-icon.png` (iPhone/iPad), `favicon.svg` and `favicon-32.png` (browser tab), `icon.svg` (editable source)

## Performance

The game keeps its look on every device by reusing drawings that haven't changed (the planet's ground is redrawn only a few times a second, and planets in space are cached) and by skipping anything off screen.

**Settings → Graphics** has four choices:
- **Auto** (default) picks for you. It uses Fast on small screens like the r1, and on other devices it starts at Beautiful and steps down if the frame rate drops.
- **Beautiful:** full resolution and every effect.
- **Balanced:** slightly lower resolution on very sharp screens.
- **Fast:** standard resolution, 30 frames a second, simpler glows and no background blur behind buttons. The game and its look stay the same.

## Moving your worlds to another device

Open the menu (☰) → **Transfer worlds**. Tap **Copy save code** (or **Download save file**). On the other device, open the game, go to the same screen, paste the code (or open the file), then tap **Load save code** and **Replace my worlds**. The code holds both your Classic and Civilisation worlds plus your settings.

## rabbit r1

The game switches to a compact layout automatically on small screens such as the r1's 240×282 display (or add `?r1` to the URL to force it), and uses Fast graphics there.

Controls on the r1:
- **Touchscreen:** drag left and right to spin the world. When zoomed in, drag up and down to move the view. The small + / − buttons on the right zoom, and the square button resets the view. Drag menus up and down to scroll them.
- **Scroll wheel:** zoom in and out (keep zooming out to fly to space). When a menu is open, it scrolls the menu.
- **Side button (click):** close the open menu. With nothing open, switch between Tend and your current power.
- **Side button (long press):** fly to space and back.

To install it on your r1:
1. Host this folder on an HTTPS site (GitHub Pages works: Settings → Pages).
2. Make a QR code of the link to `index.html` on your site, with any QR code generator.
3. On the r1, open the creations card, tap **add via QR code**, and scan it.

Saves use the browser's storage on the r1. If your r1 clears storage, use a save code (see above) to restore your worlds. The scroll wheel and side button use the event names `scrollUp`, `scrollDown`, `sideClick` and `longPressStart`. The arrow keys and Escape do the same things on a computer, for testing.

## Tuning

The main knobs are near the top of the script in `index.html`:

- `DAY` — seconds per in-game day
- `B` — buildings: names, costs ([gold, faith]) per level, unlock level and effects
- `P` — powers: unlock level and faith cost per tier
- `TECH`, `ERAS`, `ERAPOP` — research, eras and era population requirements
- `IMP` — building improvements
- `D` — decorations, `EXP` — planet expansions, `NEIGH` — neighbour planets
- `need(L)` — XP needed per level, `maxF()` — faith limit
- `GOALS` — the goal list
