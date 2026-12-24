# Development Guide

This guide describes how to build and test the code in this repository as it is currently
committed. Commands are taken from the files in the tree (`tests/CMakeLists.txt`,
`sources/CMakeLists.txt`, `hosts/electron/package.json`, `.github/workflows/ci.yml`); anything
that could not be confirmed from those files is marked as unverified.

License terms for this repository are in [../LICENSING.md](../LICENSING.md) and
[../LICENSE](../LICENSE). Preserve existing copyright and license notices in any file you edit.

## Repository layout

| Path | Purpose |
| :--- | :--- |
| `sources/` | Firmware source and the standalone desktop (SDL2) CMake project (`sources/CMakeLists.txt`) |
| `tests/` | Host-side doctest suite (separate CMake project, `tests/CMakeLists.txt`) |
| `hosts/electron/` | Electron desktop shell for Windows handhelds; see `hosts/electron/README.md` |
| `tools/` | Helper scripts: `crc.py` (firmware image CRC patch) and `fonts/` (font import scripts, see `tools/fonts/README.md`) |
| `usermanual/` | User manual sources and `build.sh` (built with the external `picosite` tool, see `usermanual/Readme.md`) |
| `LICENSES/` | Full license texts |
| `.github/workflows/ci.yml` | GitHub Actions CI |

There is no top-level `CMakeLists.txt`. `tests/` and `sources/` are configured independently.

## Host tests

Prerequisites: CMake 3.13 or newer, a C++20 compiler, and optionally Ninja. CI runs on
`ubuntu-latest` after installing:

```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
  build-essential \
  cmake \
  ninja-build \
  libsdl2-dev \
  libasound2-dev
```

The targets in `tests/CMakeLists.txt` declare no linked libraries, so as configured the test
binaries need only the C/C++ toolchain. `libsdl2-dev` and `libasound2-dev` are installed by CI
and are kept in the list for parity, not because the test targets currently link them.

Configure and build from the repository root:

```bash
cmake -S tests -B build_tests -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build_tests -j $(nproc) \
  picoTracker_tests \
  picoTracker_launchpad_tests \
  picoTracker_boundary_tests \
  picoTracker_instr_import_e2e_tests
```

Without Ninja, drop `-G Ninja` and use
`cmake --build build_tests --target picoTracker_tests picoTracker_launchpad_tests picoTracker_boundary_tests picoTracker_instr_import_e2e_tests`.

Run each test executable directly. There is no CTest registration (`enable_testing`/`add_test`
are not used), and each executable returns a non-zero exit code on failure:

```bash
./build_tests/picoTracker_tests
./build_tests/picoTracker_launchpad_tests
./build_tests/picoTracker_boundary_tests
./build_tests/picoTracker_instr_import_e2e_tests
```

See [../tests/README.md](../tests/README.md) for what each target covers and for doctest
filtering flags. `tests/README.md` also shows how to build inside `tests/build`.

## Desktop backend (SDL2)

`sources/CMakeLists.txt` is a standalone CMake project. Its `BUILD_DESKTOP` option defaults to
`ON` and produces the `picoTrackerAdvance` executable.

```bash
cmake -S sources -B build_desktop -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DSDL2_DIR=/path/to/SDL2-development-package
cmake --build build_desktop --target picoTrackerAdvance
```

`SDL2_DIR` is a cache variable. If `-DSDL2_DIR` is not passed, it defaults to the `SDL2_DIR`
environment variable (empty if that is unset, in which case you must provide the path). The
desktop branch expects a MinGW-style SDL2 development package laid out as
`<SDL2_DIR>/include` for headers and `<SDL2_DIR>/lib/libSDL2.a` plus `libSDL2main.a` for
libraries, and it links Windows system libraries (`mingw32`, `winmm`, `imm32`, `version`,
`ole32`, `oleaut32`, `setupapi`). As written it targets a Windows MinGW x86_64 build; building
it on Linux or with MSVC is not configured in this tree and is unverified.

## Electron host

`hosts/electron/` is an Electron shell that starts the desktop backend and streams frames from
it over stdio. See [../hosts/electron/README.md](../hosts/electron/README.md) for the input
mapping and architecture.

From `hosts/electron/`:

```bash
npm install
npm start        # electron .
npm run dist     # electron-builder --win portable, output in dist/
```

The host launches `picoTrackerAdvance.exe` with `--electron-bridge` from `backend/` inside
`hosts/electron/` in development, or from the packaged `resources/backend` directory. The
`dist` script packages `hosts/electron/backend` via `extraResources`, so that directory must
contain `picoTrackerAdvance.exe` (built from `sources/` as above) before packaging. The exact
Node.js version and the MinGW toolchain used to produce a working `picoTrackerAdvance.exe`
are not pinned in this tree and are unverified here.

The shell writes its launch diagnostics to `picoTracker-launch.log` inside Electron's per-user
`userData` directory (`app.getPath('userData')`), falling back to
`<os.tmpdir()>/picotracker-advance/` if that path is unavailable. The directory is created if
missing.

## Continuous integration

`.github/workflows/ci.yml` runs a single `test` job on `ubuntu-latest`. It triggers on:

- pushes to `feat/desktop-sdl2-adapter`, `main`, and `master`
- pull requests
- manual dispatch (`workflow_dispatch`)

The job checks out with submodules, installs the apt packages listed above, configures
`tests/` into `build_tests` with CMake and Ninja in Release mode, builds all four test
targets, and runs each test executable in its own step.

## Hardware firmware build

Setting `-DBUILD_DESKTOP=OFF` in `sources/CMakeLists.txt` selects the STM32 hardware build
instead of the desktop build. That branch expects the `arm-none-eabi-` toolchain on `PATH`,
CMake 3.22 or newer, and a Python 3 interpreter (`Adapters/adv/CMakeLists.txt` calls
`find_package(Python3 REQUIRED COMPONENTS Interpreter)`). As post-build steps of that target,
objcopy generates `<name>.bin` and `tools/crc.py` patches the firmware length and CRC32 into
`<name>.bin` and `<name>.elf`.

Flashing, image packaging, and release steps are not documented anywhere in this snapshot, so
they are not described here.

## Scripts and manual

- `tools/crc.py <name>`: patches the `.firmware_info` section of `<name>.bin` and `<name>.elf`.
  It is invoked automatically by the hardware firmware build and is not needed for host tests
  or the desktop build.
- `tools/fonts/`: Python scripts that convert PNG font sheets to C headers, plus source SVGs;
  see `tools/fonts/README.md`.
- `usermanual/`: the manual site and PDF are built with the external `picosite` binary
  (`usermanual/build.sh` and `usermanual/Readme.md`).
