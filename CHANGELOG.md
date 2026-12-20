# Changelog

Every version of this fork, newest first. The starting point is the original app, Stream Companion 1.0.12 (last commit `ad887b2`, August 2024). The first version of this fork was 0.2.0.

Each version has its own `versionCode`, so a new APK installs over the old one.

## 0.15.0 (versionCode 19)

Backups are now a file, a cut-off backup text can be restored, and the seek bar is fixed. Nothing about playing videos or live streams, or about chat, was changed except the seek bar.

**Changed**
- **Back up your data now saves a file, not text.** Tap it, choose a folder (the Documents folder works well) and a file called `KickCompanion-backup-` and the date is saved there. Keep that file wherever you like. A file is never overwritten: if the name is taken, Android adds (1) to the new one.
- **Restore from a backup now picks a file.** Choose the file and whatever the phone is missing is added. Nothing already on the phone is replaced or removed. Backups made with older versions were text: a small link, **Paste text instead**, lets you paste those.

**Fixed**
- **A backup text that was cut off could not be restored** ("That doesn't look like a Kick Companion backup"). A long text is often split into parts by a chat app, or loses its start or its end on the way. Now whatever can be read is restored, piece by piece, and the message says that only part of it could be read. Everything is checked the same way as a whole backup, and restoring still only adds.
- **The seek bar was unreliable, and sometimes sent the video back to 00:00:00.** A touch on the little dot or on the filled part of the bar was measured from that small piece, not from the whole bar, so it counted as "near the start". Now the whole bar measures the touch. A tap or a drag is kept inside the bar, and a bad value can never send the video anywhere.
- **The bar jumped back after a seek.** The player only reports where it is while it is playing, and can still report the old place for a moment after a seek. The bar now shows the new place at once, and ignores old places for up to 4 seconds. This also applies to the skip buttons and the double-tap gestures.

**Good to know**
- Two small Expo libraries were added (`expo-document-picker` and `expo-file-system`). The cloud build installs them by itself, so there is nothing extra to do.
- The app still never asks for the phone's storage permission. Android's own folder and file pickers give it access to just the folder or file you choose, just that once.
- A backup file is plain text. Anyone who can open it can read who you follow, your saved videos and your settings, so keep it somewhere private.
- Android 11 and newer does not let an app save into the top of Downloads or the top of the phone's storage. Choose the Documents folder, or a folder inside Downloads.
- A cut-off backup gives back only what is in the part you have. A backup starts with who you follow and your pins, and ends with where you stopped watching and your settings: the end of a backup brings back places and settings, the start brings back follows and pins. If your text came in several messages, paste all of them together, in order.
- Saving and picking a file were checked with test code, not on a real phone. If one of them fails, the message says so. Please open an issue with it.
- Live streams have no seek bar, so they are not affected. The chat is untouched.

## 0.14.1 (versionCode 18)

One fix, for videos. Nothing else changed: no new settings, no new libraries and no native changes (`plugins/` and `package.json` are untouched).

**Fixed**
- **Videos did not play, and every video had the same picture.** On 1 December 2026 Kick changed how it hands out videos. Its old list stopped giving each video an address to play, and the pictures in it were out of date. Kick's own website now uses a new list, with the right pictures, and asks for a video's address when you open the video. The app now does the same:
  - A streamer's videos come from Kick's new list, joined with the old one. A video you already started, saved or have in Continue watching is still the same video: its resume spot and its place in Saved videos and Continue watching are kept.
  - The address to play is asked for when you open a video, and it is only good for about an hour. Videos saved before this version are looked up again when you open them. The mini player hands its address to the full screen, so opening it again does not ask Kick again.
  - When Kick gives no address, the player area says why, with Kick's answer code, and has a **Try again** button. The chat replay still loads.
  - When part of a streamer's list does not load, a line above the list says so. When none of it loads, you get "Couldn't load the videos from Kick" with a **Try again** button, instead of an empty list or "No videos found".
  - Videos for subscribers only show a **Subscribers only** label (and **Private** for private ones). They can't be played here: Kick gives no address for them.

**Good to know**
- A video can take a moment longer to start, because the app asks Kick for its address first.
- Kick doesn't document this system and it changed once without notice, so it can change again. If a video still doesn't play, the message shows what Kick answered, for example "code 403". Please open an issue with it.
- A video left paused for more than about an hour may need to be opened again, because its address has run out.

## 0.14.0 (versionCode 17)

Two fixes and four new things. Each new thing has its own on/off switch in Settings, so you decide what you use.

**Fixed**
- **The short stop when a video goes into the mini player, and when you open it again.** The small window used to start at one quality and then switch to its low quality, which made the player load everything again (a stop of about two seconds). It now starts at its low quality straight away. A full screen opened from the mini player starts on Auto, instead of switching to your Starting quality after it has begun.
- **Video pictures.** The pictures in the video lists (a streamer's videos, Saved videos and Continue watching) now try every address Kick gives. When none can be loaded, a plain box with a film icon shows. Before, a video without a picture left a gap, or could stop the list from drawing.

**New**
- **Bigger video buffer** (Settings > Playback). Videos only, not live streams. The player loads further ahead (up to about 3 minutes, less at the highest qualities) and tries longer to load again when the connection drops. What is already loaded keeps playing while you jump forward or change Wi-Fi. On by default. Off means the normal buffer, as before.
- **Tap picture to play** (Settings > Playback). Tap a video's picture, in a streamer's videos or in Saved videos, to open it. It carries on where you stopped, or starts from the beginning if you haven't watched it or you finished it. The Watch and Resume buttons are gone, and the save button sits on the picture's top right corner. On by default. Switch it off to get the buttons back, as before.
- **Tap streamer card** (Settings > Home). In the Following tab, tap anywhere on a streamer's card to open their page, with the channel info and their videos. The avatar, the pin and the buttons on the card work as before. On by default. Off means only the avatar and the buttons open something.
- **Player window** (Settings > Player window). Six switches decide which parts show in the player's Settings window: **Quality**, **Playback speed**, **Sleep timer**, **Skip interval**, **Player controls** and **Chat width**. All on by default, so the window looks as it did. Hiding a part only hides its buttons: what you chose stays. Skip interval and Player controls only exist in the video player.
- **Backup** now includes all of these switches. Backups made with older versions still restore.

**Good to know**
- The bigger buffer applies the next time you open a video. It uses more data and memory, but never more than about a third of the memory the app may use: at 1080p it holds about a minute, at lower qualities up to 3 minutes. It only helps with what is already loaded. Very fast playback (10x and up) and jumps far ahead still need the network.
- The tap switches work as soon as you are back on Home, or the next time you open a video list. The Player window switches work the next time you open the player's Settings window.
- Without the Watch and Resume buttons, a finished video starts from the beginning. To go back to an earlier spot, drag the seek bar, or switch Tap picture to play off.
- A sleep timer that is already running keeps running when you hide the Sleep timer part. If you hide all six parts, the window says so and tells you where to show them again.
- Playback and chat change only in the ways above: the mini player's start, the bigger video buffer, and the parts of the player's Settings window that you hide. No new libraries and no native changes (`plugins/` and `package.json` are untouched).

## 0.13.0 (versionCode 16)

Six new things. Each one has its own on/off switch in Settings, so you decide what you use.

**If the update won't install**
If Android says **App not installed**, the new APK is usually signed with a different key than the app on your phone. The file itself is fine. To keep your data:
1. In the old app, go to Settings > BACKUP > **Back up your data**. Share it to a place you can paste from later (Notes, an email to yourself) and check that it arrived. It saves your follows, pins, followed categories, saved videos, resume spots, chat filter and settings.
2. Uninstall the old app.
3. Install the new APK.
4. In the new app, go to Settings > BACKUP > **Restore from a backup** and paste the text.

If you build the app yourself, always log in to the same Expo account. Then every new build is signed with the same key and installs over the old one.

**New**
- **Starting quality** (Settings > Playback). Choose where streams and videos start: **Best**, **720p**, **480p** or **360p**. If a stream doesn't have it, the closest one is used. On by default with Best chosen, so nothing changes until you pick another one. Switch it off to start on Auto.
- **Mini player** (Settings > Playback). Go back from a live stream or a video and it keeps playing in a small window at the bottom of the screen. Tap the window to open it again, or the X to close it. A video carries on from where it was. On by default. Switch it off and going back stops playback, as before.
- **Chat filter** (Settings > Chat). Hide chat messages from people you choose, or that contain words you choose, under "Words and people". Capitals don't matter, and an emote counts as its name. On by default, but with nothing added it hides nothing. Your lists are kept if you switch it off.
- **Hide commands** and **Hide links** (Settings > Chat). Both off by default. One hides messages that start with `!` and a word (like `!lurk`). The other hides messages that contain a web address. They don't need the chat filter switch.
- **Accent colour** (Settings > Appearance). Off by default, which keeps Kick green. Switch it on to pick **Blue**, **Purple**, **Pink**, **Orange** or **Teal** for buttons, highlights and icons, on the AMOLED Black, Dark and Light themes.
- **Only show live streamers** (Settings > Home). Off by default. When on, the Following tab shows only the streamers who are live right now, with a short line saying so.
- **Backup** now includes all of these, with your word and people lists. Backups made with older versions still restore.

**Good to know**
- The chat filter, Hide commands, Hide links and Starting quality apply the next time you open a stream or video. The accent colour shows at once, and Only show live streamers when you go back to Home.
- The higher starting qualities use more data and can buffer on a slow connection. The player stops switching quality by itself until you pick Auto.
- The mini player starts the stream again in the small window, at about 360p to save data, with no chat. It pauses when you leave the app (picture-in-picture still works from the full player). It can cover a button at the bottom of a screen: close it with the X.
- A filtered word also matches inside other words: a filter for "ass" hides "class" too. You can add up to 100 words and 100 people. For a person, type the name the way it shows in chat.
- Hide links only catches addresses that start with http, https or www.
- The filters only hide messages on your screen. They change nothing for anyone else.
- The accent colour doesn't change Material You (it uses your wallpaper colours) or the video controls.
- Only show live streamers also hides pinned streamers who are offline. Your follow list isn't changed: switch it off and everyone is back.
- Playback and chat change only in the ways above. No new libraries and no native changes (`plugins/` and `package.json` are untouched).

## 0.12.0 (versionCode 15)

**New**
- **Best quality** (Settings > Playback). Live streams and videos now start at the highest quality they offer, and the player settings show it as selected. On Kick that is 1080p at 60 frames a second at most: Kick has no 1440p or 4K. It is on by default. Switch it off to start on Auto like before. You can still pick another quality, or Auto, in the player settings.
- **Chat badges** (Settings > Chat). The small badges in front of a name (broadcaster, moderator, VIP, OG, founder, subscriber, sub gifter, verified, staff and the viewer level) now show in live chat and in a video's chat replay. It is on by default. Switch it off to get the plain names back.
- **Backup** now includes the two new switches. Backups made with older versions still restore.

**Good to know**
- Best quality uses more data, and it can buffer on a slow connection: the player stops switching quality by itself until you pick Auto. It applies the next time you open a stream or video.
- Badges Kick sends a picture for (the streamer's own subscriber badges, the viewer level) use that picture. For the others, the app draws a small coloured icon of its own. Those icons are not Kick's artwork.
- Up to 4 badges show in front of a name, because chat is narrow in landscape.
- In a video's chat replay, the streamer's own subscriber badges need one extra request. The first few messages can show the plain icon until it arrives.
- Badges depend on the way Kick sends chat messages. If Kick changes that, badges can stop showing. Chat itself keeps working.
- Playback and chat change only in the two ways above. No new libraries and no native changes (`plugins/` and `package.json` are untouched).

## 0.11.0 (versionCode 14)

**New**
- **About card** on a streamer's video page: the number of followers and a verified badge. Tap it to open the bio and the links they added on Kick (Instagram, X, YouTube, Discord, TikTok, Facebook). A link only opens the network's own website.
- **Followed categories** (Home > Category): a heart on every category, in the list and on the category's page. Your followed categories show in a row at the top of the list. You can follow up to 100, and one that Kick stops listing stays in your row.
- **Category list order**: Default (Kick's order), Most viewers or A-Z. Your choice is remembered.
- **Language chips** on a category's streams page: pick a language to see only those streams. Your choice is remembered.
- **Live alerts banner** at the top of Following. It tells you when live alerts are switched off, or when Android doesn't allow notifications for the app. A button opens Settings, and the x closes it. A closed banner stays closed until the problem changes.
- **Backup** now includes your followed categories, the category order and the language choice. Backups made with older versions still restore.

**Fixed**
- A thin bar of the page colour above the video in the live and video players, in portrait and landscape. It showed most with the Light theme.
- An empty strip under the chat in landscape that cut the last message in half. The chat now reaches the bottom of the screen.

**Good to know**
- Language chips only appear when Kick says which language the streams use, and they only filter the 20 streams loaded on that page.
- Playback and chat work as before. The only change in the players is the layout fix above. No new libraries and no native changes.

## 0.10.1 (versionCode 13)

**New**
- **Check for updates** (Settings > Updates). Tap it to see if a newer version is on GitHub. If there is one, "Open the download page" opens it in your browser. It only runs when you tap it, and it never downloads or installs anything by itself.

**Good to know**
- It reads release tags that look like a version number, such as `v0.10.1`. Other tags (such as `New`), drafts and pre-releases are ignored.
- It tells you plainly when you already have the latest version, when your version is newer than the newest release, when nothing is published yet, when there is no connection (it gives up after 12 seconds), and when GitHub is limiting requests.
- The player, chat, `plugins/` and `package.json` are untouched: no new libraries, no native changes.

## 0.10.0 (versionCode 12)

**New**
- **Continue watching** (Home > Following): up to 10 videos you started and didn't finish, newest first, with a progress bar and the time left. Tap one to carry on, like the Resume button. The x removes it, and it comes back only if you watch more.
- **Progress bars** on the pictures in a streamer's video list.
- **Following order**: Live first (most viewers on top, then A-Z), A-Z, or Added (the order you followed them). Your choice is remembered. It shows when you follow two or more streamers.
- **Pinned streamers**: tap the pin next to a name to keep that streamer at the top in every order.
- **Live alerts > Streamers** (Settings > Notifications): choose which of the streamers you follow can alert you, with All on and All off buttons.
- **Live alerts > Quiet hours**: pick a From and an Until hour (it can run past midnight). Alerts still arrive, but without sound or vibration. The test notification tells you when it was sent silently.
- **Backup and restore** (Settings > Backup). "Back up your data" opens Android's share menu with your follows, pins, saved videos, resume spots, the Continue watching row, recent searches and settings, as text. "Restore from a backup" takes that text back. It only adds what the phone is missing, and skips anything that doesn't look right. Restart the app afterwards.

**Changed**
- Following now starts in Live first order. Choose Added to get the old order back.

**Good to know**
- A video counts as started after 10 seconds, and as finished within 30 seconds of the end.
- Videos you watched before this version appear in Continue watching after you open that streamer's video list once.
- A switched-off streamer stays in your Following list. Switching one back on doesn't announce a stream that was already running.
- Quiet-hours alerts use their own notification channel, "Live streams (quiet hours)".
- The player, chat, `plugins/` and `package.json` are untouched: no new libraries, no native changes.

## 0.9.1 (versionCode 11)

**Fixed**
- The About screen no longer says the app is for TV platforms, no longer links to the original's website, and no longer repeats the original's plan for other streaming platforms. It now says Kick Companion is an Android fork of Stream Companion, and "Open Original Project" opens the original's GitHub page.

Nothing else changed from 0.9.0.

## 0.9.0 (versionCode 10)

**New**
- **Live alerts**: a notification, with the stream title and the game, when a streamer you follow goes live. Tap it to open the stream, even if the app was closed.
- The phone does the checking, with no server: about every 10 minutes in the background and every 5 minutes while the app is open.
- Only a streamer who just went live is announced. The first look after you switch alerts on is silent, the same streamer isn't announced again within 20 minutes, and one check shows at most five alerts (any more are grouped into one "N more streamers are live").
- **Settings > Notifications**: a switch (on by default), "Send a test notification", and "Check now", which says what it found (no follows, nobody live, alerts sent, nothing new, or that Kick could not be reached).
- A new app icon (a green ring with a play mark on black) that matches the launch animation, and a matching notification icon.
- This README and this changelog.

**Fixed**
- Resuming a video no longer shows its first seconds and then jumps to your saved time. It starts at the saved position, and chat starts from the same point instead of replaying the beginning.

**For developers**
- New dependencies: `expo-notifications`, `expo-task-manager`, `expo-background-fetch`.

## 0.8.1 (versionCode 9)

**Fixed**
- The 0.8.0 build failed with `Could not find com.facebook.react:flipper-integration`. Removing the TV plugin in 0.8.0 had also removed the step that takes Flipper (a debug-only tool) out of the generated Android project. A small new plugin, `plugins/withRemoveFlipper.js`, does that one job. Nothing else changed. Use this version instead of 0.8.0.

## 0.8.0 (versionCode 8) - did not build, use 0.8.1

**New**
- **Themes** (Settings > Appearance): AMOLED Black (default), Dark, Light and Material You (Android 12+). If Material You ever fails to start, the app goes back to AMOLED Black on the next launch.
- **Search page redesigned**: recent searches with a Clear button, an x in the box, and clear loading, no-results and error states with Retry. An older search can never overwrite a newer one.
- **Launch animation**: a short black screen with a green play mark and a soft ring that fades out when the app is ready.
- Volume keys, and a headset's volume buttons, control the media volume.
- The Claude icon next to "Modified by Claude" in About.

**Fixed**
- Audio stopping 5 to 10 seconds after using the PiP headphone button. The player now keeps the phone's CPU and Wi-Fi awake while it plays.
- Chat names are darker on the light themes, so they stay readable.

**Changed**
- Android only: the iOS configuration, the iOS and TV images, the TV run script and the TV plugin were removed.
- The APK is built for arm64-v8a only, which took it from about 75 MB to about 30 MB.
- `.npmrc` sets `legacy-peer-deps=true`.

## 0.7.0 (versionCode 7)

**New**
- A **headphone button in the PiP window** that switches to background audio. (It never showed before, because the player library replaced the button list.)
- A **media card in the notification shade** (title, streamer, play/pause), with a switch in Settings. Android 13 and newer asks for notification permission when the app opens, because the card is a notification.
- A **Settings screen**: the gear icon next to the info icon on Home.
- The Claude icon next to "Modified by Claude" on the About screen.
- An eye icon with the viewer count on streamer cards, instead of the word "Viewers".

**Fixed**
- Live chat not working. The connection was rewritten: it reconnects by itself, tries alternative connection keys, and shows a short notice with the reason if chat can't connect.

## 0.6.0 (versionCode 6)

**Changed**
- The player settings panel was redesigned. Live streams and videos share one panel: Quality, Playback speed, Sleep timer, Skip interval, Player controls and Chat width.

**New**
- A **Resume** button on saved videos you have already started.

**Fixed**
- Dragging a slider in the settings panel no longer scrolls the page behind it.

## 0.5.0 (versionCode 5)

**New**
- **BetterTTV and FrankerFaceZ global emotes** in chat, next to the original's 7TV emotes.

**Fixed**
- One broken 7TV entry could drop a streamer's whole set of 7TV emotes. It is now skipped on its own.

## 0.4.0 (versionCode 4)

**New**
- **Playback speed for live streams** (0.5x to 1.25x).

**Fixed**
- The skip interval and the Controls / Gestures choice were forgotten after every video. They are now remembered.

## 0.3.0 (versionCode 3)

**New**
- **Saved videos**: a bookmark button on every video, and a Saved screen opened from the top bar on Home.
- **Recent searches** in Search, as chips that run the search again in one tap.

## 0.2.0 (versionCode 2) - first version of the fork

**Changed**
- Renamed to **Kick Companion**, with its own app id (`com.kickcompanion.appv2`), so it installs next to the original app.
- A new dark look, a themed exit confirmation and a redesigned About screen.
- **Home** has Following and Live tabs. Live shows Kick categories (icon, viewer count, tags). Tap one to see its live streams.
- Followed streamers load in parallel, no longer repeat, and refresh when you come back to the screen.
- **Streamer cards**: Follow / Unfollow updates at once, a green ring shows when a streamer is live, and tapping the avatar opens the live stream (or the videos, if they are offline).
- Search has a small back icon instead of a full-width button.

**New**
- **Player**: a quality picker (switching doesn't restart the video), playback speed for videos, a skip interval you choose, Controls or Gestures mode, a sleep timer, and a chat width slider for landscape.
- **Picture-in-picture** when you leave the app, and an **audio-only mode** (headphone icon).
- Chat reconnects by itself, with a growing delay, when the connection drops.

**Fixed**
- Video durations were shown about 1000 times too long (Kick sends milliseconds).
- A short buffering stall could leave a live stream paused until you pressed play.

**For developers**
- Plugins for picture-in-picture, display cutout, Media3 version, Flipper version, black window background and the PiP background-audio action. `react-native-video` pinned to 6.19.2, `expo-screen-orientation` added, and a Gradle command for the preview APK in `eas.json`.
