# Copper Steam Idler

**Copper Steam Idler** is a Qt 6 / C++ port of **Idle Master Extended** that
idles your Steam games to earn trading card drops the fastest possible way.

- **Repository:** <https://github.com/MohamedSubarashi/CopperSteamIdler>
- **Download (latest release):** <https://github.com/MohamedSubarashi/CopperSteamIdler/releases/latest>
- **Steam group:** <https://steamcommunity.com/groups/coppersteamidler>
- **Support / donate:** <https://ko-fi.com/mohamedsubarashi>

## Requirements

- Windows 10/11 (64-bit)
- The **Steam client** must be running and signed in.
- The download is self-contained — unzip and run `CopperSteamIdler.exe`.

## Installation

1. Download `CopperSteamIdler-<version>-win64.zip` from the
   [Releases](https://github.com/MohamedSubarashi/CopperSteamIdler/releases) page.
2. Unzip it to any folder (for example `C:\Program Files\Copper Steam Idler`).
3. Make sure Steam is running and signed in.
4. Run `CopperSteamIdler.exe`.

Windows may show a SmartScreen prompt because the build is not code-signed:
choose **More info → Run anyway**.

## Signing in

Copper Steam Idler reads your Steam Community session from a single cookie,
`steamLoginSecure`. Choose **File → Sign In…**:

- **Login with browser** — opens the Steam login page in your default browser.
  If your default browser is **Firefox**, the `steamLoginSecure` cookie is
  captured automatically from `cookies.sqlite` once you finish signing in.
- **Open sign-in window** — an optional DevTools-based sign-in window for
  Chromium-based browsers (Chrome/Edge/Brave), whose cookies are encrypted.
- **Enter cookie manually** — always available via **Settings → Advanced**.

### Finding your steamLoginSecure cookie

If you need to paste the value manually:

1. Sign in to <https://steamcommunity.com> in your browser.
2. Open the browser developer tools (usually `F12`) → **Application/Storage →
   Cookies → https://steamcommunity.com**.
3. Find the cookie named `steamLoginSecure` and copy its **value**
   (it looks like `7656119...%7C%7C...`).
4. In Copper Steam Idler open **File → Settings → Advanced**, paste the value
   and click **Update**. It is validated against Steam before it is saved.

## Features

- Sign in with your default browser (Firefox cookie capture), a DevTools sign-in
  window, or manual cookie entry.
- Always-visible system tray icon with a right-click menu
  (Show / Pause / Resume / Skip / Exit).
- Game selection: all card-eligible games, a hand-picked list, or your whole
  Steam library.
- Idling strategies: fast, one-at-a-time, many-then-one, one-then-many; up to
  30 simultaneous games.
- Custom simultaneous-idle duration and per-game time-played goals.
- Pause / resume / skip, blacklist, per-game drop counters and a progress bar.
- On completion: do nothing, shut down, sleep or hibernate.
- Session and lifetime statistics.
- Interface languages (see below).

## Languages

The interface can be displayed in:

| Language | Notes |
| --- | --- |
| English | source language |
| Français | |
| Español | |
| Português (Brasil) | |
| العربية | full right-to-left mirroring |

Choose the language under **Settings → Interface Language**. The first entry,
**System default**, follows your Windows locale; any other choice takes effect
after you restart the application.

## Troubleshooting

- **"Steam is not running"** — start the Steam client and sign in first.
- **Icons or the username look wrong** — make sure you are on the latest release.
- **The tray icon seems missing** — Windows 11 may place it in the hidden-icons
  overflow; open the `^` area near the clock and drag the Copper icon onto the
  taskbar.
- **Login keeps failing** — Steam rate-limits repeated API calls; wait a few
  minutes and try again.

## Credits & license

Maintained by [MohamedSubarashi](https://github.com/MohamedSubarashi). A port of
**Idle Master Extended** by jshackles and JonasNilson. Licensed under **GPLv2**.
