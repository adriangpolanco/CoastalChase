# Coastal Chase · Vehicle & roadside art

An original illustrated sprite pack for a pseudo-3D, rear-camera arcade racer. It contains 37 distinct assets across 49 frames. Open **garage.html** to switch cars, change the steering frame, and see a sample of each environment. The garage is self-contained and works offline in a browser.

## Choose a format

| File or folder | Use |
| --- | --- |
| `racers/`, `traffic/`, `coast/`, `canyon/`, `city/`, `circuit/` | Full-resolution, individually cut, transparent PNGs. All racer frames share a 540 × 372 canvas and a rear-axle ground anchor. |
| `atlas/coastal-chase.png` and `atlas/coastal-chase.json` | A 2048 × 2048 transparent atlas with a source rectangle, original frame size, and normalized anchor for each sprite. The atlas uses a maximum side of 288 px per frame and four pixels of gutter between frames. |
| `coastal-chase-art.js` | Standalone Canvas renderer for the single-HTML game. It reconstructs compact indexed-color sprites in memory on first use. No image files, requests, libraries, or build step are needed in this mode. |
| `garage.html` | Interactive art preview with all 37 assets, all 18 racer poses, and three sample scenes. |
| `preview.png` | Printable overview of the full pack. |

## Racer selection

| Model ID | Car | Shape to recognize from behind |
| --- | --- | --- |
| `scarlet-kite` | Scarlet Kite | Red wedge body, white center stripe, broad straight wing |
| `tidal-fin` | Tidal Fin | Low silver body, full-width carbon rear wing with turquoise trim, purple helmet with fluorescent yellow chevrons |
| `solar-flare` | Solar Flare | Orange split V wing, black vented tail, fluorescent chartreuse helmet with black graphics |
| `orchid-x` | Orchid X | Low open cockpit, white body with vermilion chevrons, flat rear wing and striped yellow helmet |
| `brass-comet` | Brass Comet | Green cigar body, low gold wing, exposed rear suspension |
| `night-relay` | Night Relay | Midnight navy, red wing endplates, yellow spine, white helmet with a scarlet lion motif |

Each model has `straight`, `left`, and `right` rear views. The two cornering frames mirror the same illustrated turn. PNG and atlas exports include both directions explicitly. The Canvas renderer mirrors the right frame once and caches the left. Steering directions refer to the direction the car's nose points on screen.

## Using the pack in one HTML file

Paste the entire contents of **coastal-chase-art.js** inside a script element before your game script. During development, a regular script element also works.

```html
<script src="./coastal-chase-art.js"></script>
```

Call the renderer where the game already draws a projected sprite. All coordinates and widths use the current canvas coordinate system. The x/y position marks the ground anchor. Width is the full sprite-frame width, including transparent padding. Pass a normalized steering value from −1 to +1.

```js
const art = CoastalChaseArt;
const racer = art.car("solar-flare", steering);
art.draw(ctx, racer, playerScreenX, roadSurfaceY, playerFrameWidth);
```

For objects and rivals, project their road positions first. Draw them from farthest to nearest using the game's existing depth order and hill clipping. Their `worldWidth` is a suggested scale in units of one full player-car frame width at the same depth.

```js
const palm = "coast/wind-palm";
const width = projectedPlayerWidth * art.catalog[palm].worldWidth;
art.draw(ctx, palm, roadsideX, roadSurfaceY, width);
```

To adapt an existing sprite renderer, call `art.get(id)` to obtain a cached CanvasImageSource. Use `art.catalog[id].anchor` to align it. `art.clearCache()` releases the renderer's references to the decoded canvases. During a countdown, you can warm selected models with `art.get(art.car(model, 0))`.

With the published game using multiplayer, store a selected model ID on the driver and share that string with peers. Each device draws the pose locally. Sprite pixels do not need to travel over the connection.

## Using the PNG atlas

The JSON `frame` rectangle is in atlas pixels, measured from the top left. The `anchor` components are fractions of the frame width and height. The `size` field gives the individual PNG's full dimensions and aspect ratio. After loading the atlas PNG and JSON, this helper anchors an object consistently:

```js
function drawAtlasSprite(ctx, sheet, metadata, id, x, groundY, width) {
  const sprite = metadata.sprites[id];
  const frame = sprite.frame;
  const height = width * sprite.size[1] / sprite.size[0];
  ctx.drawImage(sheet, frame.x, frame.y, frame.w, frame.h,
    x - width * sprite.anchor[0], groundY - height * sprite.anchor[1],
    width, height);
}
```

## Scenery and traffic

| Set | Contents |
| --- | --- |
| Sunset Coast | Leaning palm, lifeguard hut, parasol and chair, lighthouse, surfboards, ice cream cart |
| Red Canyon | Blooming saguaro, sandstone arch, water tower, twin buttes, blue agave, vintage fuel pump |
| Neon City | Double streetlight, motel pylon, bus shelter, kiosk, bolt tower, pier wheel |
| Circuit hardware | Left and right chevrons, striped barrier, tire wall, cone pair, starting gantry, Afterglow billboard |
| Traffic | Surf wagon, courier van, fastback, service pickup, shuttle bus, compact hatchback |

The PNGs retain the illustrated shading. The embedded renderer uses smaller, color-indexed frames for play at phone sizes. The garage's sample road, sky, and ground shadows demonstrate placement. The sprites have transparent backgrounds so your own renderer can supply road colors, shadows, depth, and effects.
