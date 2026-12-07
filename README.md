<p align="center">
  <img src="./banner.svg" alt="Retro Packer: pack retro ROMs into single offline HTML files, powered by EmulatorJS and compiled with Hooah" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aciderix/portable-retro-games"><img src="https://img.shields.io/badge/original-aciderix%2Fportable--retro--games-22d3ee?style=for-the-badge&labelColor=0b1220" alt="Original repo"></a>
  <a href="https://github.com/sirgijoe/hooah"><img src="https://img.shields.io/badge/written%20in-Hooah%20%E2%86%92%20C11-4ade80?style=for-the-badge&labelColor=0b1220" alt="Written in Hooah"></a>
  <img src="https://img.shields.io/badge/license-MIT-f1f5f9?style=for-the-badge&labelColor=0b1220" alt="MIT License">
  <a href="https://github.com/sirgijoe/hooah-retro-rom-packer/releases"><img src="https://img.shields.io/github/downloads/sirgijoe/hooah-retro-rom-packer/total?style=for-the-badge&labelColor=0b1220&color=22d3ee" alt="Downloads"></a>
</p>

# Portable Retro Game Packer (Hooah Port)

**Original project & credit:** [aciderix/portable-retro-games](https://github.com/aciderix/portable-retro-games) by **aciderix** (MIT License).  
**Hooah rewrite:** [sirgijoe](https://github.com/sirgijoe/hooah)

A native Windows CLI port written in [Hooah](https://github.com/sirgijoe/hooah) (`.hua` → C11) that packages retro game ROMs into **self-contained, 100% offline HTML files** powered by [EmulatorJS](https://emulatorjs.org/).

## Why This Exists

The original Python tool in [aciderix/portable-retro-games](https://github.com/aciderix/portable-retro-games) already worked great. We built this port out of appreciation for that project and to use it as a real-world, non-trivial benchmark for two things:
1. **Testing the Hooah language & model**: Seeing how well Hooah handles a multi-layered CLI utility (argument parsing, file I/O, extension/system lookup, Base64 ROM encoding, EmulatorJS WASM core caching, and standalone HTML generation).
2. **Comparing Hooah vs. Python speed**: Measuring the native C11-compiled Hooah binary against the original Python script on the exact same ROM packaging tasks.

## Benchmarks (Python Original vs. Hooah Port)

| ROM | Python Original | Hooah Port |
|---|---:|---:|
| Burger Time (24 KB, NES) | 0.17 s | 0.03 s |
| Super Mario Bros. (40 KB, NES) | 0.16 s | 0.03 s |
| The Black Bass (131 KB, NES) | 0.15 s | 0.03 s |
| Paperboy 2 (512 KB, SNES) | 0.17 s | 0.04 s |
| Super Mario Kart (512 KB, SNES) | 0.15 s | 0.04 s |

Across these five ROMs, the compiled Hooah port runs **3.75× to 5.67× faster** than the Python original (**375% to 567% speed**, finishing in **18% to 27%** of the time).

## Features
- **Single-file offline output**: Embeds `emulator.min.js`, `emulator.min.css`, the system's WASM core (`<core>-wasm.data`), and the Base64-encoded ROM with `fetch` and `XMLHttpRequest` interceptors.
- **30 retro systems**: Auto-detects NES, SNES, GB/GBC/GBA, N64, NDS, Genesis, SMS, Game Gear, Atari 2600/7800/Lynx/Jaguar, PlayStation, PC Engine, C64, Amiga, ZX Spectrum, Amstrad CPC, Arcade (CPS1/CPS2/FBNeo/MAME), DOOM, and more.

## Usage

```cmd
retro_packer.exe <rom-file> [--system <id>] [--title <name>] [--output <out.html>]
retro_packer.exe --list
```

On the first run for a system, `retro_packer.exe` downloads and caches `emulator.min.js`, `emulator.min.css`, and `<core>-wasm.data` under `retro-packer/cores/` (relative to the folder you run it from) for offline reuse.

## Build & Test (Hooah)

Needs the [Hooah](https://github.com/sirgijoe/hooah) compiler (`hua`) and a C compiler.
```cmd
hua.cmd test pack_game.hua
hua.cmd build pack_game.hua retro_packer.exe
```

## License

MIT License — see [LICENSE](./LICENSE). Original `portable-retro-games` concept and EmulatorJS offline-interception pattern by **aciderix** ([aciderix/portable-retro-games](https://github.com/aciderix/portable-retro-games)).

### Note on bundled emulator cores

This repo is MIT, but the EmulatorJS files and emulator cores that the tool downloads and embeds in your HTML keep their own licences (several cores, such as fceumm, are GPL). Check them before redistributing a packed game page.
