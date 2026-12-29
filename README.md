<p align="center"><img src="AniVault.png" width="110" alt="AniVault cottage"></p>

<h1 align="center">AniVault for Mac</h1>

<p align="center">A local anime library that remembers where you left off.</p>

<p align="center"><a href="https://github.com/locky201212/AniVault/releases/tag/v0.6.2">Get the 0.6.2 beta</a> · <a href="https://github.com/locky201212/AniVault/releases/download/v0.6.2/AniVault-Sample.zip">Try the sample library</a> · <a href="https://github.com/locky201212/AniVault/issues/new?title=%5B0.6.2%5D+My+first+test&amp;body=What+worked+or+felt+confusing%3F%0A%0A-+My+Mac+chip+and+macOS+version%3A%0A-+Did+the+app+open%3F%0A-+Could+I+resume+Episode+1%3F%0A-+Could+I+change+audio+or+subtitles%3F%0A-+One+thing+I+would+change%3A%0A%0AThis+report+is+public.+Remove+names%2C+paths%2C+library+details+and+private+screenshots+before+submitting.">Send feedback</a></p>

## Can you spare five minutes?

I’m looking for people with an Apple silicon Mac running macOS 14 or later. I’d love to know whether you can open the app, resume an episode and change subtitles without needing help.

AniVault groups local videos by series and season. Browse your collection while an episode plays, check audio languages at a glance, mark favourites and see your watch time. You can keep your files on an SD card or an external drive. No anime account is required.

## Install the beta

This build uses a local signature and has no Apple notarisation. macOS may block it. If you see a warning, you can [report what it says](https://github.com/locky201212/AniVault/issues/new?title=%5B0.6.2%5D+&body=%23%23%23+What+happened%3F%0A%0A%23%23%23+What+did+you+expect%3F%0A%0A%23%23%23+How+can+I+reproduce+this%3F%0A1.%0A2.%0A%0A%23%23%23+Setup%0A-+Mac+chip+and+macOS+version%3A%0A-+File+type+and+VLC+version%2C+if+relevant%3A%0A-+Sample+library+or+other+copied+files%3A%0A-+Exact+error%2C+with+personal+details+removed%3A%0A%0APlease+keep+names%2C+file+paths%2C+private+screenshots+and+videos+out+of+this+public+report.) and stop there. Please keep your security settings enabled. [Apple’s guide to downloaded apps](https://support.apple.com/en-au/102445)

1. Open the [beta release](https://github.com/locky201212/AniVault/releases/tag/v0.6.2) and select `AniVault-0.6.2-arm64.dmg` under Assets. GitHub’s automatic source archives contain the project page. The DMG is the installer.
2. Open the DMG, drag AniVault into Applications, eject the disk image and open AniVault from Applications.
3. For MKV playback install [VLC 3 for Apple silicon](https://www.videolan.org/vlc/download-macosx.html) separately. You can try the MP4 sample first.

## Try it without using your collection

1. Download the [sample library](https://github.com/locky201212/AniVault/releases/download/v0.6.2/AniVault-Sample.zip). Unzip it, select the AniVault Sample folder in the app and choose **Scan only**. Skip online matching for this test.
2. Open Library. Expand AniVault Theatre, then Season 1. You should see two 30-second test clips. Start Episode 1 with your volume low. The two audio tracks play different test tones.
3. Pause at about 10 seconds, quit the app and reopen it. Try Resume on Home. Did the video pick up where you paused?
4. If you have VLC 3, try Episode 2. Switch the audio track and subtitles. Double-click for full screen and press Escape to return to the player.
5. [Tell me how it went](https://github.com/locky201212/AniVault/issues/new?title=%5B0.6.2%5D+My+first+test&body=What+worked+or+felt+confusing%3F%0A%0A-+My+Mac+chip+and+macOS+version%3A%0A-+Did+the+app+open%3F%0A-+Could+I+resume+Episode+1%3F%0A-+Could+I+change+audio+or+subtitles%3F%0A-+One+thing+I+would+change%3A%0A%0AThis+report+is+public.+Remove+names%2C+paths%2C+library+details+and+private+screenshots+before+submitting.) or [report a bug](https://github.com/locky201212/AniVault/issues/new?title=%5B0.6.2%5D+&body=%23%23%23+What+happened%3F%0A%0A%23%23%23+What+did+you+expect%3F%0A%0A%23%23%23+How+can+I+reproduce+this%3F%0A1.%0A2.%0A%0A%23%23%23+Setup%0A-+Mac+chip+and+macOS+version%3A%0A-+File+type+and+VLC+version%2C+if+relevant%3A%0A-+Sample+library+or+other+copied+files%3A%0A-+Exact+error%2C+with+personal+details+removed%3A%0A%0APlease+keep+names%2C+file+paths%2C+private+screenshots+and+videos+out+of+this+public+report.). A quick “it worked” with your Mac chip and macOS version helps too. GitHub requires sign-in to post.

## Your files and privacy

Start with the samples or copies. Organise can move files and deleting a series can send a whole folder to the Trash. Keep a separate backup before testing those actions.

Watch history and ratings are stored locally. Optional MyAnimeList matching sends title searches and catalogue IDs to Tenrai and can retrieve artwork from MyAnimeList. This build has no update repository configured. Check [Releases](https://github.com/locky201212/AniVault/releases) for future builds.

Issues are public. Remove personal details, folder paths and library information from reports and screenshots. Please do not upload videos.
