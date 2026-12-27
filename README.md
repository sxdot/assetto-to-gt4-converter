# Assetto to GT4 converter

Turns Assetto Corsa tracks and cars into mods for **GT4 Revisited** and **GT4 SpecII Revisited**. It is one web page that runs on your own computer. Nothing you open is uploaded.

> Early version. Tested mostly on Akina, Bathurst and Odawara Pikes Peak. Please report tracks that go wrong.

## Use it

1. From this project's **Releases**, get `Assetto-to-GT4-converter.exe` (Windows), `Assetto-to-GT4-converter.AppImage` (Linux, 64-bit) or `Assetto-to-GT4-converter.html` (any computer, open it in Chrome or Edge).
2. Choose a track folder (from Assetto Corsa's `content/tracks`) or a ZIP.
3. Check it with **Map** and **Ride the lap**, then **Download GT4 track**.
4. In the game: **Settings > Mods**, add the ZIP. The track is in **Quick race**.

On Linux, make the AppImage runnable first, in its file properties or with `chmod +x Assetto-to-GT4-converter.AppImage`, then open it. If it does not start, use the `.tar.gz`: extract it and run `assetto-to-gt4-converter` inside. Steam keeps Assetto Corsa's tracks in `~/.local/share/Steam/steamapps/common/assettocorsa/content/tracks`.

## What it does

- Circuits, one-way mountain roads and very large maps (Odawara, 41 km)
- Pit lane with six boxes, when the track has a pit lane path
- Computer drivers' lines and trackside replay cameras
- Rolling or standing start, up to 32 grid places that you can drag
- Day, evening and night
- Rain, and fog, puddles or a wet road on chosen stretches
- Cars: body, paint, interior and power figures, on a base car from your own disc

## Known limits

- Up to 6 cars in the Arcade menu; more only in a custom race or online. Online, everyone needs the same ZIP.
- One-way roads: set Laps to 1.
- No change from day to night during a race.
- Small gaps can show in far hills on giant maps.
- Giant tracks need a lot of memory (about 3 GB in the browser).

## Sharing converted tracks

A converted track holds no data from a Gran Turismo disc. It is still the work of the person who made it for Assetto Corsa: **ask them before you share it**, and keep their name on it. Please do not add tracks, cars or disc images to this project.

## For developers

Plain JavaScript, no packages to install. Open `src/index.html` in a browser to try a change. `python build.py` (`python3` on Linux) makes the single offline file in `dist`.

The Windows and Linux apps are that same file in an Electron window. With Node.js installed: `python build.py`, then in `desktop`: `npm install` and `npm run build` (Windows) or `npm run build:linux` (Linux). The `.exe`, or the `.AppImage` and `.tar.gz`, come out in `desktop/out`. They are not signed. GitHub also builds them by itself for every published release (`.github/workflows/windows-app.yml`). A Mac version is welcome.

| File | What it does |
|---|---|
| `core.js`, `app.js` | cars: reading `.kn5` files, converting, the car page |
| `track.js` | tracks: the lap, road surface, walls, scenery, the mod's files |
| `grid.js` | starting places |
| `cameras.js` | replay cameras |
| `zones.js` | fog, puddles and wet road on stretches |
| `daytime.js` | evening and night: light and sky |
| `trackapp.js`, `ui.js` | the track page |
| `textures.js`, `files.js` | pictures; folders and ZIPs |
| `builder.js` | GT4 Revisited's course builder as WebAssembly (`tools/track-builder`) |
| `meshopt.js` | meshoptimizer's simplifier |
| `basetrack.js`, `sample.js`, `sampletrack.js` | made-up data: a starting track and the examples |

## Credits

Made by SlaYeR with the help of Claude, an AI by Anthropic. Built on the work of others; their licences are in `licenses`:

- [GT4 Revisited](https://github.com/matt-pulsipher/GT4-revisited) and GT3 Revisited by Matthew Pulsipher and contributors (MIT)
- [GT4 SpecII Revisited](https://github.com/sxdot/GT4-SpecII-Revisited) (MIT)
- three.js, fflate, meshoptimizer, tex-decoder (MIT)
- The fonts Michroma and Saira (SIL Open Font License)

An unofficial fan project. Not connected with Sony, Polyphony Digital, Kunos Simulazioni or the GT4 Revisited team. Gran Turismo and Assetto Corsa are trademarks of their owners.
