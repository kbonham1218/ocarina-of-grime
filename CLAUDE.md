# Ocarina of Grime

A cleaning game built as a gift for the owner's husband. It's a top-down map of our real house, drawn from our floor plan and styled like an old Zelda game. Rooms get grimy on real-time timers and he cleans them by playing.

## Who's who

- **Linkeal** is the hero (the husband, the main player).
- **Princess Zatie** is the owner of this repo and the person I work with.
- Our son's rooms are the **Prince's Room** (bedroom) and the **Prince's Chamber** (his bathroom).
- The owner's bedroom is the **Royal Chambers**, and the bathroom off it is **Our Chamber**.

## How it's built

- Everything lives in one file, `index.html`: HTML, CSS and JavaScript together. No build step, no frameworks, no npm. Keep it that way unless the owner agrees to change it.
- Hosted on GitHub Pages and played on one iPhone, saved to the home screen. It has to work in iPhone Safari and Chrome, in portrait, with thumbs.
- The map is one inline SVG (`#map`, viewBox `70 160 850 1040`). Rooms are defined in the `rooms` array with x, y, width and height in SVG units. The yard is drawn around the house.
- Tasks are defined with `add(room, id, quest, what, everyNDays, spot, note)`. The task id becomes `room-id`, for example `kitchen-dishes`.
- Progress saves to `localStorage` under the key `ocarina-of-grime-v1`. The state shape is `{done: {taskId: timestampMs}, rupees: number}`.
  - **Never break existing saves.** When adding new things to state (gear, helpers, history, last visit), read old saves and fill in defaults. Don't rename the key or wipe data.
  - The game only stores the *last* time each task was done, not a history. Anything that needs counts (like gear levels) has to start counting from when that feature ships.
- `window.claude?.hot` hooks near the bottom come from the original artifact environment. They're harmless on GitHub Pages. Leave them in.
- Outside requests the page already makes: Google Fonts (Cinzel, Alegreya Sans) and Open-Meteo for weather at zip 70806 (lat 30.44, lon -91.13). Both are free and need no key or account. **Ask before adding any other outside request, anything that costs money, or anything that needs an account.**

## What it does today (as of the first CLAUDE.md)

- Tap a room and the hero walks there, then a bottom sheet opens with that room's tasks and a Done button for each, plus Undo.
- Each task leaves a grime blob at a spot in the room. Grime stays away for the first 35% of the timer, then creeps back to full when it's due. A room with nothing due sparkles.
- +5 rupees per task, +20 bonus when a room goes fully sparkling.
- Hearts (10, with halves) and a percentage show how clean the whole house is.
- Quest log under the map shows the 8 grimiest tasks.
- Seasons: grass grows March through October (mow every 14 days); leaves pile on the porch October through January (blow every 14 days). Out of season, those tasks show as resting.
- Real weather pill and rain drawn on the map when it's raining.
- One mini game so far: **Dishwasher Dungeon**. Tap each dish in the sink to load it, then "Run it" completes the task.
- "Start fresh" button wipes all progress after a second tap.
- Reduced motion already turns off the twinkle and the hero walk.

### Timers in the code right now

| Task | Every |
|---|---|
| Vacuum (Roomba counts), dust, rugs by hand | 7 days |
| Bedding | 30 days |
| Couch cushion covers | 90 days |
| Kitchen counters, sweep | **2 days in code** (owner described 3, see open questions) |
| Dishwasher | 1 day |
| Bathroom weekly wipe (toilet, sink, floor) | 7 days |
| Bathroom deep clean | 182 days |
| Mow | 14 days, March to October |
| Leaves | 14 days, October to January |

### Open questions to confirm with the owner

- Kitchen counters and sweeping are every 2 days in the code, but the owner described every 3 days. Which is right?
- The owner described mini games that zoom into a room. In this file only the dishwasher game exists and rooms open a bottom sheet, not a zoom. Confirm whether there's a newer version somewhere or whether that's part of the plan.

## Where it's going

The goal is to make it more playable and rewarding, a bit like the Finch self-care app, but in the Zelda style.

1. **Every task is a short animation.** When he does a task he sees it happen: the hero vacuums across the floor, wipes the counter, mows a strip. A few seconds, one or two taps or a swipe. Fun, never a chore on top of a chore.
2. **"You got an item" moment.** When a task is done, the hero holds the rupee up over his head with a sparkle, like getting an item in the old games.
3. **Gear that levels up.** Tools upgrade with use. Example: after 5 vacuums the starter vacuum becomes the Master Vac, which looks nicer and has a fancier animation. Same idea for rags, mop, mower and others. An inventory screen shows his gear.
4. **Helpers.** He can "find" the Roomba as a companion item. If a room hasn't been vacuumed in a while, the game gently reminds him the Roomba exists and can be sent there. Running the Roomba still counts as vacuuming.
5. **Gentle check-ins and tips.** A fairy guide checks in kindly: what's due today, a little encouragement, a cleaning tip. Never guilt, never nagging. If he's been away a while, welcome him back and suggest one small task to restart.
6. **Routines, starting with laundry.** A laundry area with routines for different loads and a reference for washer settings. Examples the owner will confirm: towels on hot with added sanitizer; work clothes on gentle. **Exact settings stay as clearly marked placeholders for the owner to fill in. Never make up washer settings.**

## How to work with the owner

- The owner isn't a developer but learns fast. Explain what I'm doing and why in plain language, with the reasoning behind it. Don't talk down.
- **One change at a time.** Finish one step, explain how to test it on the phone, and wait for the owner's go-ahead before starting the next.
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
