# Bar Bingo Caller (75-Ball American Bingo)

**Bar Bingo Caller** is a 100% free Windows desktop bingo caller and local Wi-Fi Smart TV / mobile phone display system built by **R & S Development** for **75-ball American B-I-N-G-O** (numbers 1–75) at bars, VFWs, legions, lodges, and community halls.

No subscriptions, no accounts, and no internet connection required—everything runs locally over your venue's Wi-Fi network.

### [Download BarBingoSetup.exe (Latest Windows Installer)](releases/latest)
*(Note: Because this is free, independent software, Windows may display a blue "Windows protected your PC" box when you run the installer. Click **More info** and then **Run anyway**.)*

🌐 **Website, Video Demos & User Manual:** [https://www.randsdevelopment.com/bingo/](https://www.randsdevelopment.com/bingo/)

---

## Key Features

* **75-Ball American Bingo Caller:** Full `1–75` (`B-I-N-G-O`) dark-themed control board with click-to-call and click-again undo, live **Game** title, **Prize** payout, and **12 built-in animated winning patterns** (*Any Line, Horizontal Line, Vertical Line, Diagonal Line, Four Corners, Letter X, Plus Sign, Letter T, Letter L, Postage Stamp, Picture Frame, Blackout*).
* **Multi-TV Wi-Fi Marquee Display:** Hosts a lightweight local web server directly on your Windows PC so any Smart TV, Fire TV, or Google TV browser on the same Wi-Fi can display the live animated board in full-screen—no HDMI splitters, cables, or TV apps required. TVs automatically reload if the caller app restarts.
* **Raffle & Door Prize Winner Screen (`RAFFLE`) — *New!*:** Draw your real physical ticket or name slip from the bucket, type it in, and fill every TV and player phone with a full-screen gold confetti celebration—without touching or clearing your active Bingo game.
  * Quick title presets (`50/50 RAFFLE`, `MEAT RAFFLE`, `DOOR PRIZE`, `BASKET RAFFLE`) or custom title.
  * Automatically groups 5+ digit ticket numbers in threes with the **last 3 digits in gold** (`120552` → `120 552`, keeps leading zeros).
  * **Tonight's Draws** session history with timestamps, **Unclaimed / Claimed** tracking, one-click **Re-Show**, and **Mark Claimed**.
  * Optional **Pin to Bottom Ticker** keeps the winning ticket scrolling until claimed.
* **In-Game Sponsor & Promo Ticker (`TICKER ON / OFF`) — *New!*:** Optional scrolling bar along the bottom of every TV **during active play** to promote local sponsors and drink specials.
  * Off by default; toggle on or off mid-game in one click from the main window.
  * Sits neatly below *Now Calling* and **never shrinks the 1–75 bingo board**.
  * Manage multiple entries (**Name** in gold + **Details** in white), toggle individual entries on/off, reorder with ▲ / ▼, pick **Slow / Normal / Fast** speed, and optionally show on player phones.
  * Automatically pauses whenever `BINGO!`, `GOOD BINGO`, `WELCOME`, or `SPONSORS` overlays are showing.
* **Hearing-Impaired Friendly Mobile Phone View & Printable QR Flyer:** Generate a Letter-size (8.5 × 11 in) printable QR code flyer (Print or Save 192 dpi PNG) with your optional Wi-Fi name. Players scan it with their phone camera to follow every called ball, pattern, raffle winner, and bingo alert live in a portrait mobile layout—no app to install.
* **Custom Welcome Banner & Automated Sponsor Slideshow:** Greet arriving players with a customizable full-screen **Welcome** banner and rotate full-screen `1920×1080` **Sponsor** graphics between games with configurable timing.
* **Two-Stage Winner Verification:** Trigger a full-screen **BINGO!** confetti alert while checking a card, then press **GOOD BINGO** to either **Clear Your Boards** (*Yes*) for the next round or **Do Not Clear Your Cards** (*No*) to continue playing for another winner.

---

## Screenshots

### Windows Caller Control Window & Configuration
| Main Caller Board | Configuration & Settings |
| :---: | :---: |
| ![Main Caller Window](mainwindo.png) | ![Configuration](configure.png) |

### New: Raffle & Door Prize Display
| Full-Screen TV Winner Overlay | Raffle / Door Prize Popup | Active Raffle & Tonight's Draws |
| :---: | :---: | :---: |
| ![Raffle on TV](<raffle on tv.png>) | ![Raffle Settings](<raffle settings.png>) | ![Raffle Active](<raffle active.png>) |

### New: In-Game Sponsor & Promo Ticker
| In-Game Ticker Settings | Live Scrolling Ticker Strip (TV Bottom Bar) |
| :---: | :---: |
| ![Ticker Settings](<ticker settings.png>) | ![Live Ticker Bar](ticker.png) |

### Player Mobile Phone View (Hearing-Impaired Friendly)
| Mobile Board & Pattern | Live Ball Call Pop-Up | Mobile BINGO! Alert |
| :---: | :---: | :---: |
| ![Phone New Game](<Phone_newgame and layout.png>) | ![Phone In Play](Phone_inplay.png) | ![Phone BINGO](Phone_BINGO.png) |

### TV Marquee Extras (Welcome Banner, Sponsors & Printable QR Flyer)
| Welcome Banner | Sponsor Slideshow | Printable QR Code Flyer |
| :---: | :---: | :---: |
| ![Welcome Banner](welcome_banner.png) | ![Sponsors](sponsers.png) | ![QR Code Print](qr_code_print.png) |

### Two-Stage Winner Screens (TV & Phone)
| Clear Your Boards (Next Game) | Do Not Clear Cards (Keep Playing) |
| :---: | :---: |
| ![Winner Clear Boards](<winner clear.png>) | ![Winner Keep Playing](<winner gook keep playing.png>) |
| ![Phone Winner Clear](Phone_Winner_Clear_Your_Cards.png) | ![Phone Winner Keep](Phone_Winner_Keep_Playing.png) |

---

## Part 1: One-Time Computer Setup

1. **Install the App:** Double-click `BarBingoSetup.exe` on your Windows 10/11 PC and follow the prompts.
2. **Set Your Wi-Fi Profile to Private:**
   * Make sure the Windows PC is connected to the **exact same Wi-Fi network** as your TVs and player phones (not an isolated Guest Wi-Fi).
   * Open **Windows Settings > Network & internet > Wi-Fi**, click your connected network, and set **Network profile type** to **Private** (*if left on Public, Windows Firewall blocks TVs and phones from connecting*).
   * If Windows Firewall asks whether to allow the app, click **Allow**.
3. **Prevent Sleep Mode (Recommended):**
   * Open **Windows Settings > System > Power & sleep** and set the PC to **Never** sleep while plugged in so TVs stay connected all night.
4. **Reserve a Static IP (Optional Pro Tip):**
   * Reserve a fixed IP address for your Bingo PC in your router so your saved TV bookmarks and laminated QR flyers never change from week to week.

---

## Part 2: Connecting Smart TVs & Player Phones

1. **Launch the App:** Double-click **Bar Bingo Caller** on your Windows desktop.
2. **Find the TV Display Address:** Look at the top right of the caller window next to **TV display:** (for example: `http://192.168.1.50:5000`).
   * *Tip:* If more than one address appears, use the one matching your Wi-Fi router (usually starting with `192.168.` or `10.`).
3. **Connect Your Smart TVs:**
   * Open the web browser on each Smart TV (Samsung Internet, LG Web Browser, Amazon Silk on Fire TV, or a Google/Android TV browser).
   * Click the **top address bar** (not the Google/Bing search box), type the exact `http://...:5000` address with no spaces, and press **Go / Enter**.
   * Switch to **Full-Screen** and **bookmark the page** so next week's setup takes 5 seconds.
4. **Print the QR Flyer for Player Phones (Optional):**
   * Click **QR Flyer** in the top right of the caller window (pick your Wi-Fi address if prompted), optionally type your venue's Wi-Fi name, and click **Print…** or **Save PNG…**.
   * Tape copies by the door or laminate a few for tables—players join your Wi-Fi, point their phone camera at the QR code, and follow every ball and raffle winner live.

---

## Part 3: Running Bingo, Raffles & Sponsors

* **Configure Settings:** Click **Configure** to set your **Web Server Port** (default `5000`), **Sponsors** image folder & seconds per card, **Welcome banner** title & message, and **In-Game Ticker** entries & scroll speed. All settings save automatically between nights.
* **Set Up the Round:** Enter the **GAME** title and **PRIZE**, and use the ◀ ▶ arrows to select any of the **12 built-in winning patterns**. Every TV and phone updates live.
* **Call Numbers:** Click each drawn number (`1–75`) on the board.
  * Calling a number automatically dismisses Welcome, Sponsors, or Raffle overlays so the board is immediately back on screen.
  * *Hit the wrong number?* Click it again to un-call it.
* **In-Game Sponsor Ticker:** Click **TICKER** along the bottom bar to turn your scrolling sponsor & drink-special strip on or off anytime during play (turns blue when **TICKER ON**).
* **Raffles & Door Prizes:** Click **RAFFLE** to open the floating popup beside the board. Pick a title preset, type the real ticket number or winner's name, and press **Enter** to broadcast it full-screen without touching the Bingo board. Use **Tonight's Draws** to **Re-Show** or **Mark Claimed**, and press **Back to Bingo** (or call the next ball) to return.
* **When Someone Shouts BINGO:**
  1. Click **BINGO!** to show the full-screen celebration while you verify the card (auto-clears after ~12 seconds, or click again to dismiss if not a good bingo).
  2. Click **GOOD BINGO** and choose:
     * **Yes:** Shows *Clear Your Boards* and resets the board for the next game.
     * **No:** Keeps the called numbers and shows *Do Not Clear Your Cards* so play continues.
     * **Cancel:** Closes the prompt with no changes.
* **Silent Reset:** Click **RESET** in the bottom-right corner at any time to clear the board back to 0 of 75 without an announcement.

---

## Quick Troubleshooting

* **TV says "Can't reach this page" or spins forever:** Confirm (1) Bar Bingo Caller is open on the PC, (2) PC and TV are on the exact same Wi-Fi, (3) PC Wi-Fi is set to **Private**, and (4) the address starts with `http://` (no `s`) and ends with `:5000` with no spaces.
* **TV opens Google/Bing search instead of the board:** The address was typed into a search box rather than the browser's top URL address bar.
* **"Connection lost – retrying…" appears on the TV:** The PC went to sleep or the app was closed. Wake the PC or reopen the app—TVs reconnect and auto-reload automatically.
* **TICKER ON is blue, but nothing scrolls:** Open **Configure → In-Game Ticker** and verify at least one entry is checked and has text. Note that the ticker pauses during overlays and is hidden on phones unless *Also show the ticker on player phones* is enabled.
* **Phones scan the QR flyer but won't load:** Have players turn off cellular data and confirm they aren't on a Guest Wi-Fi with *client isolation* enabled.

---

## License

Freeware — Copyright (c) 2026 **R & S Development**. See `LICENSE` for full terms.
