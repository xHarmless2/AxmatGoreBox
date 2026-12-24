# AXMATcheat for GoreBox (GB27)

Internal mod + loader for GoreBox (Steam, GB27, Unity).

## Download / install

1. Download `AXMATLoader.exe` from the latest release (or from this repo).
2. Run it. The loader launches GoreBox, waits for the main menu and injects the mod automatically.
3. Press `INSERT` in game to open the menu, `END` is the panic key.

`AXMATLoader.ini` is optional. Without it the loader checks this repository
(`xHarmless2/AxmatGoreBox`) for updates.

## Auto-update

On start the loader requests `releases/latest`:

- an `.dll` asset (`axmod.dll`) replaces the embedded mod for the next injection;
- an `.exe` asset (`AXMATLoader.exe`) replaces the loader itself on exit.

## Releases

| Tag  | Assets |
|------|--------|
| v5.0 | `axmod.dll`, `AXMATLoader.exe` |

## Features (v5.0)

- Aim: silent aim, auto-fire, FOV / smooth / hit part / visibility check, rvanka
- Movement: fly, noclip (passes walls, collides with players), speed / jump / gravity
- Player: god mode + HP lock, anti-push, infinite stamina / condition, waypoint + teleport
- ESP: players / AI / ragdoll, names, roles, skeleton, boxes, HP bars, distance, tracers, FOV circle, font size
- Chams: Solid / Glow / Flow / Wireframe / Bloom, per-category RGB, alpha, thickness, glow
- Items: held weapon info, item catalog / give
- Server info: session, endpoint, map, players, ping, network scan
- Diagnostics, config save, menu scale / themes
