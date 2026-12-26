# OpenTTD Codebase & Concepts — Diagnostic Quiz

**How to use this**

- Try it **closed-book** first: no source browser, no search, no notes.
- 74 questions, **1 point each** (full credit only if all parts of a multi-part question are right).
- Write answers in a separate file or a scratch buffer; the answer key with explanations and source references is in [`02-answer-key.md`](./02-answer-key.md).
- Suggested time: 75–90 minutes. If you are unsure, mark a guess with `?` so you can distinguish “wrong” from “lucky guess”.
- The quiz is deliberately broad rather than trivia-heavy: it tests the mental model needed to navigate and change this codebase safely.

**Scoring bands (also see the per-section diagnostic in the answer key):**

| Score | Reading |
|---:|---|
| 0–24 | New to the codebase — start with Stage 0–1 of the study plan. |
| 25–44 | Apprentice — can read code with guidance; determinism/networking/NewGRF are likely gaps. |
| 45–59 | Journeyman — solid big picture; ready to make small fixes with mentoring. |
| 60–69 | Strong — ready to target medium bugs and review with guidance. |
| 70–74 | Excellent — verify by explaining the answers against the source, then contribute/review. |

---

## Part A — Repository, architecture, build (Q1–Q9)

**Q1.** Which statement best describes OpenTTD’s high-level architecture?
- A. An entity-component-system engine with a pure data-oriented core and pluggable gameplay modules.
- B. A deterministic tile-based simulation with a central command bus, lookup tables, and per-tile/feature hook tables.
- C. A lock-step engine where the server streams full world snapshots to clients every frame.
- D. A single-threaded event loop with no separation between rendering and simulation.

**Q2.** In the CMake build, what are `openttd_lib`, `openttd`, and `openttd_test`? Why does `openttd_test` link against `openttd_lib`?

**Q3.** Name **three** code-generation/build-time tools in this repository and what each produces. (Example form: tool → output.)

**Q4.** In `StateGameLoop()` for normal play, which sequence is correct?
- A. `RunTileLoop` → `CallLandscapeTick` → `CallVehicleTicks` → AI/GameScript loop → window game-tick → news
- B. `CallVehicleTicks` → `RunTileLoop` → `CallLandscapeTick` → AI/GameScript loop → news → window game-tick
- C. `RunTileLoop` → `CallVehicleTicks` → `CallLandscapeTick` → AI/GameScript loop → window game-tick → news
- D. `CallLandscapeTick` → `RunTileLoop` → `CallVehicleTicks` → window game-tick → AI/GameScript loop → news

**Q5.** A window button handler wants to start a new game. Why does the code usually set `_switch_mode = SwitchMode::NewGame` and let `GameLoop()` call `SwitchToMode()` instead of rebuilding the whole game directly inside the button handler?

**Q6.** Match each function/concept to the source file most associated with it:
1. `GetTransportedGoodsIncome` — a. `src/landscape.cpp`
2. `RunTileLoop` — b. `src/network/network.cpp`
3. `NetworkGameLoop` — c. `src/economy.cpp`
4. `Command<...>::Post` — d. `src/command_func.h`

**Q7.** What does building with `-DOPTION_DEDICATED=ON` change? What does it *not* remove?

**Q8.** Why does `src/safeguards.h` redefine functions such as `malloc`, `strcpy`, `printf`, and `atoi` to `SAFEGUARD_DO_NOT_USE_THIS_METHOD`? What should you use instead for strings, formatting, and parsing?

**Q9.** Which of the following is **not** one of the official project goals in `CONTRIBUTING.md`?
- A. Stay faithful to original Transport Tycoon Deluxe gameplay.
- B. Improve the user interface.
- C. Allow extending gameplay through supported add-on APIs such as NewGRFs and GameScripts.
- D. Freely change core gameplay whenever a player requests it.

---

## Part B — Core types, storage, randomness (Q10–Q19)

**Q10.** A map is 1024×1024 tiles. What is the numeric `TileIndex` of tile `(x=5, y=7)`? Write the formula you used.

**Q11.** How many bytes does a tile occupy? Name the two structs used to store it, their sizes and fields, and one reason for splitting them.

**Q12.** Decode the tile `type` byte `0x5A`: give the `TileType`, the “bridge above” value, and the tropic zone. Show the bit fields.

**Q13.** What does a `Pool<Titem, Tindex, ...>` provide, and why is a `PoolItem`’s `index` `const`? What happens to indices when items are deleted, and why must you be careful with raw pointers into a pool across ticks?

**Q14.** Evaluate these expressions for `OverflowSafeInt32`:
1. `OverflowSafeInt32{INT32_MAX} + 1`
2. `OverflowSafeInt32{INT32_MIN} - 1`
3. `OverflowSafeInt32{-2} * INT32_MAX`
4. `-OverflowSafeInt32{INT32_MIN}`

**Q15.** `FlatSet` and `MultiMap` are custom containers in `src/core/`. Describe one key difference from their closest standard-library counterparts and why OpenTTD cares about that difference.

**Q16.** Explain the roles of `_random` and `_interactive_random`. Which one is allowed in simulation code, which one should not influence game state, and how does `RandomRange(limit)` avoid modulo bias?

**Q17.** How many tiles does `RunTileLoop()` process per tick on a 1024×1024 map, and how often is each tile visited? Why is tile 0 handled specially, and why use an LFSR at all?

**Q18.** Why does the code use types such as `TileIndex`, `CompanyID`, `TimerGameCalendar::Date`, and `TimerGameCalendar::Year` instead of plain integers? How do you get the underlying integer when needed?

**Q19.** `src/core/kdtree.hpp` warns that using a KD-tree in game logic can cause multiplayer desyncs. Why, and what must calling code do to stay deterministic?

---

## Part C — Commands, simulation determinism, multiplayer (Q20–Q30)

**Q20.** Describe the two calls to a command proc made by `Command<T>::Do()` when executing a command. What is the purpose of each call, and what does `InternalDoAfter()` do at top level?

**Q21.** In a debug build, a command’s test run returns success with cost 100, but its real execution returns success with cost 50. The command does not have `CommandFlag::NoTest`. What happens, and what does that indicate?

**Q22.** In a multiplayer client, what happens when the player triggers `Command<...>::Post(...)`? Contrast with `Do()` and `PostFromNet()`.

**Q23.** Why does the server delay its own player’s commands by one network frame? How is the frame number chosen?

**Q24.** A new client joins a running multiplayer game. How does it obtain the initial world state, and how does it avoid missing commands that were created while it was downloading/loading the map?

**Q25.** What is the multiplayer desync checksum in the current code, and why can a desync be detected long after its actual cause?

**Q26.** Name **four** categories of desync cause documented in `docs/desync.md`. Name two debug mechanisms/flags used to investigate them.

**Q27.** Why are command test runs especially dangerous for NewGRF persistent storage, and how does the engine prevent test-run writes from leaking into the real game? Name one other test-mode guard used by command execution.

**Q28.** What determines whether a command may execute while the game is paused? How does `Post()` handle Shift-click cost estimation and network-originated commands?

**Q29.** When the server receives a command packet from a client, name **three** validation/security checks applied before or during execution.

**Q30.** Why does `StateGameLoop()` wrap much of the normal simulation in an `AutoRestoreBackup` that sets `_current_company` to `OWNER_NONE`?

---

## Part D — Time, world, terrain, economy, cargo (Q31–Q43)

**Q31.** Which of these use **economy time** rather than calendar time: station rating updates, vehicle running costs, NewGRF snow-line variable, engine introduction dates, cargo payment transit time? Also state how long a game day is in ticks and what happens to economy months/years in “wallclock” mode.

**Q32.** Why can there be only one timer per trigger/priority (for priorities other than `None`), and why must `Priority::None` callbacks never call `Random()`?

**Q33.** Why does `RunEconomyVehicleDayProc()` process vehicle `i` when `i % 74 == date_fract`, instead of processing every vehicle every day? What else is handled in that same spread-out pass?

**Q34.** What is `TileTypeProcs`, and how does `landscape.cpp` use it? If you need to change how a railway tile behaves during the tile loop or when drawn, where do you look first?

**Q35.** In TerraGenesis Perlin (`tgp.cpp`), what is an “octave”, what does persistence/smoothness control, and which extra steps happen during `HeightMapNormalize()` before heights become tiles? What does `CalculateCoverageLine()` compute?

**Q36.** Decode the slope value `0x0C` using the `Slope` flags. What is a `Foundation` used for?

**Q37.** `CargoPacket::GetDistance(current_tile)` returns a minimum of two distances. Which two, and why? Why does a cargo packet store `periods_in_transit` separately from the current date?

**Q38.** In `GetTransportedGoodsIncome`, the “time factor” has four regimes as transit periods increase. Describe them and the overall income formula. What does `CargoClass::Express` change in the link graph routing?

**Q39.** Explain the difference between a **transfer** payment and a **final delivery** payment for cargo. What are `feeder_share`, `route_profit`, and `visual_profit` in `CargoPayment`?

**Q40.** `UpdateStationRating()` runs every 185 ticks per station. Name four inputs to the rating calculation. What happens to waiting cargo when rating is low, and what happens to very large waiting amounts even at higher rating?

**Q41.** How does a town decide whether and when to grow? Include the roles of active stations, town growth goals/funding, `grow_counter`, `growth_rate`, and the `TOWN_GROWTH_TICKS` cycle.

**Q42.** In `ProduceIndustryGoods()`, what happens on the 256-tick production boundary? How does `ChangeIndustryProduction()` differ between primary and processing industries in the original-style economy, and what happens under the smooth economy setting?

**Q43.** For CargoDist:
1. What are nodes and edges of a `LinkGraph`, and why does a `LinkGraphJob` copy the graph?
2. What is the difference between the two MCF passes’ Dijkstra annotations, and why does pass 2 not need cycle elimination?
3. What happens if a link-graph job is still running when its join date arrives?

---

## Part E — Vehicles, orders, pathfinding (Q44–Q53)

**Q44.** Describe the linked-list pointers on `Vehicle` (`next`, `previous`, `first`, `last`) and how `OrderList` sharing works. If two vehicles share an `OrderList`, what happens when one vehicle inserts an order, and how are shared-order peers linked?

**Q45.** What is the difference between `OT_GOTO_STATION`, `OT_GOTO_DEPOT`, `OT_GOTO_WAYPOINT`, `OT_LOADING`, and `OT_CONDITIONAL`? For a conditional order that compares load percentage with a comparator, when does the vehicle jump to the skip-to order?

**Q46.** Explain how a train can move more than one tile in a single game tick. Include `GetAdvanceSpeed`, `GetAdvanceDistance`, `TrainLocoHandler`, and `TrainController` in your answer.

**Q47.** Write the main ingredients of `GroundVehicle::GetAcceleration()`: how power, speed, resistance components, tractive effort, and mass combine. Why does the code need 64-bit intermediates, and what is special about Maglev?

**Q48.** How is vehicle reliability/breakdown modeled on economy days? What is the `_breakdown_chance` table indexed by, and what happens in `Reduced` breakdown mode?

**Q49.** In `CYapfBaseT::FindPath()`, what are the open and closed lists, what is stored in a node’s `cost` and `estimate`, and what is `best_intermediate_node` for? What does a debug `NOT_REACHED()` when a better path reaches a closed node tell you about the heuristic/cost model?

**Q50.** Name four cost components of rail YAPF. Why are red signals not simply “infinite cost”? What is the `rail_firstred_twoway_eol` behaviour trying to prevent?

**Q51.** Explain how a train path reservation is made and rolled back. What is a “safe waiting position”, why may a reservation target stop before the train’s destination, and what happens to any green PBS signals that were turned red during a failed reservation?

**Q52.** What is the node key for train YAPF versus road/ship YAPF? Why does the coarser key make sense for road vehicles and ships?

**Q53.** Ships use water regions in addition to tile-level YAPF. What is a water region and a water-region patch, and how does the region-level search help? When is a region invalidated?

---

## Part F — NewGRF and Squirrel scripting (Q54–Q63)

**Q54.** List the NewGRF loading stages in order. Why does loading need several passes over a GRF rather than one?

**Q55.** Match the NewGRF action numbers to their roles:
- Actions: `0x00`, `0x01`, `0x02`, `0x03`, `0x04`, `0x08`, `0x14`
- Roles: metadata; feature properties; spritesets; sprite groups; group associations; engine override; parameter descriptions.

**Q56.** What is a `ResolverObject` and what does it provide when resolving a `SpriteGroup`? What is the difference between a `DeterministicSpriteGroup`, a `RandomizedSpriteGroup`, and a `CallbackResultSpriteGroup`?

**Q57.** How does a randomized sprite group choose a result, and where do the random bits come from? Why are persistent-storage writes and random-bit updates during command test runs a desync risk?

**Q58.** What is a “static” NewGRF, and why does OpenTTD disable a static NewGRF that influences a non-static NewGRF? What error condition is this protecting against?

**Q59.** How does OpenTTD stop a Squirrel script from freezing the game? Explain the role of `script_max_opcode_till_suspend`, `Script_Suspend`, and the suspend callback. What happens when a script calls `Sleep()`? What happens when it builds a vehicle in multiplayer?

**Q60.** Why can’t the Squirrel VM state simply be dumped into the savegame? Describe what `ScriptInstance::SaveObject` serializes and the limits on types/nesting/strings. How is script data restored on load?

**Q61.** Compare an AI with a GameScript: ownership/CompanyID, how many run, where they run in multiplayer, and how `AI::GameLoop` vs `Game::GameLoop` are throttled or gated.

**Q62.** How do script commands reach clients in a multiplayer game, and why is it safe for only the server to run the Squirrel scripts?

**Q63.** A script calls `AIVehicle.BuildVehicle(...)`. In a multiplayer game, what must happen before the call returns a result, and how does `ScriptInstance` continue running after the result arrives? What is `ScriptInstance::Continue()` for?

---

## Part G — Save/load, networking, rendering, contribution (Q64–Q74)

**Q64.** What are the four savegame outer-container tags, what compression does each mean, and what is the default in this snapshot? What version is stored after the tag, and how is it encoded?

**Q65.** Name the five savegame chunk types. What is gamma/G1 encoding? What extra information does a `Table` chunk carry, and how should a patchpack name an extra field to keep savegames loadable by unpatched clients?

**Q66.** Trace the high-level load path from `SaveOrLoad()` to a playable game: what happens before chunks are loaded, what happens after chunks are loaded, and when does `AfterLoadGame()` run? What does a `SaveLoadResult::ReInit` cause `SafeLoad()` to do?

**Q67.** Describe OpenTTD’s game-connection authentication/encryption scheme: which cryptographic primitives are used, how are the two directional keys derived, how does PAKE avoid sending the password, and what does the server send to enable encryption?

**Q68.** What are `ServerFrame`, `ClientAck`, and `ServerSync` responsible for? What is the difference between `_frame_counter`, `_frame_counter_server`, and `_frame_counter_max`?

**Q69.** Two sortable parent sprites overlap in screen/world space. How does the viewport sorter decide which is drawn in front, and what is the role of child sprites? Why are ground tiles drawn before the sorted parent sprites?

**Q70.** Why does the 32bpp animated blitter keep a separate “animation buffer” of 8-bit palette indices, and what is “40bpp-anim”?

**Q71.** How does OpenTTD lay out and render text for Arabic/Hebrew or Devanagari, including shaping and bidi? Name the libraries/components involved and what each does.

**Q72.** You want to improve an English string in `src/lang/english.txt`. What should a normal PR change, and what should it **not** touch? When is the one case where you *should* update all translation files, and why? Who normally updates translations?

**Q73.** What does the repository’s AI policy say about submitting issues or pull requests? What Catch2 test executable exists, and how is it run through CMake/CTest?

**Q74.** Write a valid OpenTTD first-line commit message for: “Fix a player-visible infinite loop in YAPF, reported as issue #5926, component YAPF.” Then name the developer-facing keyword for an internal refactor and for fixing a mistake in an earlier commit that players would not notice.

---

*End of questions. Check your answers in [`02-answer-key.md`](./02-answer-key.md), then use [`03-study-plan.md`](./03-study-plan.md) to target gaps.*
