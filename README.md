<div align="center">

# 🎵 RAFVIA

**A free, ad-free Spotify-style music player for Android.**  
Stream and download any song. Listen offline. No account needed.

[![Version](https://img.shields.io/badge/version-2.1-1DB954?style=flat-square)](https://github.com/rejaul123/RAFVIA/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/rejaul123/RAFVIA/total?style=flat-square&color=1DB954)](https://github.com/rejaul123/RAFVIA/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20(minSdk%2024)-3DDC84?style=flat-square&logo=android&logoColor=white)](https://github.com/rejaul123/RAFVIA/releases/latest)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)

<br/>

<a href="https://github.com/rejaul123/RAFVIA/releases/latest/download/RAFVIA.apk">
  <img src="https://img.shields.io/badge/Download%20APK-v2.1%20•%2018%20MB-1DB954?style=for-the-badge&logo=android&logoColor=white" alt="Download RAFVIA APK" />
</a>

<br/>
<br/>

<img src="assets/screenshots/now-playing.jpg" alt="RAFVIA Now Playing screen" width="320" />

</div>

---

## ✨ Features

- **Stream any song** — search and play immediately, no YouTube API key required
- **Download any song** — save tracks from the Now Playing screen or the song menu
- **Download full albums** — one tap to grab an entire album or playlist
- **Offline playback** — downloaded music lives in **Library → Downloads** and plays with no internet
- **Background & screen-off playback** — keep listening when you leave the app or lock your phone
- **Fast start** — songs begin quickly, with smarter buffering on everyday phones
- **Smooth on low-end devices** — lighter image loading and buffers so RAFVIA stays responsive
- **Smart Shuffle** — mix your queue without the usual repeats
- **Suggested for you** — related songs on the Home screen, based on what you listen to
- **Endless autoplay** — when your queue ends, related songs keep playing
- **Playback speed** — 0.5x to 2x, for every song
- **Public playlists** — share your playlists so anyone can find them in Search, and save other people's playlists to your library
- **Audio disk cache & next-track preload** — faster seek and track switches with up to 192 MB LRU cache (64 MB on low-RAM phones)
- **Audio quality & data saver** — separate Low / Normal / High quality for Wi-Fi, mobile data, and downloads
- **Backup & restore** — export and restore your liked songs, playlists, and settings as a JSON file
- **Resume last session** — remembers your last track, queue, and position on app open
- **Search inside lists** — filter and play songs inside any playlist, Liked Songs, or Downloads
- **Alternative source** — switch a track to a different YouTube version if the default match is wrong
- **Export downloads** — copy downloaded tracks to your phone's shared `Music/RAFVIA` folder
- **Audio output switcher** — switch between speaker, Bluetooth, and wired headphones
- **In-app updates** — RAFVIA tells you when a new version is out and installs it for you
- **Lyrics** — follow along while a track is playing
- **Home-screen widget** — control playback without opening the app
- **No account, no ads** — install and listen. Nothing to sign up for.

## 🛠️ Tech stack

| | |
| --- | --- |
| Language | **Kotlin** |
| UI | **Jetpack Compose** |
| Playback | **Media3 / ExoPlayer** |
| Images | **Coil** |

## 📲 Install

1. Tap **[Download APK](https://github.com/rejaul123/RAFVIA/releases/latest/download/RAFVIA.apk)** — this always gets the latest release.
2. Open the file on your phone. When Android asks, allow installs from this source.
3. Tap **Install**, then open **RAFVIA**.

**Upgrading from v1.2:** uninstall the old app first, then install this APK. The signing key changed in v1.3, so Android will not install over v1.2. *(Uninstalling may clear locally saved library data.)*

**v1.3 and later:** you can install this APK directly over the previous version.

**From v1.8 on:** updates come inside the app. RAFVIA checks for a new version when you open it and shows an **Update** button. You can also check any time in **Settings → About** (tap the text). If you have v1.7 or older, install v1.8 from this page once.

Requires **Android 7.0** or newer (API 24+).

## 📝 Changelog

### v2.1
- **Mood & genre tiles now show top songs**, prioritizing English, Bangla, Hindi and Urdu
- The **Trending** and **YouTube** tiles under Start browsing also open a top-songs list with the same language mix

### v2.0
- **Smoother performance:** release optimization (`debuggable=false`), Media3 audio disk cache (up to 192 MB, 64 MB on low-RAM phones), and automatic preloading of the next queued track. Clear cache anytime in **Settings → About**
- **Audio quality & data saver:** set Low, Normal, or High quality separately for Wi-Fi, mobile data, and downloads (**Settings → About**)
- **Backup & restore:** export your liked songs, playlists, and settings to a JSON file and restore them anytime (**Settings → About**)
- **Resume last session:** automatically remembers your last track, queue, and position when you reopen RAFVIA
- **Search inside playlists, Liked Songs & Downloads:** tap **⋮** at the top right of any list → **Search in this list**
- **Alternative source:** tap **⋮** on Now Playing → **Alternative source (YouTube)** to pick another version of a song
- **Export downloads:** copy downloaded songs to shared `Music/RAFVIA` from **Downloads → ⋮ → Export all to Music/RAFVIA** or **Settings → About**
- **Audio output device switcher:** switch between phone speaker, Bluetooth, or wired headphones from **Now Playing → ⋮** or **Settings → About**

### v1.9
- **Public playlists:** open one of your playlists, tap **⋮** and choose **Share publicly**. Type your creator name once. Anyone can now find it in **Search** by its name or your name
- Change your songs and tap **⋮ → Update public playlist** to update it, or **Stop sharing** to make it private again
- Public playlists show up in Search results and in **Popular playlists** on Home. Open one to play all or any song, and tap **⋮ → Save to Your Library** to keep a copy
- **Report playlist** in the **⋮** menu. Playlists reported by 3 people are hidden automatically. Bad words in names are blocked
- No login and no personal data. Only the playlist name, your creator name and the song list are shared

### v1.8
- Playback speed now works for every song, including YouTube songs, and it stays the same after you restart the app
- New **Suggested for you** row on Home, above **Recently played**, based on the songs you play. It updates as you listen
- Endless autoplay: when your queue ends, related songs keep playing one after another
- In-app updates: RAFVIA checks for new versions and installs them for you. Tap the text in **Settings → About** to check now

### v1.7
- Bottom navigation bar now shows correctly on every phone (Samsung S23 and others) — adapts automatically to each phone's screen and navigation bar

### v1.6
- Downloads now work for any song, using a more reliable method
- Fixed a crash when opening **Settings**

### v1.5
- Added the creator’s Facebook contact under **Settings → About**

### v1.4
- App renamed to **RAFVIA**
- Download any song, plus full albums
- Offline listening in **Library → Downloads**
- Performance tweaks for low-end phones

### v1.3
- Play songs from YouTube without an API key
- Search **Songs** list shows real YouTube results
- Faster playback start

## ❓ FAQ

**Is RAFVIA safe?**  
Yes. The app does **not** request access to your contacts, gallery, camera, SMS, or location. It has no backend server and does not collect personal data. Playback, downloads, and your library stay on your device. You can confirm this yourself in **Settings → Apps → RAFVIA → Permissions**.

**Do I need an account?**  
No. There is no sign-in, and there are no ads.

**Where do downloads go?**  
Open **Library → Downloads**. Those tracks play offline.

**Google Play Protect warned me?**  
That can happen with apps installed outside the Play Store. The APK is published here so you can download it from the official source. If you want a second opinion, you can scan the file on [VirusTotal](https://www.virustotal.com).

**Need help?**  
[Open a bug report](https://github.com/rejaul123/RAFVIA/issues/new?template=bug_report.md) and include your device, Android version, and RAFVIA version.

## 👤 Creator

Built by **[REZAUL KARIM RAFI](https://github.com/rejaul123)**.

[![Facebook](https://img.shields.io/badge/Facebook-REZAUL%20KARIM%20RAFI-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/REzaulkarimrafii/)

## ⚠️ Disclaimer

RAFVIA is provided for personal use. Please respect copyright and only download music you have the right to use. RAFVIA is an independent project and is **not affiliated with, endorsed by, or associated with YouTube, Spotify, or their parent companies**.

## 📄 License

The contents of this repository are licensed under the [MIT License](LICENSE).

The RAFVIA Android app binary (the APK) is provided **as-is**, without warranty of any kind.
