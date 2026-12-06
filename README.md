<p align="center">
  <img src="assets/branding/petunia-logo-1024.png" width="160" alt="Petunia 1.0: Resonance logo">
</p>

<h1 align="center">Petunia</h1>

<p align="center">
  <strong>Internet radio on your PS5: tens of thousands of stations powered by Radio Browser, styled in Project Quicksilver obsidian glass.</strong>
</p>

<p align="center">
  <sub>Title ID <code>PPSA99017</code> · Based on <a href="https://github.com/bornaradusin/ProsperoRadio"><strong>ProsperoRadio</strong></a>, created by <strong>BlackBearReloaded</strong> and continued by <a href="https://github.com/bornaradusin"><strong>bornaradusin</strong></a></sub>
</p>

<p align="center">
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><img src="https://img.shields.io/badge/WAVE%202-INSIDER%20LIVE%20(1.0%20RESONANCE)-e82252?style=for-the-badge&labelColor=12131b" alt="Wave 2: Petunia 1.0 Resonance Live on Nightly Insider"></a>
  <a href="https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0"><img src="https://img.shields.io/badge/PUBLIC%20VIA-SOLANUM%20(~DEC%208)-924eff?style=for-the-badge&labelColor=12131b" alt="Public via Solanum ~Dec 8"></a>
  <a href="https://discord.gg/pSqgRU3YP9"><img src="https://img.shields.io/badge/NIGHTLY-DISCORD-924eff?style=for-the-badge&logo=discord&logoColor=white&labelColor=12131b" alt="Discord: join nightly"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-GPL--3.0-6b7280?style=for-the-badge&labelColor=12131b" alt="License: GPL-3.0-or-later"></a>
  <a href="https://buymeacoffee.com/oliv3rmoon"><img src="https://img.shields.io/badge/SUPPORT-BUY%20A%20COFFEE-e82252?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=12131b" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><strong>Wave 2 Insider Early Access (1.0: Resonance)</strong></a> ·
  <a href="ROADMAP.md"><strong>Release Pace &amp; Roadmap</strong></a> ·
  <a href="https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0">Get Solanum 1.0</a> ·
  <a href="https://discord.gg/pSqgRU3YP9">Join nightly</a>
</p>

> [!IMPORTANT]
> **Project Quicksilver Wave 2: Petunia 1.0: Resonance (`v1.0.0` / `01.002.000` / `PPSA99017`) is LIVE on [Nightly Insider Early Access](https://nightly-insider.nightly-ps5.workers.dev) — launching publicly 1-click inside [Solanum](https://github.com/Oliv3rmoon/Solanum) ~Dec 8!**
> Petunia 1.0: Resonance passed host/SDK verification *(physical PS5 hardware confirmation underway through Nightly Insiders)* with bounded reconnect watchdog (3 initial / 8 mid-stream retries), live ICY metadata (`Artist - Title`), smooth cosine PCM underrun recovery & clickless 20 ms volume/mute DSP (`L1`), Rest Mode quiesce & `1500 ms` post-wake auto-resume, a hardened PS5 self-updater with in-process Lapy fallback & `update-last.log`, **NightMount 2.0** X-Ray telemetry & proactive cooling, **Project Quicksilver Resonance** glass UI with reactive FFT/waveform visualizer & OLED-safe ambient screensaver, **18 offline Living Seasons**, **Jump Back In** history & custom genre collections, M3U/PLS/URL station import, **DualSense battery % HUD**, a **paired LAN phone companion**, and **one-click redacted diagnostics export**.
> **How to get it:** Verified `nightly` Discord Insiders can download `v1.0.0` (with matching GPL-3.0 Corresponding Source) today at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)**. Public release opens **1-click inside [Solanum 1.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** via `https://nightly-store.nightly-ps5.workers.dev` (~Dec 8, SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 Corresponding Source at `/v1/source/petunia/v1.0.0/`). Petunia distributes publicly through Solanum rather than as standalone GitHub binary Releases.

<p align="center"><sub>If Petunia works for you, a ⭐ on GitHub helps other PS5 owners find it.</sub></p>

---

Petunia is a native internet-radio app for the PS5, and a Nightshade app by **[Oliv3rmoon](https://github.com/Oliv3rmoon)**: browse and search the free [Radio Browser](https://www.radio-browser.info/) catalogue, keep your favourites, import custom streams, and listen using the console's native audio decoders. History and development notes live in the [changelog](CHANGELOG.md), and our official shipping schedule lives in the **[Release Pace & Roadmap](ROADMAP.md)**.

## Why Petunia

- **Thousands of stations, found fast.** Popular, Trending, Top rated, Favorites and Discover views, and search by text, country, genre, language and bitrate, with mirror failover and server-side paging.
- **A catalogue that stays.** A large SQLite catalogue and your favourites are kept on the console; a failed refresh leaves the last good catalogue untouched, so the app opens straight away offline.
- **Made for the couch.** DualSense D-pad or left stick everywhere, the PS5 keyboard for text, clickless `L1` mute and volume fade, and station names in every script (Arabic, Cyrillic, Chinese, Persian and more) with the console's own fonts and right-to-left ordering.
- **Native PS5 audio.** AAC, AAC+, and MP3 through the console's decoders, Opus through its Opus decoder, Vorbis and FLAC through bounded decoders; M3U and PLS playlists, live ICY metadata, and audio-only AAC HLS.
- **Project Quicksilver Resonance look.** Sculpted obsidian glass panels, ruby-crimson & amethyst-violet acoustic rings, FFT/waveform visualizer, OLED-safe screensaver, and the Petunia flower horn icon.
- **Seamless updates via Solanum.** Public releases install and update 1-click inside **Solanum** with SHA-256 verification while keeping `/data/petunia` untouched.

## Release Pace & Roadmap

<p align="center">
  <img src="docs/images/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

Petunia ships as **Wave 2: Media & Streaming** of the 4-wave Project Quicksilver launch, then runs on the **Monthly Media** lane (**Week 4** of the 4-week rotating drop calendar — full details in **[ROADMAP.md](ROADMAP.md)**):

| Wave / Cycle | Apps | Status / Lane |
| :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0**, **Physalis 2.0**, **Petunia 1.0: Resonance** *(this repo)* | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne**, **Mandrake 2.0: Sovereign** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |
| **Ongoing — Week 4** | **Dulcamara** *(minor)* + **Physalis** + **Petunia** | **Monthly Lane** (internet radio codecs, UI & Radio Browser polish) |

- **24–48h Emergency Hotfixes:** Out-of-band anytime for crashes, Rest Mode issues, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access (3–5 days early):** Verified `nightly` Discord Insiders receive every build at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** with matching GPL-3.0 Corresponding Source.

## Petunia and ProsperoRadio

Petunia is its own title, `PPSA99017`, so it installs **beside** ProsperoRadio (`PPSA99001`) instead of over it, and keeps its own data in `/data/petunia`. Your ProsperoRadio favourites and settings stay untouched and are not shared with Petunia. Built on ProsperoRadio `01.000.010`'s playback, catalogue, and UI foundations, Petunia adds its own identity, Project Quicksilver visual overhaul, audio/updater resilience, NightMount 2.0 integration, and 1-click Solanum distribution.

## Install

You need a PS5 with a compatible homebrew environment and title loader already set up, such as NightMount 2.0 / ShadowMountPlus. Petunia does not install or provide an exploit.

### Option A — 1-Click Inside Solanum *(Public ~Dec 8)*
1. Install **[Solanum 1.0: Herbarium + NightMount 2.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** once on your PS5.
2. Open **Solanum** → **Petunia** and select **Install**.

### Option B — Nightly Insider Early Access *(Live Today)*
1. Close Petunia if it is running.
2. Download `PPSA99017.zip` for **Petunia 1.0: Resonance** from **[nightly insider](https://nightly-insider.nightly-ps5.workers.dev)** (verified `nightly` Discord Insiders — complete GPL-3.0 Corresponding Source included).
3. Extract it on your computer, then upload the whole `PPSA99017/` folder over FTP so it ends up at `/data/homebrew/PPSA99017/` with permissions `777` recursively, and wait for the transfer to finish. Do not upload the ZIP itself.
4. Let NightMount / ShadowMountPlus discover `PPSA99017` (restart it cleanly, or restart the PS5), then launch **Petunia** and check the version on its About page.

Don't relaunch the instant you replace the app: your title loader may still have the previous folder mounted. Your catalogue, favourites and settings are in `/data/petunia`, outside the app folder, so an update keeps them.

### Updates

Public releases update 1-click inside **Solanum** via `https://nightly-store.nightly-ps5.workers.dev` (SHA-256 pinned in `Solanum-Catalog`, with public GPL-3.0 Corresponding Source at `/v1/source/petunia/<tag>/`), while Insider Early Access builds deliver matching GPL-3.0 source at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)**. Your data in `/data/petunia` is not touched.

### Where Petunia keeps its files

The app itself stays in `/data/homebrew/PPSA99017` (or wherever NightMount / ShadowMountPlus mounts it from). Everything it writes is in `/data/petunia`:

```text
/data/petunia/
├── config/     settings.txt, the favourites, the update check's state
├── catalog/    the station catalogue (rebuilt by a refresh)
└── logs/       petunia.log, update-last.log, and the previous session's
```

Without filesystem access (no resident Lapy service and no ELF loader on port 9021) the same files stay in the title's own storage, `/download0`.

## Docs

| For | Start here |
| --- | --- |
| **Listeners** | [Troubleshooting](docs/TROUBLESHOOTING.md) · [Configuration](docs/CONFIGURATION.md) · [Deployment](docs/DEPLOYMENT.md) |
| **Developers** | [Getting started](docs/GETTING_STARTED.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) · [Codec investigation](docs/CODEC_INVESTIGATION.md) |
| **Maintainers** | [Release ZIP](docs/RELEASE_ZIP.md) · [Pull request builds](docs/PULL_REQUEST_BUILDS.md) · [Presentation assets](docs/PRESENTATION_ASSETS.md) · [Contributing](CONTRIBUTING.md) |
| **Project** | [Changelog](CHANGELOG.md) · [Release Pace & Roadmap](ROADMAP.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) |

## Source & building

This public default branch is the documentation and overview landing page for Petunia. Complete matching GPL-3.0 Corresponding Source archives accompany every Insider build at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** and every public Solanum release at `https://nightly-store.nightly-ps5.workers.dev/v1/source/petunia/<tag>/`. After unpacking a release's source archive on Linux or WSL ([Getting started](docs/GETTING_STARTED.md) lists prerequisites; no proprietary SDK, system module, key, or game asset is included or fetched):

```bash
make app     # builds the complete title folder, dist/PPSA99017/
make test    # host unit tests and codec, catalogue, and update-check suites
make lint    # formatting, static analysis, metadata, and shell checks
```

## Requests, bugs and support

- **Ask for a fix or a feature:** [open an issue](https://github.com/Oliv3rmoon/Petunia/issues/new/choose), or ask in **[nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
- **Bugs in my releases:** open an issue here, with `logs/petunia.log` from `/data/petunia` (or a one-click redacted diagnostics export) if you can. Leave anything private out.
- **If my work helps you,** you can [buy me a coffee](https://buymeacoffee.com/oliv3rmoon).

## The Nightshade family

<p align="center">
  <img src="docs/images/quicksilver-family-rollout.jpg" width="100%" alt="Project Quicksilver — The Nightshade Family Rollout: all seven sculpted obsidian-glass PS5 homebrew apps">
</p>

All eight public repositories and **NightMount 2.0** by **[Oliv3rmoon](https://github.com/Oliv3rmoon)** ship under **Project Quicksilver** — one obsidian visual language, one Discord ([nightly](https://discord.gg/pSqgRU3YP9)):

| App | What it is | Wave / Status | Title ID / Role |
| --- | --- | --- | --- |
| [**Nightshade 2**](https://github.com/Oliv3rmoon/Nightshade) | Multi-system PS5 emulator hub (Switch verified on PS5; 32 in dev, 1 planned) | **Wave 4** · LIVE Insiders (Public ~Dec 10) | `PPSA99008` |
| [**Dulcamara**](https://github.com/Oliv3rmoon/Dulcamara) | 17-engine RPG, visual novel, IF & Infinity Engine hub (**3.0: Nocturne**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA75483` |
| [**Physalis**](https://github.com/Oliv3rmoon/Physalis) | Live TV, IPTV playlists, Xtream, MPEG-2 & Plex (**2.0: Lantern**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99003` |
| [**Datura**](https://github.com/Oliv3rmoon/Datura) | Moonlight PC-to-PS5 game streaming up to 4K 120 FPS (**2.0: Moonbeam**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99002` |
| [**Mandrake**](https://github.com/Oliv3rmoon/Mandrake) | PlayStation 1 emulation with SwanStation & Beetle PSX (**2.0: Sovereign**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA98510` |
| [**Solanum**](https://github.com/Oliv3rmoon/Solanum) ([catalog](https://oliv3rmoon.github.io/Solanum-Catalog/)) | Open-source PS5 homebrew store backed by 155 SHA-256-pinned apps (**1.0: Herbarium**) | **Wave 1** · **LIVE Public + Insiders** | `PPSA76526` |
| **Petunia** *(this repo)* | Native PS5 internet radio client powered by Radio Browser (**1.0: Resonance**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99017` |
| [**Belladonna 2.0**](https://github.com/Oliv3rmoon/Belladonna) | Nightshade 2's PS5 Vulkan/RADV graphics & `60 ↔ 120 Hz` pacing stack | **Wave 4** · LIVE Insiders (Public ~Dec 10) | driver library |
| **NightMount 2.0** *(bundled in Wave 1)* | Drop-in GPL-3.0 upgrade of ShadowMountPlus 1.7 with X-Ray telemetry, bounded fan cooling & auto-rescans | **Wave 1** · **LIVE Public + Insiders** | PS5 ELF daemon |

## Built on

[ProsperoRadio](https://github.com/bornaradusin/ProsperoRadio) 01.000.010, created by BlackBearReloaded and continued by bornaradusin.

## Credits

- **ProsperoRadio** was **created and written by BlackBearReloaded**, who made the app, its
  playback, catalogue and interface. All credit for the application and its development is
  theirs; they have since stepped down.
- **[bornaradusin](https://github.com/bornaradusin)** preserved ProsperoRadio when its original
  repository became unavailable, and **continues and maintains it** at
  [bornaradusin/ProsperoRadio](https://github.com/bornaradusin/ProsperoRadio), whose history this
  repository carries. You can support their work through
  [Buy Me a Coffee](https://www.buymeacoffee.com/bornaradusin).
- **[Radio Browser](https://www.radio-browser.info/)**, the free and open community catalogue that
  powers the stations, metadata, search and discovery. Thank you to its maintainers and
  contributors.
- **[Nightshade](https://github.com/Oliv3rmoon/Nightshade)**, Physalis and Datura, whose palette,
  art code and update tooling this release reuses.
- Built with the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk) by John Törnblom
  (ps5-payload-dev). Filesystem access uses [PS5-Lapy-JB-Daemon](https://github.com/ArkSama/PS5-Lapy-JB-Daemon)
  by ArkSama. Third-party components, authors and licenses are listed in
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Thanks to the testers in the nightly Discord, who asked for Petunia and try every test build.

## License

Petunia is an unofficial release. ProsperoRadio is made by BlackBearReloaded and continued by bornaradusin; neither they, Radio Browser, nor Sony endorse Petunia. It is free software under the GNU General Public License, version 3 or later, as ProsperoRadio is ([LICENSE](LICENSE)).

Copyright © 2026 BlackBearReloaded. Petunia's own changes are Copyright © 2026 Oliv3rmoon. Licensed under GPL-3.0-or-later; see [LICENSE](LICENSE). All original copyright notices and third-party acknowledgements are retained, and third-party components keep their own licenses. Complete matching Corresponding Source archives accompany every Insider build and every public Solanum release (`https://nightly-store.nightly-ps5.workers.dev/v1/source/petunia/<tag>/`).

## Disclaimer

- **No affiliation.** This is an independent homebrew project. It is not
  affiliated with, endorsed by, or sponsored by Sony Interactive Entertainment.
  "PlayStation", "PS5" and related marks are trademarks of Sony Interactive
  Entertainment Inc.
- **No proprietary material.** No Sony SDK, firmware, encryption keys or
  decrypted system modules are included.
- **Stations are not hosted here.** Radio Browser lists station metadata and
  addresses; the stations stream from their own servers.
- **No warranty.** This project is provided "as is", without warranty of any
  kind, to the extent permitted by law. See sections 15 and 16 of the GPL.
- **Use at your own risk.** Running homebrew requires a modified console, which
  may void its warranty, breach the platform's terms of service, or cause data
  loss.
- **Legal use only.** Use it only with hardware, accounts and content you own.
  This project does not support or enable piracy.

## Help it grow

Like Petunia? **[Star it](https://github.com/Oliv3rmoon/Petunia)** and **[join nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
