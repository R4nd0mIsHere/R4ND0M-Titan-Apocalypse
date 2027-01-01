# Questions and answers

[Beginner's guide](GUIDE.md) · [Download](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2) · [العربية](FAQ-AR.md)

These answers are about version 1.1.0 Public Beta. What we have not tested is named as such.

## The mod

### What is R4ND0M?

R4ND0M is the creator of this project. **R4ND0M — Titan Apocalypse** is an unofficial fan-made randomizer for the PS2 version of Crash of the Titans. It is a Windows app that builds new versions of the campaign from your own copy of the game. Most small enemies become Titans, and a seed decides which enemies you meet, where they stand, how many come and in which waves.

### Is the original game required?

Yes. You need your own US disc as an ISO file and the BIOS of your own PS2. The download contains neither of them, and we do not say where to get them online.

### Which game version is supported?

Only the US version for PS2 with the serial SLUS-21583, as an unmodified ISO file of 3,280,273,408 bytes. Other regions and the versions for other consoles do not work.

### Is PCSX2 required?

Yes. The app starts every campaign in PCSX2, and version 2.8.2 is the one we tested. A real PlayStation 2 and other emulators have not been tested.

### Does it work offline?

Yes. You need the internet only to download the programs and when you look for an update. The app needs no account and sends no saves, seeds or settings.

### Is online multiplayer supported?

No.

### Can I play local cooperative mode?

The two-player mode of the original game is still there. Connect two controllers, set Controller Port 2 to DualShock 2 and press Start on the second one. We have tested only a short session, and nobody has played a whole episode of a new campaign with two players yet.

## Campaigns and saves

### Can I use a different seed?

Yes. Write your own text of up to 80 characters or press **Random seed**. The same seed, settings and app version always give the same campaign.

### Can I create multiple campaigns?

Yes, as many as your drive can hold. Every campaign has its own disc and its own two memory cards. **My campaigns** lists them all.

### Will my original ISO be modified?

No. The app only reads it and writes every campaign to a new file.

### Will my original saves be affected?

No. The app uses its own folder for every campaign and does not open the memory cards of your own PCSX2. It reads only the controller mapping there.

### Can I continue an existing campaign?

Yes. Press **Resume Current Campaign**, or choose another one in **My campaigns**. **Randomize & Keep Progress** copies your progress to a campaign with new enemies. The app cannot import a save of the original game.

## Your PC

### Is a controller required?

No, but we recommend one. A keyboard works, and you can choose the keys in PCSX2.

### Does the mod support 4K?

Yes, as an option. "6× 4K" draws the game at about 4K, and the range goes from 1× to 8×. We measured the normal 30 frames per second at 6× in two still scenes on one strong PC. A long fight at 4K has not been tested. Choose the resolution that your computer runs at full speed.

### How much storage is required?

About 3.1 GiB for each campaign that you keep. Have 4 GiB free before you build one. Your own ISO file takes another 3.1 GiB, and the app itself about 1 MB. You can keep the campaigns on another drive.

### Why does Windows or my antivirus warn me?

The program has no Windows publisher certificate, so Windows does not know the publisher. Compare the checksum with the release page first. Leave your protection on. If it blocks a file, stop and [report it](GUIDE.md#a-warning-from-your-antivirus).

## Help

### How do I update the mod?

Press **Updates**, then **Check for Updates**. The app asks the official GitHub page, checks the digital signature and the checksum, and installs a new version only with your consent. Your campaigns, saves and settings stay, and you can go back to the previous version. There is no newer version at the moment.

### What should I do if the game freezes?

Note the seed, the episode and the place. Close PCSX2, start the campaign from **My campaigns** and choose Load Game. If it stops at the same place again, try 1× resolution, or use **Randomize & Keep Progress** for other enemies with the same progress. Please report it too. The game did not freeze while R4ND0M played the new campaigns, but that covers only [part of the episodes](LIMITATIONS.md).

### How do I report a bug?

Use the [report form](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/issues/new/choose). It asks for the version, the seed, the episode, what happened and your PC. Do not attach the game, a BIOS, saves or log files. A [list to copy](GUIDE.md#report-a-problem) is in the guide.

## The project

### Is this an official product?

No. It is a fan project. Crash of the Titans and its characters belong to their rights holders. They take no part in this project and have not approved it.

### Is it finished?

No, it is a beta. On new campaigns R4ND0M finished Episodes 1, 5, 7, 10, 14, 17, 18, 19 and 20, each on its own. Episodes 3, 4, 6, 8, 9, 12, 13, 15 and 16 have not been played there yet, nor has the whole story in one run. The full list is in [what was tested, and the limits](LIMITATIONS.md).

### Was AI used?

Yes. The code was written with the AI coding assistants Claude Code (Anthropic) and OpenAI Codex (OpenAI). They also helped with the drawings, the texts and the checks. R4ND0M directed the design and tested the game.

### Is the source code public?

No. This page holds the download and the documents. The [licence](../LICENSE.md) allows personal, non-commercial use.

---

**Created by R4ND0M** · [Official Creator Profile](https://solo.to/r4nd0m) · Copyright © 2027 R4ND0M · All rights reserved. · Unofficial fan-made modification.

**تطوير R4ND0M** · [الحساب الرسمي للمطور](https://solo.to/r4nd0m) · جميع الحقوق محفوظة · تعديل غير رسمي من تطوير المعجبين
