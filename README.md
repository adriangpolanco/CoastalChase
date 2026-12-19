# Coastal Chase

An arcade racing game, built mobile-first. Race open-wheel (formula-style) cars on circuits, or cruise **San Juan Nights**: an open city at night with cops, pursuits and street races. It uses a pseudo-3D road renderer in the style of classic 80s arcade racers, and you can play with friends peer-to-peer using a 4-character room code.

The whole game is one `index.html` file: no build step and no dependencies to install. Every car, palm tree, billboard and sound is generated in code. The only image files are the app icons.

## Deploy to GitHub Pages

1. Create a new **public** repo, for example `coastal-chase`.
2. Upload all the files, **including the `art` folder** (`index.html`, `coastal-chase-art.js`, `ads.json`, `net.json`, `manifest.webmanifest`, the `icon-*.png`, `apple-touch-icon.png` and `favicon.png` images, and `README.md`) to the repo root. On a phone, use **Add file → Upload files** on github.com.
3. Go to **Settings → Pages**. Set *Source* to **Deploy from a branch**, set *Branch* to `main` and `/ (root)`, then tap **Save**.
4. After about a minute the game is live at `https://<your-username>.github.io/coastal-chase/`

Tip: open that URL on your phone and choose **Add to Home Screen**. The game then launches fullscreen like an app.

## Playing with friends

1. Tap **HOST**. You get a code like `K7QP`.
2. Tap **💬 TEXT INVITE**. The share sheet opens with the code and a link already filled in. After you send it, **come back to the game and leave it on screen**. **SHARE LINK** opens the share sheet, or copies the link on desktop.
3. A friend who taps the link lands on the Join screen with the code filled in. They pick a name and tap **JOIN**. Friends can also open the site and type the code.
4. The host picks a **MODE**:
   - **Circuit race:** pick the laps (1, 2, 3 or 5), the traffic level and 0–4 AI rivals, then tap **START RACE**.
   - **San Juan free roam:** tap **START FREE ROAM**. Everyone drives the same city and shows up on each other's minimap. Friends who join later go straight into the streets.

You can have up to 6 human drivers and 8 cars in total. When a race ends, the host can tap **RACE AGAIN** or go back to the **LOBBY**.

### How the networking works

- The game uses [PeerJS](https://peerjs.com), which is WebRTC under the hood. PeerJS loads from jsdelivr only when you host or join, so solo play works offline.
- The room code becomes the host's peer ID (`coastalchase-v1-K7QP`). PeerJS's free public server is used only to make the introduction. After that, all game data travels directly between phones.
- The connection is a star: each guest sends its own car's state to the host 15 times a second. The host relays everyone's state, runs the AI rivals and decides the final results. Traffic is deterministic, so it is the same on every phone without being sent over the network.
- Codes leave out vowels and characters that are easy to confuse (`0/O`, `1/I`), so a random code can't spell a word.

**If friends can't join**
- **The host has to keep the game on screen.** Phones pause the browser while you're in Messages, so the room goes quiet. Now when the host comes back, the room reconnects with the same code. A friend who taps JOIN keeps trying for 30 seconds while they wait.
- **Cell data needs a relay (TURN) server.** Most phone carriers block direct phone-to-phone links. Without a relay, it usually only works when everyone is on Wi-Fi. If the join screen says *"Found room … but couldn't link the phones"*, this is the cause. To fix it for free:
  1. Sign up at **metered.ca** (the free Open Relay plan; no card needed).
  2. In the dashboard, create an app and copy its **TURN credentials API link**. It looks like `https://YOURAPP.metered.live/api/v1/turn/credentials?apiKey=…`
  3. Paste it into `net.json` as `"turnCredentialsUrl"`, then upload `net.json` to the repo. Nothing else needs to change.

  You can also list your own servers under `"iceServers"`. When a relay is set up, the lobby stops showing the "may need Wi-Fi" hint.
- **The matchmaking server.** The public PeerJS server is free and has no uptime guarantee. To use your own, put `{"host":"…","port":443,"path":"/","secure":true}` in `net.json` as `"peerServer"`.

## Controls

| | Touch (default) | Keyboard | Gamepad |
|---|---|---|---|
| Steer | Drag anywhere on the left side (floating stick) or tilt (Settings) | ← → / A D | Left stick / D-pad |
| Throttle | Automatic (turn off *Auto-throttle* in Settings to use GAS) | ↑ / W | RT |
| Brake | BRAKE | ↓ / S | LT |
| Nitro | N₂O | Space / Shift | A / B / RB |
| Pause | II button | Esc / P | Start |
| Rear-view mirror | Settings → REAR-VIEW MIRROR | – | – |
| U-turn (San Juan) | ↺ button | U | – |
| City map (San Juan) | MAP on the minimap | M | – |
| Start race at a marker | START on the card | Enter | – |

**Earning N₂O:** your nitro tank fills when you pass traffic closely (*NEAR MISS*), when you sit in another car's slipstream, and slowly on its own over time.

## Tracks

There are 10 tracks in two groups. Track select and the multiplayer lobby show them under these headings.

**TRACKS** (road courses)

| Track | What it's like |
|---|---|
| **Green Hell** | An original forest ring inspired by the classic German circuit. One lap is 2–3× any other track; 2 laps by default |
| **SBA** | An original Ardennes circuit that follows the classic Belgian lap. The weather is random, and rain means less grip |
| **Dry Lagoon** *(new)* | An original California road course in golden hills: a double-apex hairpin, a long climb, the blind Corkscrew, and a fast descent toward a dry lake |

**ROUTES**

| Track | What it's like |
|---|---|
| **Sunset Coast** | Beach boulevard with fast sweepers and palms |
| **Red Canyon** | Desert switchbacks and blind crests under a synthwave sun |
| **Neon City** | Midnight streets, long straights, heavy traffic |
| **Summit Spiral** | Spiral up the mountain, cross the snowy summit, then spiral back down |
| **The Big Easy** | A New Orleans-inspired night race: the Quarter, the riverfront, a river bridge and the bayou |
| **Boriken** | A Puerto Rico-inspired race: Old San Juan, the beachfront strip and the El Yunque rainforest, set to a reggaeton beat |
| **Grand Tour** | Coast, canyon and city in one long lap |

On Summit Spiral you drive on a ledge, with a cliff wall on the inside and a guard-railed drop on the outside. Rivals who aren't on your stretch of road still show up: cars above you appear on the spiral road wrapped around the peak, and cars below appear on the switchbacks in the valley, each with a name tag and a glow in their team colour.

In **Solo**, you pick a track from cards showing live in-game previews, then race 3 laps against 5 AI rivals. Each track keeps its own record. In multiplayer, the host chooses the track in the lobby.

## Green Hell

A pure race circuit: there is no road traffic, and steel barriers line both sides for the whole lap, so you scrape along them instead of running wide.
- **Five blind crests** where the car jumps. Steering goes light in the air and you feel the landing.
- **Two banked concrete carousels:** the banking holds you in, so you can carry far more speed than on a flat corner.
- **Three stone bridges, mist in the forest dips,** and a misty morning horizon with a castle on the ridge.
- **Spectators** crowd the fences at the crests and carousels. There are campsites, marshal huts with marshals waving yellow flags, and warning arrows before every hard corner.
- **A long back straight** for slipstream and N₂O battles before the final chicane.

In the lobby, picking Green Hell sets 2 laps and turns traffic off automatically. The host can still change both.

## Dry Lagoon

An original, counter-clockwise California road course, 3 laps.
1. **Turn 1:** a left kink over a blind rise, then down to the hairpin.
2. **Turn 2:** a broad left that tightens to a late second apex. Each apex has its own short curb with a gap between them, and the sandstone outcrop marks the second one. 3, 2, 1 boards count you down to it.
3. **Turns 3–6:** two rights, then two uphill lefts past campers on the spectator ridge.
4. **The climb:** a long uphill straight. The orange windsock and the lookout come into view on the skyline, and large 3, 2, 1 boards count down to the Corkscrew.
5. **The Corkscrew (Turns 8 and 8A):** you turn left while still climbing, so the hill hides the road below. The first apex is at the lip, marked by the forked oak. Then the road plunges into a steep right, and the right-hand curb and the dry-lake valley appear together. The real corner's grades (about 12 % to 18 %) are scaled up 1.5× to match the other hills in the game, so the drop reads from the chase camera. Green painted runoff and gravel sit beside the curbs.
6. **Turn 9:** keeps falling into a fast sweeping left with its inside left open, so the exit curb stays in view. The whole drop from the top of the Corkscrew to Turn 9 is about 30 road units, scaled the same way.
7. **Turns 10–11:** a right, then a tight left onto the straight, with room to take a late apex and get on the throttle early. Boards count you down to it too. Pick a different line from a rival and drag-race to the line.

Around the lap:
- **Start/finish:** a gantry with start lights, a pit building, a covered grandstand, a race-control tower, timing pylons and pit walls.
- **Turn 2 and Turn 11:** bleachers, fans, catch fence, hay bales and marshal posts.
- **Spectator ridge (Turns 5–6):** motorhomes, pickups, canopies, a food stand and portable toilets.
- **The climb:** a footbridge over the track and a ranch fence up the hill.
- **Corkscrew hilltop:** a water tank.
- **Everywhere:** golden oak hills and groves, with a hills panorama on the horizon.

Street cars are drawn a little smaller than before, so they sit right next to the formula cars and the scenery. The Boriken street cars and the Boriken traffic have turning (3/4) and front views. The formula cars show their own painted fronts in the rear-view mirror and to oncoming traffic in San Juan.

The forked oak only appears at the Corkscrew, so you can use it as a landmark. Other oaks, dry grass, campers and tire walls line the rest of the lap. The track-select card uses the Dry Lagoon poster, and the dry-lake panorama is the distant background.

## SBA and weather

SBA follows the flow of the classic Belgian lap:
- the hairpin right after the start
- the plunge downhill and the left-right compression up the hill
- the long climbing straight
- a chicane at the top and a descending hairpin
- the fast double-apex left
- the flat-out left sweeper
- the last-corner chicane

The start gantry shows five red lights through the countdown and goes dark at GO. Braking boards (300/200/100) count you into the big stops. There are pit garages and a timing tower on the start straight, a grandstand opposite, spectator hills, marshal posts, camera towers and catch fences.

**Rain:**
- **In solo,** each race has a 40% chance of rain.
- **Online,** the host picks **WEATHER: RANDOM / DRY / RAIN** in the lobby.
- **What changes:** a stormy sky, rain streaks, spray behind every car, puddles, and wet versions of all the trackside art. You also get less grip: the car slides wider in corners and steers more slowly.

## The Big Easy

A night street race:
- **The Quarter:** a square street grid lined with Creole townhouses in different colours, gas lamps, parade barriers, crowds throwing beads, brass bands, parade floats and a streetcar stop.
- **The riverfront:** a lit paddle-wheel riverboat out on the water.
- **The bridge:** over the river, then down an oak-lined avenue.
- **The bayou causeway:** moss-hung cypress, gators on logs, fireflies and drifting swamp mist.
- **The finish:** back past the cemetery gates to the line.

## Boriken

The island run, 2 laps:
1. **Viejo San Juan:** the grid sits under the Calle Fortaleza umbrellas, then the road winds through colonial streets on blue adoquines.
2. **El Morro:** a sweep across the lawn under the fortress walls, past garitas and cannons, with kites (chiringas) overhead.
3. **La Perla:** along Calle Norzagaray on top of the wall, with La Perla and the Atlantic below.
4. **Condado:** over the Dos Hermanos bridge with the lagoon and skyline, then the condo strip.
5. **Piñones:** narrow and twisty through Australian pines and sea grape, with fritter stands by the road.
6. **Los Kioscos de Luquillo:** a long run past the kiosk row (Bacalaítos, Piña Colada, Coco Frío…), with PR-3's guardrail on the other side.
7. **El Yunque:** rainforest switchbacks with coquís singing, up to the stone tower and back down.
8. **The autopista home:** flat out over the Moscoso bridge, then back under the umbrellas to the line.

Traffic is local: Corolla-style sedans, a wagon, an old tuned E30-style coupe, a winged tuner and a beach van. The music is a reggaeton (dembow) beat.

## San Juan Nights (free roam)

Tap **SAN JUAN** on the title screen. The city is a street network with real junctions. You turn at intersections and can drive anywhere. In San Juan you always work the throttle yourself (the **GAS** button), even if *Auto-throttle* is on in Settings, so you can stop at race beams and junctions. **MAP → HOW TO PLAY** has the instructions in the game.

**The map:** Viejo San Juan (blue adoquines), El Morro, La Perla below the wall, Puerta de Tierra, the piers and the Puerto Nuevo container port, the Dos Hermanos and Esteves bridges, Condado, Santurce, the autopista (PR-26), Hato Rey, the Moscoso bridge, the airport and Isla Verde.

**Turning:** as you near a junction, arrows at the top show each exit with its street name. Steer, or move into the left or right lane, to pick a turn. The highlighted exit locks in just before the crossing. Straight is the default. Brake for a 90° corner, or you'll run wide into the kerb. The ↺ button turns you around when you're slow.

**Minimap and GPS:** the minimap turns with you. It shows race markers, friends (with names), cops, roadblocks and the helicopter. Tap **MAP** to see the whole city, then tap a race to set the GPS. A cyan line then leads you there, and at a T-junction the GPS exit is the default.

**Street races:** drive into a coloured light beam to open the race card, then tap **START**.
- **Sprint** (yellow): A to B.
- **Circuit** (cyan): 2–3 laps of a loop.
- **Checkpoint** (pink): reach each neon arch before the timer runs out. Each arch adds time.

There are 8 races: Adoquines, Ruta 26, Fortaleza Loop, Condado Strip, Muelles, Moscoso Dash, La Perla Plunge and El Morro. Side streets are barricaded during a race, so the route turns for you. Solo races have 3 AI rivals. Online, the race card invites the whole room. Friends get 9 seconds to tap **JOIN**, and everyone who joins is moved to the grid.

**Cops:** patrol cars cruise the city. Speeding past one (about 190 km/h or more), crashing near one, or ramming one starts a pursuit.
- **Heat 1–5** (the stars at the top) rises the longer you run. Higher heat brings more units, then spike strips (2+), roadblocks with a gap to thread (3+), heavier SUVs (4+) and a helicopter with a spotlight (5).
- **BUSTED:** if you stop with a cop on top of you, the red bar fills. You lose some bounty and restart at the station in Puerta de Tierra.
- **EVADED:** break line of sight to fill the blue bar, then hide out until the green **COOLDOWN** bar fills. Green dots on the minimap are hideouts (La Perla, the container stacks, the Morro lawn, under the Moscoso bridge). Cooldown runs 3× faster in one.
- Spikes slow you for about 25 seconds. Disabling a cop, evading a roadblock and escaping all add **bounty**, which is saved on your phone.

**Online roam:** each phone runs its own cops and the city's traffic. Traffic follows the clock, so every phone shows the same cars without sending them. Positions travel through the host 10 times a second.

## Rear-view mirror

Turn on **REAR-VIEW MIRROR** in Settings. A mirror appears at the top of the screen in races and in San Juan. It shows the road behind you with the cars, cops and friends following you, including headlights and flashing light bars at night.

- Every car behind you shows its front: formula cars, street cars, Boriken traffic, police cars and SUVs, and online friends in the car they picked.
- Formula cars lean in the mirror when they steer.
- In a formula car you see your own rear tyres at the bottom corners. In a street car, nothing is drawn there.
- A car right beside you isn't drawn in the mirror.
- On **FAST** quality the mirror refreshes at half rate and lower resolution, which is easier on older iPhones. Turn it off in Settings for the most speed.
- Callouts such as SLIPSTREAM always sit below the timer, never on top of it.

## Painted art (third pack)

- **San Juan Nights:**
  - Old San Juan streets mix 8 painted colonial houses, with the church, the arcade building and a garden wall as landmarks, plus colonial street lamps.
  - La Perla has its own hillside houses.
  - The port has metal and old warehouses.
  - The avenues, highways and airport use painted modern lamps, night palms, sound walls, an office tower, a hangar and blue runway lights.
- **Classic tracks:** Red Canyon boulders, Neon City buildings, and Summit Spiral pines, snowy pines and summit flags are painted. The Summit Spiral mountain itself is painted (rivals still show climbing it), with a painted steel guard rail along the drop, painted green and snowy valley views below it, and 8 painted pines in green and snowy versions. A painted alpine panorama fills the Summit Spiral skyline, with a signature snow peak (and its spiral road) coming round every few tiles.
- **Traffic:** the six classic traffic cars have painted fronts (in the mirror and in San Juan) and lean through bends with 3/4 views.
- **Police:** police cars and SUVs lean with 3/4 views when they swerve or take a bend, lights on or off.
- **Street tuners:** the six night tuners show painted turning fronts in the mirror when they steer.
- **CAJITA NARANJA:** only the stripe is orange now; the taillights stay red.

## New street cars and sound

- **New street cars:**
  - **AMARILLO DRIFT:** yellow drift coupe with a carbon hood, inline-4.
  - **TURQUESA R:** teal twin-turbo coupe, turbo inline-6.
  - **ACERO R:** steel-grey twin-turbo coupe, turbo inline-6.
  - Each has rear, rear 3/4 turning, front and turning-front views.
- **Police mirror:** police cars and SUVs behind you lean with their turning fronts when they swerve.
- **Turning fronts everywhere:** every street car (custom paints included), the classic traffic and the Boriken traffic lean with turning fronts in the mirror. Formula cars and police already did.
- **Engine sound:**
  - The formula cars now use the **V8 RUMBLE** engine by default. You can still pick V10, Turbo V6 or Classic in Settings.
  - The engine goes silent while the game is paused or the San Juan map is open.
  - Revs build progressively. 7th gear is long, so at top speed the engine is still pulling instead of holding one screaming note, and it climbs further with slipstream and N2O.

## Engine sounds

**Settings → ENGINE SOUND** picks your car's sound: **V10 SCREAM** (default, up to 18,500 rpm), **V8 RUMBLE** (low cross-plane burble), **TURBO V6** (turbo whistle and a blow-off hiss when you lift) or **CLASSIC** (the original arcade sound). Every engine is synthesized in code with gear shifts: a crack on upshifts, a throttle blip on downshifts, and pops on overrun.

## The HD-2D look

The look mixes pixel-art sprites with modern lighting:
- Every car, tree, sign and building is drawn in code, then turned into crisp pixel art with a dark outline.
- Distant scenery is softly blurred, which gives the miniature, diorama feel.
- Bright areas glow softly and sun rays fall across the screen. While you drive normally the glow stays faint so the picture stays crisp; hold **N₂O** and it flares up with a bright exhaust glow and speed lines.
- Particles drift through each scene: dust on the coast, embers in the canyon, neon motes in the city, leaves in the pine valley and snow at the summit.

Settings → **HD-2D LIGHTING** turns off the blur, glow, sun rays and particles for older phones. The pixel-art sprites stay either way.

## Garage

The garage has two classes. Switch between them with the **FORMULA** and **STREET TUNERS** tabs.
- **Formula:** the art-pack racers Scarlet Kite, Tidal Fin, Solar Flare, Night Relay, Orchid X and Brass Comet, plus two special paint jobs.
- **Street tuners:** Borinquen R, Boriken Oro and Boriken Menta (the last two are repainted gold and mint, keeping red taillights and the real Puerto Rico flag), Cajita (two paints), Lima Hatch, Morado GT, Plata RS, Blanco 85, Naranja Rotor and Negro V8. Tuners have a lower top speed than formula cars but grip a little harder. The six newest tuners have their own turning frames, and every tuner has its own engine sound: a high-revving four with a cam kick (Lima Hatch), turbo straight-sixes with a blow-off valve (Borinquen R, Morado GT), a burbly turbo boxer (Plata RS), a raspy straight-six (Cajita, Blanco 85), a brapping rotary (Naranja Rotor) and a supercharged V8 (Negro V8). You hear yours rev when you pick it in the garage. Some of them also show up in the city's traffic, and a friend driving toward you online shows their car's front view.

Any car works in every mode. Pick yours under **GARAGE** on the title screen. Your car is saved on your phone and goes with you into multiplayer. If two drivers in a room pick the same car, the host gives the joiner the next free one.

## Chat and voice (multiplayer)

- **💬 Chat** works in the lobby and during races. Messages from others pop up on the left side of the screen. Quick-chat chips (GG, Rematch?, 🔥…) let you send a line without typing mid-race. The host relays every message to the room.
- **🎙 Voice** is off by default. Tap the mic to talk; the first tap asks for microphone permission. Tap again to mute. A 🎙 next to a name in the lobby means that driver's mic is live. In the chat panel, **🔊 VOICE ON/OFF** mutes everyone else on your phone.
- Voice is sent phone-to-phone over WebRTC, using the same PeerJS connection as the race. It only works on the real `https://` GitHub Pages site, not on a file opened from your phone's storage.
- Use headphones. Without them, the game audio and other drivers' voices can come back through your mic. On iPhone, turning the mic on can also make game sounds quieter, because iOS switches to call-style audio; headphones avoid that too.

## Ad slots

The tracks have billboards that say **YOUR AD HERE**: two face the starting grid, and more are spaced along every track. There is also a **sponsor banner** on the results screen. To fill them, edit `ads.json`:

```json
{
  "billboards": [
    { "image": "ads/brand-a.jpg", "name": "Brand A" },
    { "image": "ads/brand-b.png", "name": "Brand B" }
  ],
  "resultsBanner": { "image": "ads/banner-728x90.png", "link": "https://example.com", "alt": "Brand A" },
  "hidePlaceholders": false
}
```

- **Billboards:** use images in a **2:1** shape; 1024 × 512 works well. They are spread across the 8 billboard slots in order and repeat if you list fewer than 8.
- **Results banner:** a **728 × 90** image. Tapping it opens the `link` in a new tab.
- **Where to put images:** put them in an `ads/` folder in the repo. Images from your own site always load. An image from another website only loads if that site allows it; if it doesn't, the billboard keeps the placeholder.
- **Hiding the banner placeholder:** set `"hidePlaceholders": true` to hide the empty banner box when there's no sponsor.

## Art credits

The cars, traffic, roadside scenery, chevrons, barriers, tire walls, cones and start gantry come from the **Coastal Chase vehicle and roadside art pack**, the forest, bridges, marshals, spectators and horizon on Green Hell come from the **Green Hell art pack**, and SBA, The Big Easy and Boriken use their own art sets (the `art` folder) (`coastal-chase-art.js`, loaded from its own file). The mountain pines, flags, city tower blocks and canyon rocks are generated in code.

**San Juan Nights** mixes the Boriken day art with painted night art in `art/night/`. The Boriken art is turned to night in code: the houses, walls, trees and lamps get a light, warm tint, so Old San Juan, La Perla and El Morro still look like the Boriken track. The Morro bastion, corner and railing, the flamboyanes on Paseo de la Princesa, the casuarinas on the beach roads, and the colonial houses on the cruise-pier streets all come from the Boriken set. The painted night art in `art/night/` covers:
- police: sedan from behind (light bar off and on), from the front, and from the side for roadblocks; an SUV from behind and from the front; and the helicopter with its searchlight
- six street tuners: front, rear and turning
- five Santurce storefronts, a gas station, and the safehouse garage at every hideout
- hotels for Condado and Isla Verde, office towers for Hato Rey, and containers and cranes for the port
- cones, the police sawhorse, the spike strip, and the overhead traffic light (the red and amber versions are made in code from the green one)
- four skyline backdrops: Old San Juan, Condado, the port and the highway hills

The following are still drawn in code: race beams, neon checkpoint arches, highway signs, Santurce's two-storey shops when the storefront art is missing, and the warehouses and airport buildings. To add more painted art, put it in `art/night/` and list it in `EXTRAS`. If `coastal-chase-art.js` is missing, the game falls back to its built-in art.

## Tweaking

Everything is in `index.html`:
- **Tracks:** the `LEVELS` array. Each track has a `build()` function made of `addRoad(enter, hold, leave, curve, hill)` pieces. Mountain roads use `addPath([[segments, curve], ...], rise)`, which adds the cliff wall and the guard-railed drop automatically.
- **Zone colours:** the `ZONES` array.
- **Car liveries:** the `LIVERIES` array.
- **Handling:** the constants near the top (`MAXV`, `ACCEL`, `CENTRIFUGAL`, and so on).
- **Roadside objects:** `placeSprites()`.
- **San Juan streets:** `CNODES` (junctions: map position, elevation) and `CEDGES` (streets: kind, district, name, bend points). District night colours are in `CDIST`. Street races are in `CRACES`, and hideouts in `HIDEOUTS`.
- **Police:** `HEAT_UNITS` (units per heat level) and `updateCops()`.

## Credits

All artwork, names and brands are original and generated in code. The game is inspired by the classic arcade racers of the 1980s and is not affiliated with any game publisher or racing series.

## Update — Dec 18, 2026
- Turning cars are now the same height as their straight view (no more "growing" in turns).
- New start/finish gantry on every classic track (SBA and Dry Lagoon keep their own).
- Yellow chevron curve signs on the hard bends of every classic track.
- Summit Spiral: real snowy rock and concrete walls up top, new snowy hillside, rotating wall styles (rock, concrete, metal, panel, guard rail), orange chevron walls on sharp bends, rocks/shrubs/logs scattered on the grass (snowy versions up high).
