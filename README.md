# Bar Bingo Caller (75-Ball American Bingo)

**Bar Bingo Caller** is a 100% free Windows desktop caller, mobile remote, and local Wi-Fi TV display system built by **R & S Development** for **75-ball American B-I-N-G-O** (numbers 1–75) at bars, VFWs, lodges, and community halls [0.1.5].

No subscriptions, no accounts, and no internet connection required—everything runs locally over your venue's Wi-Fi network [0.1.5].

### [Download BarBingoSetup.exe (Latest Windows Installer)](releases/latest)
*(Note: Because this is free, unsigned software, Windows may display a blue "Windows protected your PC" box when you run the installer. Click **More info** and then **Run anyway** [0.1.5].)*

---

## Key Features

* **75-Ball American Bingo Caller:** Full `1–75` (`B-I-N-G-O`) control board with instant toggle/undo, Game #, Prize, and custom Winning Pattern selection (Standard, Four Corners, X, Blackout, and more).
* **Multi-TV Wi-Fi Marquee Display:** Hosts a local web server directly from your Windows PC so any smart TV, Fire TV, or Google TV on the same Wi-Fi can display the live board in full-screen [0.1.5].
* **Mobile Phone Remote Control:** Control the entire game right from your phone while walking the floor—pick numbers, start new games, change layouts, and verify winners without being tied to the computer.
* **Printable QR Code for Instant Phone Connection:** Generate and print a QR code right from the app so hosts or bartenders can scan it with their phone camera to connect immediately.
* **Custom Welcome Banner & Sponsor Rotation:** Display a custom welcome banner between rounds and rotate local business sponsors or drink specials right on the bar TVs.
* **Two-Stage Winner Verification:** Pause the game with a **BINGO!** alert while checking cards, then trigger either a **Clear Your Boards** screen for the next round or a **Do Not Clear Boards** screen to play on for a second winner.

---

## Screenshots

### Windows Caller Control Panel & Configuration
| Main Caller Board | Configuration & Settings |
| :---: | :---: |
| ![Main Screen](<main screen.png>) | ![Configuration](configure.png) |

### Mobile Phone Remote
| Game Setup & Layout | In-Play Number Calling | Mobile BINGO Alert |
| :---: | :---: | :---: |
| ![Phone New Game](<Phone_newgame and layout.png>) | ![Phone In Play](Phone_inplay.png) | ![Phone BINGO](Phone_BINGO.png) |

### TV Marquee Extras (Welcome Banner, Sponsors & QR Setup)
| Welcome Banner | Sponsor Display | Printable QR Code |
| :---: | :---: | :---: |
| ![Welcome Banner](welcome_banner.png) | ![Sponsors](sponsors.png) | ![QR Code Print](<qr code print.png>) |

### Two-Stage Winner Screens (TV & Phone)
| Clear Your Boards (Next Game) | Do Not Clear Boards (2nd Winner) |
| :---: | :---: |
| ![Winner Clear Boards](<winner clear.png>) | ![Winner Keep Boards](<winner gook keep paying.png>) |
| ![Phone Winner Clear](Phone_Winner_Clear_Your_Cards.png) | ![Phone Winner Keep](Phone_Winner_Keep_Playing.png) |

---

## Part 1: One-Time Computer Setup

1. **Install the App:** Double-click `BarBingoSetup.exe` on the bar's Windows computer and follow the prompts [0.1.5].
2. **Check Your Wi-Fi Setting:**
   * Make sure the Windows computer is connected to the **exact same Wi-Fi network** as the bar's TVs and phones (not a separate Guest Wi-Fi) [0.1.5].
   * Open **Windows Settings > Network & internet > Wi-Fi**, click your connected Wi-Fi network, and make sure **Network profile type** is set to **Private** (if it is set to *Public*, Windows will block the TVs and phones from connecting) [0.1.5].
3. **Prevent Sleep Mode (Recommended):**
   * Open **Windows Settings > System > Power & sleep** and set the PC to **Never** sleep while plugged in so the TVs don't disconnect mid-game.

---

## Part 2: How to Set Up the Bar TVs & Phone Remote

1. **Start the Caller App:** Double-click the **Bar Bingo Caller** icon on the Windows desktop [0.1.5].
2. **Find the Computer's Address:** Look at the top of the Caller window for the computer's local web address (for example: `192.168.1.50:5000` or `10.0.0.15:5000`) [0.1.5].
   * *Tip:* If more than one address is listed, use the one starting with `192.168.` or `10.`.
3. **Connect the Bar TVs:**
   * Open the built-in **Internet / Web Browser** app on each smart TV (or Fire TV / Google TV stick) [0.1.5].
   * Type in the computer's `http://...:5000` address and press **Go / Enter** [0.1.5].
   * Press **Full-Screen** and **bookmark the page** on each TV so next week's setup takes 5 seconds [0.1.5].
4. **Connect Your Phone Remote (Optional):**
   * Open the **QR Code** option in the desktop app (or print it out for the bar) and scan it with your phone's camera while connected to the bar's Wi-Fi to open the mobile remote controller.

---

## Part 3: How to Run a Bingo Game

* **Configure Banners & Sponsors:** Use the **Configure** menu to set up your bar's **Welcome Banner** and **Sponsor** slides, or toggle them on between games.
* **Set Up the Round:** From either the Windows PC or your Phone Remote, enter the **Game #** and **Prize**, and pick the **Winning Pattern**. It updates on all TVs automatically.
* **Call Numbers:** As you draw balls, tap the matching number on the PC or your phone.
  * The button highlights green and pops up large on every TV along with the previous called numbers.
  * *Made a mistake?* Tap the same number again to un-call it.
* **When Someone Calls BINGO:**
  1. Tap the **BINGO!** button to pause the game and display the BINGO check alert on the TVs while you verify the player's card.
  2. Once verified, tap **Good BINGO**. A prompt will ask if you want to clear the screen (**Yes**, **No**, or **Cancel**):
     * **Yes:** Clears the board and displays the winner screen telling players to **clear their boards** for the next game.
     * **No:** Keeps the called numbers on the screen and displays the winner screen telling players **do not clear their boards** so you can keep playing the same round for a second winner.
     * **Cancel:** Returns to the current state without making changes.
* **Manual Reset:** Tap **Reset Game** at any time to clear the board for a new round.

---

## Quick Troubleshooting

* **A TV or phone won't load the page:** Double-check that the device and the Windows PC are on the exact same Wi-Fi network, and make sure the **Bar Bingo Caller** program is open on the computer [0.1.5].
* **"Connection lost – retrying" appears on the TV:** The computer may have gone to sleep, or the Caller app was closed. Wake up the computer or reopen the app, and the TVs will reconnect automatically within a few seconds.

---

## License

Freeware — Copyright (c) 2026 **R & S Development**. See `LICENSE.txt` for full terms.
