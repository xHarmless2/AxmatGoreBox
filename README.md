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
| v5.9 | `axmod.dll` |
| v5.10 | `axmod.dll` |
| v5.10.1 | `axmod.dll` |
| v5.11 | `axmod.dll` |
| v5.12 | `axmod.dll` |
| v5.13 | `axmod.dll`, `AXMATLoader.exe` |
| v5.14 | `axmod.dll`, `AXMATLoader.exe` |
| v5.15 | `axmod.dll`, `AXMATLoader.exe` |
| v5.16 | `axmod.dll`, `AXMATLoader.exe` |
| v5.17 | `axmod.dll`, `AXMATLoader.exe` |
| v5.18 | `axmod.dll`, `AXMATLoader.exe` |
| v5.19 | `axmod.dll`, `AXMATLoader.exe` |
| v5.20 | `axmod.dll`, `AXMATLoader.exe` |
| v5.21 | `axmod.dll`, `AXMATLoader.exe` |
| v5.22 | `axmod.dll`, `AXMATLoader.exe` |
| v5.23 | `axmod.dll`, `AXMATLoader.exe` |
| v5.24 | `axmod.dll`, `AXMATLoader.exe` |
| v5.25 | `axmod.dll`, `AXMATLoader.exe` |
| v5.26 | `axmod.dll`, `AXMATLoader.exe` |
| v5.27 | `axmod.dll`, `AXMATLoader.exe` |
| v5.28 | `axmod.dll`, `AXMATLoader.exe` |
| v5.29 | `axmod.dll`, `AXMATLoader.exe` |
| v5.30 | `axmod.dll`, `AXMATLoader.exe` |
| v5.31 | `axmod.dll`, `AXMATLoader.exe` |
| v5.32 | `axmod.dll`, `AXMATLoader.exe` |
| v5.33 | `axmod.dll`, `AXMATLoader.exe` |
| v5.34 | `axmod.dll`, `AXMATLoader.exe` |
| v5.35 | `axmod.dll`, `AXMATLoader.exe` |

## Features (v5.35)

- Menu: AXMAT-branded port of the neverlose-last-main / HexSync menu (748x576 shell, 158 px sidebar, 56 px toolbar, 281/277 px cards at x=167/458, 37 px rows, SSTMedium/SSTBold + FontAwesome + SpaceGrotesk fonts, blue accent #4B7EFF, 29x18 animated toggles, 80 px sliders with value pill, dropdown popups with check marks, RGB color picker popup, per-feature gear settings popups, page fade/rise transition, soft-blurred game backdrop, account popover with Menu/ESP scale, theme style, Auto Save, About / Chat; HUD watermark / hotkeys / indicators overlays stay on screen with the menu closed)
- Sidebar groups: AIMBOT (Combat, Movement), PLAYER (Player), VISUALS (Players, World), COMMON (Inventory, Configs, Hotkeys, Server, Diagnostics)
- Gear buttons: cog on feature rows opens that feature's settings (aim part, wall check, cone, smooth, aim key, fire range, magic damage/force/cooldown, ESP extras, fly power, speed/jump/bunnyhop, player protections, invisibility extras, item id/slot)
- UI prefs in `%TEMP%\goremod_ui.cfg` (theme, menu/overlay scale, animation speed, overlay options, window position); named configs in `%TEMP%\goremod_cfg`

- Aim: real internal silent aim (shot-spawn detours on `elx::bwsc` / `elx::bwsd`: the spawned projectile is redirected to the target, camera / look quaternions never move), auto-fire, FOV / smooth / hit part / visibility check, rvanka
- **No Spread** (v5.20, Combat -> RAGE, default ON): local shots follow the camera crosshair exactly; the shot detours replace the fire direction (and all pellets in a volley) with the live camera forward. Remote/AI shots are not touched; silent aim still wins when it has a target
- Hotkeys: bind any toggle/value to a key (Hotkeys tab), keybind list HUD overlay, binds saved in goremod.cfg
- Menu pages: Combat (aim, auto-fire, no spread, rvanka, magic bullet), Movement (fly, noclip, speed), Player (god mode, anti-hit, invisibility, live state), Players (ESP, chams, colors), World (HUD overlays, watermark items, menu actions), Inventory (give weapon, ammo), Configs, Hotkeys, Server, Diagnostics; toolbar Save + config pill (Presets popup) + Global/Current scope + Search popup
- Movement: fly, noclip (passes walls, collides with players), speed / jump / gravity
- Player: god mode + HP lock, **Anti-hit** (vitals restored every 2 ms without god flags), **Anti-ragdoll** (consciousness/dizziness + GDPR instant get-up delays), anti-push, infinite stamina / condition, waypoint + teleport
- **Invisibility (network)**: hides your body locally AND sends a hidden (0.001) scale through the game's own NetworkTransform sync, so other players cannot see you; toggling off sends the real scale back
- **Magic bullet**: game's own TargetRpc damage call sent to the aimed player through walls (60 deg cone), with live hp-drop verification and automatic damage-kind discovery
- God mode / Anti-hit now also block the network vitals sync receiver and the death latch (hooks on `bzca` / `cdxz` / `cdur` / `cgiy`) so hits no longer kill you
- Bunnyhop, model scale
- ESP: players / AI / ragdoll, names, roles, skeleton, boxes, HP bars, distance, tracers, FOV circle, font size
- **Full internal D3D12 rendering** (v5.24): menu, watermark, hotkeys, HUD, ESP and chams are all drawn into the game's D3D12 swapchain backbuffer before `Present` (inline hooks on `Present`/`Present1` - jump chains through Steam's overlay handler are followed - and `ExecuteCommandLists`, overlay submitted on the game's own queue with a fullscreen shader). The overlay renders synchronously on the game's Present thread for the exact frame being presented (camera/bones read at that moment, no async frame lag), so ESP sticks to the world. The layered window only remains as an invisible input shield for the open menu (alpha = 1 premultiplied inside the UI hit rectangles). Any hook failure logs `internal: ...` and keeps the layered fallback
- **Real game-model chams** (v5.25, fixed v5.35): the character's actual `SkinnedMeshRenderer` mesh is skinned on the Present thread from live bone transforms and rasterised depth-buffered with the thin outline; v5.35 replaces the overflowing 96-slot mesh cache with a 512-slot LRU cache + queued main-thread builds, so chams no longer fall back to round capsules, double up or stall the game; characters with a live SMR never get a procedural body drawn over them
- Chams (v5.23): real body shape - a procedural 3D humanoid mesh (torso, neck, head, arms with hands, legs with feet) built from the live bone positions and depth-buffered/rasterised per pixel (self-occluding, 2x supersampled) through walls, with a shaded solid body highlight and a thin bright outline; outline 0.6..1.6 px adaptive, per-category RGB colors (Enemy / AI / Dead); ESP box/skeleton are hidden while chams are on
- Items: held weapon info, item catalog / give
- Server info: session, endpoint, map, players, ping, network scan
- Diagnostics, config save, menu scale / themes
- Stability: memory scanner reads go through `ReadProcessMemory` and the region map is refreshed before each player scan, fixing a crash (`c0000005` in `bulk_read`) when a previously scanned memory region was freed by the game
- v5.13: silent aim crash fixed (`bwsc` hook steals the full 19-byte prologue; the shot origin is kept, only a local direction copy is steered, `bwsd` no longer mutates caller buffers); startup scans run on 4-10 threads so ESP/overlay appears much faster; loader injects 3 s after the game window, waits for the GitHub DLL, discovers GoreBox via Steam libraryfolders.vdf / registry / all drives / uninstall entries, retries injection and logs to `%TEMP%\axloader.log`
- v5.14: 250 fps menu rasterizer fast paths (opaque blurred backdrop and flat solid fills write bytes directly instead of the float lerp/blend loop, up to 12 band workers); loader rebuilt with the v5.14 DLL embedded as offline fallback
- v5.15: loader injects only after the game main menu has loaded (~27 s after GoreBox.exe starts, progress + `%TEMP%\axloader.log`), so nothing is injected while the engine is still loading; startup scans use an SEH-guarded direct copy (full memory bandwidth, falls back to ReadProcessMemory on a fault) and scan mapped module regions first; uniform-colour menu triangles skip per-pixel colour interpolation and the perf log reports the slowest band (`bmax=..@band`)
- v5.16: fixed the attach-time resolver regression (module-only image scan could return false `GB27.Runtime.dll` hits and the resolver looped on `GB27.Runtime image not found`; image struct refs are now verified and the full scan is the fallback); ESP/chams run without the 6 ms frame cap while on, the live snapshot is rebuilt every rendered frame (8 ms throttle removed), and the "no snapshot yet" poll dropped to 1 ms so ESP shows up immediately
- v5.17: faster resolver (one full multi-threaded image-name scan verified by struct refs + class scan reads only the il2cpp metadata region first, full sweep only as fallback); the loader attach path (game started by you / Steam) also waits for the main menu (~27 s after process start) before injecting, like the launch path
- v5.18: loader adopts a GoreBox you started yourself if its own launched instance is closed by Steam while loading (was: "game exited during load"); both paths wait for the main menu (~27 s) before injecting
- v5.19: the adoption check now polls up to 15 s for the replacement GoreBox process (it usually appears 0.2-1 s after Steam closes the loader's instance, which the one-shot check missed); if you start GoreBox from Steam while the loader's instance is loading, the loader picks up your instance, waits for its menu and injects; clearer "closed while loading" vs "crashed while loading (exit code)" messages
- v5.20: **No Spread** (local shots forced along the camera crosshair in the `bwsc`/`bwsd` shot detours, default on) and reworked **chams**: fixed body-only highlight + thin outline, distance-adaptive outline width (0.6..1.6 px) and smaller min capsule radius so far bodies are no longer wide blobs; removed the obsolete chams style/alpha/thickness/glow options and hotkey binds
- v5.21: loader now starts GoreBox through the Steam client (`steam.exe -applaunch <appid>`, appid read from the Steam library's `appmanifest_*.acf`, fallback `2027330`) instead of launching `GoreBox.exe` directly - no stray non-Steam instance that the game closes/relaunches ~25 s later, and the launch works on PCs where that second launch never happened (direct CreateProcess + adoption of a replacement instance stay as fallback); module log writes are now serialized (v5.20 could lose the `bwsd`/`installed` hook lines when two threads logged at once); `net:` log line shows `hooks=N/8 bwsd=0/1`
- v5.22: fixed the v5.21 Steam launcher lookup - the install folder name was taken from the exe name (`GoreBox.exe`) instead of its parent folder (`GoreBox`), so the `appmanifest_*.acf` lookup never matched and the loader silently fell back to the direct launch; the appid is now read from the manifest and the game is started through `steam.exe -applaunch 2027330`
- v5.23: internal D3D12 ESP/chams (Present/Present1/ExecuteCommandLists hooks, overlay drawn into the game's swapchain backbuffer on the game's own command queue, layered window hidden in internal mode, layered fallback on failure) and chams rebuilt as a real body-shaped procedural 3D humanoid mesh from the live bones, depth-buffered and shaded instead of capsule limbs
- v5.35: fixed round / doubled / lagging chams - the real-mesh cache was a fixed 96-slot table that overwrote slot 0 once full, rebuilding the active characters every frame on the game main thread and falling back to the round procedural body; now a 512-slot LRU cache with shared ownership, a locked pending-build queue with throttling, per-frame native/hierarchy validation, bulk hierarchy reads up to 2048 entries, cached local matrices + affine 3x4 skinning, no procedural fallback over SMR characters, and one host/vitals/doll/SMR resolve per entity per frame; loader embeds the v5.35 DLL
- v5.34: fixed the v5.33 in-match crash (`0xc0000028` STATUS_BAD_STACK in ntdll): the mod's scanner worker threads inherited the host's 4 KB initial stack commit, so an SEH-guarded read that hit a freed/changed region overflowed the guard page during exception dispatch; all mod worker threads now commit a 192 KB stack at start. Includes the GPU D3D12 chams+ESP geometry pass, faster resolver with in-frame loading splash, FOV circle hidden off-screen, forced third-person cached-permission fix and the Present/Present1 jump-chain hook fix; loader embeds the v5.34 DLL
- v5.33: fixed v5.32 startup freeze - DXGI Present/Present1 jump-chain resolution now follows E9/EB/FF25 thunks through to the real handler and only patches targets inside a loaded module (a private shared overlay thunk is logged and skipped); GPU D3D12 chams+ESP geometry pass, faster resolver with in-frame loading splash (stage text + progress bar), FOV circle hidden off-screen with the white viewport frame removed, forced third-person reads/restores the cached `ServerPermissions.allowThirdPerson`; loader embeds the v5.33 DLL
- v5.32: chams + ESP geometry moved from the CPU rasteriser to a GPU geometry pass inside the game's D3D12 frame (skinned mesh depth/fill/outline passes, GPU boxes/HP/skeleton/tracers/FOV circle; CPU overlay cost drops sharply); faster resolver (direct-copy reads with RPM fallback, 8-thread hook patching, cached PC-scan regions) with an in-frame loading splash (stage text + progress bar, 900 ms min / 15 s cap); FOV circle is hidden when it would cross a screen edge and the white dashed viewport frame is removed; forced third-person now reads/restores the cached `ServerPermissions.allowThirdPerson` field so the V toggle works where the server disables third person; loader embeds the v5.32 DLL
- v5.31: fix shotgun / multi-pellet crash with silent aim / No Spread (`bwsd` detour ABI now matches the game's 6-argument signature), ESP role line always shown, FOV circle always drawn and follows Aim FOV (dashed circle < 90 deg, full-viewport frame >= 90 deg), Aim FOV 1..180 including targets behind the camera, straight-alpha swapchain blend removing the full-frame premultiply pass (~1.3 ms/frame saved)
- v5.30: fixed a crash during memory rescan (access violation in the SEH-guarded direct-memcpy fast path when the game unmapped a region mid-scan); scans now use ReadProcessMemory only
- v5.29: real-model chams performance (frustum cull before skinning, incremental-barycentric triangle fill, tighter SSAA budget, no redundant GDI+ flush, `rm=drawn/culled px=...` in the perf log)
- v5.28: fixed real-mesh managed array copy (element count vs bytes) so the real character mesh loads and skins per frame
- v5.27: real-model chams diagnostics (failure reason + array lengths logged) and per-bone TransformData hierarchy arrays with a 2048-entry animation window cache
- v5.26: fixed the cheat menu key not opening in the game's main menu/lobby (v5.25 gated it on the cursor-hidden gameplay check); menu/panic keys now work whenever the game window is foreground, feature binds stay gameplay-only (cursor captured/hidden)
- v5.25: real game-model chams (actual `SkinnedMeshRenderer` mesh skinned per frame from live bones, procedural body only as fallback); render-thread-private live snapshot for ESP/chams on the exact rendered frame (no jitter/lag/skipped frames); binds, menu/panic keys, aim key and key-driven features only fire in actual gameplay (game window foreground, cursor captured/hidden - dead in chat, menus and other applications); hidden always-on third-person unlock (`PlayerRegistry._allowThirdPerson`)
- v5.24: entire overlay (menu, watermark, hotkeys, HUD, ESP/chams) rendered internally inside the game's frame; Present/Present1 hooks resolve the jump chain into Steam's overlay handler (internal no longer fails to hook); same-frame rendering on the Present thread fixes ESP floating/swimming; invisible alpha=1 input shield window for the menu; SSE2 premultiply + chams supersampling budget; silent aim and no-spread fixed for third person (`bwsd` uses the real shot origin, no-spread aims from the muzzle to the crosshair in third person)

