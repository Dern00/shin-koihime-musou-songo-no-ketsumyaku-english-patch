![Bloodline of Son Go English logo and key visual](banner.png)

# Shin Koihime † Musou -Kakumei- Songo no Ketsumyaku English Patch

An unofficial English translation of *Bloodline of Son Go* (真・恋姫†夢想-革命- 孫呉の血脈), the second game in BaseSon’s *Shin Koihime † Musou -Kakumei-* trilogy for Windows.

**v1.1 · English patch for the main campaign, character episodes, battles, and Extras**

**Base game only.** The separately distributed Append (add-on) content was not translated and is not included in this patch.

[![Download v1.1](download.svg)](https://github.com/Dern00/shin-koihime-musou-songo-no-ketsumyaku-english-patch/releases/download/v1.1/Shin_Koihime_Musou_Songo_no_Ketsumyaku_English_Patch_v1.1.zip)

## Hotfix for the official Ver. 2.0 game update

If you use BaseSon’s official Ver. 2.0 update, **keep `update01.int`, `update04.int`, and `update05.int` in the game folder**. The hotfix preserves unlimited camp visits and the settings reset fix. Gallery is available from the start. Use **Unlock All** in the lower left to show all pictures and scenes, then turn it off to return to the entries you’ve earned.

[Download the Ver. 2.0 hotfix (62.3 KiB)](https://github.com/Dern00/shin-koihime-musou-songo-no-ketsumyaku-english-patch/releases/download/v1.1/SonGo_English_v1.1_Official_Ver2.0_Hotfix.zip) · [SHA-256 checksum](https://github.com/Dern00/shin-koihime-musou-songo-no-ketsumyaku-english-patch/releases/download/v1.1/SonGo_English_v1.1_Official_Ver2.0_Hotfix.zip.sha256)

1. Close the game and launcher. Install the full v1.1 English patch first if you haven’t already.
2. In the folder containing `songo.exe`, back up the full English `update99.int` (716,227,354 bytes) outside the game folder. **Rename the copy in the game folder to `update98.int`.** If that name is already in use, check which mod supplied it before proceeding.
3. Copy the small `update99.int` from the hotfix ZIP into the game folder. Keep both English archives alongside the official files.
4. To update the English manual, back up `html/manual/html/playguide.html` and copy the hotfix’s `html` folder into the game folder. Launch the game normally.

**Your folder should look like this**

Look for these two English patch archives in the folder containing `songo.exe`.

```text
update98.int    Full English patch (renamed)    716,227,354 bytes
update99.int    Ver. 2.0 compatibility hotfix   59,509 bytes
```

[Installation](#installation) · [Existing saves](#existing-saves) · [Removing the patch](#removing-the-patch) · [Report an issue](https://github.com/Dern00/shin-koihime-musou-songo-no-ketsumyaku-english-patch/issues)

[First game in the trilogy · Souten no Haou English Patch](https://github.com/Dern00/shin-koihime-musou-souten-no-haou-english-patch) | [Third game in the trilogy · Ryuuki no Taibou English Patch](https://github.com/Dern00/shin-koihime-musou-ryuuki-no-taibou-english-patch)

## What’s new in v1.1

This release aligns names, places, titles, and battle terminology across the trilogy. Deployment screens and battlefield tooltips now fit the revised skill names and their morale costs. The illustrated manual uses the updated terms. Players upgrading from v1.0.12 can extract the full ZIP over their existing installation and continue from their saves.

## Features

- English dialogue and narration throughout the 16-chapter campaign, camp episodes, *Otome Story*, and *The False Prophet*. Characters use their Japanese names.
- English lettering in illustrated scenes and their Gallery stills.
- Localized battle briefings, formations, deployment menus, tutorials, combat dialogue, and victory and defeat artwork.
- English launcher, title art, menus, settings, map labels, Gallery, and illustrated manual.
- Story text wraps for Gradient, Classic, and Panel dialogue boxes. Longer voiced passages use smaller lettering where needed to keep the spoken line together. The backlog and combat dialogue have their own wrapping.
- English subtitles for the next-game preview, including overlapping voices. The opening and ending movies retain their original credits.

## Requirements

An installed copy of the original Japanese Windows base game that already launches on your PC. This patch targets the base game.

## Installation

1. Close the game and launcher. Back up your game folder and saves.
2. Download the **v1.1 patch ZIP** using the button above.
3. Extract its contents into the folder containing `songo.exe` and `bootmenu.exe`. Keep the `config`, `fonts`, and `html` folders in place and accept file replacements.
4. If you use the official Ver. 2.0 update, apply the [Ver. 2.0 hotfix](#hotfix-for-the-official-ver-20-game-update) before launching. Open `bootmenu.exe` and choose **Launch Game**. Choose **Manual** to open the English guide. For a separate installation, run its own `songo.exe` directly.

The game uses Meiryo when available and automatically loads the bundled M PLUS 1p Regular and Bold otherwise. Keep `SonGoFonts.dll` and the `fonts` folder beside `songo.exe`.

## Existing saves

The patch uses the original save folder. Existing saves can be loaded after installation. Skip Read follows your existing read progress across passages that now fit in one box. The launcher retains the Japanese product name so it can find the registered installation.

## Removing the patch

To undo only the hotfix, close the game and launcher, move the small `update99.int` out of the game folder, and rename the full English `update98.int` back to `update99.int`. Restore the backed-up manual page if you replaced it.

Close the game and launcher. Restore your backed-up game folder, or reinstall the Japanese game into an empty folder. The game stores saves separately.

## Verification and feedback

The release includes a SHA-256 checksum. The [validation notes](VALIDATION.md) cover route progression, saves, text layout, battles, and Gallery playback. The [release metadata](RELEASES.json) identifies the exact download.

For a bug report, include the patch version, chapter or menu, and how to reproduce the issue. A short quote or screenshot helps identify a dialogue problem.

## Credits

Original game, story, artwork, music, and branding by **BaseSon** and their respective creators. M PLUS 1p is distributed under the SIL Open Font License, included in `fonts/OFL.txt`.
