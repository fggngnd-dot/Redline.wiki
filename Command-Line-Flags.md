# Command-line flags

_This page is generated from the code by `tools/wiki/build_wiki.py` every time `main` changes. Edit the code (or the script), not this page._

`RedlineSandbox` takes **350 flags**. Most exist so a scene can be set up and photographed or tested without touching the keyboard: the README shots job, the Windows CI frames and the `tools/windows/*.bat` shortcuts are all built from them. In Visual Studio, add them under *Debug and Launch Settings* (`"args": [ ... ]`); from a terminal, put them after `RedlineSandbox.exe`.

Handy ones: `--frames N` (quit after N frames), `--pause-at N`, `--screenshot-at N file.bmp`, `--camera X Y Z YAW PITCH` with `--fly-at N` (yaw 0 = north / -Z, 90 = east / +X), `--time 0-3` (noon, golden hour, dusk, night), `--wet`, `--opengl` / `--d3d12`, `--skip-menu`, `--place N`, `--wanted N`.

The "Args" column is how many values follow the flag. The description is the comment next to the flag in the code (or the README sentence that mentions it); a blank one means nobody has written one yet.

| Flag | Args | What it does | Code |
| --- | --- | --- | --- |
| `--acoustics-demo` |  | --acoustics-demo FILE.wav  write the 3D sound demo (siren passing, steps circling, a shot behind a wall), then quit | [main.cpp:1274](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1274) |
| `--acoustics-demo-phones` |  | --acoustics-demo-phones FILE.wav  the same through the headphone head model | [main.cpp:1274](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1274) |
| `--aim` |  | --aim                      hold the aim button | [main.cpp:1310](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1310) |
| `--air` | 1 | --air F                    at frame F the police helicopter is overhead (with --wanted 3 or more it stays) | [main.cpp:1759](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1759) |
| `--air-cam` | 3 | --air-cam D A H            film it from D metres, A degrees off its nose, H metres above it | [main.cpp:1761](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1761) |
| `--animal-cam` | 4 |  | [main.cpp:1689](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1689) |
| `--animals` | 1 | --animals D                frame 1: every species posing in rows D m ahead (screenshots) | [main.cpp:1810](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1810) |
| `--animals-page` | 1 | --animals-page N           with --animals: one row only (0 small, 1 woods/hills, 2 big game, 3 exotic hunters, 4 exotic giants) | [main.cpp:1812](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1812) |
| `--army-air` | 1 | --army-air F               at frame F the National Guard's gunship is overhead (--air-cam films it instead) | [main.cpp:1330](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1330) |
| `--army-roadblock` | 2 | --army-roadblock F N       at frame F a Guard roadblock stands N junctions ahead (--roadblock-cam films it) | [main.cpp:1332](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1332) |
| `--audio-demo` | 1 | --audio-demo FILE.wav      write every engine, a tyre slide and a crash to a WAV file, then quit | [main.cpp:1272](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1272) |
| `--aurora` | 1 | --aurora A / --clouds C    force the northern lights (0..1) / cloud cover (0 clear .. 1 overcast) | [main.cpp:1254](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1254) |
| `--autopilot` | 1 | --autopilot S              fly straight ahead at S metres per second | [main.cpp:1041](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1041) |
| `--bags-demo` | 1 | --bags-demo F: at frame F, a game of bags at the beer garden (Teo to toss) | [main.cpp:1411](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1411) |
| `--bags-toss` | 1 | --bags-toss F: Teo's swing held for frames [F-48, F) (let go at the top) | [main.cpp:1413](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1413) |
| `--bar-dice-demo` | 1 | --bar-dice-demo F: at frame F, bar dice with the bartender (Teo's second shake to come) | [main.cpp:1415](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1415) |
| `--bench` | 1 | Benchmark runs (--bench FILE): after the warm-up, records every frame's | [main.cpp:1130](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1130) |
| `--bench-flythrough` |  | --bench-flythrough         ... over the dev menu's 40 s fly-through of Shy Town, then quit | [main.cpp:1209](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1209) |
| `--bench-label` | 1 | --bench-label TEXT         ... naming the scene in the report | [main.cpp:1211](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1211) |
| `--bike` |  | A bike of this model on the ground just ahead of the player, ready to ride (--bike MODEL). | [main.cpp:1542](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1542) |
| `--bike-cam` | 4 | --bike-cam F dist angle height: from frame F, a screenshot camera on the player's bike | [main.cpp:1550](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1550) |
| `--bike-hop-at` | 1 | --bike-hop-at N: bunny hop at frame N | [main.cpp:1555](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1555) |
| `--bike-lean` | 1 | --bike-lean F: hold the rider's weight back (-) or forward (+) | [main.cpp:1548](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1548) |
| `--birds` | 3 | --birds K N D              frame 1: a flock of N birds of kind K (0..19) landed D m ahead | [main.cpp:1817](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1817) |
| `--blackout` | 1 | --blackout N               at frame 3, substation N trips (its district goes dark; a crew comes to fix it) | [main.cpp:1801](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1801) |
| `--blast-ahead` | 1 | metres in front of Teo the B key's blast goes off (--blast-ahead) | [main.cpp:1084](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1084) |
| `--blast-at` | 1 | set: the B-key / --blast-at blast goes off here (x, z on the ground), not in front of Teo (--blast-spot X Z) | [main.cpp:1075](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1075) |
| `--blast-spot` | 2 | set: the B-key / --blast-at blast goes off here (x, z on the ground), not in front of Teo (--blast-spot X Z) | [main.cpp:1081](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1081) |
| `--blow` | 1 | --blow N                   at frame 3, substation N's transformers blow up (fire, longer repair) | [main.cpp:1803](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1803) |
| `--boat` |  | A boat of this model in open water just off the end of Navel Pier, heading out (--boat MODEL), | [main.cpp:1557](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1557) |
| `--boat-holes` | 1 | --boat-holes N             with --boat: N rifle rounds fired down through its cockpit at the start | [main.cpp:1538](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1538) |
| `--body` | 1 | --body "drunk 6;break leg": body dev commands at frame 2 | [main.cpp:1446](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1446) |
| `--body-panel` |  | --body-panel: the body / pocket panel open | [main.cpp:1452](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1452) |
| `--bounty-board` | 1 | --bounty-board N           opens Brandt Bail Bonds' board of skip files at frame N (gigs/Bounty.h) | [main.cpp:1467](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1467) |
| `--bounty-take` | 1 | --bounty-take N            takes the picked skip file at frame N (the hunt starts) | [main.cpp:1469](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1469) |
| `--brake-at` | 1 | --brake-at N               stamp on the brakes from frame N | [main.cpp:1116](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1116) |
| `--build-speed` | 1 | --build-speed S: construction work S times faster | [main.cpp:1636](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1636) |
| `--cage-demo` | 2 | --cage-demo F C: at frame F, batting in cage C (0-4: 40-75 mph) | [main.cpp:1398](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1398) |
| `--cage-swing` | 1 | --cage-swing F: swing at frame F | [main.cpp:1401](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1401) |
| `--camera` | 5 | --camera x y z yaw pitch   start the camera here | [main.cpp:1034](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1034) |
| `--car-age` | 1 | --car-age N                ... that worn (0 showroom .. 3 rust bucket) | [main.cpp:1100](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1100) |
| `--car-dirt` | 1 | --car-dirt F               ... that dirty (0 just washed .. 1 filthy) | [main.cpp:1102](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1102) |
| `--car-fire-at` | 1 | --car-fire-at N            set the nearest car on fire at frame N (the fire department comes) | [main.cpp:1728](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1728) |
| `--carry` |  | --carry                    start carrying a black duffel bag (as after a bank job) | [main.cpp:1785](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1785) |
| `--charge` | 1 | > 0: that blast is a high-explosive charge of this many kg TNT (--charge KG) | [main.cpp:1077](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1077) |
| `--chess-demo` | 1 | --chess-demo: sits Teo down at the nearest table, a few moves in, a piece in hand. | [main.cpp:1409](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1409) |
| `--choose` | 1 | --choose N                 answer mission choices with option N (0: wait at the choice, for screenshots) | [main.cpp:1442](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1442) |
| `--cirrus` | 1 | --cirrus A | [main.cpp:1258](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1258) |
| `--city-cam` | 5 | --city-cam F WHO D A H     from frame F, a screenshot camera on the newest city crew: WHO 0 its truck, 1 its | [main.cpp:1642](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1642) |
| `--city-crew` | 2 | --city-crew K N            at frame N send a city crew to where you stand: 0 garbage truck, 1 street sweeper, | [main.cpp:1670](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1670) |
| `--climb-at` | 1 | --climb-at F: and climbing from that one | [main.cpp:1905](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1905) |
| `--clock` | 1 | --clock S                  start the traffic lights' clock at S seconds | [main.cpp:1791](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1791) |
| `--cloud-quality` | 1 | --cloud-quality 0-3: march steps 48/72/110/160 (-1: the Clouds setting) // screenshots: force the northern lights / cloud cover | [main.cpp:1264](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1264) |
| `--clouds` | 1 | --aurora A / --clouds C    force the northern lights (0..1) / cloud cover (0 clear .. 1 overcast) | [main.cpp:1256](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1256) |
| `--cold` | 1 | --cold C                   push the temperature C degrees (negative: a cold snap) | [main.cpp:1622](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1622) |
| `--collection` | 1 | --collection N: the first N of The Collection count as found (screenshots, testing) | [main.cpp:1779](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1779) |
| `--cpu-skinning` |  | --cpu-skinning             bend people's bodies on the CPU instead of the GPU (to compare) | [main.cpp:1134](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1134) |
| `--crash-demo` | 1 | --crash-demo N             crash test scene by the start: at frame N, cars hit a concrete barrier, each | [main.cpp:1268](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1268) |
| `--crash-test` | 1 | --crash-test segv\|abort\|throw\|divide\|stack: crash on purpose at frame 3 | [main.cpp:1188](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1188) |
| `--crater` | 4 | --crater FRAME X Z KG: a high-explosive charge on the ground there (for crater shots) | [main.cpp:1343](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1343) |
| `--crater-stage` | 1 | --crater-stage S: then the city's response at once (0 open, 1 coned, 2 plated, 3 patched) | [main.cpp:1351](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1351) |
| `--crime-scene` | 1 | --crime-scene F            at frame F a shooting 2 m ahead of Teo, gone quiet: tape, evidence tents, detectives | [main.cpp:1299](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1299) |
| `--crouch` |  | --crouch                   start crouched (sneaking) | [main.cpp:1805](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1805) |
| `--d3d12` |  | --opengl / --d3d12         pick the renderer (default: Direct3D 12 on Windows) | [main.cpp:1045](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1045) |
| `--darts-demo` | 1 | --darts-demo F: at frame F, a leg of 301 at the nearest board (Teo to throw) | [main.cpp:1391](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1391) |
| `--darts-throw` | 1 | --darts-throw F: Teo throws at frames F, F+60, F+120 | [main.cpp:1423](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1423) |
| `--date` | 1 | --date MM-DD               a fixed date instead (winter S1), e.g. --date 01-20 | [main.cpp:1605](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1605) |
| `--demolish` | 1 | --demolish FRAME: bring down the nearest breakable building | [main.cpp:1237](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1237) |
| `--dev-test` | 2 | --dev-test LABEL FRAME: press a dev menu button (screenshots) | [main.cpp:1857](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1857) |
| `--dice` | 2 | Dev menu, --dice and tests: a game near the player (0 = nowhere for one); somebody shouts "cops!". | [main.cpp:1648](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1648) |
| `--dice-cam` | 3 | --dice-cam D A H           with --dice: the camera D m from the pit, A degrees round from the street, H m up | [main.cpp:1666](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1666) |
| `--did` | 1 | --did LIST: what he has already changed, "shop:19551105,tree:19551105,wreck.heers:19551105" | [main.cpp:1893](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1893) |
| `--dlss` | 1 | --dlss off\|dlaa\|quality\|balanced\|performance\|ultra (or 0-5); -1 = the setting | [main.cpp:1194](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1194) |
| `--dof` | 2 | --dof F A                  depth of field focused at F metres, aperture A (blur pixels at 1080p) | [main.cpp:1206](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1206) |
| `--doors-open` | 1 | --doors-open F             ... with its doors held open F (0..1) | [main.cpp:1098](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1098) |
| `--drive` | 1 | --drive M                  start at the wheel of car model M (0-7) on the road by the start | [main.cpp:1096](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1096) |
| `--drying` | 1 | --drying H                 a heavy shower ended H hours ago: everything drying since (puddles, damp brick, drops on glass) | [main.cpp:1058](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1058) |
| `--dummies` |  | --dummies                  stand a row of range dummies ahead at the start | [main.cpp:1328](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1328) |
| `--emote` | 2 | --emote E FRAME            Teo starts emote E (motion/Emotes.h order) at FRAME | [main.cpp:1493](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1493) |
| `--encounter` | 2 | Dev menu, --encounter and the checks: one near Teo now (0 if there was nobody to stage it with). | [main.cpp:1651](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1651) |
| `--encounter-cam` | 2 | breakdown, foot_chase), whatever the hour; --encounter-cam D H frames it | [main.cpp:1654](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1654) |
| `--enter-at` | 1 | --enter-at N               press F at frame N (get into the nearest car / out) | [main.cpp:1124](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1124) |
| `--export-car-designs` | 1 | RedlineSandbox --export-car-designs DIR writes them. | [main.cpp:1864](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1864) |
| `--facade-blast` | 2 | --facade-blast FRAME KG: a car bomb at the kerb by the nearest tall building (camera put across the street) | [main.cpp:1348](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1348) |
| `--face` | 1 | --face MOOD                hold Teo's face in a mood (pain, anger, fear, effort, talk, out; screenshots of C3) | [main.cpp:1673](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1673) |
| `--fall` | 1 | --fall H                   start on foot H metres up in the air (tests hard landings) | [main.cpp:1086](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1086) |
| `--fell-pole` | 1 | --fell-pole FRAME          storm damage: at FRAME the nearest utility pole comes down with its wires (lands at once) | [main.cpp:1601](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1601) |
| `--fell-tree` | 1 | --fell-tree FRAME          storm damage: at FRAME the nearest tree to the player comes down (lands at once) | [main.cpp:1599](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1599) |
| `--fell-trees` | 1 | --fell-trees FRAME         bring down ~14 trees 45 m ahead of the view at FRAME (they fall for real, across the view) | [main.cpp:1873](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1873) |
| `--felony-stop` | 1 | --felony-stop F            the same, but the car comes back stolen (a high-risk stop) | [main.cpp:1772](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1772) |
| `--feud` | 1 | --feud F                   at frame F the two residents nearest Teo fall out over a parking spot (words); --feud-blows F: it comes to fists | [main.cpp:1305](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1305) |
| `--feud-blows` | 1 | --feud F                   at frame F the two residents nearest Teo fall out over a parking spot (words); --feud-blows F: it comes to fists | [main.cpp:1305](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1305) |
| `--fight-demo` | 2 |  | [main.cpp:1314](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1314) |
| `--fight-style` | 1 |  | [main.cpp:1317](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1317) |
| `--film-look` | 1 | --film-look F              film-style highlights 0..1 (0 = the old per-channel tone curve; default: the setting) | [main.cpp:1166](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1166) |
| `--fire-at` | 1 | --fire-at N --fire-for M   pull the trigger at frame N, holding it for M frames (default 1) | [main.cpp:1312](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1312) |
| `--fire-for` | 1 | --fire-at N --fire-for M   pull the trigger at frame N, holding it for M frames (default 1) | [main.cpp:1326](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1326) |
| `--fire-speed` | 1 | --fire-speed S: building fires grow S times faster (screenshots) | [main.cpp:1252](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1252) |
| `--fireworks` | 1 | --fireworks S: start a lakefront show now, S seconds already under way (S12) | [main.cpp:1887](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1887) |
| `--flood` |  | --flood [MM]               a flash flood: the sewers this full (ground storage, default 110 mm) under a cloudburst | [main.cpp:1583](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1583) |
| `--flood-cut-pumps` |  | --flood-cut-pumps          ... and the expressway trench pumps lose power | [main.cpp:1587](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1587) |
| `--fly` |  | --fly                      start with the fly camera instead of on foot | [main.cpp:1066](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1066) |
| `--fly-at` | 1 | --fly-at N                 test runs: switch to the fly camera (placed by --camera) at frame N | [main.cpp:1126](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1126) |
| `--frame-gen` | 1 | --frame-gen 1-4 (frames shown per rendered one; 1 = off); -1 = the setting | [main.cpp:1190](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1190) |
| `--frames` | 1 | --frames N                 quit after N frames | [main.cpp:1037](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1037) |
| `--fresh` |  | --fresh: don't load the saved game | [main.cpp:1431](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1431) |
| `--frost` | 1 | --frost F (0..1 hoar frost, for screenshots) | [main.cpp:1608](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1608) |
| `--funeral` | 1 | --funeral F                at frame F a funeral outside the church nearest Teo's block; Teo moved to watch it | [main.cpp:1303](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1303) |
| `--gear` | 1 | Equipment (gear/): --gear-all owns everything; --gear KEY puts it in his hands (or on him) at | [main.cpp:1709](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1709) |
| `--gear-all` |  | every item and every mask (dev menu, --gear-all) | [main.cpp:1707](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1707) |
| `--gear-at` | 1 | --gear-at F (default 2); --gear-raise F holds the right mouse from F (binoculars/camera up, | [main.cpp:1712](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1712) |
| `--gear-look` | 2 | --gear-look YAW PITCH: the follow camera from --gear-at (screenshots) | [main.cpp:1721](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1721) |
| `--gear-mask` | 1 | --gear-mask K wears mask K (0 balaclava, 1 hockey, 2 bandana, 3 clown). | [main.cpp:1725](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1725) |
| `--gear-raise` | 1 | --gear-at F (default 2); --gear-raise F holds the right mouse from F (binoculars/camera up, | [main.cpp:1714](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1714) |
| `--gear-use` | 1 | flashlight pointed); --gear-use F clicks it once; --gear-wheel F holds the gear wheel open; | [main.cpp:1716](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1716) |
| `--gear-wheel` | 1 | screenshots (--gear-wheel): as if J were held | [main.cpp:1718](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1718) |
| `--gig` | 1 | --gig APP                  goes online in a gig app at frame 2 (doordosh\|amazoom\|lyfted\|all); an offer pings soon after | [main.cpp:1463](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1463) |
| `--gig-accept` | 1 | --gig-accept N             accepts the offer showing at frame N (the run starts) | [main.cpp:1465](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1465) |
| `--go` | 2 | --go X Z                   put the player on foot at X Z (world metres) at frame 2 | [main.cpp:1638](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1638) |
| `--golf-demo` | 2 | --golf-demo H: on the tee of hole H (1-9), lined up. | [main.cpp:1393](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1393) |
| `--golf-putt` | 1 | --golf-putt F: let go of the putter at frame F (held from F-50: ~70% on the meter) | [main.cpp:1396](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1396) |
| `--gore` | 1 | Full; the settings menu (and --gore off\|reduced\|full) can turn it down. | [main.cpp:1732](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1732) |
| `--gore-cam` | 4 | --gore-cam F D A H         from frame F, frame the --gore-demo scene from D m away, A degrees round from | [main.cpp:1741](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1741) |
| `--gore-demo` | 2 | Staged wounds for screenshots and the headless checks (--gore-demo N F): | [main.cpp:1736](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1736) |
| `--gore-focus` | 1 | --gore-focus N             with --gore-cam: frame the demo's Nth person (0..) instead of the middle | [main.cpp:1739](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1739) |
| `--grab-at` |  |  | [main.cpp:1319](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1319) |
| `--green-river` | 1 | --green-river G (0..1: the St. Patrick's dye in the river, S12 screenshots) | [main.cpp:1885](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1885) |
| `--greet-at` | 1 | --greet-at N: say hello to the person in front at frame N (screenshots) | [main.cpp:1866](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1866) |
| `--grime` | 1 | --grime S / --no-grime     weathering strength on walls and pavement (1 = normal) | [main.cpp:1204](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1204) |
| `--grime-look` | 1 | --grime-look L             Teo soaked, sweaty, dirty or bloodied at once: wet, rain, sweat, dirt, mud, blood, beaten, all | [main.cpp:1677](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1677) |
| `--guard-at` | 2 |  | [main.cpp:1320](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1320) |
| `--gun-audio-demo` | 1 | --gun-audio-demo FILE.wav  write every gun, reload and impact sound to a WAV file, then quit | [main.cpp:1287](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1287) |
| `--gust` | 3 | --gust X Z SPEED [R]       storm damage: a downburst of SPEED m/s at world X Z (radius R m, default 220) for three minutes | [main.cpp:1569](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1569) |
| `--hail` | 1 | --hail MM                  hail of MM mm (19 quarters, 44 golf balls, 70 baseballs) everywhere, whatever the weather | [main.cpp:1589](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1589) |
| `--handbrake-at` | 1 | --handbrake-at N           pull the handbrake from frame N for a second | [main.cpp:1122](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1122) |
| `--herd` | 3 | --herd S N D               frame 1: a group of N of species S (0 deer, 1 elk, 2 wolf, 3 coyote, 4 bear, | [main.cpp:1821](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1821) |
| `--hero-collapse` | 1 | Dev menu / --hero-collapse: bring down the nearest hero within `reach` m (falling toward the player). Its name or empty. | [main.cpp:1632](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1632) |
| `--hero-skip` | 1 | --hero-skip S: ... and run it S seconds on at once | [main.cpp:1634](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1634) |
| `--hold-e-from` | 1 | --press-e-at N             press E at frame N (hold it with --hold-e-from N) | [main.cpp:1832](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1832) |
| `--hour` | 1 | --hour H                   the hour (0-24) people live by (default: from the time of day) | [main.cpp:1516](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1516) |
| `--house-fire` | 1 | Dev menu / --house-fire: a fire in the nearest breakable building's | [main.cpp:1250](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1250) |
| `--hover-at` | 1 | --hover-at F: X pressed on that frame (up on the thrusters) | [main.cpp:1899](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1899) |
| `--hovering` | 1 | --hovering M: in the time car from the start, already hovering that high (metres) | [main.cpp:1903](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1903) |
| `--hud-demo` |  | --hud-demo                 the HUD's test pattern: police glow behind you, a caller to your right, | [main.cpp:1381](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1381) |
| `--hydrants` | 1 | Dev/--hydrants: opens every hydrant within `radius` m for `hours`. | [main.cpp:1881](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1881) |
| `--ice` | 1 | --ice CM                   CM centimetres of ice on the sheltered lake shore, harbours and river | [main.cpp:1620](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1620) |
| `--ice-run` | 1 | --ice-run M (spring S9: the rivers broken up, floes M thick, jams at the mouths) | [main.cpp:1618](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1618) |
| `--injure-at` | 1 | --injure-at N              at frame N the nearest person collapses, hurt (an ambulance comes) | [main.cpp:1730](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1730) |
| `--into-cloud` |  | --into-cloud: at frame 10 move the --camera into the nearest thick cloud (screenshots) | [main.cpp:1260](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1260) |
| `--jump-to` | 1 | --jump-to D: Teo at the wheel at 104 mph, that date set (screenshots, testing) | [main.cpp:1897](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1897) |
| `--kart-demo` | 2 | --kart-demo F S: at frame F, a race at Lead Foot Raceway S seconds in (0: on the grid) | [main.cpp:1406](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1406) |
| `--kick-at` |  |  | [main.cpp:1319](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1319) |
| `--knock-props` | 1 | knocks over the street furniture round Teo as a car would (dev, --knock-props) | [main.cpp:1079](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1079) |
| `--land-at` | 1 | --land-at N: leave the fly camera at frame N (as if V was pressed) | [main.cpp:1128](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1128) |
| `--leaves` | 1 | --leaves L (0..1 fallen leaves on the ground, autumn S11 screenshots) | [main.cpp:1883](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1883) |
| `--legend` | 2 | --legend I D               frame 1: legendary animal I (0 Old Ironjaw, 1 the Kessick Ghost) D m ahead | [main.cpp:1825](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1825) |
| `--licence` |  | --licence                  start with a hunting licence | [main.cpp:1837](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1837) |
| `--lineup` | 1 | Screenshot helper (--lineup): the given looks standing in a row in | [main.cpp:1224](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1224) |
| `--lineup-grips` | 1 | lineupGrips >= 0 (--lineup-grips G): their forearms raised in front of | [main.cpp:1235](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1235) |
| `--local-exposure` | 1 | --local-exposure N (0 off .. 3 strong; -1 = the setting) | [main.cpp:1182](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1182) |
| `--look-at-animal` |  | --look-at-animal           keep the on-foot camera turned toward the nearest animal (screenshots) | [main.cpp:1841](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1841) |
| `--loot-demo` | 1 | --loot-demo N              at frame N, a spread of valuables (gems, bullion, coins, jewelry, cash, papers) on the ground | [main.cpp:1662](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1662) |
| `--loot-demo-kind` | 1 | in front of Teo, settling under the loot physics; --loot-demo-kind ID puts down one kind only | [main.cpp:1664](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1664) |
| `--map-3d` |  | --map-3d: open it tilted | [main.cpp:1365](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1365) |
| `--map-at` | 1 | --map-at N                 open the full map at frame N | [main.cpp:1359](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1359) |
| `--map-cursor` | 2 | --map-cursor X Y           the map's cursor at these screen pixels (screenshots) | [main.cpp:1377](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1377) |
| `--map-no-fog` |  | --map-no-fog: the whole map, no fog of war | [main.cpp:1367](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1367) |
| `--map-reveal` |  | --map-reveal: clear the fog everywhere (it stays drawn) | [main.cpp:1369](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1369) |
| `--map-tab` | 1 | --map-tab N: open on a page (0 MAP, 1 BRIEF) | [main.cpp:1373](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1373) |
| `--map-theme` | 1 | --map-theme 0..2: Day, Pale, Night | [main.cpp:1371](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1371) |
| `--map-view` | 3 | --map-view X Z PX          with --map-at: centre the map on world X Z at PX pixels per metre | [main.cpp:1361](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1361) |
| `--map-yaw` | 1 | --map-yaw RADIANS: the 3D view turned | [main.cpp:1375](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1375) |
| `--meltdown` | 1 | --meltdown FRAME: Unit 0 at Kaskaw Point loses offsite power | [main.cpp:1239](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1239) |
| `--meltdown-skip` | 1 | --meltdown-skip S: at --meltdown, run the reactor S of its seconds ahead at once | [main.cpp:1241](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1241) |
| `--meltdown-speed` | 1 | --meltdown-speed S: how much faster than real the reactor runs | [main.cpp:1243](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1243) |
| `--memorial` | 1 | --memorial F               at frame F a street memorial 2.5 m ahead of Teo (candles, flowers, balloons) and a vigil | [main.cpp:1301](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1301) |
| `--menu` | 1 | --menu SCREEN              screenshots of the front end: intro, title, main, settings, pause, credits, dev | [main.cpp:1845](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1845) |
| `--menu-audio-demo` | 1 | --menu-audio-demo FILE.wav write the logo sting and a minute of the menu theme to a WAV file, then quit | [main.cpp:1853](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1853) |
| `--menu-row` | 1 | --menu-row N               with --menu: move the selection down N rows | [main.cpp:1849](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1849) |
| `--menu-time` | 1 | --menu-time S              with --menu intro: start the intro S seconds in | [main.cpp:1851](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1851) |
| `--minimap-3d` |  | --minimap-3d               start with the minimap's 3D buildings on | [main.cpp:1383](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1383) |
| `--mission` | 1 | --mission ID               start a mission at frame 2 (e.g. out); --new-story: the story from the beginning | [main.cpp:1433](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1433) |
| `--mission-autoplay` |  | --mission-autoplay         play the mission like a very fast player (teleports to each objective) | [main.cpp:1440](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1440) |
| `--month` | 1 | --month M                  the month the weather plays to, 1..12 (default: the season setting; | [main.cpp:1603](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1603) |
| `--motion-blur` | 1 | --motion-blur S            motion blur strength (0 off; default: the setting) | [main.cpp:1164](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1164) |
| `--mud` | 1 | --mud M (0..1 spring mud season on unpaved ground, for screenshots) | [main.cpp:1612](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1612) |
| `--music-demo` | 1 | --music-demo FILE.wav  audio A4/A8: the score following a scripted day (exploring, stealth, a fist fight, car and foot chases, a gunfight, wasted, night and storm exploring) | [main.cpp:1276](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1276) |
| `--mute` |  | --mute                     no sound | [main.cpp:1270](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1270) |
| `--needle-at` | 1 | --needle-at N: needle them instead | [main.cpp:1868](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1868) |
| `--neon-demo` |  | A wall of neon signs to show off the neon tech (--neon-demo, dev menu WORLD > | [main.cpp:1156](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1156) |
| `--new-story` |  | --mission ID               start a mission at frame 2 (e.g. out); --new-story: the story from the beginning | [main.cpp:1435](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1435) |
| `--no-anim-lod` |  | --no-anim-lod              work out every person's pose every step, however far away | [main.cpp:1136](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1136) |
| `--no-auto-exposure` |  | --no-auto-exposure         fixed exposure per time of day (no eye adaptation) | [main.cpp:1160](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1160) |
| `--no-bike-docks` |  | --no-bike-docks | [main.cpp:1546](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1546) |
| `--no-boat-traffic` |  | --no-boat-traffic          no boats out on the lake round the player | [main.cpp:1540](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1540) |
| `--no-bounce` |  | --no-bounce                screen-space bounce light off (to compare its grain) | [main.cpp:1144](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1144) |
| `--no-clouds` |  | --no-clouds: the flat sky layer instead of the volumetric cloud pass | [main.cpp:1262](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1262) |
| `--no-clusters` |  | --no-clusters              draw every mesh whole: no per-cluster culling (virtual geometry G1; to compare) | [main.cpp:1150](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1150) |
| `--no-clutter` |  | --no-clutter: no street litter or wind-blown paper | [main.cpp:1140](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1140) |
| `--no-dash-cam` |  | --no-dash-cam              stay on the normal camera when pulled over | [main.cpp:1775](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1775) |
| `--no-encounters` |  | the director picks new events (dev menu, REDLINE_NO_ENCOUNTERS=1, --no-encounters) | [main.cpp:1658](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1658) |
| `--no-gpu-culling` |  | --no-gpu-culling           Direct3D 12: cull clusters on the CPU (G1) instead of the GPU (G2, two-pass Hi-Z) | [main.cpp:1154](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1154) |
| `--no-grade` |  | --no-grade                 the plain filmic curve, no colour grade per time of day/weather (to compare) | [main.cpp:1162](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1162) |
| `--no-grime` |  | --grime S / --no-grime     weathering strength on walls and pavement (1 = normal) | [main.cpp:1172](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1172) |
| `--no-hud` |  |  | [main.cpp:1174](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1174) |
| `--no-instancing` |  | --no-instancing            one draw call per copy of a mesh (to measure what instancing saves) | [main.cpp:1138](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1138) |
| `--no-lens` |  | --no-lens                  no lens dirt, colour fringing or ghosts | [main.cpp:1168](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1168) |
| `--no-life` |  | --no-life                  street people are random strangers, not the city's residents | [main.cpp:1297](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1297) |
| `--no-live-stats` |  | --no-live-stats turn it off. | [main.cpp:1146](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1146) |
| `--no-occlusion` |  | --no-occlusion             don't skip meshes hidden behind buildings (to measure what it saves) | [main.cpp:1148](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1148) |
| `--no-patrols` |  | --no-patrols               no police cars come (only K9, fire and EMS): for K9 screenshots with --wanted; | [main.cpp:1752](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1752) |
| `--no-probe` |  | --no-probe                 reflections show only the sky (no scene probe; to compare) | [main.cpp:1142](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1142) |
| `--no-taa` |  | --no-taa                   FXAA instead of temporal anti-aliasing | [main.cpp:1158](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1158) |
| `--no-volumetrics` |  | --no-volumetrics           no sun shafts or lamp halos (volumetric light) | [main.cpp:1170](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1170) |
| `--noambient` |  | --noambient                people only walk (no benches, groups, buskers, phones, dogs...) | [main.cpp:1514](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1514) |
| `--nobody` |  | --nobody: no body simulation | [main.cpp:1454](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1454) |
| `--noparked` |  | Leaves every kerb empty (--noparked, for shots of the past until period cars exist). | [main.cpp:1293](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1293) |
| `--nopeople` |  | --notraffic / --nopeople   empty streets | [main.cpp:1295](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1295) |
| `--noprops` |  | --noprops                  don't put props around the start | [main.cpp:1090](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1090) |
| `--noradio` |  | --noradio                  no police radio sound (dispatch callouts) | [main.cpp:1781](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1781) |
| `--noservices` |  | --noservices               no police, ambulances or fire engines | [main.cpp:1777](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1777) |
| `--notraffic` |  | --notraffic / --nopeople   empty streets | [main.cpp:1291](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1291) |
| `--novsync` |  | --novsync                  don't wait for the monitor (shows the real FPS) | [main.cpp:1064](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1064) |
| `--nowildlife` |  | --nowildlife               no animals or birds | [main.cpp:1793](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1793) |
| `--occupied-car` | 1 | --occupied-car M           a car of model M at the kerb by the start with people sitting in it | [main.cpp:1106](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1106) |
| `--opengl` |  | --opengl / --d3d12         pick the renderer (default: Direct3D 12 on Windows) | [main.cpp:1043](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1043) |
| `--orbit` | 3 | --orbit A D H              with --fly-at: put the fly camera D m from the player, A degrees round | [main.cpp:1456](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1456) |
| `--outfit` | 1 | --outfit a,b,c             what Teo wears from his pack (tee, jeans, bomber, trainers) | [main.cpp:1675](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1675) |
| `--own-homes` |  | --own-homes: every home already bought (screenshots) | [main.cpp:1444](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1444) |
| `--panel` | 1 | --panel KEYS: the time car's dash panel, up close | [main.cpp:1901](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1901) |
| `--paper` |  | --paper: the newspaper held up | [main.cpp:1895](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1895) |
| `--pathing` |  |  | [main.cpp:1284](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1284) |
| `--pathing-demo` |  | --pathing-demo FILE.wav    audio A6: round a corner, through a shop door, a helicopter overhead | [main.cpp:1275](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1275) |
| `--pathing-demo-phones` |  | --pathing-demo-phones FILE.wav  the same on headphones (the measured KEMAR head) | [main.cpp:1275](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1275) |
| `--pause-at` | 1 | --pause-at N               freeze the simulation at frame N (keeps drawing; for screenshots) | [main.cpp:1088](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1088) |
| `--pbr-range` |  | --pbr-range                PBR range check debug view (implausible base colours painted red/yellow/blue/magenta) | [main.cpp:1152](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1152) |
| `--ped-cam` | 4 | --shove-at N S             shove the person --ped-cam frames, sideways at S m/s worth (active ragdoll) | [main.cpp:1694](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1694) |
| `--phone` | 1 | --phone FRAME              Teo takes his phone out at FRAME | [main.cpp:1459](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1459) |
| `--phone-911` | 2 | --phone-911 KIND FRAME     Teo calls 911 at FRAME: 1 police, 2 ambulance, 3 fire | [main.cpp:1490](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1490) |
| `--phone-answer` |  | --phone-ring FRAME         Ma calls at FRAME (--phone-answer: he picks up a second later) | [main.cpp:1488](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1488) |
| `--phone-app` | 1 | --phone-app NAME           ... and opens home\|contacts\|911\|yapp\|thread\|settings\|camera\|selfie\|gallery\|photo\|doordosh\|amazoom\|lyfted | [main.cpp:1461](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1461) |
| `--phone-filter` | 1 | --phone-filter N           the camera filter (phone::photoFilters order) | [main.cpp:1484](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1484) |
| `--phone-pose` | 1 | --phone-pose N             the selfie pose (phone::SelfiePose: 0 smile, 1 peace, 2 thumbs up, 3 point, 4 tough, 5 wave) | [main.cpp:1482](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1482) |
| `--phone-ring` | 1 | --phone-ring FRAME         Ma calls at FRAME (--phone-answer: he picks up a second later) | [main.cpp:1486](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1486) |
| `--phone-shoot` | 1 | --phone-shoot FRAME        the phone's camera takes a photo at FRAME (with --phone-app camera or selfie) | [main.cpp:1477](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1477) |
| `--phone-then` | 2 | --phone-then APP FRAME     switch the phone to APP (gallery, photo, camera...) at FRAME, e.g. after --phone-shoot | [main.cpp:1479](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1479) |
| `--pistol` |  | --pistol                   start with the pistol in hand (same as --weapon 3) | [main.cpp:1308](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1308) |
| `--place` | 1 | --place N: start at a place's front door | [main.cpp:1429](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1429) |
| `--player-at` | 3 | --swim                     with --player-at out on the lake: start in the water, swimming | [main.cpp:1807](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1807) |
| `--player-cam` | 4 | --player-cam N D A H [L]   from frame N, frame Teo: camera D m away, A degrees round from his front, H m up, | [main.cpp:1682](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1682) |
| `--poi` | 2 | --poi K D                  start on foot D m in front of wild-country place K, facing it (0 Ironback Outdoor | [main.cpp:1795](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1795) |
| `--police-lights` | 1 | --police-lights S          brightness of the light bars' wash on the street (1 = normal, 0..3) | [main.cpp:1178](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1178) |
| `--pool-aim` | 1 | --pool-aim A: turn Teo's aim by A radians first | [main.cpp:1427](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1427) |
| `--pool-demo` | 1 | Screenshots and checks (--pool-demo): a game with the nearest table's regular, Teo to break. | [main.cpp:1389](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1389) |
| `--pool-shoot` | 1 | --pool-shoot F: Teo lets the break go at frame F (full power) | [main.cpp:1425](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1425) |
| `--pose` |  | --pose                     animals spawned by these flags stand still for the camera | [main.cpp:1839](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1839) |
| `--press-e-at` | 1 | --press-e-at N             press E at frame N (hold it with --hold-e-from N) | [main.cpp:1830](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1830) |
| `--puddles` | 1 | --puddles P (0..1 standing water, frozen if cold) | [main.cpp:1610](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1610) |
| `--pump-fire` | 1 | Dev menu / --pump-fire: knock over the nearest pump with its valve failed and light it. Station or -1. | [main.cpp:1245](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1245) |
| `--punch-at` |  |  | [main.cpp:1319](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1319) |
| `--radio-demo` | 1 | --radio-demo FILE.wav      write a sample dispatcher callout through the radio to a WAV file, then quit | [main.cpp:1787](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1787) |
| `--ragdoll-at` | 1 | --ragdoll-at N             on foot: go limp at frame N | [main.cpp:1073](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1073) |
| `--rain` | 1 | --rain R                   falling rain, 0..1 (wets the streets; ripples in the puddles), whatever the weather | [main.cpp:1201](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1201) |
| `--ray-tracing` |  | --ray-tracing              ray-traced ambient occlusion (Direct3D 12 + DXR 1.1 card) | [main.cpp:1176](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1176) |
| `--rebuild` | 2 | Dev / --rebuild / tests: wreck the nearest breakable building (within | [main.cpp:1628](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1628) |
| `--rebuild-gas` | 2 | --rebuild-gas FRAME STAGE: the same for the nearest gas station | [main.cpp:1628](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1628) |
| `--reflection-strength` | 1 | --reflection-strength S    how strongly glass/water/paint mirror (1 = true to life, 0..2) | [main.cpp:1180](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1180) |
| `--reflex` | 1 | --reflex 0\|1\|2; -1 = the setting | [main.cpp:1192](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1192) |
| `--render-scale` | 1 | --render-scale S           draw the world at S x the window's pixels (0.5..1), then upscale | [main.cpp:1186](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1186) |
| `--repo-board` | 1 | --repo-board N             opens Hook & Crook Recovery's clipboard of repo orders at frame N (gigs/Repo.h) | [main.cpp:1471](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1471) |
| `--repo-take` | 1 | --repo-take N              takes the picked repo order at frame N | [main.cpp:1473](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1473) |
| `--require-d3d12` |  | --require-d3d12            quit with an error if Direct3D 12 can't start (instead of falling back to OpenGL) | [main.cpp:1047](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1047) |
| `--road-snow` | 1 | --road-snow MM             then leave MM (water) of packed snow on the roads, unplowed (Snow Command's | [main.cpp:1616](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1616) |
| `--roadblock` | 2 | --roadblock F N            at frame F, two police cars stand across the road N junctions ahead (drive first: --drive) | [main.cpp:1756](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1756) |
| `--roadblock-cam` | 4 | --army-roadblock F N       at frame F a Guard roadblock stands N junctions ahead (--roadblock-cam films it) | [main.cpp:1769](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1769) |
| `--roadblock-spikes` |  | --roadblock-spikes         with --roadblock: a spike strip already out in front of it | [main.cpp:1767](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1767) |
| `--runtime-body` |  | --runtime-body             Teo without his Blender-built character pack (the body made at startup) | [main.cpp:1092](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1092) |
| `--scene` | 2 | --scene K N                at frame N, set up a street-life scene near the player and point | [main.cpp:1518](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1518) |
| `--scissor-doors` |  | --scissor-doors            every car's doors swing up and forward (supercar doors, for a look) | [main.cpp:1104](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1104) |
| `--screenshot-at` | 2 | --screenshot-at N FILE     save frame N (HUD included) as a .bmp (repeat for more frames) | [main.cpp:1050](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1050) |
| `--sea` | 1 | --sea WIND [FROM]          force the wind over the water (m/s; FROM = compass bearing it blows | [main.cpp:1532](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1532) |
| `--seed` | 1 | --seed N                   world seed | [main.cpp:1039](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1039) |
| `--semi` | 1 | --semi K: the trailer behind a tractor driven with --drive (0 dry van, 1 tanker, 2 flatbed) | [main.cpp:1108](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1108) |
| `--sense` |  | --sense                    hold the hunter's eye (C) | [main.cpp:1828](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1828) |
| `--service-cam` | 5 | --service-cam F W D A H    from frame F, frame the first emergency responder of kind W | [main.cpp:1746](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1746) |
| `--settings-file` | 1 | --settings-file PATH       read and write settings here instead of the usual place | [main.cpp:1871](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1871) |
| `--settings-tab` | 1 | --settings-tab N           with --menu settings: which tab (0 display .. 6 accessibility) | [main.cpp:1847](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1847) |
| `--settle` | 1 | --settle S                 test runs: S seconds go by on the street before the fourth frame, with nothing drawn (much | [main.cpp:1213](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1213) |
| `--shoot-ped-at` | 2 | --shoot-ped-at N SEV       shoot the person --ped-cam frames in the chest (SEV 0..1; over 0.55 the legs give out) | [main.cpp:1508](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1508) |
| `--shove-at` | 2 | --shove-at N S             shove the person --ped-cam frames, sideways at S m/s worth (active ragdoll) | [main.cpp:1505](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1505) |
| `--shove-player-at` | 2 | --shove-player-at N S      shove the player sideways at S m/s worth (stagger, or down) | [main.cpp:1511](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1511) |
| `--show-local-exposure` |  | --show-local-exposure: heat map of what local exposure lifts (blue) and pulls down (red) | [main.cpp:1184](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1184) |
| `--showroom` |  | --showroom                 line every car model up along the street by the start | [main.cpp:1266](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1266) |
| `--shuffle-demo` | 1 | --shuffle-demo F: at frame F, a game of shuffleboard (Teo to shoot) | [main.cpp:1417](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1417) |
| `--shuffle-power` | 1 | --shuffle-shoot F: Teo's swing held for frames [F-N, F) (N from --shuffle-power) | [main.cpp:1421](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1421) |
| `--shuffle-shoot` | 1 | --shuffle-shoot F: Teo's swing held for frames [F-N, F) (N from --shuffle-power) | [main.cpp:1419](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1419) |
| `--sirens` |  | --sirens                   sound the outdoor warning sirens from the start (the monthly test) | [main.cpp:1597](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1597) |
| `--skate-demo` | 2 | --skate-demo F L: at frame F, a scripted line at the Grindhouse (SkateSession::demo) | [main.cpp:1403](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1403) |
| `--skip-menu` |  | --skip-menu                straight into the game (test runs with --frames, --pause-at, --camera... skip it anyway) | [main.cpp:1843](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1843) |
| `--skyscraper` | 2 | Dev / tests / --skyscraper: bring the tower nearest `at` down. how: | [main.cpp:1335](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1335) |
| `--skyscraper-storey` | 1 | --skyscraper-storey K: the storey whose columns go (default: see bringDownNearest) | [main.cpp:1338](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1338) |
| `--snake` | 2 | --snake K D                frame 1: a snake of kind K (0 rattler .. 5 cobra) D m ahead | [main.cpp:1814](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1814) |
| `--snow` | 1 | --snow D                   start with D metres of snow on the ground wherever it is cold enough, | [main.cpp:1614](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1614) |
| `--sound-gaps-demo` | 1 | --sound-gaps-demo FILE.wav  audio A3: wet road, spray, flat tyre, roller shutter, vault job, tills, new animals | [main.cpp:1276](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1276) |
| `--span-collapse` | 2 | Dev menu / --span-collapse: bring down the nearest bridge deck (bridge) or El bent within `reach` m. What, or empty. | [main.cpp:1340](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1340) |
| `--speed-trap` | 2 | --speed-trap F N           at frame F, a patrol car sits with its radar on N junctions ahead | [main.cpp:1764](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1764) |
| `--start-date` | 1 | --start-date D: the game begins on that day, in that year's city | [main.cpp:1891](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1891) |
| `--stations-demo` | 1 | --stations-demo FILE.wav   write a minute of the car radio (across the dial, then out past a shop radio), then quit | [main.cpp:1789](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1789) |
| `--steer` | 1 | A/D wheel, F steps off onto a dock or the shore); --throttle/--steer drive it. | [main.cpp:1114](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1114) |
| `--store-pick-at` | 2 | --store-pick-at N K        at the counter: pick menu line K (1-8) at frame N | [main.cpp:1834](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1834) |
| `--storm-here` |  | --storm-here               a mature thunderstorm over the player at the start (--supercell-here: a supercell) | [main.cpp:1530](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1530) |
| `--story-set` | 2 | --story-set KEY VALUE (screenshots, tests) | [main.cpp:1437](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1437) |
| `--strike` | 2 | --strike X Z [KA]          a lightning flash comes down at world X Z (peak current KA, default rolled): it finds the | [main.cpp:1591](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1591) |
| `--substation` | 2 | --substation N D           start on foot D m in front of substation N's gate (0-10), facing it | [main.cpp:1798](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1798) |
| `--subtitles` |  | --subtitles                start with subtitles on (the radio's words, the call log and what the police know; U toggles) | [main.cpp:1783](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1783) |
| `--supercell-here` |  | --storm-here               a mature thunderstorm over the player at the start (--supercell-here: a supercell) | [main.cpp:1561](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1561) |
| `--swim` |  | --swim                     with --player-at out on the lake: start in the water, swimming | [main.cpp:1536](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1536) |
| `--tattoo` | 2 | --tattoo D S               ink on Teo (repeatable): design D (0-8, body::tattooDesigns), spot S (0-9, body::BodySpot) | [main.cpp:1679](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1679) |
| `--textures` | 1 | --textures N               texture size in pixels (512, 1024, 2048; 0 = flat colours only) | [main.cpp:1094](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1094) |
| `--throttle` | 1 | A/D wheel, F steps off onto a dock or the shore); --throttle/--steer drive it. | [main.cpp:1112](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1112) |
| `--time` | 1 | --time N                   time of day: 0 noon, 1 golden hour, 2 dusk, 3 night | [main.cpp:1053](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1053) |
| `--tornado` | 3 | --tornado X Z EF [SECS]    a tornado (EF 0-5) touches down at world X Z under a supercell, warned for, lasting SECS | [main.cpp:1576](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1576) |
| `--tow-demo` | 1 | --tow-demo N               parks a rollback with a car on its deck 9 m ahead of Teo at frame N | [main.cpp:1475](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1475) |
| `--tower-fire` | 2 | --tower-fire FRAME STOREY: the nearest framed building catches on that storey (+ --hero-skip S) | [main.cpp:1247](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1247) |
| `--tracks-demo` | 2 | --tracks-demo X Z          lay a sample of tracks in the snow round (X, Z): boots, deer, tyres, a body, birds | [main.cpp:1624](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1624) |
| `--traffic-stop` | 1 | --traffic-stop F           at frame F a patrol car pulls in behind the player's car and lights it up (drive first: --drive) | [main.cpp:1754](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1754) |
| `--tyres-at` | 3 | --tyres-at F MASK STATE: at frame F, the player's car's wheels in MASK (1 FL, 2 FR, 4 RL, 8 RR) | [main.cpp:1118](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1118) |
| `--vehicle-command` | 2 | --vehicle-command F NAME   work a car switch at frame F (signal_left, hazards, lights, high_beams, windows...; repeat) | [main.cpp:1500](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1500) |
| `--vehicle-menu` | 3 | --vehicle-menu F PAGE TILE the vehicle menu open from frame F on a page (0 radio, 1 vehicle, 2 drive), tile picked | [main.cpp:1496](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1496) |
| `--vendor` | 1 | --vendor N: stand at a body vendor's counter (frame 3) | [main.cpp:1448](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1448) |
| `--vendor-pick` | 1 | --vendor-pick N: highlight row N of its menu | [main.cpp:1450](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1450) |
| `--view` | 3 | --view yaw pitch distance  on-foot camera angle (degrees) and distance | [main.cpp:1068](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1068) |
| `--walk` | 1 | --walk S                   on foot: keep moving forward (S: 1 walk, 2 jog, 3 sprint) | [main.cpp:1071](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1071) |
| `--wanted` | 1 | --wanted N                 at frame 2, somebody calls the police on you (N stars, 1-5) | [main.cpp:1705](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1705) |
| `--warmup` | 1 | --warmup N                 test runs: simulate the first N frames without drawing them | [main.cpp:1215](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1215) |
| `--waypoint` | 2 | --waypoint X Z             start with a waypoint here (world metres) | [main.cpp:1385](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1385) |
| `--weapon` | 1 | --weapon N                 start holding weapon N (0 fists, 1 knife, 2 bat, 3 pistol, 4 SMG, 5 rifle, 6 shotgun, | [main.cpp:1289](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1289) |
| `--weather` | 1 | --weather NAME             start in this weather: fair, overcast, showery, rainy, thunderstorms, | [main.cpp:1528](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1528) |
| `--weather-freeze` |  | --weather-speed S          the weather clock runs S x game time (default 8); --weather-freeze holds it still | [main.cpp:1565](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1565) |
| `--weather-skip` | 1 | --weather-skip S           run the weather S seconds forward before the first frame | [main.cpp:1567](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1567) |
| `--weather-speed` | 1 | --weather-speed S          the weather clock runs S x game time (default 8); --weather-freeze holds it still | [main.cpp:1563](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1563) |
| `--wet` |  | --wet                      start with rain-wet streets | [main.cpp:1056](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1056) |
| `--wheel-at` | 1 | --wheel-at N               open the weapon wheel from frame N (for screenshots) | [main.cpp:1503](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1503) |
| `--wind` | 2 | if set: this wind everywhere instead (--wind) // hair is simulated this close; further, it just follows the head | [main.cpp:1060](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1060) |
| `--world-audio-demo` | 1 | --world-audio-demo FILE.wav write every ambience bed, footsteps on each surface, the El and the animals, then quit | [main.cpp:1855](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1855) |
| `--world-detail` | 1 | --world-detail M           full building detail (modelled windows) within M metres (default: the setting; 450 = before) | [main.cpp:1132](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1132) |
| `--write-encounter-script` | 1 | this table (RedlineSandbox --write-encounter-script FILE). | [main.cpp:1660](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1660) |
| `--write-handling` | 1 | --write-handling FILE: every car's built-in handling as a handling file, then quit | [main.cpp:1860](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1860) |
| `--write-population` | 1 | The whole table as a population file (`RedlineSandbox --write-population FILE`). | [main.cpp:1862](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1862) |
| `--year` | 1 | --year Y: the crime game's Shy Town as it stood that year (0 = today; ShyTown.h) | [main.cpp:1889](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L1889) |

## Environment variables

The code reads **44** `REDLINE_*` environment variables (set them before starting the game, e.g. `set REDLINE_HITCH_MS=30` in Command Prompt). Most turn on a debug log.

| Variable | Comment where it is read | Code |
| --- | --- | --- |
| `REDLINE_ANIMAL_PACKS` |  | [AnimalPack.cpp:115](https://github.com/fggngnd-dot/Redline/blob/main/game/src/wildlife/AnimalPack.cpp#L115) |
| `REDLINE_ASSETS` |  | [Textures.cpp:60](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/Textures.cpp#L60) |
| `REDLINE_BIKE_DEBUG` |  | [BikeSim.cpp:470](https://github.com/fggngnd-dot/Redline/blob/main/game/src/bikes/BikeSim.cpp#L470) |
| `REDLINE_BREATH_LOG` |  | [main.cpp:8991](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L8991) |
| `REDLINE_CACHE_DIR` |  | [DiskCache.cpp:145](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/DiskCache.cpp#L145) |
| `REDLINE_CASCADE_LOG` |  | [Graphics.cpp:838](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/Graphics.cpp#L838) |
| `REDLINE_CLUTTER_LOG` |  | [main.cpp:9493](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L9493) |
| `REDLINE_CRASH_DEBUG` |  | [CrashSystem.cpp:166](https://github.com/fggngnd-dot/Redline/blob/main/game/src/vehicles/softbody/CrashSystem.cpp#L166) |
| `REDLINE_CRATER_LOG` |  | [DestructionSystem.cpp:276](https://github.com/fggngnd-dot/Redline/blob/main/game/src/destruction/DestructionSystem.cpp#L276) |
| `REDLINE_D3D12_WARP` | Prefer the fastest graphics card (on laptops: the NVIDIA/AMD one, not the one built into the CPU). | [D3D12Renderer.cpp:1252](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L1252) |
| `REDLINE_DESTRUCTION_LOG` | REDLINE_DESTRUCTION_LOG=1: once a second, what each woken building is doing. | [DestructionSystem.cpp:1224](https://github.com/fggngnd-dot/Redline/blob/main/game/src/destruction/DestructionSystem.cpp#L1224) |
| `REDLINE_DLSS_EMULATE` |  | [Streamline.cpp:50](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/Streamline.cpp#L50) |
| `REDLINE_DLSS_JITTER_SIGN` | "1,-1" (default), for checking on a real card | [D3D12Renderer.cpp:3894](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L3894) |
| `REDLINE_DLSS_MIP_BIAS` |  | [D3D12Renderer.cpp:3215](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L3215) |
| `REDLINE_DUMP_SKIN` |  | [HumanDetail.cpp:628](https://github.com/fggngnd-dot/Redline/blob/main/game/src/HumanDetail.cpp#L628) |
| `REDLINE_EXPOSURE_LOG` | tuning: print the measurement | [GLRenderer.cpp:1399](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/gl/GLRenderer.cpp#L1399) |
| `REDLINE_FACADE_LOG` |  | [Facades.cpp:505](https://github.com/fggngnd-dot/Redline/blob/main/game/src/destruction/Facades.cpp#L505) |
| `REDLINE_FRAME_LOG` | Test runs: note how the car is doing once a second. | [main.cpp:10533](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L10533) |
| `REDLINE_FUR` | "off": plain coats (to compare) | [AnimalMeshes.cpp:402](https://github.com/fggngnd-dot/Redline/blob/main/game/src/wildlife/AnimalMeshes.cpp#L402) |
| `REDLINE_HITCH_MS` | Frames slower than this are logged with their CPU breakdown and any first-use work (REDLINE_HITCH_MS overrides; 50 ms = a frame at 20 FPS, which anyone notices at 60). | [main.cpp:5336](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L5336) |
| `REDLINE_HIT_LOG` |  | [Pedestrians.cpp:1773](https://github.com/fggngnd-dot/Redline/blob/main/game/src/Pedestrians.cpp#L1773) |
| `REDLINE_MARKS_LOG` |  | [BlastMarks.cpp:154](https://github.com/fggngnd-dot/Redline/blob/main/game/src/destruction/BlastMarks.cpp#L154) |
| `REDLINE_NO_CACHE` |  | [DiskCache.cpp:136](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/DiskCache.cpp#L136) |
| `REDLINE_NO_COPY_QUEUE` |  | [D3D12Renderer.cpp:1063](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L1063) |
| `REDLINE_NO_CRASH_DIALOG` |  | [main.cpp:10607](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L10607) |
| `REDLINE_NO_DIRECTSTORAGE` |  | [DirectStorage.cpp:83](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/DirectStorage.cpp#L83) |
| `REDLINE_NO_DLSS` |  | [Streamline.cpp:269](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/Streamline.cpp#L269) |
| `REDLINE_NO_DRED` |  | [D3D12Renderer.cpp:1242](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L1242) |
| `REDLINE_NO_ENCOUNTERS` | Random street events (encounters/Encounters.h). | [main.cpp:2583](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L2583) |
| `REDLINE_NO_LIFE` |  | [Simulation.cpp:393](https://github.com/fggngnd-dot/Redline/blob/main/game/src/Simulation.cpp#L393) |
| `REDLINE_NO_PARALLEL` |  | [Parallel.cpp:24](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/Parallel.cpp#L24) |
| `REDLINE_OCCLUSION_DUMP` |  | [Graphics.cpp:414](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/Graphics.cpp#L414) |
| `REDLINE_PHOTO_DIR` |  | [PhoneView.cpp:695](https://github.com/fggngnd-dot/Redline/blob/main/game/src/phone/PhoneView.cpp#L695) |
| `REDLINE_PROBE_DUMP` | Debugging (env REDLINE_PROBE_DUMP=1, on screenshot frames): draw every face and save them next to the screenshot. | [GLRenderer.cpp:894](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/gl/GLRenderer.cpp#L894) |
| `REDLINE_PROBE_LOG` |  | [Graphics.cpp:368](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/Graphics.cpp#L368) |
| `REDLINE_REQUIRE_DXC` |  | [D3D12Renderer.cpp:1683](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L1683) |
| `REDLINE_ROUTER_DEBUG` |  | [LandRouter.cpp:332](https://github.com/fggngnd-dot/Redline/blob/main/game/src/roads/LandRouter.cpp#L332) |
| `REDLINE_SAVE_DIR` |  | [main.cpp:10591](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L10591) |
| `REDLINE_SHADER_COMPILER` | "fxc" = stay on Shader Model 5.0 | [D3D12Renderer.cpp:1687](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/d3d12/D3D12Renderer.cpp#L1687) |
| `REDLINE_SHOW_AO` | debugging: draw only the occlusion | [GLRenderer.cpp:1245](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/gl/GLRenderer.cpp#L1245) |
| `REDLINE_TORNADO_LOG` |  | [StormDamageView.cpp:385](https://github.com/fggngnd-dot/Redline/blob/main/game/src/weather/StormDamageView.cpp#L385) |
| `REDLINE_TREE_LOG` |  | [main.cpp:9397](https://github.com/fggngnd-dot/Redline/blob/main/game/src/main.cpp#L9397) |
| `REDLINE_TRI_REPORT` |  | [GLRenderer.cpp:868](https://github.com/fggngnd-dot/Redline/blob/main/engine/src/gl/GLRenderer.cpp#L868) |
| `REDLINE_WATER_DEBUG` |  | [Simulation.cpp:957](https://github.com/fggngnd-dot/Redline/blob/main/game/src/Simulation.cpp#L957) |
