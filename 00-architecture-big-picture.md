# OpenTTD — Architecture and Big Picture

**Repository:** `https://github.com/openttd/openttd`  
**Snapshot investigated:** `dd75c6bc3c3c935b4dbd565766572b84087e0399` (master, 2026-12-26, “Update: Translations from eints”)  
**Project version in `CMakeLists.txt`:** 17.0  
**License:** GPL v2, with a few third-party components under compatible licenses (see `COPYING.md`, `README.md`).

> **Coverage note.** This is a survey of the whole codebase, not a line-by-line reading of all 1,900+ files. I read all top-level docs/build files, the main loop and command code, and representative parts of every major subsystem: map/tiles, timers, economy/cargo, towns/industries/stations, vehicles/orders, YAPF/PBS, link graph/MCF, NewGRF, Squirrel scripting, saveload, networking/crypto, rendering/blitters/UI, fonts, audio, tests, and CI. The subsystem sections below point at the files worth reading next. The codebase snapshot is about **1,304 first-party C++ source/header files and roughly 388k lines** (excluding `src/3rdparty`, tests, translation text and generated data tables), plus ~89k lines of bundled third-party code and 67 language files (4,818 `STR_*` entries in `english.txt`).

---

## 1. What OpenTTD is, technically

OpenTTD is a large, data-driven, deterministic, real-time transport simulation game written in **C++20**. It spans:

- a tile-based isometric 2D/2.5D world, 64×64 up to 4096×4096 tiles, four climates, with height levels and slopes;
- deterministic simulation running at fixed **game ticks** (~27 ms, 74 ticks per day);
- a multiplayer architecture that ships a savegame once, then broadcasts only player/AI/GameScript **commands** with a scheduled network frame;
- an extensible content system: **NewGRF** binary add-ons plus a sandboxed **Squirrel** AI/GameScript runtime;
- a long-lived savegame format with backwards compatibility back to Transport Tycoon Deluxe and old OpenTTD versions;
- platform video/audio/music drivers, pure-software blitters (8bpp/32bpp, SSE variants), widget-based GUI, and translated text rendered via sprite fonts or FreeType/HarfBuzz/ICU.

The core design pattern is “**small generic engine + large tables + hooks per tile/feature**”: many behaviours are selected through `TileTypeProcs`, feature spec tables, callback masks, command tables, and settings descriptors rather than through deep class hierarchies.

---

## 2. Repository map

| Path | Role |
|---|---|
| `src/` | All first-party C++ code. |
| `src/openttd.cpp` | `openttd_main`, `GameLoop`, `StateGameLoop`, `SwitchToMode`. Start here. |
| `src/command*` | The command pipeline: test/execute, network scheduling, command traits, auth, callbacks. |
| `src/tile_map.h`, `map.cpp`, `map_func.h`, `landscape.cpp`, `*_map.h`, `*_cmd.cpp` | World storage, per-tile-type accessors, tile procs, landscape tick. |
| `src/timer/` | Tick, Calendar and Economy clocks; interval/timeout timers and priorities. |
| `src/core/` | RNG, pools, overflow-safe integers, strong typedefs, bitsets, containers, string utilities, KD-tree. |
| `src/pathfinder/yapf/` | YAPF A* pathfinding for trains, road vehicles, ships, depot/safe-tile searches; PBS reservation. |
| `src/linkgraph/` | CargoDist link graphs, demands, multi-commodity flow (MCF), background jobs. |
| `src/economy.cpp`, `station_cmd.cpp`, `town_cmd.cpp`, `industry_cmd.cpp`, `cargopacket.*` | Game economy and world simulation. |
| `src/vehicle*`, `train*`, `roadveh*`, `ship*`, `aircraft*`, `ground_vehicle*`, `order*` | Vehicle chains, physics, order lists, shared orders, timetables. |
| `src/newgrf*`, `src/newgrf/` | NewGRF loader, Action handlers, sprite groups, callbacks, feature specs. |
| `src/script/`, `src/ai/`, `src/game/` | Squirrel VM wrapper, AI and GameScript runtimes, Script API. |
| `src/saveload/` | Chunked savegame format, version conversion (`afterload.cpp`), old TTD/TTDP loaders. |
| `src/network/` | TCP/UDP, game protocol, admin port, coordinator, content service, STUN/TURN, X25519 PAKE/encryption. |
| `src/blitter/`, `src/video/`, `src/os/`, `src/sound/`, `src/music/`, `src/fontcache/`, `src/spriteloader/` | Rendering/audio/platform backends. |
| `src/window.cpp`, `widget.cpp`, `viewport.cpp`, `*_gui.cpp`, `src/widgets/` | Window and widget tree, viewports, all windows. |
| `src/lang/`, `src/strgen/`, `docs/eints.md` | Master English strings, translations, language compiler, translation workflow. |
| `src/table/` | Static lookup/data tables and generated-friendly settings INIs. |
| `src/tests/`, `regression/` | Catch2 unit tests and scripted regression GameScript scenarios. |
| `cmake/`, `CMakeLists.txt`, `.github/workflows/` | Build, code generation, packaging, CI. |
| `docs/` | Essential subsystem docs (desync, multiplayer, savegame format, admin network, fonts, etc.). |
| `bin/`, `media/` | Base scripts/NoAI/GameScript content and base graphics/media. |

Source code size by major area (first-party C/C++ only):

| Area | Files | Lines |
|---|---:|---:|
| `src/` root (game core, GUI windows, vehicle/tile commands) | 563 | 227,607 |
| `script/` (+ `ai/`, `game/` separately) | 174 | 32,114 |
| `network/` | 75 | 23,571 |
| `saveload/` | 79 | 21,088 |
| `newgrf/` (+ root `newgrf*`) | 44 | 9,944 |
| `video/` + `blitter/` + `spriteloader/` + `fontcache/` | 68 | 14,444 |
| `core/` | 34 | 6,851 |
| `pathfinder/` | 27 | 5,560 |
| `linkgraph/` | 20 | 4,091 |
| `sound/` + `music/` | 33 | 5,170 |
| `timer/` | 14 | 1,571 |
| `tests/` | 22 | 3,181 |

---

## 3. Process startup and the main loop

Entry: `openttd_main()` in `src/openttd.cpp`.

```text
openttd_main
  parse command line (-D dedicated, -g load, -n join, -G seed, -q inspect, etc.)
  DeterminePaths(config/data dirs); LoadFromConfig(); InitializeLanguagePacks()
  FontCache, window system, palettes, blitters, video/sound/music drivers
  NetworkStartUp(); GenerateWorld(GWM_EMPTY, 64, 64); LoadIntroGame(false)
  RequestNewGRFScan(scanner); VideoDriver::GetInstance()->MainLoop()
```

The video driver owns the event loop and calls `GameLoop()` once per frame/tick. On dedicated servers, the video driver is a null/dedicated driver.

`GameLoop()` (`openttd.cpp:1322`) each iteration:

1. returns early in bootstrap mode (network background only);
2. runs a pending NewGRF scan (blocking, deliberately kept on the game thread);
3. finishes async saves (`ProcessAsyncSaveFinish`);
4. advances real-time timers;
5. performs a mode switch if requested (`SwitchToMode`);
6. ages sprite cache (`IncreaseSpriteLRU`), services network background connections (content, coordinator, HTTP, UDP, queries);
7. if networking: `NetworkGameLoop()`; otherwise `StateGameLoop()`;
8. advances palette animation; drives `SoundDriver::MainLoop`, music loop, social-integration callbacks.

Mode control is centralised in `SwitchToMode()` (`Menu`, `NewGame`, `LoadGame`, `Editor`, `LoadScenario`, `StartHeightmap`, `JoinGame`, `SaveGame`, etc.). Game modes are `Bootstrap`, `Menu`, `Normal`, `Editor`.

`StateGameLoop()` (`openttd.cpp:1197`) is the actual simulation tick (only when not paused/no modal progress):

```text
LinkGraph pause control (server/single-player)
if paused: update landscaping limits, run GameScript loop, return
if Editor:
    RunTileLoop(); CallVehicleTicks(); CallLandscapeTick(); window tick; news
else (Normal):
    maybe dump desync savegame every 32 days when desync logging on
    CheckCaches()
    run as OWNER_NONE for multiplayer consistency
    AnimateAnimatedTiles()
    if calendar day elapsed: RunVehicleCalendarDayProc()
    TimerGameEconomy::Elapsed(); TimerGameTick::Elapsed(1)
    RunTileLoop(); CallVehicleTicks(); CallLandscapeTick()
    AI::GameLoop(); Game::GameLoop()          (server/single-player only)
    UpdateLandscapingLimits(); window game-tick; NewsLoop()
```

Everything state-changing in the normal game is expected to go through the **command system** (see §6). `StateGameLoop` asserts `IsLocalCompany()` at the end.

---

## 4. Time model

Three time systems live in `src/timer/`:

- **`TimerGameTick`** — monotonic tick counter, `Ticks::DAY_TICKS = 74`; constant `MILLISECONDS_PER_TICK = 27` (~37 ticks/s target). Periodic work uses constants such as `STATION_RATING_TICKS=185`, `STATION_ACCEPTANCE_TICKS=250`, `INDUSTRY_PRODUCE_TICKS=256`, `TOWN_GROWTH_TICKS=70`, `CARGO_AGING_TICKS=185`, `STATION_LINKGRAPH_TICKS=504`.
- **`TimerGameCalendar`** — real calendar date/year/leap years. Used for technology introduction/obsolescence, engine/vehicle age in years, seasonal NewGRF variables, snow line, inflation, etc.
- **`TimerGameEconomy`** — game-pace time. Used for production/consumption, town growth, company finance, vehicle operating age/reliability/renewal, running/maintenance costs, cargo payment time, station ratings. Normally kept in sync with the calendar; in “wallclock” mode economy has 12×30-day months (360-day year).

Both calendar and economy advance at one game day per 74 ticks by default. `IntervalTimer<TimerGameCalendar|TimerGameEconomy>` callbacks run on day/week/month/quarter/year boundaries with **priorities**. The header comment is a determinism contract: timers with the same trigger/priority cannot coexist, and a `Priority::None` callback must not call `Random()`, because ordering among those would not be deterministic.

---

## 5. World representation

### 5.1 Coordinates, tiles, projection

- `TileIndex` is a 32-bit strong typedef (`tile_type.h`); index = `y << Map::LogX() | x`, so `TileX = tile & MaxX`, `TileY = tile >> LogX`. Map dimensions are powers of two, 64..4096 (`MIN_MAP_SIZE_BITS=6`, `MAX_MAP_SIZE_BITS=12`).
- `TILE_SIZE = 16` world units per tile; `TILE_PIXELS = 32` base pixel spacing; `TILE_HEIGHT = 8` pixels per height level; max tile height 255.
- World→screen projection (`landscape.h`):
  `screen.x = (y - x) * 2 * ZOOM_BASE`, `screen.y = (y + x - z) * ZOOM_BASE`, where `ZOOM_BASE = 1 << ZOOM_BASE_SHIFT` and `ZoomLevel` ranges from 4× in to 8× out.
- There are several tile iterators: orthogonal/diagonal rectangles, bitmaps, spiral (`SpiralTileSequence`), airport layouts, etc.

### 5.2 Tile storage

A tile is 12 bytes, split for cache friendliness (`map_func.h`):

- **TileBase (8 bytes):** `type`, `height`, `m2` (u16), `m1`, `m3`, `m4`, `m5`.
- **TileExtended (4 bytes):** `m6`, `m7`, `m8` (u16).

`type` bits: upper 4 = `TileType` (`Clear`, `Railway`, `Road`, `House`, `Trees`, `Station`, `Water`, `Void`, `Industry`, `TunnelBridge`, `Object`), bits 3..2 = bridge presence/axis, bits 1..0 = tropic zone. `m1..m8` are overloaded per tile type; `docs/landscape.html` is the authoritative field-by-field description. Void tiles exist on the south and (with freeform edges) north/west borders. Accessors are inline functions in `*_map.h`; most code should use those, not raw bit operations.

### 5.3 Slopes, foundations, height

`Slope` (`slope_type.h`) packs the four corner bits (`W,S,E,N`), a steep flag, and optional half-tile flags. `Foundation` describes how a slope is levelled/supported for a building or track. `GetSlopePixelZ(x, y)` interpolates height within a tile for rendering/vehicle Z; the tile’s north-corner height lives in the map array.

### 5.4 Per-tile-type dispatch

Every tile type supplies a `TileTypeProcs` table (`tile_cmd.h`): draw, tile-loop, clear, terraform, slopes/foundations, cargo accept/produce, owner change, click, description, vehicle-enter, etc. The global `_tile_type_procs[TileType]` array in `landscape.cpp` dispatches all of these. Adding a tile type is invasive; adding behaviour to an existing type is usually done in its `*_cmd.cpp`.

`RunTileLoop()` (`landscape.cpp:805`) updates every tile once per `TILE_UPDATE_FREQUENCY = 256` ticks (about 3.5 game days) without scanning the whole map each tick. It walks a **Galois LFSR** of width `LogX+LogY` bits, choosing a feedback constant based on map size; each tick it updates `map_size / 256` tiles. Tile 0 is special because the LFSR never produces zero and is updated manually every 256 ticks. This gives deterministic pseudo-random ordering with minimal state and O(1) work per tile per tick.

`CallLandscapeTick()` then calls `OnTick_Town`, `OnTick_Trees`, `OnTick_Station`, `OnTick_Industry`, `OnTick_Companies`, `OnTick_LinkGraph`; station/industry/town work is spread over ticks using counters/modulo with `TimerGameTick::counter` and stable IDs.

### 5.5 World generation

`genworld.cpp` runs the generation pipeline (with modal progress, progress callbacks, abort support):

- set `_random` to generation seed; economy startup; landscape generation;
- landscape generator choices: original TTD-style template generator (`GenerateTerrain` using mapgen sprites), **TerraGenesis Perlin** (`tgp.cpp`), or heightmap (PNG/BMP grayscale);
- TGP is fixed-point Perlin noise: multiple octaves with persistence/smoothness controls, uplift trick for mountains, histogram-based water level, coastline carving, slope smoothing, sine/curve remapping; river carving uses BFS downhill flow plus a connected-sea-size check;
- `GenerateClearTile`, `GenerateTowns`, `GenerateIndustries`, `GenerateObjects`, `GenerateTrees`, startups for companies/engines/disasters, then 0x500 tile-loop warm-up iterations and optionally GameScript startup iterations;
- seed determinism: `_random.SetSeed(generation_seed)`, Script randomizers initialised from it.

Snow/desert lines aren’t fixed: `CalculateCoverageLine` builds a height histogram (and an edge histogram for tropic growth) to find the height covering the requested percentage of land.

---

## 6. Commands, determinism, and multiplayer

This is the most important architectural idea in OpenTTD.

### 6.1 Command pattern

All player/AI/GameScript/console/server actions are `Commands` enum entries handled by functions:

```cpp
std::tuple<CommandCost, ...> CmdSomething(DoCommandFlags flags, TileIndex tile, ...);
```

`CommandTraits<Commands::X>` declares name, flags, type, arguments and proc. `Command<Commands::X>::Do()` / `::Post()` wrap it (`command_func.h`).

`Do()`:

1. bounds-check tile (unless `AllTiles`);
2. call proc with `Execute` cleared — the **test run**. It must only validate and compute `CommandCost`; it must not persist state changes;
3. if test failed or not executing: stop;
4. call proc again with `Execute` — the **real run**;
5. `InternalDoAfter`: at top level, deduct/add money via `SubtractMoneyFromCompany`; nested commands (`RecursiveCommandCounter`) do not double-charge;
6. result checks: test and execution costs/errors must match (assert) unless `CommandFlag::NoTest`;
7. signal changes are buffered and applied by `UpdateSignalsInBuffer()`; company `last_build_coordinate` updates.

`Post()` is the player-facing path. It additionally handles pause rules, shift-cost estimation, local feedback (error/cost animations), callbacks, and **network send**. In a network game, a client’s `Post()` runs the test locally for immediate feedback, then sends a `CommandPacket` and **does not execute locally**. The server assigns each command a future network frame and broadcasts it; every client executes the commands for a frame in the same order at the same frame boundary (server’s own commands are delayed one frame for fairness; `commands_per_frame` limits flood).

In single-player/local server execution (`!send_net`), `Post()` goes straight to test+execute.

### 6.2 Command flags

Command traits carry flags: `Auto` (town/AI-like automated execution), `Offline` (single-player only), `Spectator`, `Server`, `Deity`, `NoWater`, `AllTiles`, `ClientID`, `StrCtrl`, `NoEst`, `NoTest`, `Bankrupt`, `Location`, etc. The command type determines pause-level allowance (`CommandType::LandscapeConstruction`, `VehicleConstruction`, … mapped to `CommandPauseLevel`). Network input is validated: command range check, `Offline` rejection, callback index checked against a whitelist table, string arguments sanitised, and `ClientID` arguments replaced by the server with the actual sender ID.

### 6.3 Multiplayer join and sync

1. TCP connect on game port; `ClientJoin` carries revision and NewGRF version.
2. Server chooses auth method: X25519 key exchange only, X25519 PAKE (password as extra payload), or authorized public key; server sends public key + nonce.
3. Client responds with public key, encrypted 8-byte message, MAC; server validates. Server then enables encryption for subsequent packets.
4. Identify (name/company), NewGRF check (GRF IDs + MD5), welcome/client list.
5. Client requests map; server sends a savegame snapshot in map packets; client loads it.
6. Server sends `ServerFrame` (frame counter/max), clients `ClientAck`; `ServerSync` carries RNG-state checksums. Commands are queued on the server and distributed ahead of the frame they execute on, including sync of commands queued while a client was downloading (`NetworkSyncCommandQueue`).
7. Network background loop runs even in single-player for content downloads, coordinator, HTTP, queries, LAN discovery.

An **admin port** (default 3977) offers secure auth, subscribed or polled updates (date, clients, companies, economy, stats, chat, console, command logging), and rcon. A **Game Coordinator** handles public/invite-only registration and connection bootstrapping: direct IPv4/IPv6 first, STUN hole-punching second, TURN relay last. The **content service**/HTTP stack handles online content (BaNaNaS) and server listing.

### 6.4 How determinism is maintained

OpenTTD does not stream world state in multiplayer; each client simulates the same deterministic world from the same savegame + command stream. Therefore:

- **Two RNGs** (`core/random_func.*`): `_random` is part of game state (used by simulation, saved and checksummed); `_interactive_random` is for UI/cosmetic choices and must not affect simulation. Both use the same 64-bit state (`uint32_t state[2]`) update function.
- **Stable iteration and tie-breaking:** sort free wagons by VehicleID, pick lowest VehicleID on a track (“anti-desync”), use `MultiMap` which preserves insertion order for equal keys, avoid pointer/`unordered_*` iteration in game logic, and be careful with KD-tree result order.
- **Caches must be invalidated** (NewGRF caches are notorious). `CheckCaches()` and `-d desync=2` recompute caches to find mismatches.
- **Test runs must not leak state.** NewGRF persistent storage arrays use `BasePersistentStorageArray::SwitchMode(PSM_ENTER_TESTMODE/LEAVE_TESTMODE)` to roll back changes made during test runs; town rating test mode, cleared-object-area backup, and signal buffers exist for the same reason.
- **Deterministic timers:** only one timer per trigger/priority, ordered callbacks.
- **Desync checksum is the RNG state** (`_random.state`), sent periodically. It detects divergence only when RNG calls diverge; a desync can be silent for a long time.
- **Debug tooling:** `-d desync=1` writes `commands-out.log`; level 2 adds cache validation; level 3 adds periodic `dmp_cmds_*.sav`; replay with `DEBUG_DUMP_COMMANDS` and `commands.log`, then binary-search by replaying from periodic saves. `gamelog` records unsafe actions (NewGRF changes, modified builds, etc.) in savegames.

Common desync causes documented in `docs/desync.md`: incomplete save state, non-deterministic iteration/UB, cache invalidation bugs, state mutation in test runs, direct state changes outside commands, and NewGRF static-vs-nonstatic interactions.

---

## 7. Economy, cargo, towns, industries, stations

### 7.1 Cargo

- `CargoPacket` (`cargopacket.h`) represents cargo from one origin/time: count, `periods_in_transit` (aging periods, default 185 ticks, default 2.5 days, overridable by vehicle NewGRF), `feeder_share`, `source_xy`, `travelled` vector, `source` (industry/town), first station, next hop.
- Packets are pooled (about 16M capacity), split/merged/reduced; `CargoList` caches count and total aging periods. A packet merges only if source tile, transit periods, first station and source match.
- Loading records pickup tile and travel; unloading converts the travelled vector into a distance. Payment distance is `min(actual travelled Manhattan-ish vector length, Manhattan(source, unload))` — prevents free in-station teleport tricks and caps detours.
- `GetTransportedGoodsIncome(num, dist, transit_periods, cargo)` (`economy.cpp:942`) computes `current_payment * dist * time_factor * num / 2^21` (or NewGRF profit callback). The time factor is a piecewise function of transit periods vs cargo-specific `transit_periods[0]/[1]`: constant fast zone, -1 slope, -2 slope, then asymptotic `1/(x+1)`-style decay down to a minimum. Cargo class matters for link-graph routing (passengers/mail/express optimise time, bulk cargoes optimise distance).
- `CargoPayment` collects per-vehicle trip payments: final delivery pays full profit minus feeder shares; transfers pay a virtual feeder share (`feeder_payment_share` setting) accumulated into the packet and later deducted; visual animations differ from actual route profit.
- Subsidies multiply profit according to the difficulty setting (1.5× to 4×).

### 7.2 Stations

- `Station`/`BaseStation` (`station_base.h`, `station.cpp`, `station_cmd.cpp`). Stations include rail/road/air/water facilities, waypoints are unified under `BaseStation`; train station platforms are multi-tile; catchment tiles are precomputed and station/news signs are indexed in KD-trees.
- **Acceptance** is recalculated every 250 ticks (spread by `(tick + station_id) % 250`) from houses and industries in catchment; station cargo history tracks accepted/waiting supply/lost via compressed “rx” history.
- **Ratings** update every 185 ticks (`UpdateStationRating`): driven by last vehicle speed, time since pickup, max waiting cargo, town statue, vehicle age, NewGRF cargo callback, then clamped to change by ±2/period. Low ratings randomly discard waiting cargo; very low ratings with high waiting amounts discard more; cargo above ~4096 is progressively truncated.
- Loading/unloading (`PrepareUnload`, `LoadUnloadStation`) uses cargo reservations and staged moves (transfer/deliver/keep/load), supports gradual loading and FIFO or not.

### 7.3 Towns

- Towns grow by trying to build a house or road on a tick determined by `growth_rate` and `grow_counter` (checked every 70 ticks). Growth requires active stations (load/unload within 20 ticks) or funding; towns may have cargo acceptance goals (food/water in arctic/tropic, or custom via GameScript).
- `GetNormalGrowthRate` is a lookup table by number of active stations (0..5) and whether “fund new buildings” is active, divided by (`num_houses/50 + 1`), adjusted by growth setting and city flag. `UpdateTownGrowth` gates growth on goals/active stations; towns with no stations still have a 1/12 chance per check.
- Town layout/grid, local authority rating/bribes/statues/exclusive rights, road building/terraforming/bridges, house spec/probabilities/year ranges, protected houses, noise, cargo supply history (`UpdateTownMaxPass` etc.).
- Town cargo generation is tied to population/houses and `TownProductionEffect`; cargo acceptance affects town growth/rating.

### 7.4 Industries

- Industry specs define inputs/outputs, production rates, probabilities by climate, layouts, behaviours (plant fields, cut trees, built on water, ...), callbacks and NewGRF overrides.
- `ProduceIndustryGoods` runs every tick per industry counter; production happens each 256 ticks (scaled by cargo scale) with special effects (farm fields, lumber mill tree cutting). Input cargo delivered produces output cargo via input/output multipliers (original economy) or production callbacks (NewGRF).
- Monthly `ChangeIndustryProduction` handles smooth/original/frozen economies: primary industries change output based on transported percentage; processing industries may close if poorly served, with control flags (no increase/decrease/closure) and abandonment after years without production.
- Industry generation, `IndustryBuildData` targets, monthly spawning logic, and industry cargo history/statistics.

### 7.5 Economy and finance

- `Company` holds money (64-bit), loan, colour, HQ, inaugurated year, quarterly economy history (24 quarters), liveries, per-company settings, infrastructure counts, AI instance/config, allow-list.
- Monthly/quarterly accounting (`CompaniesGenStatistics`): infrastructure maintenance if enabled; every quarter (months 0/3/6/9) shift history, update company rating/value, preview counters. Loan interest and inflation are handled elsewhere; `AddInflation` uses approximate monthly compounding and stops after the original TTD year range (1920..2090).
- `GetPrice` applies price base table, cost factor, NewGRF per-GRF multipliers and shift. Company check bankruptcy runs monthly: after 4 months warning, 7 months offered for sale, 10+ months deletion/spectator rules.
- Company value/rating, performance score, graphs, subsidies, goals/league/story systems are layered on top.

### 7.6 Cargo distribution (CargoDist / link graph)

`src/linkgraph/` solves multi-commodity flow for cargo distribution when enabled per cargo:

- **Graph:** each connected component is a `LinkGraph` for one cargo; nodes are stations (supply, demand, location), edges are directed links with capacity, usage, travel-time sum, last update/restricted dates, sorted by destination.
- **Jobs:** a `LinkGraphJob` takes a **deep copy** of the graph (plus a snapshot of settings) and runs in a worker thread (or synchronously if threads unavailable), so gameplay never blocks on the solver. Jobs are scheduled by a `LinkGraphSchedule` at `recalc_interval/2`; a finished job is joined at the scheduled join date, and the game automatically pauses (`PauseMode::LinkGraph`) if a join is due but the job isn’t done (still saved/loaded correctly, multiplayer-safe).
- **Pipeline handlers:** `InitHandler` (clear flows) → `DemandHandler`/`DemandCalculator` (distribute supply to demands with distance/accuracy scaling, symmetric or asymmetric) → `MCF1stPass` → `FlowMapper(false)` → `MCF2ndPass` → `FlowMapper(true)`.
- **MCF algorithm:** two passes. Pass 1 runs a Dijkstra-like search per source using a **distance annotation** (with free capacity preference and artificial saturation `short_path_saturation`), pushes flow along shortest paths, repeats until demand exhausted or capacity saturates, and eliminates flow cycles; it may use edges over capacity once to guarantee routability. Pass 2 runs a capacity-annotation search and pushes remaining demand only over edges/paths already used in pass 1, saturating paths with most capacity left first. Both use an `accuracy` setting to trade flow granularity for compute.
- Flows are written back to station `GoodsEntry` flow statistics; cargo packets carry `next_hop`, vehicles pick cargo destined for the next stop; stale links are detected by `DeleteStaleLinks` (with a timeout distance formula and a pass that gives vehicles a chance to refresh links), and graphs compress over time.

---

## 8. Vehicles, orders, physics, pathfinding

### 8.1 Vehicle model

- `Vehicle` is a pool item with a doubly-linked chain (`next/previous/first/last`), shared-order chain (`next_shared/previous_shared`), current order, cargo list, cash/profit, age/service/breakdown state, NewGRF/vehicle caches, position/speed/progress, sprite cache, viewport and tile hash links.
- Specialised classes: `GroundVehicle<T, Type>` (trains, road vehicles), `Train`, `RoadVehicle`, `Ship`, `Aircraft`, `DisasterVehicle`, `EffectVehicle`. Chains contain articulated parts/wagons; `GetNextUnit()` skips articulated/rear-multihead parts.
- Caches (`GroundVehicleCache`, `TrainCache`, `NewGRFCache`, `VehicleCache`) are recomputed on consist/cargo/load changes and invalidated otherwise. `ConsistChanged` handles length, capacity, power, tractive effort, air drag, max speed, wagon overrides.

### 8.2 Orders and shared orders

- `Order` is a packed struct (type + flags + destination + refit cargo + wait/travel time + max speed). Types: goto station/depot/waypoint, loading, leave station, dummy, conditional, implicit. Flags cover non-stop/via, stop location, load/unload mode (full load any, transfer, no load, etc.), depot action, timetable flags.
- An `OrderList` is pooled and shared by vehicles: `num_vehicles`, `first_shared`, order vector, timetable/total duration. Editing shared orders affects all sharers. Conditional orders evaluate load %, reliability, age, max speed, service need, etc. and skip to an order index; implicit orders are synthesised for non-stop/via travel; timetables track wait/travel/max speed and timetable start.
- `Vehicle::Tick()` for trains increments tick/day counters and runs `TrainLocoHandler` for front engines; multi-part chains tick through their own `Tick` stubs.

### 8.3 Train movement and acceleration

- Trains track exact position along the track chain; `cur_speed` is in km-ish/h-ish internal units, `subspeed` adds fractional precision (for older movement code) and `progress` carries leftover movement across ticks. `GetAdvanceSpeed(speed) = speed*3/4`; `GetAdvanceDistance()` is 192 for diagonal moves and 256 for non-diagonal tile-corner moves. `TrainLocoHandler` computes a tick’s total advance `j`; while `j >= advance_distance` it calls `TrainController()` to move the train to the next tile/waypoint, possibly multiple tiles per tick at high speed; collision checks and “via” order processing happen each step. `TrainController` handles slopes, bridges/tunnels, crossings, track reservation, speed limits, reversing, etc.
- `GroundVehicle::GetAcceleration()` (`ground_vehicle.cpp`): power [W] = HP*746 at speed in km/h; resistance = axle + rolling + air drag (area * drag * speed² /1000) + slope resistance; force is power*18/(speed*5) capped by max tractive effort (or at speed 0 kickoff `min(max_te, power)` / at least `mass*8+resistance`); acceleration = `(force - resistance)/(mass*4)` clamped to at least ±1 direction; braking has a different clamp. Maglev ignores axle/rolling resistance and uses `power/25`.
- Vehicle economy/calendar day processing is **spread over 74 ticks**: vehicle index `i` is processed when `i % 74 == date_fract` (see `RunVehicleCalendarDayProc`, `RunEconomyVehicleDayProc`), so per-day costs/aging don’t spike. Economy day handling includes 32-day NewGRF callbacks, running costs, breakdown check, service check, order check, value depreciation. Calendar day handles `AgeVehicle`/max age.

### 8.4 YAPF pathfinding

- `src/pathfinder/yapf/` is an A* template framework (`CYapfBaseT<Types>`): open/closed node lists keyed by tile + exit direction / trackdir, `Node::cost` g and `estimate` f; `FindPath()` pops best open node, detects destination, expands via `PfFollowNode`, stops on destination, empty open list, or `max_search_nodes` (default 10000), remembers `best_intermediate_node` to return closest path when search fails; nodes carry parent pointers for path reconstruction and per-segment caches.
- Each vehicle type supplies `TrackFollower`, cost estimator, destination detector and transport-char. Rail cost includes base tile length (100 diagonal, 71 corner), slope, 45°/90° curves, double-slip switch, level crossing, PBS reservation/crossing penalties, and **look-ahead signal penalties** computed as a quadratic polynomial (`p0 + i*(p1+i*p2)`) for red signals; first red signal penalties vary by signal type. Segment cost caches are global for rail and invalidated by `YapfNotifyTrackLayoutChange` on track changes.
- **PBS/track reservations:** `CYapfReserveTrack::TryReservePath` walks back from destination node applying `TryReserveRailTrack` (single track, station platform, tunnel/bridge, crossing, depot); on failure it rolls back reservations and restores any green signals it turned red. Rail YAPF can reserve to the first safe waiting position rather than all the way to destination. `pbs.cpp` implements safe-position checks, reservation following, finding trains on reserved tracks (lowest VehicleID), and signal/block logic.
- Road vehicle and ship YAPF use path caches (`YAPF_ROADVEH_PATH_CACHE_SEGMENTS=8`, destination limit 8; ship path cache), different cost functions and track followers. There is no separate NPF anymore; pathfinding-specific settings live under `_settings_game.pf` / `yapf`.

---

## 9. NewGRF

NewGRF is OpenTTD’s binary modding format (TTDPatch-compatible container with pseudo-sprites and actions). Key files: `src/newgrf.h`, `src/newgrf.cpp`, `src/newgrf/*.cpp`, `src/newgrf_*.h/.cpp`.

### 9.1 Loading pipeline

`LoadNewGRF` runs all configured GRFs through **stages** (`GrfLoadingStage`): `FileScan` (Action 8 metadata), `SafetyScan` (detect static-unsafe actions), `LabelScan` (find goto labels), `Init`, `Reserve` (reserve feature/GRM slots), `Activation` (apply). Each action handler is a specialised `GrfActionHandler<0xNN>` with per-stage methods; this multi-pass approach allows GRFs to reference/goto forward and lets label/parameter logic settle before allocation. `AfterLoadGRFs` runs finalisation (engine/cargo/house/industry/airport/object validation, refit masks, price multipliers, badges, shore/tram sprites).

### 9.2 Actions and features

- Action `0x00`: change feature properties (trains, road vehicles, ships, aircraft, stations, canals, bridges, houses, global vars, industry tiles, industries, cargoes, sounds, airports, signals, objects, rail/road/tram types, road stops, badges, ...). Split across `newgrf_act0_*.cpp`.
- `0x01`: define spritesets (sets of real sprite IDs used by layout resolution).
- `0x02`: define sprite groups — `RealSpriteGroup`, `DeterministicSpriteGroup`, `RandomizedSpriteGroup`, `CallbackResultSpriteGroup`, `ResultSpriteGroup`, `TileLayoutSpriteGroup`, `IndustryProductionSpriteGroup`.
- `0x03`: associate feature IDs with sprite groups / default groups.
- `0x04`: engine override/replacement; `0x05`: base graphics blocks (signals, catenary, slopes, canals, shore, GUI, etc.); `0x06`: modify sprites; `0x07/0x09`: conditional skip based on parameters/version; `0x08`: GRF metadata (ID, name, description, version); `0x0A`–`0x0F`/`0x10`–`0x14`: canals, houses/industries, etc., text, parameters, and newer extensions. Action 14 defines parameter descriptions/defaults for the UI.
- Feature types are `GrfSpecFeature` (trains, road vehicles, ships, aircraft, stations, canals, bridges, houses, global vars, industry tiles, industries, cargoes, sounds, airports, signals, objects, rail types, airport tiles, road/tram types, road stops, badges).

### 9.3 Runtime resolution

`ResolverObject` plus one `ScopeResolver` for self/parent/relative resolves sprite groups. A deterministic group reads a NewGRF variable (in a scope, with shift/mask/add/div/mod and operation: add/sub/min/max/div/mod/mul/and/or/xor/store/rotate/compare/shift, etc.), compares ranges, and jumps to a result group or subroutine; `CallbackResultSpriteGroup` returns a callback value. Randomized groups use per-object `random_bits`, trigger masks and a lowest-random-bit selection, with rerandomisation triggers; persistent storage is per-GRF and saved in savegames.

Callbacks cover vehicle 32-day events, cargo profit/station rating, house/industry/station/airport/object drawing and production, engine availability, sound, etc. Caches like `NewGRFCache` must be invalidated whenever underlying state changes or clients desync.

Static NewGRFs (those loaded before the game and used to compute other GRFs’ IDs/parameters) must not influence non-static NewGRFs; the loader detects this (`DisableStaticNewGRFInfluencingNonStaticNewGRFs`) because it can cause desyncs. Engine IDs can be dynamic per GRF or shared via overrides; GRF parameters, MD5 checks and GRF ID form the compatibility contract checked on multiplayer join and in savegames.

---

## 10. Squirrel scripting: AI and GameScript

- **Squirrel** is embedded as a C++-callable VM (`src/script/squirrel.*`, `src/3rdparty/squirrel`). A `Squirrel` object owns a VM, an allocator, print/error handlers, and registers a native API (`ScriptAccount` classes under `src/script/api/`). C++ `ScriptObject` instances are attached to Squirrel instances via userdata/release hooks; API functions often check the active instance/company.
- **AI** (`src/ai/`): one `AIInstance` per AI company, selected from `ai/` content directories; `AI::GameLoop` runs only on server/single-player, throttled by `competitor_speed`, and round-robins companies. **GameScript** (`src/game/`) is one game-wide script running as `OWNER_DEITY`. Both share `ScriptInstance` machinery and generate API bindings via `cmake/SquirrelExport.cmake`.
- **Cooperative time-slicing:** `ScriptInstance::GameLoop` is a state machine driven once per game tick. On each resume it grants an opcode budget (`script_max_opcode_till_suspend`); the Squirrel VM tracks `_ops_till_suspend` and suspends itself when the budget is exhausted, preserving its stack so it can resume on a later tick. Native API calls that need to wait cannot suspend mid-call, so they throw the C++ `Script_Suspend` exception; `ScriptInstance` catches it and stores a continuation callback and tick delay. `Sleep(n)` suspends for n ticks; `DoCommand` waits until the command result arrives (for network games, until the server executes it and invokes the callback). A script that exceeds load/constructor limits or crashes is marked dead. Scripts also have operation budgets for Save(), and `DisallowDoCommandScope` prevents commands in constructors/Save.
- **Save/load:** the VM state is not serialized. The script implements `Save()` returning a table; `ScriptInstance::SaveObject` recursively writes a restricted set of types (`int` now int64, string up to 255 bytes, array, table, bool, null, registered ScriptObject instances via their `SaveObject`/`LoadObject`), max nesting depth 25, into the script savegame chunk. On load, the script is re-instantiated, the table is rebuilt on the VM stack and passed to the script’s `Load` function. Scripts are versioned; compatibility scripts can downgrade newer APIs to older script versions.
- **Events:** AI/GameScript events (town founded, company in trouble, vehicle crash, etc.) are queued per instance and delivered at the next script tick.
- **Commands only:** scripts may not mutate game state directly; they call `Script*` APIs which use `Command<...>::Post`/`Do` and must respect pause/company/auth rules. In multiplayer scripts run only on the server; clients replay their commands.

---

## 11. Save/load

- **Container:** savegame starts with a 4-byte tag: `OTTD` (LZO, legacy), `OTTN` (none), `OTTZ` (zlib), `OTTX` (liblzma; default). Then 4 bytes big-endian format version: major in high 16 bits, minor in next 8 (minor unused since version 18), low 8 zero. Body is the compressed chunk stream.
- **Chunk stream:** each chunk starts with 4-byte tag; zero tag terminates. Low nibble of next byte is `ChunkType`: `Riff` (raw binary, e.g. MAP tile bits), `Array`, `SparseArray`, `Table`, `SparseTable` (self-describing table since savegame version 295). Old array formats use gamma/G1 length prefix (7-bit-ish variable length); tables describe field types/names and nested structs so patched clients can ignore unknown fields prefixed with `__<shortname>`. 16-bit/32-bit/etc. values are big-endian via `SlRead/Write`.
- **Save path:** `DoSave` writes all chunks into a memory dumper first (`SlSaveChunks`), then `SaveFileToDisk` writes tag+version, applies compression filter chain, and does compression/disk write in an optional background thread (`ottd:savegame`). Saving to memory synchronously while the game is stopped avoids inconsistent state; `ProcessAsyncSaveFinish` joins and reports success/failure later.
- **Load path:** `SaveOrLoad`/`DoLoad` reads tag+version, rejects newer or patchpack-range versions, selects decompressor, `ResetSaveloadData`, `InitializeGame(256,256,...)` (old maps lacked size), loads chunks (`SlLoadChunks`), fixes index→pointer references (`SlFixPointers`), then runs `AfterLoadGame()` which applies all version migrations (old vehicles, stations, orders, water classes, NewGRF remaps, etc.). Failure returns `ReInit`; `SafeLoad`/`SwitchToMode` fall back to intro/editor/new game as appropriate. `LoadCheck` mode parses only metadata/NewGRFs for the savegame dialog (`-q` uses a similar check).
- **Old TTD/TTDP/TTO savegames** are handled by `oldloader*.cpp` (hard-coded 256×256, old map layout, old orders/vehicles/faces) then go through the same `AfterLoadGame`.
- **Compatibility contract:** savegames are append-only in `SaveLoadVersion`; fields have `from`/`to` version ranges, and `AfterLoadGame` upgrades old structures. Savegame version in this snapshot is 369 (`EngineRenewsOwnership` is the last entry before `MaxVersion`; `SAVEGAME_VERSION = MaxVersion-1`). The `SaveLoad` descriptions also drive settings save/load; `Table` chunks are generated for settings and script data.
- **What is saved:** map/tiles, companies, vehicles, stations, towns, industries, orders/order lists, cargo packets, link graphs/jobs, randomizer state, NewGRF config/state, persistent storage, script Save() tables, animated tiles, water regions, etc. `docs/savegame_format.md` is the readable spec.

---

## 12. Rendering, GUI, fonts, audio

### 12.1 Blitters and sprites

- A `Blitter` (`blitter/base.hpp`) abstracts pixel output for 8/16/24/32 bpp and palette animation; factory/registry selects by name/priority. Implementations include 8bpp simple/optimized, 32bpp simple/optimized/anim, 40bpp anim (32bpp pixels + 8bpp palette indices for fast palette animation), and SSE2/SSSE3/SSE4 specialisations. Autodetection chooses 8bpp vs 32bpp based on baseset/settings; dedicated uses `null` blitter.
- Sprites are loaded from GRF/base files by `spriteloader` into 8bpp indexed or 32bpp RGBA encodings; `SpriteCache` stores them with LRU and can reload from disk; `GetRawSprite` encodes on demand into the active blitter format. Palette remapping handles company colours (2CC), transparency and crash/black remaps.

### 12.2 Viewport pipeline

`ViewportDoDraw` (`viewport.cpp:1814`):

1. `ViewportAddLandscape`: iterate isometric rows/columns overlapping the dirty rectangle, dispatch `_tile_type_procs[type]->draw_tile_proc`; draw ground sprites immediately, queue parent/child sortable sprites and tile highlights.
2. `ViewportAddVehicles`: query a spatial viewport hash over the dirty rectangle, recompute stale sprite sequences, queue vehicle sprites.
3. Add signs/town names/station labels via KD-tree, text effects, and overlays.
4. Draw tile sprites (ground/selection), then sort and draw **parent sprites with child sprites**. The sorter uses an insertion/stack algorithm: two sprites overlap in 3D bounding boxes; the one with larger `xmin+xmax+ymin+ymax+zmin+zmax` (twice the center-of-mass coordinate sum) draws in front; an SSE4.1 path uses 128-bit loads/compares when available. Finally draw overlays, strings, bounding boxes/dirty-block debug.
5. Viewports are clipped recursively against windows in front (`DoSetViewportPosition`) and scroll via `GfxScroll` plus dirty-rect redraws.

### 12.3 Window/widget system

`WindowDesc` declares position, INI storage key, window/parent class, flags, hotkeys and a span of declarative `NWidgetPart`s. `Window` builds a tree of `NWidget` objects (containers: horizontal/vertical, stacked, scrollbars, spacing; leaves: panels, buttons, captions, matrices, edit boxes, viewports, etc.) resolved into a flat widget lookup table for fast event dispatch. State changes mark widgets/windows dirty; rendering paints only dirty blocks. Windows form a z-order list; modal/parent relationships, toolbars, dropdowns, tooltips, query strings, hotkeys, drag/drop, and focused widgets are managed centrally.

### 12.4 Text and translation

- `src/lang/english.txt` is the master; `strgen` compiles `.txt` to `.lng` language packs and generates `table/strings.h` (`STR_*` IDs) and control-code tables. Strings use control codes for parameters, plural/gender/case forms, colours and sprite glyphs; Eints is the online translator service that syncs daily; contributors should normally edit only `english.txt` (see `docs/eints.md`).
- Fonts: four sizes (normal/small/large/monospace). `FontCache` implementations: sprite font from base graphics, FreeType TrueType (`freetypefontcache.cpp`), and fallback chaining across fonts. `gfx_layout` chooses a layouter: fallback for simple scripts, or ICU + HarfBuzz (`gfx_layout_icu.cpp`) for complex scripts/RTL/bidi and shaping; layout runs produce glyphs + positions independent of drawing. Fonts and GUI scale via `_gui_scale`.

### 12.5 Audio

- `SoundDriver` and `MusicDriver` are separate driver factories; `SoundDriver::MainLoop` runs per game loop. `mixer.cpp` mixes active channels to signed 16-bit stereo; sound effects are stored as 8/16-bit PCM or Opus and optionally resampled by SoXR; `sound.cpp` maps base sounds/NewGRF sound overrides, allocates channels, and pans/attenuates by viewport position and zoom. Music is either a streaming callback source (PCM synth/decoder) or a MIDI driver (FluidSynth, DMusic, Win32, extmidi, etc.); base music sets define standard MIDI or MPS CAT entries, names, override timing.

---

## 13. Build, tooling, tests, CI, and contribution

### 13.1 Build

- CMake (minimum 3.17; project C++20, CMake sets `CMAKE_CXX_STANDARD 20`, no extensions), out-of-source builds enforced. `OPTION_DEDICATED=ON` builds headless server (no GUI libs), `OPTION_TOOLS_ONLY=ON` builds generators only, `OPTION_USE_ASSERTS=ON` default for nightlies/RC (defines `WITH_ASSERT`). Libraries are optional-ish but highly recommended: zlib, liblzma, libpng, libcurl, breakpad, plus platform video/audio/font libraries (SDL3/Allegro, FreeType, Fontconfig, HarfBuzz, ICU, FluidSynth, OpusFile, SoXR, etc.). Windows uses vcpkg and MSVC 2022; Linux CI uses GCC/Clang; macOS arm64; Emscripten/WASM is also supported; Windows/macOS/Linux drivers and Emscripten shell live under `os/`, `video/`, `sound/`, `music/`.
- Code generation tools: `settingsgen` expands `src/table/settings/*.ini` templates into `settings_table.cpp` (settings with type, min/max/interval, default, string IDs, flags, pre/post checks); `strgen` compiles language files into `table/strings.h` and `.lng`; `SquirrelExport.cmake` generates script API glue; `FindVersion.cmake` generates `rev.cpp`; GRFCodec/NFORenum optionally regenerate baseset `.grf` files.
- `safeguards.h` deliberately `#define`s unsafe C APIs (`malloc`, `strcpy`, `memcpy`, `printf`, `atoi`, etc.) to `SAFEGUARD_DO_NOT_USE_THIS_METHOD`; use STL containers/strings, `fmt`, `StringConsumer`, `std::copy`, etc. `safeguards.h` is included at the end of almost every file.

### 13.2 Tests and CI

- **Unit tests:** `src/tests/` are Catch2 tests compiled into `openttd_test` (linked with `openttd_lib`), registered via `catch_discover_tests`; e.g. `overflowsafe_type`, `flatset_type`, `test_network_crypto`, `string_consumer`, `tilearea`, `enum_over_optimisation`. They use mock environment/font/sprite headers. Run with `ctest` or `openttd_test`.
- **Regression tests:** `regression/` contains a custom `regression.cfg` + scripted AI/GS “tests” (`regression/regression/main.nut`, plus `stationlist`, `gs`, `gs_compat`) which run the real game and diff `result.txt`; CMake targets `regression_files` and `regression`.
- **CI:** `.github/workflows/ci-build.yml` fans out to Linux (Clang, GCC SDL3, GCC dedicated + RANDOM_DEBUG), macOS arm64 Debug/Release, Windows x86/x64, Emscripten, plus catch-all annotation check. Build workflow downloads OpenGFX, configures with CMake/vcpkg, builds, runs `ctest -j --timeout 120`, and verifies `git diff --exit-code`. Other workflows cover commit message checks, Doxygen/docs, unused strings, CodeQL, preview builds, releases, CDN/Steam/GOG uploads. Commit checker enforces commit message format via `OpenTTD-git-hooks`.

### 13.3 Contribution rules (important)

- **AI policy:** `AGENTS.md` and `CONTRIBUTING.md` explicitly forbid submitting issues or pull requests generated by an LLM or fully automated tools. You must understand and be able to explain every line of a PR you submit. AI can proofread wording, but do not post AI-authored issues/PRs to OpenTTD. **I will not create or submit an upstream issue/PR for you.** Use this study material to learn, then write your own change and discuss it on Discord/IRC/forums with maintainers.
- **Project goals:** stay faithful to original TTD gameplay, improve UI, support modding through NewGRF/GameScripts, keep the core stable for patchpacks/add-on authors. Gameplay-altering features usually belong in add-ons, not core; ask first before large changes.
- **Commit message format:** first line must match `Keyword( #issue|commit ...)?: [Component]? Details`; player-facing keywords `Feature/Add/Change/Fix/Remove/Revert/Doc/Update`; developer-facing `Codechange/Cleanup/Codefix`; mention issue/regressing commit for `Fix`; details start capital, no trailing dot. Examples: `Fix #5926: [YAPF] Infinite loop in pathfinder`, `Codefix 80dffae: Warning about unsigned unary minus`.
- **Process:** fork → branch from upstream master → topic branch → logical commits → rebase upstream → PR against `master`; install OpenTTD-git-hooks; follow `CODINGSTYLE.md` (CamelCase functions, lower_snake variables, `this->`, brace style, Doxygen). Reviewing (`REVIEWING.md`) is open to anyone and is a good low-risk first contribution.
- **Good-first-issue candidates seen live on the repo** (verify they are still open and unassigned before acting; human-written work only):
  - [#15178](https://github.com/OpenTTD/OpenTTD/issues/15178) — No “not enough cash” message for buying land or building objects.
  - [#15608](https://github.com/OpenTTD/OpenTTD/issues/15608) — “Road vehicles drive on left/right” also affects semaphore graphics.
  - [#12980](https://github.com/OpenTTD/OpenTTD/issues/12980) — Timetable heuristic in `UpdateVehicleTimetable()`.
  - [#14666](https://github.com/OpenTTD/OpenTTD/issues/14666) — Train/road depots maintenance-free but ship depots are not.
  - [#11034](https://github.com/OpenTTD/OpenTTD/issues/11034) — Refit in stations with zero-capacity leading articulated part.
  - More at `https://github.com/OpenTTD/OpenTTD/labels/good%20first%20issue` (live list; verify state before acting).
  Start by reproducing one with a nightly build, reading the relevant command/UI code, and discussing your intended fix in the issue before writing code.

### 13.4 Local environment findings

At investigation time this Windows machine had no CMake/`cl`/`g++` on PATH. WSL Ubuntu had `g++ 15.2`, `make` and network access, so I downloaded a portable CMake, configured an out-of-tree **dedicated** build of this snapshot under WSL, built both `openttd` and `openttd_test`, and ran the unit tests: **95 test cases / 2167 assertions passed**. No zlib/liblzma/libpng/libcurl/breakpad was installed, so savegame compression, screenshots/heightmaps, content downloads and crash dumps are disabled in that build; it is still enough to compile and exercise the engine and tests without installing Visual Studio. For full Windows builds, follow `COMPILING.md` (VS 2022 + vcpkg). See `03-study-plan.md` for exact build/test commands.

---

## 14. Suggested first reading trail

1. `README.md`, `CONTRIBUTING.md`, `CODINGSTYLE.md`, `AGENTS.md` (policy), `docs/desync.md`, `docs/savegame_format.md`.
2. `src/openttd.cpp` — `GameLoop`, `StateGameLoop`, `SwitchToMode`.
3. `src/tile_type.h`, `src/tile_map.h`, `src/map_func.h`, `docs/landscape.html`, `src/landscape.cpp` (`RunTileLoop`, `CallLandscapeTick`).
4. `src/command_func.h`, `src/command.cpp`, `src/network/network_command.cpp`.
5. `src/timer/*` and `src/core/random_func.*`.
6. `src/cargopacket.h`, `src/economy.cpp` (`GetTransportedGoodsIncome`, `DeliverGoods`), `src/station_cmd.cpp` (`UpdateStationRating`, `OnTick_Station`), `src/town_cmd.cpp` (`TownTickHandler`, `UpdateTownGrowth*`), `src/industry_cmd.cpp` (`ProduceIndustryGoods`, `ChangeIndustryProduction`).
7. `src/vehicle_base.h`, `src/order_base.h`, `src/ground_vehicle.cpp`, `src/train_cmd.cpp` (`TrainLocoHandler`, `Train::Tick`).
8. `src/pathfinder/yapf/yapf_base.hpp`, `yapf_rail.cpp`, `yapf_costrail.hpp`, `src/pbs.cpp`.
9. `src/linkgraph/linkgraph.h`, `linkgraphschedule.cpp`, `mcf.cpp`, `demands.cpp`.
10. `src/newgrf_spritegroup.h`, `src/newgrf.cpp`, `src/newgrf/newgrf_act*.cpp` (start with act0, act1, act2, act8, act14).
11. `src/script/script_instance.*`, `src/script/squirrel.*`, `src/ai/ai_core.cpp`, `src/game/game_core.cpp`.
12. `src/saveload/saveload.cpp`, `saveload.h`, `afterload.cpp`, `docs/savegame_format.md`.
13. `src/network/network_command.cpp`, `network_crypto_internal.h`, `network.cpp` (`NetworkGameLoop`), `network/core/tcp_game.h`.
14. `src/blitter/base.hpp`, `src/viewport.cpp` (`ViewportDoDraw`, sort), `src/gfx_layout_icu.cpp`, `src/window_gui.h`.

---

## 15. One-paragraph mental model

**OpenTTD is a deterministic tile simulation with a command bus.** A video driver pumps `GameLoop`; in normal play `StateGameLoop` advances clocks, updates a slice of tiles selected by an LFSR, ticks vehicles (whose daily work is spread across ticks), runs towns/stations/industries/link-graph jobs, and then runs Squirrel scripts. Players, AIs and GameScripts never poke at the world directly; they submit commands. A command is tested, then executed, with cost, pause, callback and signal-buffer handling; in multiplayer the server timestamps it to a network frame broadcast to all clients so every client performs the identical transition. Because all clients simulate independently, randomness is split into game-state `_random` and cosmetic `_interactive_random`, ordering is kept stable, caches are validated, and test-runs must not persist state. Content comes from NewGRF sprite groups/callbacks and Squirrel scripts; state is persisted via chunked, versioned, compressed savegames with `AfterLoadGame` migrations; rendering is blitter-based software rasterisation over isometric viewports with a widget-tree GUI.