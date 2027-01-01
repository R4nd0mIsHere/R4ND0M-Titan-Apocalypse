# R4ND0M · Titan Apocalypse 1.1.0 Public Beta

[العربية](README-AR.md)

Titan Apocalypse is an unofficial randomizer for the PS2 version of Crash of the Titans. Its Windows app reads your own US disc image and writes a separate campaign for the PCSX2 emulator. Most small enemies become Titans, and the seed decides which species you fight, where they stand, how many come and in which waves. Your original disc image stays as it is.

This is a public beta. [Limitations](LIMITATIONS.md) says what has been played and what has not. Save inside the game often.

Start with the [Quick Start](QUICKSTART.md). The details are in [Installation](INSTALL.md) and [Troubleshooting](TROUBLESHOOTING.md).

## The main buttons

- **Generate New Campaign** builds a Titan Apocalypse campaign with a new random seed and starts it. Each campaign has its own disc of about 3.1 GiB and its own two memory cards.
- **Randomize & Keep Progress** builds a campaign with another seed and copies your memory cards to it. Save inside the game and close PCSX2 first. On the new disc choose Load Game, then Continue Story.
- **Resume Current Campaign** returns to the same disc and your newest progress. If the title screen opens, choose Load Game, then Continue Story.
- **Reference campaign** builds one fixed campaign. R4ND0M finished all 20 episodes on earlier builds of it.
- **My Campaigns** lists all your campaigns. If you delete a disc, its saves stay.

## Modes

| Mode | What it does |
|---|---|
| Original | Starts your own disc without changes. |
| Classic Randomizer | Keeps the number of enemies. Changes matching types and places. |
| Performance | Up to 5 Titans in one phase of a fight, 2 waves, normal AI. |
| Titan Remix | Up to 8 Titans in one phase, 4 waves, more aggressive AI. |
| Titan Apocalypse | Up to 10 Titans in one phase. Every seed changes species, places, number and waves. Experimental. |
| Titan Only | Tries to turn every eligible small enemy into a Titan. Experimental. |
| Custom | Uses your own settings. |

Choose a mode and a seed, then press **Generate & Play**. **Preview** shows the changes of every episode before a disc is written.

## What you can change

Open **Customize**. Each of the six options works on its own, and **All changes** returns them to the recommended setting.

| Option | What it does |
|---|---|
| Enemy types | The seed picks the species of every fight. All 12 Titan species of the game can appear. |
| Enemy places | Moves enemies to checked places in the same arena, only trades the original places, or keeps everybody in place. |
| Additional enemies inside fights | 0 to 100%. They never count toward the story. |
| Distribution between fights | Moves some enemies to another fight of the same episode. |
| Reinforcement waves | Changes the number of waves and who comes in each one. |
| Enemy strength | Changes the health, damage and stun resistance of each species. Experimental and off in the recommended setting. |

The protection is always on. It covers memory, the story route, scenes, hidden idols, challenge rooms, bosses and the limits of the game engine. An arena that allows no safe change stays as it was, so some fights look alike.

**Enemies & Titans** sets how often each enemy appears, and its health, damage and range. **Episodes** has settings for a single episode. **Advanced** has the aggression. All of these are experimental.

The same seed, settings and app version give the same campaign. Share the seed and the settings with friends, but never the disc.

## Saving

Choose Save and Exit in the game and wait until the save is finished. A checkpoint alone is not a permanent save. Then close PCSX2, and next time press **Resume Current Campaign**.

Everything of yours is in the `private` folder. The memory cards are in `private/randomizer/play/Randomized`, in the folder of the campaign, under `PCSX2/memcards`. Back up this folder after PCSX2 is closed, and keep both cards together. Never load an emulator state on another disc.

## Two players

Connect two controllers. In **Settings** open the controllers of the campaign. In PCSX2 set Controller Port 2 to DualShock 2 and map it. Start the campaign and press Start on the second controller. Only a short session was tested.

## Privacy

The app works without an internet connection and without an account. It contacts GitHub only when you check for updates, or if you turn on the check at startup. Your saves, seeds and settings stay on your computer. The app also makes some small pictures and a list of places for enemies from your own disc. They stay on your computer too.

## More

[Updates](UPDATES.md) · [Changelog](CHANGELOG.md) · [Licence](LICENSE.md) · [Credits and third-party notices](THIRD-PARTY.md) · [Report a problem](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/issues)

---

**Created by R4ND0M** · [Official Creator Profile](https://solo.to/r4nd0m) · Copyright © 2027 R4ND0M · All rights reserved. · Unofficial fan-made modification.

**تطوير R4ND0M** · [الحساب الرسمي للمطور](https://solo.to/r4nd0m) · جميع الحقوق محفوظة · تعديل غير رسمي من تطوير المعجبين
