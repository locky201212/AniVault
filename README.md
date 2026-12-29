<p align="center"><img src="AniVault.png" width="88" alt="AniVault cottage icon"></p>

<h1 align="center">AniVault for Mac</h1>

<p align="center"><strong>Keep your anime in folders. Pick up where you left off.</strong></p>

<p align="center">Turn a folder on your Mac, SD card or external drive into a browsable anime library.<br>Find a season, check the audio languages and press play. No server or account needed.</p>

<p align="center"><a href="https://github.com/locky201212/AniVault/releases/download/v0.6.2/AniVault-0.6.2-arm64.dmg"><strong>Download for Mac ↓</strong></a> &nbsp; · &nbsp; <a href="https://github.com/locky201212/AniVault/releases/download/v0.6.2/AniVault-Sample.zip">Try two sample clips</a> &nbsp; · &nbsp; <a href="https://github.com/locky201212/AniVault/releases/tag/v0.6.2">Release notes</a></p>

<p align="center"><sub>Apple silicon &nbsp; · &nbsp; macOS 14 or later &nbsp; · &nbsp; Public beta 0.6.2 &nbsp; · &nbsp; <a href="#getting-started">Installation notes</a></sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="Library-Night.webp">
  <source media="(prefers-color-scheme: light)" srcset="Library-Day.webp">
  <img src="Library-Day.webp" width="100%" alt="AniVault library showing series artwork, audio languages, season counts, watch progress and a button to resume the selected episode">
</picture>

<p align="center"><a href="Library-Day.webp">Day mode with mini player</a> &nbsp; · &nbsp; <a href="Library-Night.webp">Night mode</a></p>

## 41 series. 652 episodes. One SD card.

Take *The Misfit of Demon King Academy* in the library above. There are 37 files across two seasons. One click shows the English and Japanese audio tags and a button to resume episode 3.

Expand a series to browse individual episodes, filter by genre or press <kbd>⌘</kbd> + <kbd>L</kbd> to jump straight to a title.

- **Sub or dub?** See audio track counts and language tags before you play. Expand a season to spot episodes with different tracks.
- **Different names for the same show?** Optional MyAnimeList matching adds translated titles, covers, scores and genres. Review uncertain matches yourself.
- **Already happy with your folders?** Choose **Scan only** to keep them in place. You can preview a new layout later or import ZIPs in the background.

## Keep watching while you browse

The player below and the [daytime library](Library-Day.webp) show the same episode at **09:40**. Click Library and the episode moves into the mini player. Switch audio or subtitles while you browse, then click the picture to jump back in.

[![AniVault playing Season 2, Episode 3 at 09:40 with audio, subtitle and episode controls](Player.webp)](Player.webp)

## Come back tomorrow

| [Home](Home.webp) | [Stats](Stats.webp) |
| --- | --- |
| [![Home with two Continue watching cards and saved playback times](Home.webp)](Home.webp) | [![Stats with episode progress, watch time and seven milestone badges](Stats.webp)](Stats.webp) |
| Resume each series at its own timestamp. Taking a break from one? Hide that season and keep your progress. | Track minutes watched, earn seven badges and export your watched titles as a text file. |

## Getting started

1. [Download the DMG](https://github.com/locky201212/AniVault/releases/download/v0.6.2/AniVault-0.6.2-arm64.dmg), open it and drag AniVault into Applications. Eject the disk image and open AniVault from Applications.
2. Choose your anime folder and select **Scan only**. Want to explore first? Unzip the [sample library](https://github.com/locky201212/AniVault/releases/download/v0.6.2/AniVault-Sample.zip) and select the AniVault Sample folder. It includes two short clips with test tones and subtitles.
3. Open Library and choose an episode. For MKV playback, install [VLC 3 for Apple silicon](https://www.videolan.org/vlc/download-macosx.html). The MP4 sample plays using macOS.

This beta is locally signed and has no Apple notarisation. macOS may block it. Keep security protections enabled and [check Apple’s guidance](https://support.apple.com/en-au/102445) if you see a warning. Check [Releases](https://github.com/locky201212/AniVault/releases) for updates to this build.

<details>
<summary>What happens to my files and watch history?</summary>

Your history, ratings and bookmarks stay on your Mac. Matching is optional. It sends title searches and catalogue IDs to Tenrai and can fetch artwork from MyAnimeList. AniVault saves results locally for reuse.

Organise can move files. Deleting a series can send a whole folder to the Trash. Review the listed paths and keep a backup before making changes.

</details>

## How does it fit your collection?

Use AniVault for your next few episodes. If you find yourself going back to Finder, I’d love to know what you were looking for.

[Share an idea](https://github.com/locky201212/AniVault/issues/new?title=%5BFeedback%5D+&body=What+were+you+trying+to+do%3F%0A%0AWhat+worked+well%2C+or+what+would+you+change%3F%0A%0A%0AThis+is+public.+Please+remove+private+paths%2C+names+and+personal+information.) · [Report a problem](https://github.com/locky201212/AniVault/issues/new?title=%5B0.6.2%5D+&body=What+happened%2C+and+what+did+you+expect%3F%0A%0ASteps+to+reproduce%0A1.+%0A2.+%0A%0AMac+chip+and+macOS+version%0A%0AFile+type+and+VLC+version+%28if+relevant%29%0A%0AExact+error+message+%28if+any%29%0A%0A%0AThis+is+public.+Please+remove+private+paths%2C+names+and+personal+information.) · [See what others have suggested](https://github.com/locky201212/AniVault/issues)

GitHub feedback is public. Please leave out personal file paths and private library details.
