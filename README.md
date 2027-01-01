![Titan Apocalypse, an unofficial fan-made modification for the PS2 version of Crash of the Titans. Created by R4ND0M.](images/banner.png)

# R4ND0M — Titan Apocalypse

**Created by R4ND0M** · [Official Creator Profile](https://solo.to/r4nd0m) · Unofficial fan-made modification · [العربية](README.ar.md)

Play the 20 episodes of Crash of the Titans (PS2) with new fights every time. Titan Apocalypse is a Windows app. It reads your own US disc image and writes a separate campaign for the PCSX2 emulator. Most small enemies become Titans, and a seed decides which species you fight, where they stand, how many come and in which waves.

## [Download 1.1.0 Public Beta](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2)

New here? The [beginner's guide](docs/GUIDE.md) explains every step from the download to your first campaign. Short answers are in [Questions and answers](docs/FAQ.md).

> [!IMPORTANT]
> The download contains the app only. It has no game, BIOS or emulator. You need your own US disc (SLUS-21583) and the BIOS of your own PS2.

## What it does

- **Six independent options.** Enemy types, enemy places, additional enemies, distribution between fights, reinforcement waves and enemy strength.
- **All 20 episodes and all 12 Titan species.** Protection for memory, story, scenes, hidden idols, challenge rooms and bosses is always on. A fight that allows no safe change stays as it was.
- **Your own seeds.** The same seed, settings and app version give the same campaign. Preview the changes of every episode before a disc is written.
- **Independent campaigns.** Every campaign has its own disc, two memory cards and saves. **Resume Current Campaign** continues from your newest progress. **Randomize & Keep Progress** copies your cards to a new seed.
- **Fine tuning.** Change how often each enemy appears, and its health, damage, range and aggression. Experimental.
- **Graphics.** Vulkan or Direct3D 12, from 1× to 8× resolution.
- **English and Arabic.** The whole app works in both languages, offline and without an account.

## Pictures

| | |
|---|---|
| ![Play page with the modes and the seed](images/home-en.png) | ![Customize page with the six options](images/customize-en.png) |
| ![First start: select the disc, the emulator and the BIOS](images/setup-en.png) | ![The same app in Arabic](images/home-ar.png) |

## Requirements

| Item | Needed |
|---|---|
| System | Windows x64. Tested on Windows 11 |
| Runtimes | [.NET 10 Desktop Runtime x64](https://dotnet.microsoft.com/download/dotnet/10.0) and [Node.js 24 x64](https://nodejs.org/en/download) |
| Emulator | [PCSX2](https://pcsx2.net/downloads) for Windows. Tested with 2.8.2 |
| Game | Your own US disc of Crash of the Titans for PS2 as an unmodified ISO file |
| BIOS | From your own PS2 |
| Free space | 4 GiB for each campaign |

4K and HD textures are optional. The guide also lists [what is recommended, and what has been tested](docs/GUIDE.md#what-you-need).

## Quick start

1. Download `R4ND0M-1.1.0-beta.2-win-x64-player.zip` from the [release page](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2) and compare its SHA-256 with the value there.
2. Extract the whole ZIP into a short folder such as `D:\R4`.
3. Open `Start R4ND0M.cmd`. If a runtime is missing, it shows the official link.
4. Select your ISO file, PCSX2 and your BIOS, then press **Generate New Campaign**.

All 22 steps with pictures are in the [beginner's guide](docs/GUIDE.md). The [player guide](docs/README-EN.md) explains every mode and option.

## This is a beta

R4ND0M finished Episodes 1, 5, 7, 10, 14, 17, 18, 19 and 20 on new campaigns, each on its own, and all 20 episodes on earlier builds of the reference campaign. The game did not freeze in the sessions on new campaigns. Nobody has played Episodes 3, 4, 6, 8, 9, 12, 13, 15 and 16 on a new campaign yet, or the whole story in one run. Two players were tried only in a short session, and a second Windows PC has not been tested. Read [what was tested, and the limits](docs/LIMITATIONS.md), and save inside the game often.

## Updates

The app can check this page for updates, but only when you ask it to or turn the check on. It installs nothing without your consent, checks the digital signature of R4ND0M first, and keeps the previous version. Your campaigns and saves stay as they are. More is in [Updates](docs/UPDATES.md).

## Help

- [Beginner's guide](docs/GUIDE.md) and [Questions and answers](docs/FAQ.md)
- [When something goes wrong](docs/GUIDE.md#when-something-goes-wrong) and the short [troubleshooting table](docs/TROUBLESHOOTING.md)
- [Report a problem](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/issues/new/choose). Please do not attach the game, a BIOS, saves or log files.
- [Changelog](docs/CHANGELOG.md)

## Rights

Copyright © 2027 R4ND0M. All rights reserved. The app has a [personal, non-commercial licence](LICENSE.md). This repository holds the official downloads and documents. The source code is not public.

This is an unofficial fan project. Crash of the Titans, its characters, names, artwork and other assets belong to their rights holders. They take no part in this project and have not approved it, and R4ND0M claims no ownership of any of them. The campaign discs that the app writes contain your copy of the game, so keep them for yourself. See [credits and third-party notices](docs/THIRD-PARTY.md).
