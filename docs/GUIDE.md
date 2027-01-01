# Beginner's guide

[Questions and answers](FAQ.md) · [Download](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2) · [العربية](GUIDE-AR.md)

This guide goes from the download to your first campaign, one step at a time. You do not need Visual Studio or any programming knowledge. Button names are written the way they appear in the app, version 1.1.0 Public Beta.

**On this page:** [What you need](#what-you-need) · [Programs and official links](#programs-and-official-links) · [Step by step](#step-by-step) · [When something goes wrong](#when-something-goes-wrong) · [Report a problem](#report-a-problem)

## What you need

### Mandatory

| Item | Needed |
|---|---|
| Windows | 64-bit Windows for x64 processors |
| Game | Your own US disc of Crash of the Titans for PS2, serial SLUS-21583, as an unmodified ISO file of 3,280,273,408 bytes. Other regions and other consoles do not work |
| BIOS | A BIOS file from your own PS2 |
| Emulator | PCSX2 for Windows x64 |
| .NET | .NET 10 Desktop Runtime x64 |
| Node.js | Node.js 24 or later, x64 |
| Free space | 4 GiB for each campaign. A finished campaign takes about 3.1 GiB. The app itself takes about 1 MB |
| Input | A keyboard, or a controller that PCSX2 supports |

### Recommended

- **Windows 11 and PCSX2 2.8.2.** This is what we tested.
- **A controller.** The game was made for one.
- **A computer that meets the [requirements of PCSX2](https://pcsx2.net/docs/setup/requirements).** We have not established a minimum processor or graphics card for this mod.

### Optional

- **4K.** The setting "6× 4K" needs a stronger graphics card. The fights are the same at every resolution, so choose the one that your computer runs at full speed.
- **HD textures.** They need a PCSX2 texture pack for this game that you already have, as PNG files in `private/PCSX2/textures/SLUS-21583/replacements` inside the app folder. The mod contains no textures and does not link to any.
- **A second controller** for the local two-player mode of the game.
- **More space.** Plan another 4 GiB for every further campaign that you want to keep.

### Tested and not tested

| Tested | Not tested |
|---|---|
| Windows 11, on one PC with an NVIDIA graphics card | Windows 10, Windows on Arm, a second PC, AMD or Intel graphics |
| PCSX2 2.8.2, .NET 10, Node.js 24 | Newer versions of these programs |
| Normal speed, 30 frames per second, in two still scenes: Vulkan at 1×, 2×, 4× and 6×, Direct3D 12 at 1× and 2× | 3×, 5× and 8×, Direct3D 12 above 2×, a long fight at 4K |
| This version: first setup, two campaigns built, start, resume and the update check | HD textures with this version |
| A short session with two players | Two real controllers for a whole episode |

PCSX2 and Node.js still run on Windows 10, but Microsoft lists .NET 10 only for the long-term Enterprise and IoT editions of Windows 10. On our test PC the app used up to 1.1 GB of memory while it built a campaign, and the emulator used 0.8 to 1.2 GB. Which episodes have been played is written in [what was tested, and the limits](LIMITATIONS.md).

## Programs and official links

| Program | Official page | What to take |
|---|---|---|
| R4ND0M — Titan Apocalypse | [Release page](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2) | `R4ND0M-1.1.0-beta.2-win-x64-player.zip` |
| PCSX2 | [pcsx2.net/downloads](https://pcsx2.net/downloads) | The stable version for Windows, as **Installer** |
| .NET 10 Desktop Runtime | [dotnet.microsoft.com](https://dotnet.microsoft.com/download/dotnet/10.0) | Under ".NET Desktop Runtime", the Windows installer for **x64** |
| Node.js | [nodejs.org](https://nodejs.org/en/download) | Version **24**, the Windows Installer for **x64** |
| Visual C++ runtime | [learn.microsoft.com](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) | PCSX2 needs it. The installer of PCSX2 brings it along, so you need this page only for the portable version |

Take these programs only from these pages. We do not link to the game or to a BIOS. Both must come from your own disc and your own console.

## Step by step

### Prepare your PC

**1. Download R4ND0M.** Open the [release page](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2) and click `R4ND0M-1.1.0-beta.2-win-x64-player.zip` under "Assets". You need no account. GitHub also lists "Source code" there. That is only a copy of these documents, not the app.

Check the file before you use it. Open the folder with the download, right-click an empty place, choose **Open in Terminal** and run this line:

```powershell
Get-FileHash .\R4ND0M-1.1.0-beta.2-win-x64-player.zip -Algorithm SHA256
```

The result must be `7c1d2700432ceede76d146097c17bcf936a1b1d20489601baf4d7de4a169106a`. Capital and small letters make no difference. If the value is another one, delete the file and download it again from the official page.

**2. Extract the ZIP.** Right-click the file, choose **Extract All…** and enter the folder from step 3. Do not open the app from inside the ZIP.

**3. Choose the folder.** Take a short folder on a local drive, such as `D:\R4` or `C:\Games\R4`. Avoid Program Files, temporary folders and folders that a cloud service keeps in sync. The app stores your campaigns and saves in this folder too, and each campaign is a file of about 3.1 GiB. A very long folder name can stop PCSX2 from saving its resume state.

**4. Install the two runtimes.** Install .NET 10 Desktop Runtime x64 and Node.js 24 x64 from the pages above. Keep the suggested settings and folders. If the Node.js installer offers extra tools for native modules, leave that box empty. The app does not need them.

**5. Install PCSX2.** Run the installer and keep **Standard Installation**. Then open PCSX2 once and go through its setup wizard. You may leave the pages **BIOS Image** and **Game Directories** empty and answer the question with Yes, because the app asks for these files itself. On the page **Controller Setup** press **Automatic Mapping** under Controller Port 1 and choose your controller. Finish the wizard and close PCSX2.

The app copies this controller mapping into every new campaign. It keeps all other emulator settings of a campaign separate, so there is nothing else to set up in PCSX2.

**6. Prepare your BIOS.** PCSX2 cannot start a game without a BIOS, and the BIOS has to come from your own PS2. The [PCSX2 guide to the BIOS](https://pcsx2.net/docs/setup/bios) shows how to copy it. Keep the file in a folder that you can find again. The app lists files that end in `.bin` or `.rom`. If your file ends in `.rom0`, make a copy of it and change the ending of the copy to `.bin`.

**7. Prepare your ISO file.** Copy your own US disc to an ISO file. The [PCSX2 guide to discs](https://pcsx2.net/docs/setup/dumping) shows how. Right-click the finished file and open **Properties**. The size must be 3,280,273,408 bytes. You select this file in step 9. The app only reads it and never changes it.

### First start

**8. Open the app.** Double-click `Start R4ND0M.cmd` in the extracted folder. If a runtime is missing, the starter names it and offers to open the official page. A small text window stays open behind the app. Leave it open while you use the app.

Windows may say that the publisher is unknown, because the program has no Windows publisher certificate. Go on only if the checksum in step 1 was right. If your security program blocks a file, stop, leave the protection on and [report it](#report-a-problem).

**9. Set up the game once.**

![First start with the buttons Select ISO, Select PCSX2 and Select BIOS](../images/setup-en.png)

- **English** or **العربية** at the top changes the language at any time.
- **Select ISO** takes your file from step 7. The app reads the whole file to check it, so wait a moment.
- **Select PCSX2** takes the file `pcsx2-qt.exe`. After a standard installation it is in `C:\Program Files\PCSX2`. If the line **Emulator** already shows it, the app has found it by itself.
- **Select BIOS** takes your file from step 6.
- **Choose storage** is optional. It keeps campaigns and saves on another drive. Use it before your first campaign, then close the app and open it again.

After a choice the app shows its Settings page, which has the same three buttons. When all three files are there, press **Back to play**.

**10. Controller or keyboard.** If you mapped your controller in step 5, there is nothing left to do.

- **To change it later:** open **Settings**, go to **Controllers** and press **Selected campaign**. This button works as soon as you have a campaign. PCSX2 opens with the settings of that campaign. Choose Settings → Controllers there, set up Controller Port 1 and close PCSX2.
- **Keyboard:** a new campaign uses the keys that PCSX2 shows under Settings → Controllers. If you never opened PCSX2, it uses these keys instead:

  | Button | Key | Button | Key |
  |---|---|---|---|
  | Cross | X | Start | Enter |
  | Circle | C | Left stick | W A S D |
  | Square | Z | Directional buttons | Arrow keys |
  | Triangle | T | Shoulder buttons, right stick | None, add them in PCSX2 |

- **Two players:** in the same PCSX2 window set Controller Port 2 to DualShock 2 and map the second controller. In the game press Start on it.

**11. Graphics.** Open **Settings** and go to **Graphics**. Choose **Vulkan** or **Direct3D12** and an **Internal resolution**. Start with 2×, and take 1× on a slower PC. **HD textures** stays grey until a texture pack is there. **Fullscreen** is off at first. Your choice applies the next time the game starts.

Would you like to test PCSX2, the BIOS and the controller first? **Play Original** on the Play page starts your own disc without any change.

### Make a campaign

**12. Create a new campaign.** Press **Generate New Campaign** on the **Play** page. This is the quickest way. The app picks a random seed, builds a Titan Apocalypse campaign and starts it. Continue with step 16. To choose the mode, the seed or the options yourself, use steps 13 to 15.

![The Play page with the modes and the seed](../images/home-en.png)

**13. Choose a seed.** The seed decides which enemies you meet in the whole campaign. Choose a mode on the Play page, for example **Titan Apocalypse**. Then write your own text of up to 80 characters into the box **Seed**, or press **Random seed**. The same seed, settings and app version always give the same campaign, so you can share a seed with friends.

**14. Choose what changes.** Press **Customize**.

![The Customize page with the six options](../images/customize-en.png)

| Option | What it does |
|---|---|
| Enemy types | The seed picks the species of every fight |
| Enemy places | Moves enemies to checked places in the same arena, only trades the original places, or keeps everybody in place |
| Additional enemies inside fights | From 0 to 100%. They never count toward the story |
| Distribution between fights | Moves some enemies to another fight of the same episode |
| Reinforcement waves | Changes the number of waves and who comes in each one |
| Enemy strength | Changes health, damage and stun resistance of each species. Experimental, and off at first |

**Preview seed** shows the changes of every episode before anything is written. **All changes · experimental** brings back the recommended setting.

The pages **Enemies & Titans**, **Episodes** and **Advanced** hold finer settings: how often each enemy appears, its health, damage and range, settings for a single episode, and the aggression. They are experimental. For your first campaign you can leave them as they are.

**15. Build the game.** Press **Generate & Play**. The bar at the bottom shows the progress. **Cancel generation** stops the build during the first two thirds of it.

![A campaign is being built](../images/building-en.png)

The first time, the app also measures places for enemies from your disc. This took about 20 seconds on our test PC and happens only once. Without it, the game opened about 25 seconds after the click. A slower PC or drive needs longer. **Generate** builds a campaign without starting it. If a build fails or you cancel it, your earlier campaigns stay as they were.

### Play

**16. Start and play.** PCSX2 opens by itself with your campaign. If the game asks to format the new, empty memory card, choose YES. If a card could already hold progress, choose NO. Only one PCSX2 window can be open at a time.

**17. Save.** Choose **Save and Exit** inside the game and wait until the save is finished. A checkpoint alone is not a permanent save. Then close PCSX2. In addition, F1 saves the state of the emulator and F3 loads it. Such a state works only with the same campaign and the same version of PCSX2, so always save inside the game too.

**18. Continue.** Open the app and press **Resume Current Campaign**. It returns to your newest progress. If the title screen opens, choose Load Game, then Continue Story.

**19. Make another campaign.** Press **Generate New Campaign** again, or choose another seed. Every campaign has its own disc and its own two memory cards, so one never touches the progress of another. **My campaigns** lists them all.

![The list of campaigns](../images/campaigns-en.png)

There you can start or select a campaign, read its details, copy its settings into the editor or delete its disc. The saves of a deleted disc stay. The selected campaign cannot be deleted.

**20. New enemies, same progress.** Save inside the game and close PCSX2. Then press **Randomize & Keep Progress** on the Play page. The app builds a Titan Apocalypse campaign with another seed and copies both memory cards to it. Your old campaign and its cards stay. On the new disc choose Load Game, then Continue Story.

**21. Update the app.** Save inside the game and close PCSX2. Press **Updates**, then **Check for Updates**. "You are up to date." means that there is nothing newer. If there is a new version, read the notes and press **Download and Install Update**. The app checks the digital signature of R4ND0M and the checksum before it installs anything, and it keeps the previous version. Your campaigns, saves and settings stay. Nothing is installed without your consent. The manual way is in [Updates](UPDATES.md).

**22. When something does not work,** look for your problem in the next section. Before you delete or move anything, close PCSX2 and make a copy of the folder `private`. It holds your campaigns and saves. If you chose another place for them, copy the folder `TitanApocalypseData` there.

## When something goes wrong

### Something is missing at the start

- **"Missing requirements"** names .NET 10 Desktop Runtime or Node.js 24. Install the x64 version from the official page with the suggested folder, then open `Start R4ND0M.cmd` again. The ordinary .NET Runtime is not enough. It has to be the **Desktop** Runtime.
- **"Missing … Extract the complete ZIP"** means that files are not there. Extract the whole ZIP again.

### PCSX2 is not accepted or not found

- **"Select pcsx2-qt.exe for Windows x64."** Choose the program file `pcsx2-qt.exe` itself, not a shortcut, an installer or a 7z file.
- **"PCSX2 is missing."** You moved, removed or replaced PCSX2. Open **Settings**, press **Select PCSX2** and choose it again.
- **"Close PCSX2 before launching another session."** Another PCSX2 window is still open. Save and close it.

### The ISO file is refused

**"This disc does not match the supported original US revision."** The app accepts only an unmodified copy of the US disc with 3,280,273,408 bytes. Files from another region, compressed files such as CHD or CSO, patched files and campaigns that the app built cannot be the source. If the size is right and the file is still refused, clean the disc and copy it again.

### The BIOS is missing or refused

- **"Select a valid BIOS dump from your PS2."** Choose the main BIOS file of 1 to 8 MB, not the small files that were saved with it.
- **The file is not listed.** The window shows only `.bin` and `.rom`. See step 6 for a file that ends in `.rom0`.
- **"BIOS missing."** The file was moved or deleted. Open **Settings** and choose it again.

### There is not enough space

**"Insufficient storage"** or **"The drive filled up while writing."** No unfinished disc is kept. Free 4 GiB, delete the disc of a campaign that you no longer play in **My campaigns**, or press **Choose storage** in Settings and choose a folder on another local drive. After a change of storage, close and open the app. Keep the old folder, because the earlier campaigns stay there.

### A campaign cannot be built

- **"Another campaign is being generated."** Wait until it is done. If the PC was switched off during a build, start a new one. The app removes the unfinished copy by itself.
- **"Windows refused to write to the campaign library."** Use a folder that you may write to, such as `D:\R4`, or read the notices of your security program.
- **The measured places do not match.** Install Node.js 24 x64 and try again. If it happens again, report the version of Node.js.
- **"The written disc did not match your original."** Try again. If it happens again, check the storage drive for errors.

Your other campaigns stay as they were in all these cases.

### The controller does not react as expected

- **Nothing happens.** Connect the controller before you start the game. Open **Settings → Controllers → Selected campaign** and map Controller Port 1 in PCSX2.
- **The second controller does nothing.** Set Controller Port 2 to DualShock 2 in the same window and map its buttons.
- **A second player joins and copies every move.** A program such as DS4Windows shows one controller twice. Close it, or set Controller Port 2 to Not Connected.

### The game is slow

- 30 frames per second is the normal speed of this game.
- Set the **Internal resolution** to 1×, turn **HD textures** off and try the other one of Vulkan and Direct3D12.
- Close other programs that use the graphics card. More advice is in the [performance guide of PCSX2](https://pcsx2.net/docs/troubleshooting/performance).
- A slow motion of one or two seconds in a fight is part of the original game.

### Saves and resume

- **The game starts from the beginning.** Choose Load Game in the game. Check in **My campaigns** that the right campaign is selected. Each one has its own cards.
- **Resume opens the title screen.** The app found no matching emulator state, or the memory card is newer, so it starts from the card. Choose Load Game, then Continue Story.
- **Saving fails, or no memory card is found.** The loaded emulator state does not match the card, so PCSX2 disconnected the card to protect it. Close PCSX2, start the campaign from **My campaigns** and choose Load Game.

### The update does not work

**"Update failed."** Your installed version stays and keeps working. Check your connection and your free space, and try again later. If it still fails, download the player ZIP from the [release page](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/releases/tag/v1.1.0-beta.2) and follow the manual way in [Updates](UPDATES.md). The app refuses a file whose signature or checksum is wrong. Never take an update from another site or a private message.

### A warning from your antivirus

Leave your antivirus and Windows security on, and do not add an exception because someone tells you to.

1. Compare the checksum from step 1 with the release page. If it is different, delete the file.
2. If it is the same, stop anyway and [report](#report-a-problem) the name of the security program, its version and the exact message.
3. You can also send the file to the maker of your security program for a check. Microsoft has a [page for this](https://www.microsoft.com/en-us/wdsi/filesubmission).

We do not call a warning a false alarm before someone has checked it.

### The game freezes

1. Wait a moment. Short stops and slow motion can be part of the game.
2. Write down the seed, the episode and the place.
3. Close PCSX2. Start the campaign from **My campaigns**, choose Load Game, then Continue Story.
4. Does it stop at the same place again? Try 1× resolution. If that does not help, **Randomize & Keep Progress** gives you other enemies with the same progress.
5. Please report it. This is a beta, and your report helps to find the cause.

## Report a problem

Use the [report form](https://github.com/R4nd0mIsHere/R4ND0M-Titan-Apocalypse/issues/new/choose). It needs a free GitHub account. You can copy this list:

```text
App version:            1.1.0 Public Beta
Seed and mode:
Settings I changed:
Episode and place:
What happened:
How it can be repeated:
PCSX2 version:
Graphics:               Vulkan or Direct3D12, resolution, HD textures on or off
Speed in PCSX2:
Windows version:
Processor and graphics card:
Security program:       only for a warning, with the exact message
```

Do not attach the game, a BIOS, saves or log files. Log files can contain your Windows user name. Look at a picture before you send it, because a folder name can also show your user name.

---

R4ND0M — Titan Apocalypse is an unofficial fan project for your own copy of the game. The makers and rights holders of Crash of the Titans, PlayStation, PCSX2, .NET and Node.js take no part in it.

**Created by R4ND0M** · [Official Creator Profile](https://solo.to/r4nd0m) · Copyright © 2027 R4ND0M · All rights reserved. · Unofficial fan-made modification.

**تطوير R4ND0M** · [الحساب الرسمي للمطور](https://solo.to/r4nd0m) · جميع الحقوق محفوظة · تعديل غير رسمي من تطوير المعجبين
