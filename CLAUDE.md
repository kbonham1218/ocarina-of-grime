# Ocarina of Grime

A cleaning game built as a gift for the owner's husband. It's a top-down map of our real house, drawn from our floor plan and styled like an old Zelda game. Rooms get grimy on real-time timers and he cleans them by playing.

## Who's who

- **Linkeal** is the hero (the husband, the main player).
- **Princess Zatie** is the owner of this repo and the person I work with.
- Our son's rooms are the **Prince's Room** (bedroom) and the **Prince's Chamber** (his bathroom).
- The owner's bedroom is the **Royal Chambers**, and the bathroom off it is **Our Chamber**.

## How it's built

- Everything lives in one file, `index.html`: HTML, CSS and JavaScript together. No build step, no frameworks, no npm. Keep it that way unless the owner agrees to change it.
- Hosted on GitHub Pages from the `main` branch and played on one iPhone, saved to the home screen. It has to work in iPhone Safari and Chrome, in portrait, with thumbs.
- The map is one inline SVG (`#map`, viewBox `70 160 850 1040`). Rooms are defined in the `rooms` array with x, y, width and height in SVG units. The yard is drawn around the house.
- Tasks are defined with `add(room, id, quest, what, everyNDays, spot, note)`. The task id becomes `room-id`, for example `kitchen-dishes`.
- Progress saves to `localStorage` under the key `ocarina-of-grime-v1`. The state shape is `{done: {taskId: timestampMs}, rupees: number}`.
  - **Never break existing saves.** When adding new things to state (gear, helpers, history, last visit), read old saves and fill in defaults. Don't rename the key or wipe data.
  - The game only stores the *last* time each task was done, not a history. Anything that needs counts (like gear levels) has to start counting from when that feature ships.
- **Home Screen icon:** a green rupee with sparkles on the night-blue background, a 180x180 PNG embedded as a data URI in `<link rel="apple-touch-icon">` (iPhone won't use an SVG there). He adds it to the Home Screen from Chrome. After an icon change, delete the shortcut and add it again; the phone keeps the old icon otherwise.
- `window.claude?.hot` hooks near the bottom come from the original artifact environment. They're harmless on GitHub Pages. Leave them in.
- Outside requests the page already makes: Google Fonts (Cinzel, Alegreya Sans) and Open-Meteo for weather at zip 70806 (lat 30.44, lon -91.13). Both are free and need no key or account. **Ask before adding any other outside request, anything that costs money, or anything that needs an account.**

## What it does today (as of the first CLAUDE.md)

- Tap a room and the hero walks there, then a bottom sheet opens with that room's tasks and a Done button for each, plus Undo.
- Each task leaves a grime blob at a spot in the room. Grime stays away for the first 35% of the timer, then creeps back to full when it's due. A room with nothing due sparkles.
- +5 rupees per task. A +20 bonus (red rupee, +25 total) only when the *whole house* becomes sparkling at the same time. Rooms still sparkle on the map but give no bonus. Undo takes back the bonus too.
- Hearts (10, with halves) and a percentage show how clean the whole house is.
- Quest log under the map shows the 8 grimiest tasks.
- Seasons: grass grows March through October (mow every 14 days); leaves pile on the back deck October through January (blow every 14 days). Out of season, those tasks show as resting.
- Real weather pill and rain drawn on the map when it's raining.
- "Start fresh" button wipes all progress after a second tap.
- Reduced motion already turns off the twinkle and the hero walk.

### Timers in the code right now

| Task | Every |
|---|---|
| Tidy ("Clear the Clutter"): Royal Chambers, Prince's Room, Game Room, Living, Dining, Office, Kitchen, both bathrooms | 2 days |
| Vacuum (Roomba counts), dust, rugs by hand | 7 days |
| Bedding | 30 days |
| Couch cushion covers | 90 days |
| Kitchen counters, sweep | 3 days |
| Dishwasher | 1 day |
| Laundry load (no vacuum task in the laundry room) | 2 days |
| Bathroom weekly wipe (toilet, sink, floor) | 7 days |
| Bathroom deep clean | 60 days (owner changed from twice a year) |
| Mow | 14 days, March to October |
| Leaves | 14 days, October to January |

- **Laundry room ("Spin Cycle Shrine").** Tapping it opens a card: Towels & bedding, or Clothes. After picking, he taps and holds the gold button for 2 seconds while a clump of laundry tosses into the washer (beige, white and grey for towels; navy, green and blue for clothes). It remembers the last load and when. Washer settings for each load are in the `LOADS` object and came from the owner. Don't change them without asking.
- The tap-and-hold code is shared. A target is `{p, done, paint(p), finish()}`; `holdTarget(el)` maps an element (`[data-hold]` or `[data-pspot]`) to its target. Reuse this for every new room interaction.
- **Tutorial** runs once on first open (`state.tutorialDone`). Fairy says hi, spotlights the hearts, rupees and Bag, opens the bag with the Master Vac grayed out, then a **practice Living Room** with three glowing spots (Tidy up, Vacuum, Dust). Each spot is tap and hold. First rupee, then "Only 2 jobs left...", then "Last one!", then "You earned the Master Vac!" (hero holds a generic stick vac overhead) and the fairy sends him to the map. Practice never touches the real Living Room. Rupees from practice count the first time only; a replay gives none. "Replay tutorial" button is in the footer. "Start fresh" keeps `tutorialDone` and `masterVac`.
- **Sani, the fairy guide** (her name is a play on the fairy guide from the old games plus "sanitize"). She lives in the bottom-right corner (blue glow, flapping wings). Tapping her opens a small menu: a tip from `TIPS`, or **Sani's Cleaning Guide**, a look-up of what to use where (`GUIDE`, grouped by room with expandable sections). Tips and guide entries come from the owner. Kitchen counters, sink and stovetop are one guide entry, all Clementine Charm (owner). Entries set to `TBD` show "Not filled in yet." Never fill those by guessing.
- Products from the owner: counters use Mrs. Meyer's Clementine spray (game name "Clementine Charm"), dusting uses a Swiffer duster ("Fairy Duster"), mopping uses the Tri-Force. Sani's tips include the owl's (Kaepora Scrubora's) rules from the original guide.
- Triforce Elixir: 1 teaspoon of Tide and 1/3 cup of bleach in a gallon of **warm** water. The owner confirmed Tide and bleach are fine together.
- **Bag** button in the HUD opens a look-only inventory of 8 tool icons. Names match the original guide: Kokiri Rags, Clementine Charm (spray), Happy Mask Sponge, Fairy Duster, Kokiri Canister (starter vacuum, green like the real one), Master Vac, Megaton Mop, Leaf Waker (the leaf blower; a play on the Wind Waker, picked here since the guide has no name for it). Only the Master Vac can be locked (`state.masterVac`).
- After any task, a "you got an item" screen shows the hero holding a rupee overhead with sparkles. Green rupee for +5, red rupee for +25 when the whole house becomes sparkling. Tap to close, or it closes itself after 3.5 seconds.

## Decisions so far

- Counters and sweeping are every 3 days (changed from 2).
- **Interact with the room, not a list.** Today, tapping a room opens a pop-up list that covers the room. Instead, tapping a room should zoom into it, and he cleans by interacting with the actual objects in the room. Main gesture: **tap and hold for about 2 seconds** while a scrub animation plays, then the task is done. A small "confirm cleaned ___" step is fine where it makes sense. Keep the existing dishwasher game.
- The animations he'll repeat most are the vacuum and the wipe, so those come first. Mowing is a low priority.
- **Don't make it too much of a game.** The point is to clean a real house. Gear doesn't level up with use and doesn't do anything.
- **Inventory is just for looks.** A simple screen of little cleaning-tool icons. Locked items are grayed out.
- **One-time tutorial.** The first time he plays, the game walks him through one room: "tap and hold to clean," his first rupee, then "only 2 jobs left," and when that room is done, "You earned the Master Vac!" (looks like a generic stick vacuum, no brand). That unlocks it in the inventory. It happens once, as a gift for finishing the tutorial, and never repeats.
- **Kitchen:** drop the Dishwasher Dungeon dish game when the room interactions are built. The dishwasher becomes a tap-and-hold like everything else (loading, unloading, or the door opening and closing).
- **Tutorial room:** a practice version of the Living Room that is *not* part of normal gameplay and doesn't affect the real Living Room's timers. Three real chores: tidy up the clutter, vacuum, dust. He hasn't played yet, so the tutorial runs the first time the game opens.
- **Inventory items:** rag, spray bottle, sponge, duster, starter vacuum, Master Vac (locked until the tutorial), mop, leaf blower. No plunger.
- Build priority: the item moment (done), laundry (done), inventory plus tutorial plus fairy tips (done), then the room interactions and animations (vacuum and wipe first, dishwasher as a hold, replacing the dish game). The fairy guide is next after those. The Roomba helper and mowing are later.

## Room close-ups (in progress)

- Engine: `SCENES[roomId] = {spots, draw(), top(), paint(taskId, p, dirt), onDone(taskId)}`. `openScene(room)` replaces the list pop-up for any room in `SCENES` (see `goTo`). Each spot is `{task, x, y, ly, label}` in a 360x300 viewBox. Mess is drawn per task and scaled by that task's `dirt` (more clutter or dishes appear as it gets grimier). Hold a spot to clean (paint animates it), quick tap shows status and Undo in `#sinfo`. Tools go in `top()` so they draw above the rings. `motion(p)` gives no movement under reduced motion.
- **Kitchen: done.** Cabinets are light grey-blue (#9fb3c8) and the darker floor tiles match (owner's choice). Tidy (clutter flies into cabinets), Wipe (rag over spills), Load/Unload (dishwasher alternates using `state.dw` = 'empty' or 'full' and `state.dwAt`; light shows Running for 3 hours, then Clean), Sweep (broom over crumbs). The old Dishwasher Dungeon dish game is removed; `dishArt` is kept for drawing dishes.
- **Bathrooms: done.** `bathScene(room, layout)` builds both. Tidy = clothes on the floor (to the hamper) and toiletries (into the cabinet). Toilet = brown ring in the bowl, toilet brush scrubs it. Sink = gunk on the counter, rag. Vacuum = hair and dust bunnies, the Master Vac. Deep clean = grime veil on the tub (and the shower glass in Our Chamber), spinner scrubber.
  - Our Chamber: beige tile floor, separate glass shower, tub under a window.
  - Prince's Chamber: black and white checkered floor, one big tub with a rubber duck and boat, green step stool by the toilet.
- Tools live in `top()` inside a `pointer-events="none"` group so they never block a hold.
- **Prince's Room: done.** Navy starry wall and a space theme (original art only, no real Star Wars characters or ships, since that's someone else's IP). White bunk bed (blue top blanket, green bottom), dresser with brick builds, blue rug. Tidy = bricks, toy ship and glowing toy sword fly into a red bin. Bedding = bunks crossfade from rumpled to made. Dust = Fairy Duster on the dresser. Rug = Master Vac. Vacuum = the Roomba does a lap of the floor (the Roomba counts for vacuuming).
- Timers are easy to change any time; the owner tunes them as we go.
- **Royal Chambers: done.** No rug in this room, so it has no rug task (owner's call). King bed with dark green bedding and a wood headboard, a nightstand with a lamp on each side, a wide green chair in the corner. Tidy = dishes on the nightstands (off to the kitchen) and the clothes pile on the chair (to the hamper). Bedding = rumpled blanket fades over a made bed. Dust = Fairy Duster across the nightstands and headboard. Vacuum = the Roomba.
- Bed crossfade: the made bed is always drawn solid and only the rumpled layer fades, so it never looks see-through.
- **Room chore lists (owner's, as of the Living Room round):**
  - Game Room = his office (desk, lots of screens, his clean space, rarely dirty): Tidy (kids' toys) and Vacuum only.
  - Living Room: Tidy, Dust, Vacuum, Couch covers. No rug task.
  - Den (the map's old "Dining Room", renamed; it's a second living room): same as Living Room. The Den is where the Dyson (Master Vac) and Roomba live and has the den closet.
  - Office: Tidy and Vacuum.
  - Halls: Tidy (boxes, bins, laundry baskets) and Vacuum.
  - Yard: mowing and leaves.
- **Living Room and Den: done.** `livingScene(room, layout)` builds both. Matching light warm grey couches (#bcb3a8). Tidy = cups, remote, blanket, toys onto a basket. Covers = stains fade while the cushions lift and settle. Dust = Fairy Duster (Living: TV stand and TV; Den: bookshelf). Vacuum = the Roomba. The Den shows the Master Vac on its charging pedestal and the Roomba dock.
- Note: scene code that uses shared art (`ART`, `BRICK`, `CUP`...) has to come after those are defined, or the page fails to load. Keep new scenes just above the Fairy guide section.
- **Living Room** has a pothos on a plant stand (owner's request). **Den** walls are a darker blue (#2f4a6b).
- **Game Room, Office, halls: done** with `tvScene(room, layout)` (Tidy + Vacuum, the Roomba).
  - Game Room (his office): slate wall, carpet, long desk with a big screen and three monitors, a black rolling office chair. His timers stay the same as other rooms (he just keeps it cleaner). Kids' toys go into a green toy bin.
  - Office (hers): dark brown wall (#5a4030), desk under a window, craft corner with yarn shelves and a craft table. Craft clutter goes into a clear supply bin.
  - Halls: closet and room doors, a picture. Boxes, bins and laundry baskets go into the hall closet.
- **Yard: done.** The back of the house: grey siding, dark green door, the house raised up on skirting, no porch. A low wooden back deck is where the leaves land (owner's description). The map's old concrete porch strip is now drawn as a wooden deck. Leaves (leaf blower, October to January) blow off the deck. Mow (March to October) drives in rows and the tall grass disappears behind the mower. Out of season, a spot shows "Grass is sleeping" or "No leaves this season" and can't be held.
- **Every room is now a close-up.** The old list sheet (`drawSheet`) is still in the code as a fallback for any room without a scene. Leave it.
- Shared art is defined before the scenes that use it. If you add a constant with a common name, check it isn't already declared (there was a `BASKET` clash; the hall one is `LBASKET`).
- The owner's floors are tile, not real wood, so the Tri-Force is fine for mopping.
- The original strategy guide (bathroom deep clean, item names like Deku Wipes, Bowl Potion, Kokiri Rags, the Tri-Force, the owl's rules) is the source for the cleaning guide. Its real product names are in `GUIDE`.

## Room makeover ideas from the owner

Decisions:
- Every main room has a Tidy task, listed first and done first in the close-up, but it never locks other chores (he can still do a quick vacuum).
- Each room close-up replaces that room's list pop-up, like the laundry room. Rooms not yet converted keep the list until their turn.
- Dishwasher alternates load and unload. Either one counts as the daily dishwasher chore. The Dishwasher Dungeon dish game goes away.
- No "make the bed" task. The bed looks unmade when the bedding wash is due and made when it's done.
- **Gentle check-ins: done.** `checkIn()` / `maybeCheckIn()`. Once a day when the game opens or comes back from the background, Sani says hi (good morning/afternoon/evening), lists up to 3 rooms that would love attention (most waiting first), and offers "Go to the ___" or "Later." After 4+ days away she only welcomes him back and suggests one small thing (dishwasher first, then any tidy). Nothing due means "The whole house is sparkling." Never counts or overdue numbers. Stays quiet during the tutorial, while a room or item screen is open, or if he's already walking to a room. State adds `lastVisit` (ms) and `lastCheckin` (date string); old saves just get a check-in on next open. Finishing the tutorial counts as that day's hello. Her bubble closes when he enters a room.
- **Roomba reminder: done.** `ROOMBA_ROOMS` (rooms where the Roomba vacuums). Once a room's vacuum is 2+ days past due (or never done, but only after his first week, tracked by `state.since`, set the first time the game opens with this feature), the check-in adds one "Psst" line naming the room that's waited longest, and that room's close-up message mentions sending the Roomba.
- Possible later idea, not built: grime creeps back slower (visually only, due dates unchanged) while a room is tidy.


Tapping a room should open a close-up of that room drawn like the tutorial room, with themed mess that he cleans by tap and hold:
- Prince's Room: toys as clutter.
- Royal Chambers: a few dishes on the nightstands, clothes on chairs, an unmade bed.
- Bathrooms: toiletries on the counters, a ring in the toilet, clothes on the floor, a thin veil of grime on the tub and shower.
- Kitchen: little spills and dirt on the floor and counters, dishes in the sink. The dishwasher alternates: load it one time, and the next time he opens the kitchen it needs unloading.

## Original wish list

The goal is to make it more playable and rewarding, a bit like the Finch self-care app, but in the Zelda style.

1. **Every task is a short animation.** When he does a task he sees it happen: the hero vacuums across the floor, wipes the counter, mows a strip. A few seconds, one or two taps or a swipe. Fun, never a chore on top of a chore.
2. **"You got an item" moment.** When a task is done, the hero holds the rupee up over his head with a sparkle, like getting an item in the old games.
3. **Gear.** Originally "tools upgrade with use." Replaced by the decision above: a look-only inventory and a one-time Master Vac reward from the tutorial.
4. **Helpers.** He can "find" the Roomba as a companion item. If a room hasn't been vacuumed in a while, the game gently reminds him the Roomba exists and can be sent there. Running the Roomba still counts as vacuuming.
5. **Gentle check-ins and tips.** A fairy guide checks in kindly: what's due today, a little encouragement, a cleaning tip. Never guilt, never nagging. If he's been away a while, welcome him back and suggest one small task to restart.
6. **Routines, starting with laundry.** A laundry area with routines for different loads and a reference for washer settings. Examples the owner will confirm: towels on hot with added sanitizer; work clothes on gentle. **Exact settings stay as clearly marked placeholders for the owner to fill in. Never make up washer settings.**

## How to work with the owner

- The owner isn't a developer but learns fast. Explain what I'm doing and why in plain language, with the reasoning behind it. Don't talk down.
- **One change at a time.** Finish one step, explain how to test it on the phone, and wait for the owner's go-ahead before starting the next.
- The owner gave permission to push finished, tested changes straight to `main` so they show up on the phone. Still commit to the working branch too.
- Ask before adding anything that costs money, needs an account, or sends data anywhere.
- Don't remove existing features unless the owner asks.
- If something is unclear, ask. If I have to assume something, say so plainly so the owner can correct it. Don't invent facts (washer settings, cleaning products, house details).
- Write anything player-facing in a warm, kind voice. No guilt, no shame, no nagging.

## Technical guardrails

- Keep animations smooth on a phone: animate `transform` and `opacity`, avoid heavy filters and large repaints, keep each animation a few seconds at most.
- **Respect reduced motion.** Under `prefers-reduced-motion: reduce`, skip or replace animations with an instant result (a still frame or a simple fade). Every new animation needs this.
- Tap targets at least 44px. Account for the iPhone notch and home bar with `env(safe-area-inset-*)`.
- Swipes need `touch-action` set so the page doesn't scroll or zoom mid-gesture.
- Keep it working offline-ish: if weather or fonts fail, the game still works.
- Draw art with inline SVG and CSS in the same visual language as the map. No external image files unless the owner agrees.
- Original art only. Zelda-inspired style is the point, but don't copy actual Nintendo sprites, music or logos.
