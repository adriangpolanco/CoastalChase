# Coastal Chase

An arcade racing game with open-wheel (formula-style) cars, built mobile-first. It uses a pseudo-3D road renderer in the style of classic 80s arcade racers, and you can race friends peer-to-peer with a 4-character room code.

The whole game is one `index.html` file: no build step and no dependencies to install. Every car, palm tree, billboard and sound is generated in code. The only image files are the app icons.

## Deploy to GitHub Pages

1. Create a new **public** repo, for example `coastal-chase`.
2. Upload all the files (`index.html`, `manifest.webmanifest`, the `icon-*.png`, `apple-touch-icon.png` and `favicon.png` images, and `README.md`) to the repo root. On a phone, use **Add file → Upload files** on github.com.
3. Go to **Settings → Pages**. Set *Source* to **Deploy from a branch**, set *Branch* to `main` and `/ (root)`, then tap **Save**.
4. After about a minute the game is live at `https://<your-username>.github.io/coastal-chase/`

Tip: open that URL on your phone and choose **Add to Home Screen**. The game then launches fullscreen like an app.

## Playing with friends

1. Tap **HOST**. You get a code like `K7QP`.
2. Tap **💬 TEXT INVITE**. Your messaging app opens with the code and a link already filled in. **SHARE LINK** opens the share sheet, or copies the link on desktop.
3. A friend who taps the link lands on the Join screen with the code filled in. They pick a name and tap **JOIN**. Friends can also open the site and type the code.
4. The host picks the laps (1, 2, 3 or 5), the traffic level and 0–4 AI rivals, then taps **START RACE**.

You can have up to 6 human drivers and 8 cars in total. When a race ends, the host can tap **RACE AGAIN** or go back to the **LOBBY**.

### How the networking works

- The game uses [PeerJS](https://peerjs.com), which is WebRTC under the hood. PeerJS loads from jsdelivr only when you host or join, so solo play works offline.
- The room code becomes the host's peer ID (`coastalchase-v1-K7QP`). PeerJS's free public server is used only to make the introduction. After that, all game data travels directly between phones.
- The connection is a star: each guest sends its own car's state to the host 15 times a second. The host relays everyone's state, runs the AI rivals and decides the final results. Traffic is deterministic, so it is the same on every phone without being sent over the network.
- Codes leave out vowels and characters that are easy to confuse (`0/O`, `1/I`), so a random code can't spell a word.

**Limitations to know about**
- The host has to keep the game open and on screen. Phone browsers pause tabs that are in the background.
- Some strict networks (certain carriers, corporate Wi-Fi) block direct WebRTC connections. PeerJS's default setup includes public relay servers. If friends still can't connect, add your own TURN server in the `new Peer(...)` options in `index.html`.
- The public PeerJS server is free and has no uptime guarantee. To run your own, see `peerjs-server`.

## Controls

| | Touch (default) | Keyboard | Gamepad |
|---|---|---|---|
| Steer | Drag anywhere on the left side (floating stick) or tilt (Settings) | ← → / A D | Left stick / D-pad |
| Throttle | Automatic (turn off *Auto-throttle* in Settings to use GAS) | ↑ / W | RT |
| Brake | BRAKE | ↓ / S | LT |
| Nitro | N₂O | Space / Shift | A / B / RB |
| Pause | II button | Esc / P | Start |

**Earning N₂O:** your nitro tank fills when you pass traffic closely (*NEAR MISS*), when you sit in another car's slipstream, and slowly on its own over time.

## Tracks

| Track | What it's like |
|---|---|
| **Sunset Coast** | Beach boulevard with fast sweepers and palms |
| **Red Canyon** | Desert switchbacks and blind crests under a synthwave sun |
| **Neon City** | Midnight streets, long straights, heavy traffic |
| **Summit Spiral** *(new)* | Spiral up the mountain, cross the snowy summit, then spiral back down |
| **Grand Tour** | Coast, canyon and city in one long lap |

On Summit Spiral you drive on a ledge, with a cliff wall on the inside and a guard-railed drop on the outside. Rivals who aren't on your stretch of road still show up: cars above you appear on the spiral road wrapped around the peak, and cars below appear on the switchbacks in the valley, each with a name tag and a glow in their team colour.

In **Solo**, you pick a track from cards showing live in-game previews, then race 3 laps against 5 AI rivals. Each track keeps its own record. In multiplayer, the host chooses the track in the lobby.

## The HD-2D look

The look mixes pixel-art sprites with modern lighting:
- Every car, tree, sign and building is drawn in code, then turned into crisp pixel art with a dark outline.
- Distant scenery is softly blurred, which gives the miniature, diorama feel.
- Bright areas such as neon, sun and snow glow (bloom), and sun rays fall across the screen.
- Particles drift through each scene: dust on the coast, embers in the canyon, neon motes in the city, leaves in the pine valley and snow at the summit.

Settings → **HD-2D LIGHTING** turns off the blur, glow, sun rays and particles for older phones. The pixel-art sprites stay either way.

## Tweaking

Everything is in `index.html`:
- **Tracks:** the `LEVELS` array. Each track has a `build()` function made of `addRoad(enter, hold, leave, curve, hill)` pieces. Mountain roads use `addPath([[segments, curve], ...], rise)`, which adds the cliff wall and the guard-railed drop automatically.
- **Zone colours:** the `ZONES` array.
- **Car liveries:** the `LIVERIES` array.
- **Handling:** the constants near the top (`MAXV`, `ACCEL`, `CENTRIFUGAL`, and so on).
- **Roadside objects:** `placeSprites()`.

## Credits

All artwork, names and brands are original and generated in code. The game is inspired by the classic arcade racers of the 1980s and is not affiliated with any game publisher or racing series.
