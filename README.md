# picoTracker Advance Firmware

This repository holds source code releases of the picoTracker Advance firmware. The firmware started as a modified version of [LittleGPTracker](https://littlegptracker.com/) but has now diverged in many areas and added alot of new and improved functionality. It implements a user interface similar to the refined track-by-joypad software [*littlesounddj*](http://www.littlesounddj.com/).

Each new stable release is added as a snapshot commit to this repository.

Please start a new Discussion to report a bug or submit a feature request.

##  Modified Firmware Disclaimer

The source code in this repository is provided for informational and educational
purposes for picoTracker Advance owners.

You may use it to build modified ("third-party") firmware for the Advance at your
own risk. Third-party firmware is not recommended, certified, or supported by
xiphonics, and is maintained solely by its publisher. Anyone who builds, installs,
or uses third-party firmware — whether the publisher or any Advance owner — does so
entirely at their own risk and accepts full responsibility for any loss of data,
damage to the Advance, or damage to devices connected to or operated with it.
xiphonics does not certify, or support third-party firmware.


## Firmware Features

* Sample, Synth and MIDI instruments
* MIDI control surfaces
* MIDI clock and transport
* 8 channel mixer
* Master Reverb and Delay effects
* Custom UI colour themes
* Remote UI Display via USB

Per project:
* 8 song channels
* 255 chains
* 255 phrases
* 32 tables
* 64 instruments
* 256 samples

The Advance uses a STM32 microcontroller and has the following hardware:

* Headphone/Lineout
* TRS MIDI In & Out, USB Device and Host MIDI In/Out
* 720x720 4in LCD display
* 64MB of Ram
* MicroSD card slot for project & sample library storage and firmware upgrades 
* USB-C for Device and Host MIDI and charging

## Advance

The picoTracker Advance model was launched in November 2025 and has significantly upgraded hardware over the original RP2040 based "pico v2" model including hi-dpi screen, line-input, internal mic and a speaker. See [here for more information](https://xiphonics.com/products/picotracker).

## MANUAL

Head over to the [User Manual](https://manual.xiphonics.com/)

## Remote UI

The [remote UI client app is available here](https://ui.xiphonics.com/) and its [git repo is here](https://github.com/xiphonics/picotracker_client).

## Get involved!

Discussion of the Advance and its firmware happens on [Discord](https://discord.gg/F9nhkd7qj2)

## Development

See [the development docs](docs/DEV.md) for repository layout, prerequisites, build and test commands, the Electron host, and continuous integration.

## Development & Testing

### Doctest C++ Test Suite
The firmware includes a unit testing suite using `doctest`, covering instrument voice pipelines, MIDI routing, phrase sequencing, and table processing. The host tests are a standalone CMake project in `tests/`; this snapshot has no root `CMakeLists.txt`. From the repository root:

```bash
cmake -S tests -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
ninja -C build -j $(nproc) picoTracker_tests picoTracker_launchpad_tests picoTracker_boundary_tests picoTracker_instr_import_e2e_tests
./build/picoTracker_tests
./build/picoTracker_launchpad_tests
./build/picoTracker_boundary_tests
./build/picoTracker_instr_import_e2e_tests
```
> The commit that added the `picoTracker_tests` suite reports 502 test cases and 144,919 assertions running in about 2.5 seconds on host systems. See [tests/README.md](tests/README.md) for target descriptions and doctest filters.

### Automated CI
Continuous integration runs on GitHub Actions. The workflow in `.github/workflows/ci.yml` triggers on pushes to `feat/desktop-sdl2-adapter`, `main` and `master`, on pull requests, and on manual dispatch. It installs the Linux build dependencies, configures `tests/` with CMake and Ninja in Release mode, builds all four host test targets, and runs each test executable.

## License

This repository is under mixed licensing. New original contributions are licensed under GPL-3.0-only unless stated otherwise. Inherited material from the public picoTracker v2.3.0 baseline retains its BSD-3-Clause license, and third-party components retain their own terms. See [LICENSING.md](LICENSING.md) for the scope of each license, [LICENSE](LICENSE) for the original notice and the third-party component inventory, and the [LICENSES](LICENSES) directory for full license texts.
