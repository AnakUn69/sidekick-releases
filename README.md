<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img alt="SideKick" src="assets/logo-light.svg" height="72">
</picture>

### Kick and Twitch in one desktop app

Streams, chat, clips and recordings from both, side by side.<br>
Its own player keeps Kick streams about 0.6 s behind live.

<a href="#windows"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/windows-dark.svg"><img src="assets/buttons/windows-light.svg" alt="Download for Windows" height="46"></picture></a>&nbsp;
<a href="#linux"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/buttons/linux-dark.svg"><img src="assets/buttons/linux-light.svg" alt="Download for Linux" height="46"></picture></a>&nbsp;
<a href="https://discord.gg/S2BajkcC72"><img src="assets/buttons/discord.svg" alt="Join the Discord" height="46"></a>

<sub>More platforms are planned.</sub>

<sub>[![Latest release](https://img.shields.io/github/v/release/AnakUn69/sidekick-releases?style=flat-square&label=latest&color=2f8f0e&labelColor=161a18)](https://github.com/AnakUn69/sidekick-releases/releases/latest) ![Status: beta](https://img.shields.io/badge/status-beta-2563eb?style=flat-square&labelColor=161a18)</sub>

<br>

<img src="assets/screens/channel.webp" alt="A live channel in SideKick: the player, channel details and chat side by side" width="100%">

</div>

<br>

## A look inside

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/multi.webp" alt="Two Kick and two Twitch streams in a grid with tabbed chat">
      <p><b>Multistream</b><br>Up to four streams at once, Kick and Twitch together, with every chat in its own tab.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screens/twitch.webp" alt="A Twitch channel in SideKick with its live chat">
      <p><b>Twitch channels</b><br>The same player, chat, videos and clips as on Kick, 7TV emotes included.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/screens/browse.webp" alt="Browsing Twitch categories while a Kick stream plays in the mini player">
      <p><b>Browse and mini player</b><br>Look through Kick or Twitch categories while your stream keeps playing in the corner.</p>
    </td>
    <td width="50%" valign="top">
      <img src="assets/screens/reels.webp" alt="A clip in Reels with buttons to save it or open the channel">
      <p><b>Reels</b><br>Kick clips one after another: from your follows, one category or the whole of Kick.</p>
    </td>
  </tr>
</table>

## Themes

<img src="assets/themes.webp" alt="Six SideKick themes cut into diagonal slices: Kick, GTA VI, Avengers: Doomsday, Ghost of Tsushima, Metro 2039 and Night sky" width="100%">

A theme changes the whole app, not just the accent colour. Most come with their own intro. Pick one during setup or later in **Settings → General → Appearance**.

**New themes are added regularly.** In development:
- **Theme Studio**, for making your own themes
- **Theme marketplace**, for sharing them and finding new ones

## Features

**Kick and Twitch together**
- Sign in to both and see all your follows in one place
- Watch live streams, recordings and clips, and chat on either platform
- Mix Kick and Twitch channels in one multistream

**Player**
- Up to 1080p60, Kick streams about **0.6 s behind live**, and it catches up by itself when it falls behind
- Rewind a live stream, with preview pictures on the timeline
- Recordings remember where you stopped, and their chat follows the video
- Mini player, theatre mode, audio-only mode, and Shazam on any stream or clip

**Clips**
- Watch, download and create clips, or scroll through them as **Reels**
- Find a channel's clips by date, then carry on in the recording from the same moment

**Chat**
- [7TV](https://7tv.app) emotes, combos, pasted pictures, and GIFs from Giphy and Tenor
- Mentions, highlighted words, pinned messages, polls and predictions
- Subs, gifts, raids and KICKs shown as proper events

**Watching more**
- **Panels** keep channels open side by side, like tabs in a browser
- **Big Picture**, a keyboard-driven mode for the couch or a TV (<kbd>Ctrl</kbd> <kbd>Shift</kbd> <kbd>B</kbd>)
- Go-live notifications, quick search with <kbd>Ctrl</kbd> <kbd>K</kbd>, and favourites on the Windows taskbar
- Multistream counts every Kick stream as watched, for channel points, drops and the daily reward

**For streamers and moderators**
- **SideChat**: your chat in a small window that can stay on top of your game or OBS
- Moderator tools and a moderator dashboard

The app is in English and Czech.

## SideKick Partners

For streamers who support SideKick. Partners get:
- A **SideKick Partner** badge on their channel and a frame on their stream cards
- A place at the front of Home while they are live
- The song they are playing on Spotify, shown under their stream

More perks are on the way, and partners can ask for something custom on [Discord](https://discord.gg/S2BajkcC72). Apply in **Settings → SideKick Partner**. Every application is approved by hand.

## Install

### Windows

Windows 10 or 11. No administrator rights needed.

1. Download **`SideKick_<version>_Setup.exe`** from the [latest release](https://github.com/AnakUn69/sidekick-releases/releases/latest).
2. Run it and press **Install**.
3. Open SideKick and press **Sign in** to log in to Kick. You can add Twitch from the account menu.

> [!NOTE]
> Windows may show a blue *"Windows protected your PC"* screen, because the installer has no Microsoft-recognised certificate yet. Choose **More info**, then **Run anyway**.

### Linux

An x86_64 AppImage for Ubuntu 24.04+, Debian 13, Fedora 40+, Arch and others with glibc 2.39 or newer. The video player is included.

1. Download **`SideKick_<version>_amd64.AppImage`** from the [latest release](https://github.com/AnakUn69/sidekick-releases/releases/latest).
2. Make it executable and start it:

   ```sh
   chmod +x SideKick_*_amd64.AppImage
   ./SideKick_*_amd64.AppImage
   ```

> [!NOTE]
> Signing in needs an installed browser and a keyring: GNOME Keyring, KWallet or KeePassXC. The Linux build is newer than the Windows one, so tell us if something does not work.

## Updates

SideKick updates itself on both systems and never interrupts a stream you are watching. Choose *Automatic*, *Ask me* or *Off* in **Settings → Updates**, where you also find what changed in each version. The app checks the signature of every update before installing it.

## Help and feedback

SideKick is in **beta**: polished, used every day and close to the full release. New versions come out often.

- **Questions and ideas:** join the [Discord](https://discord.gg/S2BajkcC72).
- **Bugs:** [open an issue](https://github.com/AnakUn69/sidekick-releases/issues). You can attach the report from **Settings → Advanced → Logs and diagnostics**.
- **Privacy:** the app sends only an anonymous usage count, which you can turn off in **Settings → Updates**.
- **Uninstall:** on Windows, go to **Settings → Apps → SideKick**. On Linux, delete the AppImage.

This repository holds only the downloads.

<br>

<div align="center">
<sub>Made by a viewer, for viewers. By <a href="https://kick.com/anakun">AnakUn</a>.</sub><br>
<sub>SideKick is an independent project, not affiliated with or endorsed by Kick or Twitch. Game and film artwork in the themes belongs to its respective owners.</sub>
</div>
