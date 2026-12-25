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
| v5.6 | `axmod.dll` |
| v5.6.1 | `axmod.dll` |
| v5.7 | `axmod.dll` |
| v5.8 | `axmod.dll` |

## Features (v5.8)

- Menu: AXMAT-branded port of the neverlose-last-main / HexSync menu (748x576 shell, 158 px sidebar, 56 px toolbar, 281/277 px cards at x=167/458, 37 px rows, SSTMedium/SSTBold + FontAwesome + SpaceGrotesk fonts, blue accent #4B7EFF, 29x18 animated toggles, 80 px sliders with value pill, dropdown popups with check marks, RGB color picker popup, page fade/rise transition, soft-blurred game backdrop, account popover with Menu/ESP scale, theme style, Auto Save, About / Chat; HUD watermark / hotkeys / indicators overlays stay on screen with the menu closed)
- UI prefs in `%TEMP%\goremod_ui.cfg` (theme, menu/overlay scale, animation speed, overlay options, window position); named configs in `%TEMP%\goremod_cfg`

- Aim: real internal silent aim (hitscan hook, camera never moves), auto-fire, FOV / smooth / hit part / visibility check, rvanka
- Hotkeys: bind any toggle/value to a key (Hotkeys tab), keybind list HUD overlay, binds saved in goremod.cfg
- Menu pages: Rage (Combat), Legit (Movement), Visuals -> Players / World (Player + ESP + Chams + Colors), Inventory (Items), Miscellaneous (Main + overlay options + watermark items), Configs, Hotkeys, Server, Diagnostics; toolbar Save + config pill (Presets popup) + Global/Current scope + Search popup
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

