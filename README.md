# Go Fast Rally

A rally game that runs in the browser. The cars look low-poly, but the handling is realistic. Stages are procedural mountain roads full of hard turns, and your co-driver calls every one.

**Play:** open `index.html`. It works straight from the folder or from any static host, such as GitHub Pages. You don't need to install or build anything, because Three.js is included in `lib/`.

## Controls

| Key | Action |
|---|---|
| W / ↑ | Throttle |
| S / ↓ | Brake. Hold it when stopped to reverse. |
| A D / ← → | Steer |
| Space | Handbrake |
| C | Change camera (chase, far chase, cockpit, bonnet, bumper, helicopter) |
| R | Reset to the road (+5 s) |
| E / Q | Shift up / down (when the gearbox is set to manual) |
| Esc / P | Pause |
| T | Restart the stage |
| M | Mute |
| F | Show the FPS counter |
| G | Ghost car: show / faint / hide (also in Settings) |

- **Handling:** the default is **Arcade**: grippy and predictable, with easy handbrake drifts. Switch to **Sim** in Settings for realistic tyres that let go at the limit.
- **Gamepad:** RT throttle, LT brake, A handbrake, Y reset, X camera, LB/RB gears, START pause.
- **Touch:** on-screen buttons appear on phones and tablets.

## Modes

- **Featured Stages:**
  - Fifteen fixed stages. Each has bronze, silver and gold times.
  - Medals give stars, and stars unlock the Mistral 77 (4 ★), the Atlas Raid (8 ★), the Tempest Evo (11 ★), the Havoc B (14 ★) and the Scorpion 037 (18 ★).
- **Landscapes:** Pine Forest, Red Canyon, Alpine Snow, Coastal Tarmac, **Autumn Valley** (fast gravel through red maples and golden aspens) and **Highland Moor** (open heather hills, huge blind crests and dry-stone walls along the road). Clear nights on snow and moor stages bring the northern lights.
- **Quick Stage:**
  - Pick the landscape, length (2–10 km), turn difficulty, time of day, weather and seed.
  - Each stage has a code, for example `F1201-2FMC`. A friend can type it in to drive the same stage.
- **Rally Event:**
  - Three stages in a row against 11 rival drivers. Damage carries over.
  - Between stages you can pay a time penalty to repair the car.
- **Daily Stage:** a new stage every day, the same one for everyone.
- **Endless Run:** a road that never ends. You start with 75 s, and each kilometre checkpoint adds time.

Every stage keeps a **ghost** of your best run. After the finish you can **watch a replay** with TV-style cameras.

Each stage opens with a short **TV intro**: a drone shot down the road, a trackside shot of your car, then the camera swings in behind you. Press any key or tap to skip it. Retrying a stage goes straight to the countdown. A **TV helicopter** follows you down the stage (with a searchlight at night), and the crowd cheers louder as you pass. Both can be turned off in Settings.

## Play with friends

- **Lobbies:** sign in, pick **Play with Friends** and create a lobby. Send your friends the 4-letter code. Up to 8 racers.
- **Host settings:** the host picks the stage and turns collisions on or off. Racers can change car (in the garage) and press **Ready**.
- **Collisions on:** everyone starts on a two-wide grid and the cars bump into each other for real. This needs a **wide stage**: twelve stages with a road about twice as wide and no hairpins (Timber Boulevard, Mesa Motorway, Glacier Highway, Harbour Dash, Thunder Valley, Dust Devil Dash, Moonlight Mile, Storm Coast, Golden Mile, Moorland Motorway, Red Leaf Rush, Highland Fling).
- **Collisions off:** the cars are see-through and everyone shares the start. Any stage works: wide stages, featured stages, the Daily Stage or any quick-stage code.
- **The race:** the start lights are synced so everyone gets GO together. A live standings box shows your position and the gap to each racer, and their cars show on the minimap with name tags above them. Esc opens a menu, but the race keeps going.
- **Smooth cars:** each racer sends about 10 updates a second. The other cars are drawn from a short buffer along a smooth curve through those updates, then carried forward by the measured network delay so they show where they really are. A late or bunched-up update never makes a car jump.
- **Rewards:** credits for your place, style points, XP and daily challenge progress. Lobby races don't post leaderboard times.

Lobbies use the same database and racer accounts as Riptide Run. They're stored under `lobbies/R-XXXX`, so they never mix with Riptide Run's lobbies and the existing database rules already allow them.

## Style, levels and daily challenges

- **Style points:** drifts, jumps and perfect launches build a combo shown at the top right.
  - Each new move in the same combo raises the multiplier, up to ×5.
  - The combo banks after a couple of seconds without a new move. A big crash or a reset loses it.
- **Perfect launch:** hit the gas just before GO, so the revs are in the sweet spot (not bouncing off the limiter) as the lights go out.
- **XP and levels:** every finished stage gives XP for distance, medals and style. Each level-up pays a credit bonus.
- **Daily challenges:** three new challenges every day (easy, medium and hard), shown on the main menu. They pay credits and XP.
- Style points also pay credits at the end of a stage, up to 500 CR.

## Photo mode

Pause and pick **Photo**. Drag to orbit the car, pinch or scroll to zoom, and change the field of view and filter (Natural, Vivid, Mono, Retro, Cold). **Save photo** downloads a PNG.

## Credits, upgrades and cars

- **Earning credits (CR):** every finished stage pays out. Medals pay more, and so do a new personal best, a medal for the first time and the Daily Stage. Rally Events pay a prize for your final place.
- **Upgrades:** each car has its own upgrades, three levels each, bought in the Garage:
  - engine, turbo and intake, gearbox, brakes, suspension, weight reduction
  - three tyre compounds: gravel tyres, snow studs and tarmac slicks
- **Tyres matter:** stock tyres slide on loose surfaces. Fit the right compound for the stage you're driving.
- **Unlocking cars:** a locked car unlocks with stars, or you can buy it early with credits.
- **Performance index (PI):** every car shows a PI number that rises with its upgrades. It also appears on the leaderboards.

## Accounts and world leaderboards

- **Signing in:** sign in from the main menu with a racer name and a 4-digit PIN. It's the same account as Riptide Run, so the same name and PIN work in both games.
- **What's saved:** credits, upgrades, cars and best times are saved online, so signing in on another device brings them back.
- **Leaderboards:** your times go to a world leaderboard for every featured stage, the Daily Stage and quick stages.
  - Use the **Leaderboards** menu, or the **World** tab on the results screen.
  - Press **👻 RACE** to download someone's ghost and race it.

### Playing from the Riptide Run site

Go Fast Rally is also hosted inside the Riptide Run site at `https://notkeycon-oss.github.io/riptide-run/rally/`. The Riptide Run menu links to it.

- **Sign-in:** if you're signed in to Riptide Run there, Go Fast Rally signs you in with the same racer.
- **Online list:** you show up in Riptide Run's **Online now** list.
- **Admin:** the Riptide Run admin panel's **🏁 GO FAST RALLY** tab manages rally racers and rally leaderboards.
- **Events and announcements:** the admin panel's **Events** tab works for both games. Each setting can target both games, Riptide Run only or Go Fast Rally only:
  - **Pop-up announcement:** shows once for every racer who opens the game in the next 24 hours (never mid-stage).
  - **Main-menu message** and **multiplier:** in Go Fast Rally the multiplier (×2, ×3, ×5) applies to the credits and XP from every stage.
  - **Rally featured stage:** the chosen featured stage pays ×1.5 credits and gets a ⭐ tag in the stage list.
  - **Maintenance mode:** turns off leaderboards and lobbies in both games.
  - The game checks for changes every 10 seconds.
- **Updating the hosted copy:** run `tools/deploy-to-riptide.sh /path/to/riptide-run`, then commit in that repo.

### One-time database setup

Go Fast Rally uses the Riptide Run Firebase project and keeps its data under `/gfr`. Riptide Run's database rules block any path they don't list, so add the Go Fast Rally block once:

1. Open the Firebase console for the **riptide-run** project and go to **Realtime Database**, then **Rules**.
2. Inside `"rules": { ... }`, paste the `"gfr": { ... }` block from `firebase-rules-gofastrally.json`. Put it next to the existing entries such as `"names"` and `"players"`.
3. Replace `YOUR_ADMIN_UID` with your admin UID, the same one used in Riptide Run's rules.
4. Click **Publish**.

Until then the game still works offline. The Leaderboards screen will say the online leaderboards aren't switched on yet.

The online features need the GitHub Pages version (`https://notkeycon-oss.github.io/GoFastRally/`). The claude.ai preview link can't connect to outside servers.

## Project layout

```
index.html        page, HUD and menu markup
css/style.css     all styling
lib/three.min.js  Three.js r149 (MIT, see lib/three.LICENSE)
js/util.js        maths, seeded random, simplex noise, save data
js/data.js        surfaces, landscapes, cars, featured stages
js/track.js       procedural stage generator + pace notes + reference times
js/world.js       streamed terrain (3 levels of detail), road, scenery, sky, weather
js/geo.js         low-poly trees, rocks, people, banner textures
js/physics.js     vehicle dynamics (suspension, tyres, drivetrain, damage)
js/carmodel.js    car models, liveries, lights, dents
js/fx.js          dust trails, gravel, sparks, flames, tyre marks
js/audio.js       procedural engine/surface audio, co-driver voice, menu music
js/input.js       keyboard, gamepad, touch
js/camera.js      chase/bonnet/bumper/helicopter, replay TV cams, garage orbit
js/ai.js          autopilot (menu demo, cool-down lap, testing)
js/hud.js         timer, pace-note cards, speedo, minimap
js/net.js         accounts (name + PIN), cloud save, world leaderboards, ghosts
js/style.js       style points: drift / jump / launch combos
js/progress.js    XP, levels and daily challenges
js/heli.js        the TV helicopter
js/mp.js          play with friends: lobbies, live car sync, standings, race results
js/session.js     one stage: intro, countdown, timing, splits, ghost, replay, resets
js/ui.js          menus, garage, settings, results, rally event
js/main.js        renderer, quality presets, dynamic resolution, main loop
```

See `AUDIT.md` for the rally-game research and the reasons behind each feature.

## Performance notes

- **Auto graphics.** The game picks Low, Medium or High from the device. The renderer then lowers resolution on its own if the frame rate drops, and raises it again when there's room.
- **Terrain streaming.** Terrain streams in 128 m chunks at three levels of detail. Chunks are built a little at a time across frames, so the game doesn't hitch.
- **Physics.** Physics runs at a fixed 240 Hz and costs well under 1 ms per frame.
- **Trees and scenery.** Trees and rocks are instanced. Roadside props are merged per road section.
