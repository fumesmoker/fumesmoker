<h1 align="center">Hi, I'm Mihai 👋</h1>

<p align="center">
  Developer building desktop apps, bots and web tools, from native <b>Rust</b> to <b>Python</b> and the web.<br/>
  Currently working on <a href="https://github.com/fumesmoker/lumen-music-releases"><b>Lumen</b></a>, a GPU-rendered music player for Windows.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white" alt="Rust"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white" alt="PowerShell"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML"/>
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
  <img src="https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows"/>
</p>

---

## 🎵 Featured project: Lumen

<a href="https://github.com/fumesmoker/lumen-music-releases/releases/latest">
  <img src="https://img.shields.io/github/v/release/fumesmoker/lumen-music-releases?style=flat-square&label=latest&color=8A2BE2" alt="Latest release"/>
</a>
<a href="https://github.com/fumesmoker/lumen-music-releases/releases">
  <img src="https://img.shields.io/github/downloads/fumesmoker/lumen-music-releases/total?style=flat-square&color=blueviolet" alt="Downloads"/>
</a>
<img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square" alt="Windows"/>
<img src="https://img.shields.io/badge/built%20with-Rust-000000?style=flat-square&logo=rust" alt="Rust"/>

**Lumen** is a native music player for Windows, written from scratch in Rust. The interface is drawn directly on the GPU (no Electron, no browser shell), so it starts fast and stays light.

**Highlights**

- 🎧 **Local library playback**: MP3, FLAC, WAV, OGG and M4A/AAC, with tag and cover-art reading
- 🔀 **DJ mix**: songs blend into the next one on the beat, with tempo matching
- 🎤 **Timed lyrics and karaoke mode**: lyrics follow the song; click a line to jump to it
- 📻 **Podcasts and streaming sources**, plus playlist import
- 🎚️ **Equaliser**, themes, and a custom title bar that follows the theme
- 📱 **iPod mode**: a compact click-wheel player for small screens
- 🔔 **Auto-updates** with signed releases, a system-tray mode and an installer

**Under the hood:** `eframe`/`egui` (OpenGL UI) · `rodio` + `symphonia` (audio decoding) · `lofty` (tags) · `rayon` (parallel library scanning) · `ed25519` signatures for updates · a companion Rust server.

👉 **[Download the latest version](https://github.com/fumesmoker/lumen-music-releases/releases/latest)**: grab `Lumen Setup.exe` and run it.

---

## 🤖 LumenBot

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord"/>
<img src="https://img.shields.io/badge/Twitch-9146FF?style=flat-square&logo=twitch&logoColor=white" alt="Twitch"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>

A **Discord and Twitch bot** that tracks **League of Legends** and **Valorant** ranked games for linked accounts.

- 📈 Posts every new game: win/loss, champion or agent, K/D/A, CS or ACS/HS%, **LP/RR gained or lost**, rank and promotions
- 📊 `/stats`, `/recent`, `/lastgame` and a server **leaderboard** over 24h, 7 days, 30 days or all time
- 🧮 Works out League LP changes per game, including promotions, demotions and dodges, since Riot's match data doesn't include LP
- 🎮 Mini-games (skin guessing, a daily skin puzzle) with coins, streaks and a button-driven shop
- 📺 **Twitch chat commands** (`!rank`, `!lastgame`, `!today`, `!mmr` and more) for streamers, with Discord and Twitch sign-in on a companion website

---

## ✏️ Trace

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
<img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA"/>
<img src="https://img.shields.io/badge/mobile-first-black?style=flat-square" alt="Mobile first"/>

A **camera tracing app for drawing**. Pick an image and it floats over your phone's live camera, so you can trace it onto paper.

- 🤏 Pinch to move, scale and rotate the image, then **lock** it in place
- 🌗 Opacity slider, **outline mode**, mirror and a rule-of-thirds grid
- 📷 Switch between cameras; hide the controls for a clean view
- 📲 Installable as an app (PWA) that works offline, in a single dependency-free HTML file

👉 **[Try Trace](https://fumesmoker.github.io/trace/)** on your phone · [source](https://github.com/fumesmoker/trace)

---

## 📂 Projects

| Project | Description | Stack |
|---|---|---|
| [**lumen-music-releases**](https://github.com/fumesmoker/lumen-music-releases) | Public downloads and release notes for Lumen | Releases |
| **lumen-music** *(private)* | Source code for the Lumen player and its server | Rust · PowerShell |
| **LumenBot** | Discord and Twitch bot tracking League and Valorant ranked progress | Python · SQLite |
| [**Trace**](https://github.com/fumesmoker/trace) | Camera tracing web app for drawing ([live](https://fumesmoker.github.io/trace/)) | JavaScript · PWA |

---

## 📊 GitHub stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=fumesmoker&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=fumesmoker&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=fumesmoker&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

---

<p align="center"><i>Always building something. Thanks for stopping by!</i></p>
