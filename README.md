# Stack 5150

A circuit-level model of a 120 W high-gain tube head (VST3 and standalone), built with JUCE.

## How it works

The plugin models the amplifier stage by stage, using its real component values:

- Rhythm and lead preamp paths, switched the way the amp's relays switch them
- Cascaded 12AX7 gain stages with grid current and bias shift, solved sample by sample
- Passive Low, Mid and High tone stack, solved as a circuit
- Long-tail-pair phase inverter with loop feedback, Resonance and Presence
- Four 6L6GC power tubes in push-pull

The amp runs at 4x oversampling. It processes a mono signal and sends its output to both channels.

The amp front is rendered procedurally, with no image files.

## Controls

| Control | Purpose |
|---|---|
| Rhythm Pre, Lead Pre | Preamp gain for each channel |
| Low, Mid, High | Tone stack |
| Rhythm Post, Lead Post | Output level for each channel |
| Resonance, Presence | Low and high response of the power amp |
| Channel | Selects rhythm or lead |
| Crunch | Adds gain to the rhythm channel |
| Standby, Power | Both must be on for the amp to make sound |
| Cabinet | Off, built-in cabinet filter, or a loaded impulse response |
| Load IR | Loads a WAV, AIFF or FLAC impulse response; files can also be dropped onto the amp |
| Input Cal | Sets how hot the DAW signal looks to the circuit; 0 dB means 0 dBFS = 1 V peak |

Presets are saved in `Documents/Stack 5150 Presets` and include every control and the impulse response's file path.

## Installing

Download the zip for your system from the [Releases page](https://github.com/Michael-cpp/stack-5150/releases) and unzip it.

| System | VST3 plugin | Standalone app |
|---|---|---|
| Windows | Copy `Stack 5150.vst3` to `C:\Program Files\Common Files\VST3` | `Standalone/Stack 5150.exe` |
| macOS | Copy `Stack 5150.vst3` to `~/Library/Audio/Plug-Ins/VST3` | `Standalone/Stack 5150.app` |
| Linux | Copy `Stack 5150.vst3` to `~/.vst3` | `Standalone/Stack 5150` |

Then rescan plugins in your DAW.

The builds are not code-signed yet:

- **macOS** blocks unsigned downloads. After copying, run this in Terminal once:
  ```
  xattr -cr ~/Library/Audio/Plug-Ins/VST3/"Stack 5150.vst3"
  ```
  For the standalone app, run the same command on `Stack 5150.app`.
- **Windows** may show a SmartScreen warning for the standalone app. Choose "More info", then "Run anyway".

Each zip's SHA-256 checksum is listed in `SHA256SUMS.txt` on the release.

## Building

Requires CMake 3.22 or newer, Git and a C++17 compiler. JUCE is downloaded automatically during configuration.
On Linux, install the JUCE dependencies listed in [`.github/workflows/build.yml`](.github/workflows/build.yml).

On Windows (Visual Studio):

```
cmake -S . -B build
```

On macOS and Linux (requires [Ninja](https://ninja-build.org)):

```
cmake -S . -B build -G "Ninja Multi-Config"
```

Then build:

```
cmake --build build --config Release --target Stack5150_VST3 Stack5150_Standalone
```

The plugin is written to `build/Stack5150_artefacts/Release/VST3`.

To run the checks (each exits with the number of failures):

```
cmake --build build --config Release --target ModelTest TunerTest IrTest PresetTest
build/Release/ModelTest
build/Release/TunerTest
build/IrTest_artefacts/Release/IrTest
build/PresetTest_artefacts/Release/PresetTest
```

Every push and pull request is built and checked on Windows, macOS and Linux by GitHub Actions. See [RELEASING.md](RELEASING.md) for how releases are made.

## License

Copyright (C) 2026 Michael-cpp

Stack 5150 is free software: you can redistribute it and/or modify it under the terms of the
[GNU Affero General Public License](LICENSE), version 3 or (at your option) any later version.
It is distributed in the hope that it will be useful, but without any warranty; see the license
for details.

Stack 5150 is built with [JUCE](https://juce.com), which it uses under the same license.
