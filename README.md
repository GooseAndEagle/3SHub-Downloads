# 3SHub downloads

3SHub runs **Street Fighter III: 3rd Strike** on **3SCore**, our arcade emulator based on work by MAMEdev and contributors. **GekkoNET** provides rollback netplay.

## Get started

| Platform | Download or play | First launch |
| --- | --- | --- |
| Windows 10 or 11 (x64) | [Windows launcher](https://github.com/GooseAndEagle/3SHub-Downloads/releases/download/alpha/3SHub-Launcher.zip) | Extract the **entire ZIP** to a writable folder. Open `3SHub.exe` there to download and verify the app. Microsoft Edge WebView2 is required. |
| Linux (x86-64) | [Linux AppImage](https://github.com/GooseAndEagle/3SHub-Downloads/releases/download/alpha/3SHub-x86_64.AppImage) | Mark the AppImage as executable in its file properties, then open it. |
| Browser | [Open the web app](https://www.play3shub.com/webapp) | Allow pop-ups for 3SHub so the game can open in its own window. |

1. **Choose your game files.** You’ll need your own copy of the Japan 990512 NO CD set (`sfiii3nr1`). Keep the game ZIPs intact. For a split set, keep `sfiii3nr1.zip` and `sfiii3.zip` together. Select **Choose ROM folder** and pick the folder containing your game files. 3SHub checks the contents. No ROMs are included.
2. **Map your controls.** Open **Settings > Input > Controls > Map Player 1 Controls**. Bind Coin and Start along with your movement and attack buttons.
3. **Play online.** Sign in or choose **Create account** and enter your alpha invitation when prompted. Challenge someone in the lobby, join a room or queue for ranked matchmaking.

## What you can do

- **Play sets.** Challenge friends or track your Elo by character in ranked matchmaking. Host public or private rooms for casual sets, King of the Hill, Team battles and Round Robin.
- **Practice.** Train solo or with a friend in Effie Training. Try Trials, Virtual opponent or Offline Arcade. On desktop, you can also load your own Lua scripts.
- **Watch and review.** Spectate live matches, check both players’ inputs with Analysis, save clips and playlists, take over a replay or turn a clip into a Custom Trial.
- **Customize your game.** Set up PalMods, adjust the in-game overlay and CRT filters, and set replay volume separately from game volume.
- **Find the community.** Browse upcoming tournaments and live streams, chat in the lobby and share your replays.

## Updates and troubleshooting

- **Windows.** Keep the extracted launcher folder. Close the game and app, then reopen `3SHub.exe` from that folder. The launcher verifies the signed update manifest and checks the downloaded package. The launcher itself has no Windows Authenticode signature.
- **Linux.** The app updates the AppImage in place. If it won’t launch, check the file’s execute permission. On Ubuntu 24.04, install `libfuse2t64` if you see a FUSE error.
- **Online play.** If you can’t connect, open **Settings > Network & latency > Test connection**. Direct connections can expose your IP address to the other player. 3SHub can use a relay if a direct connection fails.
- **Privacy.** The alpha requires diagnostic reporting. Check your reporting status in **Settings > Reports**. See [what reports can include](https://www.play3shub.com/privacy).

Updates preserve your settings. Open **Home** in 3SHub for release highlights and patch history.

[Website and roadmap](https://www.play3shub.com/#roadmap) · [Latest patch notes (JSON)](https://github.com/GooseAndEagle/3SHub-Downloads/releases/download/alpha/patch-notes.json)

## Compatibility and notices

3SHub was formerly **3SNetplay**. Some filenames and updater URLs still use the old name. Keep the original launcher folder so existing installations can follow the update redirects.

The desktop packages include the native game host source and [third-party notices](NOTICES.txt). The desktop interface, launcher and backend source remain private. [Linux library sources](https://github.com/GooseAndEagle/3SHub-Downloads/releases/tag/library-sources) and [browser notices](https://www.play3shub.com/notices.txt) are available separately. For older builds, follow the licenses and notices included with that build.

3SHub is an independent project. No affiliation with or endorsement by Capcom, Fightcade, MAME or GekkoNET is implied.
