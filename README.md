# Kick Companion

**An Android app for watching Kick live streams, videos and chat.**

Kick Companion is a fork of [Stream Companion](https://github.com/raymon-io/streamcompanionCrossPlatform) by Raymon (raymon-io). The original stopped getting updates in August 2024 (last commit `ad887b2`). This fork starts from that code and turns it into an Android-only app with a new look, picture-in-picture, background audio, live alerts and more.

> **Built with free Claude, on an Android phone.** Every change in this fork was made with the free version of [Claude](https://claude.ai), working only from an Android phone with [Termux](https://termux.dev) and [Expo](https://expo.dev). Expo's cloud (EAS Build) compiles the APK.

> **Unofficial.** Not made, endorsed or sponsored by Kick or by the original author. It uses the same web endpoints as Kick's own website, and those can change without notice. "Kick" belongs to its owners.

Current version: **0.15.0** (versionCode 19) · Android only (64-bit ARM) · MIT licence · [Changelog](CHANGELOG.md)

---

## What it does

### Watching
- **Live streams and videos**, with a quality picker (Auto, 1080p, 720p...). Changing quality doesn't restart the video.
- **Starting quality**: every stream and video starts at the quality you choose in Settings: **Best** (1080p is the most Kick has), **720p**, **480p** or **360p**. If a stream doesn't have it, the closest one is used. You can switch it off to start on Auto.
- **Mini player**: go back from a live stream or a video and it keeps playing in a small window at the bottom of the screen while you look around the app. Tap the window to open it again, or the X to close it. The window starts at its low quality straight away, and the full screen it opens starts on Auto, so the picture should not stop to reload. You can switch it off in Settings.
- **Picture-in-picture** when you leave the app, with a headphone button in the window for background audio.
- **Audio-only mode** (headphone icon in the player): the picture hides and the sound keeps playing in the background.
- **Notification card** with the title, the streamer and play/pause. You can switch it off in Settings.
- **Playback speed** (live up to 1.25x, videos up to 30x), **skip buttons** or **double-tap gestures**, a **sleep timer**, and an adjustable **chat width** in landscape. Your choices are remembered.
- **Tap a video's picture** (in a streamer's videos or in Saved videos) to open it. It carries on where you stopped, or starts from the beginning if you haven't watched it or you finished it. Video and chat start at your saved time. A switch in Settings brings the Watch and Resume buttons back.
- **Bigger video buffer** (videos only): the player loads further ahead, so jumping forward through what is already loaded, or losing the connection for a moment (changing Wi-Fi), doesn't stop the picture. You can switch it off in Settings.
- **Player window**: choose which parts show in the player's Settings window (Quality, Playback speed, Sleep timer, Skip interval, Player controls, Chat width). One switch for each, in Settings > Player window.
- The phone's volume keys and your headset's volume buttons control the volume.

### Chat
- Live chat reconnects by itself, and shows the reason if it can't connect.
- Emotes from 7TV, BetterTTV and FrankerFaceZ.
- **Chat badges** (subscriber, moderator, VIP, OG, founder and more) in front of the names, in live chat and in a video's chat replay. You can switch them off in Settings.
- **Chat filter**: hide messages from people you choose, or that contain words you choose, in live chat and in a video's chat replay. You can switch it off in Settings.
- **Hide commands** and **Hide links**: two more switches in Settings, both off by default. One hides messages that start with `!` and a word (like `!lurk`), the other hides messages that contain a web address. They work in live chat and in a video's chat replay.

### Browsing
- **Following**: the streamers you follow. Order them **Live first** (default), **A-Z** or **Added**, and **pin** favourites to the top. A switch in Settings (**Only show live streamers**, off by default) shows only the ones who are live right now.
- **Continue watching**: a row of videos you started but didn't finish, with a progress bar and the time left.
- **Live**: Kick categories with viewer counts and tags. Tap one to see its live streams.
- **Followed categories**: tap the heart on a category (in the list or on its page) to follow it. Your followed categories show in a row at the top of the list.
- **Category list order**: **Default** (Kick's order), **Most viewers** or **A-Z**. On a category's page, **language chips** show only the streams in one language, when Kick says which language they use.
- **Saved videos**: bookmark a video and find it later. Videos you started show a progress bar.
- **About card** on a streamer's video page: the followers, a verified badge and, when you tap it, the bio and the links they added on Kick.
- **Search**, with recent searches.
- Streamer cards show a green ring when live. Tap the avatar to open the live stream, or the videos if they are offline. Tap anywhere else on the card to open the streamer's page, with the channel info and videos (a switch in Settings, on by default).

### Live alerts
- A notification when a streamer you follow goes live, with the title and the game. Tap it to open the stream.
- Choose which streamers can alert you, and set **quiet hours** (alerts still arrive, but without sound or vibration).
- The phone does the checking, with no server: about every 10 minutes in the background and every 5 minutes while the app is open.
- Settings > Notifications has a test button and a "Check now" button.
- A **banner** at the top of Following tells you when alerts are switched off, or when Android doesn't allow notifications. It has a button that opens Settings, and you can close it.

### Backup and updates
- **Back up your data** (Settings > Backup) saves your follows, pins, followed categories, saved videos, resume spots, chat filter and settings as a file in a folder you choose (the Documents folder works well). **Restore** lets you pick that file and adds back whatever the phone is missing. It never replaces or removes anything. Backups made with older versions were text: you can still paste those, even if the text was cut off, and whatever can be read is restored. Restart the app afterwards.
- **Check for updates** (Settings > Updates) looks on GitHub for a newer version when you tap it. It never downloads or installs anything by itself.

### Look
- Themes: **AMOLED Black** (default), **Dark**, **Light** and **Material You** (Android 12 and newer).
- **Accent colour** (off by default): use **Blue**, **Purple**, **Pink**, **Orange** or **Teal** instead of Kick green on the AMOLED Black, Dark and Light themes.
- A short launch animation, a new icon, a Settings screen (gear icon on Home) and an About screen that credits the original author and Claude.

### Smaller, Android only
- The iOS and TV files were removed. The APK is built for 64-bit ARM only: about 30 MB instead of 75 MB. It won't install on a 32-bit-only phone or an x86 emulator.
- It has its own app id (`com.kickcompanion.appv2`), so it installs next to the original app.

---

## Install

1. Download the latest APK from the [Releases](https://github.com/Hammoudi99/Kick-Companion/releases) page.
2. Open it, and allow "Install unknown apps" if Android asks.
3. You need a phone with a 64-bit ARM processor (almost every phone from the last several years).

To update later, tap **Settings > Updates > Check for updates**, then install the new APK over the old one.

For the best experience, open Android's settings for Kick Companion (Settings > Android app settings in the app takes you there) and:
- allow **Notifications**: live alerts and the notification card need them,
- allow **Picture-in-picture**, if you want the floating window,
- set **Battery** to **Unrestricted**, if you want live alerts on time.

## Build it yourself

You need Node.js and a free [Expo](https://expo.dev) account. The `android/` folder is not stored here: EAS creates it from `app.json` and the plugins in `plugins/`.

```bash
npm install
npm install -g eas-cli      # once
eas login                   # once
eas build -p android --profile preview
```

When the cloud build finishes, EAS gives you a link to the APK.

The cloud build installs everything itself. On a phone, run `npm install` in Termux's own home folder, not inside Downloads: Android does not allow what it needs there.

On a phone, install Node.js in [Termux](https://termux.dev) (`pkg install nodejs`) and run the same commands. The original's other commands (`npx expo run:android`, local EAS builds) need the Android SDK on a computer. They have not been tried with this fork.

## Good to know

- **Live alerts are best effort.** Android decides when background checks run. Battery saver, Doze and some phone makers' battery managers can delay or skip them. Setting Battery to Unrestricted helps. Force-stopping the app stops the checks until you open it again. There is no push server, so an alert is never instant.
- **Starting quality uses more data.** The higher choices can buffer on a slow connection, and the player stops switching quality by itself until you pick Auto. Kick has no 1440p or 4K, so 1080p is the top.
- **The chat filter only hides messages on your screen.** A word also matches inside other words (a filter for "ass" hides "class" too). You can add up to 100 words and 100 people. Your lists stay on the phone and are part of the backup.
- **Hide links and Hide commands are simple.** Hide links only catches web addresses that start with http, https or www. Hide commands only catches messages that start with `!` and a word. Neither needs the chat filter switch.
- **The bigger video buffer uses more data and memory.** It is for videos only, not live streams, and it applies the next time you open a video. It only helps with what is already loaded: very fast playback (10x and up) and jumps far ahead still need the network. It stops at about a third of the memory the app may use, so at 1080p it holds about a minute, and up to 3 minutes at lower qualities.
- **Tap picture to play has no buttons.** A video you finished starts from the beginning when you tap it. To go back to an earlier spot, drag the seek bar, or switch the setting off to get the Watch and Resume buttons back.
- **Pictures in the video lists** try every address Kick gives. When none can be loaded, a plain box with a film icon shows.
- **Videos use Kick's newer video system.** Since 1 December 2026 Kick no longer puts a video's playable address in its old list. Its own website uses a new list and asks for a video's address when you open it, and the address is only good for about an hour. The app does the same, so a video can take a moment to start. A video for subscribers only is marked in the list and can't be played here. When Kick gives no address, the player area says why, with Kick's answer code, and has a Try again button. Kick doesn't document any of this, so it can change again.
- **The Player window switches only hide buttons.** What you chose (quality, speed, skip seconds, controls, chat width) stays as it is, and a sleep timer that is already running keeps running. Skip interval and Player controls only exist in the video player. If you hide everything, the window says so.
- **The mini player is a small, simple window.** It starts the stream again at about 360p to save data, shows no chat, and pauses when you leave the app (picture-in-picture still works from the full player, as before). It sits at the bottom of the screen and can cover a button there: close it with the X.
- **Only show live streamers also hides pinned streamers who are offline.** Switch it off to see everyone again. Your follow list is never changed.
- **The accent colour doesn't change Material You** (it uses your wallpaper colours) **or the video controls.**
- **Badges are partly the app's own.** Badges Kick sends a picture for (the streamer's own subscriber badges, the viewer level) use that picture. For the others, the app draws a small coloured icon of its own.
- **Language chips depend on Kick.** They only appear when Kick says which language the streams use, and they only filter the 20 streams loaded on that page.
- **Kick can change its endpoints at any time.** If it does, parts of the app can stop working until it is updated.
- **Tested on one phone.** Other phones and Android versions can behave differently. Please open an issue if something doesn't work.
- **Your data stays on your phone.** There is no account or login. Your follows, saved videos, resume spots and settings are stored only on the phone, and a backup is a file you keep wherever you choose.
- **Who the app talks to.** Kick; 7TV, BetterTTV and FrankerFaceZ (for emotes); and GitHub, only when you tap Check for updates. That request sends no account or personal data, but, like any web request, it lets GitHub see your IP address.
- **Uninstalling the app removes its data.** Make a backup first if you want to keep your follows, saved videos and settings.

## For developers

- `react-native-video` is pinned to 6.19.2 with Media3 1.4.1.
- Small Expo config plugins in `plugins/` patch the generated Android project: picture-in-picture, the headphone action, background keep-alive, media volume stream, notification permission, display cutout, black window background, arm64-only packaging, and Flipper removal (needed by the `react-native-tvos` base).
- `.npmrc` sets `legacy-peer-deps=true`. `eas.json` has a `preview` profile that makes an installable APK.
- The original's TV navigation code is still in the project, because the player, chat and profile screens use it.
- **Check for updates** reads the releases of this repository. Tag each release with its version, like `v0.15.0`, and attach the APK.

```
App.tsx                 navigation, About screen, launch and exit handling
theme.ts                the colour themes
kick/                   screens: home, profile, search, settings, live and video players
kick/services/          Kick API, chat, emotes, saved videos, Continue watching, following order and pins,
                        followed categories, live alerts, backup, update check, settings store,
                        starting quality, chat badges, chat filter, mini player, video buffer, video pictures,
                        video lists and playlist addresses
kick/components/        shared pieces: player settings panel, slider, launch animation, chat badges,
                        mini player window, video picture
plugins/                Expo config plugins that patch the generated Android project
assets/                 icons
```

## Credits and licence

- **Stream Companion**, the original app, is by Raymon LLC ([raymon-io](https://github.com/raymon-io)): <https://github.com/raymon-io/streamcompanionCrossPlatform>. This fork would not exist without it.
- Modified with **Claude** (Anthropic), on an Android phone with Termux and Expo.
- Emotes come from [7TV](https://7tv.app), [BetterTTV](https://betterttv.com) and [FrankerFaceZ](https://www.frankerfacez.com).
- Released under the **MIT licence**, the same as the original. See [LICENSE](LICENSE), which keeps the original copyright notice.
