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
  <a href="https://github.com/Oliv3rmoon/Petunia/releases"><img src="https://img.shields.io/badge/UPCOMING-1.0%20RESONANCE-e82252?style=for-the-badge&labelColor=12131b" alt="Upcoming release: 1.0 Resonance"></a>
  <a href="https://discord.gg/pSqgRU3YP9"><img src="https://img.shields.io/badge/NIGHTLY-DISCORD-924eff?style=for-the-badge&logo=discord&logoColor=white&labelColor=12131b" alt="Discord: join nightly"></a>
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><img src="https://img.shields.io/badge/NIGHTLY-INSIDER-e82252?style=for-the-badge&labelColor=12131b" alt="nightly insider"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-GPL--3.0-6b7280?style=for-the-badge&labelColor=12131b" alt="License: GPL-3.0-or-later"></a>
  <a href="https://buymeacoffee.com/oliv3rmoon"><img src="https://img.shields.io/badge/SUPPORT-BUY%20A%20COFFEE-e82252?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=12131b" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <a href="https://github.com/Oliv3rmoon/Petunia/releases"><strong>Releases page (1.0 Resonance coming soon)</strong></a> ·
  <a href="https://discord.gg/pSqgRU3YP9">Join nightly</a>
</p>

> [!IMPORTANT]
> **Project Quicksilver Public Rollout — Petunia 1.0: Resonance (`PPSA99017`) is launching publicly alongside Nightshade 2.**
> Petunia has no published binary release yet; **Petunia 1.0: Resonance (`01.002.000`)** will be its first public drop on [GitHub Releases](https://github.com/Oliv3rmoon/Petunia/releases) (complete with `PPSA99017.zip`, `SHA256SUMS`, and its matching GPL Corresponding Source archive). Currently in active development *(physical PS5 verification pending)* with stream reconnect & ICY metadata hardening, clickless audio fade recovery, Rest Mode auto-resume, a hardened PS5 self-updater, **NightMount 2.0** X-Ray telemetry integration, **Project Quicksilver Glass** visuals with reactive FFT/waveform visualizer & OLED-safe ambient screensaver, **18 offline Living Seasons**, **Jump Back In** history & custom genre collections, M3U/PLS/URL station import, **DualSense battery % HUD**, a **paired LAN phone companion**, and **one-click redacted diagnostics export**.

<p align="center"><sub>If you're excited for Petunia, a ⭐ on GitHub helps other PS5 owners find it.</sub></p>

---

Petunia is a native internet-radio app for the PS5, and a Nightshade app by **[Oliv3rmoon](https://github.com/Oliv3rmoon)**: browse and search the free [Radio Browser](https://www.radio-browser.info/) catalogue, keep your favourites, import custom streams, and listen using the console's native audio decoders. History and development notes live in the [changelog](CHANGELOG.md).

## Why Petunia

- **Thousands of stations, found fast.** Popular, Trending, Top rated, Favorites and Discover views, and search by text, country, genre, language and bitrate, with mirror failover and server-side paging.
- **A catalogue that stays.** A large SQLite catalogue and your favourites are kept on the console; a failed refresh leaves the last good catalogue untouched, so the app opens straight away offline.
- **Made for the couch.** DualSense D-pad or left stick everywhere, the PS5 keyboard for text, and station names in every script (Arabic, Cyrillic, Chinese, Persian and more) with the console's own fonts and right-to-left ordering.
- **Native PS5 audio.** AAC, AAC+, and MP3 through the console's decoders, Opus through its Opus decoder, Vorbis and FLAC through bounded decoders; M3U and PLS playlists, ICY metadata, and audio-only AAC HLS.
- **Project Quicksilver Resonance look.** Sculpted obsidian glass panels, ruby-crimson & amethyst-violet acoustic rings, and the Petunia flower horn icon.
- **Updates from its own releases.** Checks this repository for newer full releases, shows release notes, and installs with **Update now** after verifying `PPSA99017.zip` against `SHA256SUMS`.

## Petunia and ProsperoRadio

Petunia is its own title, `PPSA99017`, so it installs **beside** ProsperoRadio (`PPSA99001`) instead of over it, and keeps its own data in `/data/petunia`. Your ProsperoRadio favourites and settings stay untouched and are not shared with Petunia. Built on ProsperoRadio `01.000.010`'s playback, catalogue, and UI foundations, Petunia adds its own identity, Project Quicksilver visual overhaul, audio/updater resilience, NightMount 2.0 integration, and independent GitHub releases.

## Install *(once 1.0 Resonance publishes)*

You need a PS5 with a compatible homebrew environment and title loader already set up, such as NightMount / ShadowMountPlus. Petunia does not install or provide an exploit.

1. Close Petunia if it is running.
2. From the [Releases page](https://github.com/Oliv3rmoon/Petunia/releases), download `PPSA99017.zip`.
3. Extract it on your computer, then upload the whole `PPSA99017/` folder over FTP so it ends up at `/data/homebrew/PPSA99017/`, and wait for the transfer to finish. Do not upload the ZIP itself.
4. Let NightMount / ShadowMountPlus discover `PPSA99017` (restart it cleanly, or restart the PS5), then launch **Petunia** and check the version on its About page.

Don't relaunch the instant you replace the app: your title loader may still have the previous folder mounted. Your catalogue, favourites and settings are in `/data/petunia`, outside the app folder, so an update keeps them.

### Updates

Once per launch Petunia asks GitHub for the newest release of [Oliv3rmoon/Petunia](https://github.com/Oliv3rmoon/Petunia/releases) that is not a pre-release. When it is newer than the one installed and carries `PPSA99017.zip` and `SHA256SUMS`, the app offers **Update now**, **What's new** and **Skip**; **Update now** downloads the ZIP, checks it against `SHA256SUMS`, and replaces the app's files once it has closed. Your data in `/data/petunia` is not touched. It needs filesystem access (a resident Lapy service, or the console's payload loader on port 9021); otherwise update by copying the folder as above. Test builds are pre-releases, so the app never offers them: install those by hand.

### Where Petunia keeps its files

The app itself stays in `/data/homebrew/PPSA99017` (or wherever NightMount / ShadowMountPlus mounts it from). Everything it writes is in `/data/petunia`:

```text
/data/petunia/
├── config/     settings.txt, the favourites, the update check's state
├── catalog/    the station catalogue (rebuilt by a refresh)
└── logs/       petunia.log and the previous session's
```

Without filesystem access (no resident Lapy service and no ELF loader on port 9021) the same files stay in the title's own storage, `/download0`.

## Docs

| For | Start here |
| --- | --- |
| **Listeners** | [Troubleshooting](docs/TROUBLESHOOTING.md) · [Configuration](docs/CONFIGURATION.md) · [Deployment](docs/DEPLOYMENT.md) |
| **Developers** | [Getting started](docs/GETTING_STARTED.md) · [Architecture](docs/ARCHITECTURE.md) · [Testing](docs/TESTING.md) · [Codec investigation](docs/CODEC_INVESTIGATION.md) |
| **Maintainers** | [Release ZIP](docs/RELEASE_ZIP.md) · [Pull request builds](docs/PULL_REQUEST_BUILDS.md) · [Presentation assets](docs/PRESENTATION_ASSETS.md) · [Contributing](CONTRIBUTING.md) |
| **Project** | [Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md) · [Third-party notices](THIRD_PARTY_NOTICES.md) |

## Source & building

This public default branch is the documentation and overview landing page for Petunia. Complete matching GPL Corresponding Source archives ship alongside every binary release on [GitHub Releases](https://github.com/Oliv3rmoon/Petunia/releases). After unpacking a release's source archive on Linux or WSL ([Getting started](docs/GETTING_STARTED.md) lists prerequisites; no proprietary SDK, system module, key, or game asset is included or fetched):

```bash
make app     # builds the complete title folder, dist/PPSA99017/
make test    # host unit tests and codec, catalogue, and update-check suites
make lint    # formatting, static analysis, metadata, and shell checks
```

## Requests, bugs and support

- **Ask for a fix or a feature:** [open an issue](https://github.com/Oliv3rmoon/Petunia/issues/new/choose), or ask in **[nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
- **Bugs in my releases:** open an issue here, with `logs/petunia.log` from `/data/petunia` if you can. Leave anything private out.
- **If my work helps you,** you can [buy me a coffee](https://buymeacoffee.com/oliv3rmoon).

## The Nightshade family

<p align="center">
  <img src="docs/images/quicksilver-family-rollout.jpg" width="100%" alt="Project Quicksilver — The Nightshade Family Rollout: all seven sculpted obsidian-glass PS5 homebrew apps">
</p>

All eight public repositories and **NightMount 2.0** by **[Oliv3rmoon](https://github.com/Oliv3rmoon)** are upgrading together under **Project Quicksilver** — one obsidian visual language, one Discord ([nightly](https://discord.gg/pSqgRU3YP9)):

| App | What it is | Title ID / Role |
| --- | --- | --- |
| [**Nightshade 2**](https://github.com/Oliv3rmoon/Nightshade) | Multi-system PS5 emulator hub (**Switch runs on PS5 today**; 31 systems in development, 2 planned). | `PPSA99008` |
| [**Dulcamara**](https://github.com/Oliv3rmoon/Dulcamara) | RPG Maker 2000/2003 & Ren'Py visual novel player — **Dulcamara 3.0: Nocturne** upcoming. | `PPSA75483` |
| [**Physalis**](https://github.com/Oliv3rmoon/Physalis) | Live TV, IPTV playlists, Xtream, MPEG-2, and Plex — **Physalis 2.0: Lantern** upcoming. | `PPSA99003` |
| [**Datura**](https://github.com/Oliv3rmoon/Datura) | Moonlight PC-to-PS5 game streaming up to 4K 120 FPS — **Datura 2.0: Moonbeam** upcoming. | `PPSA99002` |
| [**Mandrake**](https://github.com/Oliv3rmoon/Mandrake) | PlayStation 1 emulation with SwanStation & Beetle PSX — **Mandrake 2.0: Sovereign** upcoming. | `PPSA98510` |
| [**Solanum**](https://github.com/Oliv3rmoon/Solanum) ([catalog](https://oliv3rmoon.github.io/Solanum-Catalog/)) | Open-source PS5 homebrew store backed by 154 SHA-256-pinned apps — **Solanum 1.0: Herbarium** upcoming. | `PPSA76526` |
| **Petunia** *(this repo)* | Native PS5 internet radio client powered by Radio Browser — **Petunia 1.0: Resonance** upcoming. | `PPSA99017` |
| [**Belladonna 2.0**](https://github.com/Oliv3rmoon/Belladonna) | Nightshade 2's PS5 Vulkan/RADV graphics and frame-pacing stack. | driver library |
| **NightMount 2.0** *(coming with Nightshade 2)* | Drop-in GPL-3.0 Nightshade Edition upgrade of ShadowMountPlus 1.7 with X-Ray telemetry, bounded fan cooling, and home-screen forwarders *(PS5 verification pending)*. | PS5 ELF daemon |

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
  art code and GitHub update check this release reuses.
- Built with the [PS5 Payload SDK](https://github.com/ps5-payload-dev/sdk) by John Törnblom
  (ps5-payload-dev). Filesystem access uses [PS5-Lapy-JB-Daemon](https://github.com/ArkSama/PS5-Lapy-JB-Daemon)
  by ArkSama. Third-party components, authors and licenses are listed in
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Thanks to the testers in the nightly Discord, who asked for Petunia and try every test build.

## License

Petunia is an unofficial release. ProsperoRadio is made by BlackBearReloaded and continued by bornaradusin; neither they, Radio Browser, nor Sony endorse Petunia. It is free software under the GNU General Public License, version 3 or later, as ProsperoRadio is ([LICENSE](LICENSE)).

Copyright © 2026 BlackBearReloaded. Petunia's own changes are Copyright © 2026 Oliv3rmoon. Licensed under GPL-3.0-or-later; see [LICENSE](LICENSE). All original copyright notices and third-party acknowledgements are retained, and third-party components keep their own licenses. Binary releases on GitHub Releases are accompanied by their matching complete Corresponding Source archives.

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
