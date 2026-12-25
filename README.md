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
| v5.1 | `axmod.dll` |
| v5.2 | `axmod.dll` |
| v5.3 | `axmod.dll` |
| v5.4 | `axmod.dll` |
| v5.4.1 | `axmod.dll` |
| v5.4.2 | `axmod.dll` |
| v5.5 | `axmod.dll` |

## Features (v5.4)

- Aim: silent aim, auto-fire, FOV / smooth / hit part / visibility check, rvanka
- Movement: fly, noclip (passes walls, collides with players), speed / jump / gravity
- Player: god mode + HP lock, **Anti-hit** (vitals restored every 2 ms without god flags), **Anti-ragdoll** (consciousness/dizziness + GDPR instant get-up delays), anti-push, infinite stamina / condition, waypoint + teleport
- **Invisibility (network)**: hides your body locally AND sends a hidden (0.001) scale through the game's own NetworkTransform sync, so other players cannot see you; toggling off sends the real scale back
- **Magic bullet**: game's own TargetRpc damage call sent to the aimed player through walls (60 deg cone), with live hp-drop verification and automatic damage-kind discovery
- God mode / Anti-hit now also block the network vitals sync receiver and the death latch (hooks on `bzca` / `cdxz` / `cdur` / `cgiy`) so hits no longer kill you
- Bunnyhop, model scale
- ESP: players / AI / ragdoll, names, roles, skeleton, boxes, HP bars, distance, tracers, FOV circle, font size
- Chams: flat solid whole-body silhouette (head to feet) through walls; ESP skeleton/joints are hidden while chams are on; Solid / Glow / Flow / Wireframe / Bloom, per-category RGB, alpha, thickness, glow
- Items: held weapon info, item catalog / give
- Server info: session, endpoint, map, players, ping, network scan
- Diagnostics, config save, menu scale / themes

