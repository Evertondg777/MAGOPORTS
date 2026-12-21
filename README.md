# MagoPorts

![MagoPorts launcher](media/MagoPorts.png)

**Experimental Windows fork of [VODKA 0.8.1](https://github.com/skuza-oss/vodka)** maintained by Mago. The goal is a clear 1080p picture with a 30 FPS target on a Ryzen 7 5700X, an RTX 5060 8 GB and 16 GB of system RAM.

## What changed

- Portuguese launcher with a purple sidebar, quick profiles and recent frame timing feedback.
- Custom F9 performance panel, F10 settings menu and shader preparation notices.
- The 30 FPS HD profile selects Series S, 1080p output, DLSS Balanced, full textures, Reflex and a 30 FPS cap with frame generation off. It limits optional host memory mirrors below 1 GiB of available RAM when no custom threshold is set.
- Separate launcher preferences. The first run can import existing VODKA paths, so both launchers may share saves, settings and caches. Back up those files before switching. Automatic launcher updates are disabled.

## Preview

[Settings](media/Menu-F10.png) · [Performance](media/Painel-F9.png) · [Shader preparation](media/Shaders.png)

The overlay previews use simulated values. See [measured results](BENCHMARK.md) for gameplay data.

## Build and test

This is a source-only preview. Use your own game files. No game content or Windows binaries are included. See [BUILD.md](BUILD.md) and the [release notes](RELEASE.md). The base project documentation is preserved in [UPSTREAM.md](UPSTREAM.md). Its release links refer to upstream builds.

## Credits

Based on VODKA by skuza and contributors and the LARP community. MagoPorts changes are documented in [MAGOPORTS.txt](MAGOPORTS.txt). GPL-3.0-or-later, see [LICENSE](LICENSE). Retain upstream credits, font licenses and third-party notices. Independent project, unaffiliated with Rockstar Games or Take-Two.
