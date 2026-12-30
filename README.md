<p align="center"><img src="AniVault.png" width="88" alt="AniVault cottage icon"></p>

<h1 align="center">AniVault for Mac</h1>

<p align="center">A local anime library and video player for macOS.</p>

<p align="center">Pick up where you left off, check audio languages and add new episodes as a season airs.<br>Works with folders on a Mac, SD card or external drive. No account or media server required.</p>

<p align="center"><a href="https://github.com/locky201212/AniVault/releases/download/v0.8.0/AniVault-0.8.0-arm64.dmg"><strong>Download for Mac ↓</strong></a> &nbsp; · &nbsp; <a href="https://github.com/locky201212/AniVault/releases/download/v0.8.0/AniVault-Sample.zip">Sample library</a> &nbsp; · &nbsp; <a href="https://github.com/locky201212/AniVault/releases/tag/v0.8.0">Release notes</a></p>

<p align="center"><sub>Apple silicon &nbsp; · &nbsp; macOS 14 or later &nbsp; · &nbsp; Public beta 0.8.0 &nbsp; · &nbsp; <a href="#installation">Installation</a></sub></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="Library-Night.webp">
  <source media="(prefers-color-scheme: light)" srcset="Library-Day.webp">
  <img src="Library-Day.webp" width="100%" alt="AniVault library showing series artwork, audio languages, season counts, watch progress and a button to resume the selected episode">
</picture>

<p align="center"><a href="Library-Day.webp">Day mode with mini player</a> &nbsp; · &nbsp; <a href="Library-Night.webp">Night mode</a></p>

## New in 0.8.0 · Keep up with an airing season

Already have episodes 1–8 and just downloaded a ZIP with episodes 1–10? Open **Library → ZIP downloads → Mass import**. For a recognised series, AniVault suggests adding episodes 9 and 10 with their subtitles. Preview several shows together, watch the transfer speed and rescan once at the end.

- **Check the match.** Use saved titles or opt into MyAnimeList lookup during the preview.
- **Review repeats.** Suggestions use the series, season and episode number. Choose **Compare files** to check for identical copies, or **Keep both** to save a different dub. Partial imports leave the original ZIP in place.
- **Stay caught up.** Right-click a show and select **Follow as ongoing**. It stays in Watching with a *Caught up* label between episodes, subject to your inactivity setting.

[Try the two-show import sample](https://github.com/locky201212/AniVault/releases/download/v0.8.0/AniVault-Mass-Import-Sample.zip) · Extract the outer ZIP once, scan the sample folder and preview both inner ZIPs with online matching off. Look for one repeat and three new episodes.

## Library and discovery

AniVault groups episodes into seasons, even when each season lives in a separate folder. Expand a series to compare seasons, then open a season to play an episode or mark it as watched.

| Feature | What it does |
| --- | --- |
| Audio languages | See track counts and language tags by episode. `2 · EN/JA` indicates two tracks with English and Japanese tags. |
| MyAnimeList matching | Switch between English and Japanese titles. Add cover art, ratings and genres, review uncertain matches and reuse saved results offline. |
| Search and filters | Sort by date added or filter by genre, minimum MAL score or watch status. Press <kbd>⌘</kbd> + <kbd>L</kbd> to jump to a series by name. |
| Library views | Switch between a compact list, detailed rows and a poster grid. Choose light or dark mode, or follow the Mac’s appearance. |

## Built-in player and mini player

Switch audio tracks and subtitles during playback. Return to the library and the episode continues in the [mini player](Library-Day.webp), with the same track controls available. Double-click the video for full screen. Playback past 90% marks the episode watched, so you can skip the ending song or let the credits roll.

[![AniVault video player with an episode menu, playback timeline, audio selection and subtitle controls](Player.webp)](Player.webp)

## Continue watching and stats

| [Continue watching](Home.webp) | [Watch history and stats](Stats.webp) |
| --- | --- |
| [![Home screen with saved playback positions and Resume buttons](Home.webp)](Home.webp) | [![Statistics showing episode progress, watch time and milestone badges](Stats.webp)](Stats.webp) |
| Resume from a saved timestamp or start the next unwatched episode. Remove a show from Watching without losing progress, or hide inactive shows after 14 days. | Keep watch history after removing videos. Track minutes and milestones, rate shows and export a text prompt for recommendations. |

## File organisation and ZIP imports

- **Scan only** builds a library without moving or renaming files.
- **Organise** previews folder changes and filename conflicts before moving episodes and matching subtitles. The last move can be undone.
- **ZIP imports** extract in the background with a progress bar. AniVault verifies the extracted files before moving approved archives to the Trash.

## Installation

1. Quit any earlier version. [Download AniVault for Apple silicon](https://github.com/locky201212/AniVault/releases/download/v0.8.0/AniVault-0.8.0-arm64.dmg). Open the DMG, drag AniVault into Applications and eject the disk image.
2. Open AniVault, choose a folder and select **Scan only**. The optional [sample library](https://github.com/locky201212/AniVault/releases/download/v0.8.0/AniVault-Sample.zip) contains two short clips with test tones and subtitles.
3. Select an episode in Library. Compatible MP4 files play through macOS. MKV playback requires a separate installation of [VLC 3 for Apple silicon](https://www.videolan.org/vlc/download-macosx.html).

[DMG checksum](https://github.com/locky201212/AniVault/releases/download/v0.8.0/AniVault-0.8.0-arm64.dmg.sha256) · [All beta downloads](https://github.com/locky201212/AniVault/releases/tag/v0.8.0)

This beta is locally signed and has no Apple notarisation. macOS may block it. Keep security protections enabled and consult [Apple’s guidance](https://support.apple.com/en-au/102445) if a warning appears.

<details>
<summary>Local storage, network access and file safety</summary>

Watch history, ratings and bookmarks stay on the Mac. Optional MyAnimeList matching sends title searches and catalogue IDs to Tenrai and can fetch artwork from MyAnimeList. AniVault caches results locally. Check for Updates contacts GitHub for stable releases. Sharing a recommendation export is up to you.

Organising files can change their location. Deleting a series can send an entire folder to the Trash. Review the listed paths and keep a backup before making changes.

</details>

## Feedback and updates

[Suggest a feature](https://github.com/locky201212/AniVault/issues/new?title=%5BFeedback%5D+&body=What+were+you+trying+to+do%3F%0A%0AWhat+worked+well%2C+or+what+would+you+change%3F%0A%0A%0AThis+is+public.+Please+remove+private+paths%2C+names+and+personal+information.) · [Report a bug](https://github.com/locky201212/AniVault/issues/new?title=%5B0.8.0%5D+&body=What+happened%2C+and+what+did+you+expect%3F%0A%0ASteps+to+reproduce%0A1.+%0A2.+%0A%0AMac+chip+and+macOS+version%0A%0AFile+type+and+VLC+version+%28if+relevant%29%0A%0AExact+error+message+%28if+any%29%0A%0A%0AThis+is+public.+Please+remove+private+paths%2C+names+and+personal+information.) · [Browse releases](https://github.com/locky201212/AniVault/releases)

GitHub issues are public. Remove names, private file paths and personal details from reports. Use the Releases page for beta updates. The in-app update checker looks for stable releases only.
