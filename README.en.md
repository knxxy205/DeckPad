<p align="center"><img src="images/demo-en.gif" width="800" alt="DeckPad demo: press a button on the phone and the computer reacts, then allow a coding agent from the phone"></p>

<p align="center">
<a href="../../releases/latest"><img alt="Latest version" src="https://img.shields.io/badge/version-0.4.0-FF684D"></a>
<img alt="Runs on macOS, Windows, Android, iOS" src="https://img.shields.io/badge/runs%20on-macOS%20%7C%20Windows%20%7C%20Android%20%7C%20iOS-24262D">
<a href="LICENSE.md"><img alt="Free to use" src="https://img.shields.io/badge/license-free%20to%20use-24262D"></a>
</p>

<p align="center"><a href="README.md">Bahasa Indonesia</a> · <b>English</b></p>

<p align="center">
<a href="https://deckpad-silk.vercel.app/?lang=en"><b>Try it in your browser</b></a> · <a href="#download"><b>Download</b></a> · <a href="https://github.com/knxxy205/DeckPad"><b>Star on GitHub</b></a>
</p>

**Got an idle phone? Make it the remote for your computer.** When your coding agent asks for permission, answer from your phone.

DeckPad turns your phone into a button deck, mouse, keyboard, webcam and second screen for Mac and Windows. Phone and computer talk directly over your home Wi-Fi or a USB cable. Free, with no account, ads or tracking.

**[Try it on the web first](https://deckpad-silk.vercel.app/?lang=en)**: press the buttons right in your browser, with sample data and nothing to install.

<p align="center"><img src="images/hero-en.png" alt="DeckPad on a Mac, with the Deck and Agents pages on a phone"></p>

## Download

| Device | File | Needs |
|---|---|---|
| **Mac** | [DeckPad-0.4.0.dmg](../../releases/latest/download/DeckPad-0.4.0.dmg) | macOS 13 or later, Intel or Apple silicon |
| **Windows** | [DeckPad-0.4.0-Setup.exe](../../releases/latest/download/DeckPad-0.4.0-Setup.exe) | Windows 10 or 11, 64-bit |
| **Android** | [DeckPad-0.4.0-arm64-v8a.apk](../../releases/latest/download/DeckPad-0.4.0-arm64-v8a.apk) | Android 7.0 or later. Older 32-bit phones: [armeabi-v7a](../../releases/latest/download/DeckPad-0.4.0-armeabi-v7a.apk) |
| **iPhone** | [DeckPad-0.4.0-iPhone.ipa](../../releases/latest/download/DeckPad-0.4.0-iPhone.ipa) | iOS 15 or later, installed with [Sideloadly](https://sideloadly.io) |

Install it on the computer **and** the phone. To verify a file, use [SHA256SUMS.txt](../../releases/latest/download/SHA256SUMS.txt).

## Start in three steps

1. Open DeckPad on the computer and the phone, both on the same home Wi-Fi.
2. On the computer, click **Pair**. A QR code appears.
3. On the phone, tap **Scan QR code**. From then on they connect by themselves.

No Wi-Fi? Plug in a USB cable and follow the guide in the app.

## What it does

### Deck

![Arranging the deck on a computer](images/desktop-deck-en.png)

- Buttons for shortcuts, apps, websites, sound effects and OBS. Drag to arrange, pick colors and icons.
- **Smart Deck** changes the buttons with the app in front: Premiere Pro, After Effects, DaVinci Resolve, CapCut, Photoshop, Figma, VS Code, browsers, Word, Excel and more.

### Mouse, music and computer

| | |
|---|---|
| ![Mouse](images/phone-mouse-en.png) | ![Music](images/phone-music-en.png) |
| **Mouse and keyboard.** One finger moves, two scroll, three drag. | **Music.** Song, lyrics, controls and volume per app. |
| ![Computer](images/phone-computer-en.png) | ![Clock](images/phone-clock-en.png) |
| **Computer.** Processor, memory, temperature, battery, network, brightness, mic and screenshots. | **Clock.** Full screen, with Dex for company. |

### Coding agents

![The Agents page](images/desktop-agents-en.png)

- See which agent is working, for how long, and what is left of its limits. Dex tells you when one finishes, fails or asks something.
- Knows Claude Code, Claude Desktop, Codex, Antigravity, Gemini CLI, GitHub Copilot, OpenCode, Qwen Code, Kilo Code, Kimi Code, Cline, Goose and a few more. Limits only show when the agent provides them.
- **Allow or deny from your phone** for Claude Code, Codex, OpenCode, Kilo Code and Qwen Code.

Watching agents is off until you turn it on.

### Second screen · Beta

![Placing the screen](images/desktop-screen-en.png)

- **Extend** adds room to work on a phone or another computer. **Mirror** shows the computer's screen as it is: pinch to zoom, and the keyboard opens by itself when you tap a text field.
- Up to two screens at once.

> [!IMPORTANT]
> This is still a beta. How smooth it is depends on your Wi-Fi and graphics card, and 60 fps is a target, not a promise. Don't make it your only screen for important work. Most stable: a USB cable for the phone, a LAN cable between computers.

### Webcam and files

- **Webcam:** your phone's camera at up to 1080p in Zoom, Discord, OBS or a browser.
- **Files:** drop files on DeckPad, up to 4 GB each, sent directly without the internet. The receiver is asked first, unless **Save files without asking** is on at that computer (off by default).

The app speaks Indonesian and English, and one computer can remember up to five devices.

## Installing

<details>
<summary><b>Mac</b></summary>

1. Open the `.dmg`, drag DeckPad to **Applications** and open it.
2. DeckPad isn't notarized by Apple yet, so macOS holds it back once. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
3. Follow the setup in the app. **Accessibility** lets the phone move the mouse and type. **Screen Recording** is only needed for Second screen.

**The phone as a webcam on a Mac** goes through the OBS virtual camera: install [OBS](https://obsproject.com/download), click **Start Virtual Camera** once, quit OBS, then pick **OBS Virtual Camera** in Zoom.
</details>

<details>
<summary><b>Windows</b></summary>

1. Run `Setup.exe`. It has no publisher certificate yet, so SmartScreen may appear. Check the file's SHA-256 first, then choose **More info → Run anyway**. If your antivirus names a threat, stop and [report it here](../../issues).
2. If the firewall asks, allow **Private networks**.
3. For the webcam, pick **DeckPad Camera** in Zoom, Discord, OBS or a browser.
</details>

<details>
<summary><b>Android</b></summary>

1. Open the `.apk` on your phone and allow installs from the app you opened it with.
2. Not sure which one? Take `arm64-v8a`.
</details>

<details>
<summary><b>iPhone</b></summary>

1. Install [Sideloadly](https://sideloadly.io) on a computer and connect the iPhone.
2. Load the `.ipa` and install it with your own Apple ID.
3. On the iPhone, open **Settings → General → VPN & Device Management** and trust that Apple ID.

With a free Apple ID, Apple lets it run for 7 days. After that, install it again the same way.
</details>

## Updates

DeckPad looks for new versions on this page. Mac, Windows and Android can update from inside the app. An iPhone is only told, and you install it again with Sideloadly. Your pairings and settings stay.

## Security and privacy

- Network connections use TLS 1.3, and every device has to be paired first with a QR code or PIN.
- Remove a device at any time from the phone or the computer. Its access ends at once.
- Agent chats, project names, tokens and keys are not stored and not sent to the phone. The one exception: if you turn on allow or deny, the request itself shows on your phone.
- Use it on a network you trust, not public Wi-Fi. Don't open its port to the internet.

[PRIVACY.md](PRIVACY.md) has the details, including everything that goes out to the internet. Found a security hole? See [SECURITY.md](SECURITY.md).

## Questions

**Is it free?** Yes, at home and at work.

**Is the source available?** Not yet. This repository holds the installers, the documentation and the issue tracker.

**The phone can't find the computer.** Check that both are on the same Wi-Fi, not a guest network, with VPNs off. Still nothing? Use a USB cable, or type the IP address shown on the computer.

**Why are an agent's limits empty?** Not every agent provides them. They appear once the agent is signed in and has been used.

**Something is wrong.** Open **Settings → About → Beta report** on the computer, copy it, and [open an issue](../../issues/new/choose). Leave out PINs, QR codes and private screenshots.

## Like DeckPad?

Star this repo so more people can find it. Got an idea or found a bug? [Tell me here](../../issues/new/choose).

## License

DeckPad is free to install and use, at home and at work, but it is **not open source**. Share it with a link to this page; don't re-upload or sell the installers. The full text is in [LICENSE.md](LICENSE.md), and third-party licenses are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

Button icons by [Icons8](https://icons8.com). Agent logos from [LobeHub](https://github.com/lobehub/lobe-icons). Other product names and logos belong to their owners, and DeckPad is not affiliated with them.
