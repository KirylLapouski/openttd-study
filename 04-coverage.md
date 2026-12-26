# Investigation Coverage

This file records what was actually examined during the investigation, so the conclusions are not mistaken for a line-by-line audit of every file.

## Snapshot and method

- **Repository:** `https://github.com/openttd/openttd`
- **Commit:** `dd75c6bc3c3c935b4dbd565766572b84087e0399` (master, 2026-12-26, “Update: Translations from eints”)
- **Clone:** shallow (`--depth 1`) into `C:\Users\Computer\openttd`
- **Change policy:** no tracked files in the clone were modified. The dedicated build was done out-of-tree under WSL (`~/openttd-build`).
- **Inventory:** 1,908 files, ~926k physical lines total (including binary-ish text counts); `src/` has 1,551 files. First-party C/C++ excluding `src/3rdparty` (64 files, ~89k lines) and `src/tests` (22 files, ~3.2k lines): **1,304 files, ~388k lines**. `src/lang/english.txt` has 4,818 `STR_*` entries; there are 67 language `.txt` files.
- **Important:** I did **not** read every line of all 1,900 files. I read the top-level docs/build files, the core runtime files in substantial part, and representative or key sections of every major subsystem. Test, CI, platform and third-party code were sampled where relevant to architecture. The rest of this file makes the gaps explicit.

## Read fully or substantially (the source behind the study material)

| Area | Files / sections read |
|---|---|
| Project/process docs | `README.md`, `CONTRIBUTING.md`, `COMPILING.md`, `AGENTS.md`, `REVIEWING.md`, `CODINGSTYLE.md` (all headings + style/commit sections), `docs/desync.md`, `docs/multiplayer.md`, `docs/savegame_format.md`, `docs/linkgraph.md`, `docs/game_coordinator.md`, `docs/admin_network.md` (1–220), `docs/logging_and_performance_metrics.md`, `docs/debugging_desyncs.md`, `docs/symbol_server.md`, `docs/fonts.md`, `docs/eints.md`, `docs/compiling_lang_files.md`, `docs/directory_structure.md`, `docs/landscape.html` (1–120 + structure via field accessors). |
| Build/CI/tests | `CMakeLists.txt` (full), `cmake/SourceList.cmake`, `cmake/Options.cmake`, `src/tests/CMakeLists.txt`, `regression/CMakeLists.txt`, `regression/regression/main.nut` (1–240), `.github/workflows/ci-build.yml`, `ci-linux.yml`, `commit-checker.yml`, `src/tests/test_main.cpp`, `overflowsafe_type.cpp`, `flatset_type.cpp`, `test_network_crypto.cpp` (1–240). |
| Runtime entry | `src/openttd.cpp` (486–1382, i.e. `openttd_main` option handling through `GameLoop`). |
| Commands | `src/command.cpp` (1–422), `src/command_func.h` (full), `src/command_type.h` (1–300). |
| Tiles/world | `src/tile_type.h`, `tile_map.h`, `map.cpp`, `map_type.h`, `map_func.h` (1–300, 336–515), `landscape.h`, `slope_type.h`, `landscape.cpp` (780–899 `RunTileLoop`, 1320–1742 rivers/generation/landscape tick), `tgp.cpp` (1–250 + key function index), `heightmap.cpp` (1–260), `genworld.cpp` (1–330). |
| Core utilities | `core/bitmath_func.hpp` (1–180), `core/math_func.hpp` (1–200), `core/enum_type.hpp` (1–200), `core/strong_typedef_type.hpp` (1–180), `core/pool_type.hpp` (full), `core/pool_func.hpp` (1–180), `core/overflowsafe_type.hpp` (1–180), `core/flatset_type.hpp`, `core/multimap.hpp`, `core/kdtree.hpp` (1–140), `core/random_func.hpp/.cpp` (full), `core/backup_type.hpp`, `safeguards.h`. |
| Time | `timer/timer_game_common.h`, `timer_game_tick.h`, `timer_game_calendar.h/.cpp`, `timer_game_economy.h/.cpp`, `timer/timer.h`. |
| Cargo/economy/stations/towns/industries | `cargopacket.h` (1–340), `economy.cpp` (300–1284), `station.cpp` (1–320), `station_cmd.cpp` (3840–4409), `town.h` (388–407), `town_cmd.cpp` (880–1309, 1900–2299, 2860–3159, 3850–3979), `industry_cmd.cpp` (730–1029, 1140–1269, 2250–2679, 2880–3059), `company_type.h`, `company_base.h`, `company_cmd.cpp` (1–280). |
| Link graph / CargoDist | `linkgraph/linkgraph.h` (1–260), `mcf.h`, `mcf.cpp` (1–599), `demands.cpp` (1–280), `linkgraphschedule.cpp` (full), `linkgraphjob.cpp` (1–180). |
| Vehicles/orders | `vehicle_base.h` (1–669), `vehicle.cpp` (900–1379), `ground_vehicle.hpp` (1–280), `ground_vehicle.cpp` (full), `train.h` (1–280), `train_cmd.cpp` (4035–4357), `order_type.h` (full), `order_base.h` (1–520). |
| Pathfinding/PBS | `pathfinder/yapf/yapf.h`, `yapf_base.hpp` (1–310), `yapf_node.hpp`, `yapf_costbase.hpp`, `yapf_rail.cpp` (1–240, 540–609), `yapf_costrail.hpp` (1–260), `pbs.cpp` (1–300), `water_regions.h`, `water_regions.cpp` (1–180), `yapf_ship_regions.cpp` (1–230). |
| NewGRF | `newgrf.h` (1–260), `newgrf.cpp` (1–250 + function index), `newgrf_spritegroup.h` (1–474), `newgrf/newgrf_internal.h`, `newgrf_act14.cpp` (top), action handler index for `act0–14`. |
| Scripting | `script/script_instance.hpp` (1–260), `script_instance.cpp` (1–853), `squirrel.hpp` (1–400), `squirrel.cpp` (360–479, 520–846), `script_suspend.hpp`, `script/api/script_object.cpp` (220–368), `ai/ai_core.cpp` (full), `ai/ai_instance.cpp` (80–126), `game/game_core.cpp` (full), `game/game_instance.cpp` (70–106). |
| Saveload | `saveload/saveload.h` (1–280, 405–434), `saveload.cpp` (2180–2409, 2740–3424), `afterload.cpp` (1–180), `saveload_type.h`, `saveload_internal.h`. |
| Network/crypto | `network/network_command.cpp` (full), `network/network.cpp` (760–1349), `network/network_type.h`, `network/network_internal.h`, `network/network_crypto.h`, `network/network_crypto_internal.h`, `network/core/tcp_game.h` (1–250), key parts of `network_crypto.cpp`. |
| Rendering/UI/text/audio | `viewport.cpp` (200–560, 1050–1439, 1580–1939, 2100–2400), `sprite.cpp`, `viewport_sprite_sorter.h/.cpp`, `blitter/base.hpp`, `blitter/factory.hpp`, `blitter/32bpp_anim.hpp`, `blitter/40bpp_anim.hpp`, `spritecache.h`, `gfx_type.h` (1–300), `zoom_type.h`, `window_gui.h` (1–330), `gfx_layout.h` (1–240), `gfx_layout_icu.cpp` (1–220), `fontcache.h` (1–240), `mixer.h`, `sound/sound_driver.hpp`, `music/music_driver.hpp`, `sound.cpp` (1–240), `music.cpp` (full), `video/video_driver.hpp` (1–280), `driver.h`, `docs/fonts.md`. |
| Settings/localization/generation | `settingsgen/settingsgen.cpp` (1–200), `settings.cpp` (1–260 + key index), `settings_internal.h` (1–240), `settings_type.h` (index), `strgen/strgen.cpp` (1–240), `src/lang/english.txt` (1–70). |

## Sampled, skimmed, or consulted only where needed

- **`src/` root GUI/window files** (`*_gui.cpp`, `window.cpp`, `widget.cpp`, `smallmap_gui.cpp`, etc.): architecture and patterns understood; individual windows not read. This is the largest unread portion of first-party code.
- **Vehicle command implementations** (`roadveh_cmd.cpp`, `ship_cmd.cpp`, `aircraft_cmd.cpp` beyond function locations, most of `train_cmd.cpp`): physics/model and train tick read; type-specific state machines not read in full.
- **Most NewGRF action handlers and feature files** (`newgrf_act0_*.cpp`, `newgrf_engine.cpp`, `newgrf_station.cpp`, etc.): loader/stages/sprite groups/actions index read; individual property decoding only sampled.
- **Most `saveload/*_sl.cpp` chunk handlers and `oldloader_sl.cpp`**: architecture, format, load flow and example conversions read; individual chunk layouts not enumerated.
- **Network extras**: `network_admin.cpp`, `network_content*.cpp`, `network_coordinator.cpp`, `network_server.cpp`, `network_client.cpp`, `network_gui.cpp`, `network_stun.cpp`, `network_turn.cpp`, UDP/query code: protocol roles and docs read; implementations sampled via headers/docs, not line-by-line.
- **Rendering implementations**: 8bpp/32bpp/SSE/OpenGL/Win32/SDL video drivers, software blitter bodies, `gfx.cpp` drawing internals: interfaces/pipeline read; pixel-level implementations not read.
- **Audio**: mixer implementation, sound loaders/resamplers, MIDI decoders/drivers: interfaces and high-level flow read; implementation details not read.
- **`src/3rdparty/`**: only public interfaces/spot checks (Squirrel suspend internals, licenses mentioned in README). Not audited.
- **`src/table/` data tables, most `src/widgets/` definitions, `src/lang/*.txt` translations**: structure/size sampled; not read in full.
- **Tests/regression**: test framework and representative tests read; every test/regression script not read.

## Local build verification

To make sure the snapshot is real and buildable, I configured and built an out-of-tree dedicated build in WSL Ubuntu with `g++ 15.2` and a portable CMake 3.31.6 (system CMake/MSVC were not installed on Windows). The build directory was `/home/klapkovskiy/openttd-build`; the clone stayed untouched (`git status --short` empty). Optional libraries (zlib, liblzma, libpng, libcurl, breakpad) were absent, so configure warned and disabled those features.

**Result:** `openttd` and `openttd_test` linked successfully; running `./openttd_test` reported:

```text
Passed all 95 test cases with 2167 assertions.
```

For a full build with savegame compression/content/screenshots, install the libraries listed in `COMPILING.md` (or use VS 2022 + vcpkg on Windows). See the final section of `00-architecture-big-picture.md` or the commands in `03-study-plan.md` to reproduce.
