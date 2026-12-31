# Bingo Master

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Live Demo](https://img.shields.io/badge/demo-online-green.svg)](https://commputethis.github.io/Bingo_Master/bingo.html)

A complete, self-hosted bingo solution that runs entirely in your browser with no Internet connection required.

**🎮 Live Demo:** [Play Bingo Master Online](https://commputethis.github.io/Bingo_Master/bingo.html)

_Note: If you visit [https://commputethis.github.io/Bingo\_Master/](https://commputethis.github.io/Bingo_Master/), click the link above to launch the caller._

---

## 📸 Screenshots

| Dark Mode | Light Mode |
| --- | --- |
| [![Dark Mode Main](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/dark-mode-main.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/dark-mode-main.png) | [![Light Mode Main](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/light-mode-main.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/light-mode-main.png) |
| _Main caller interface in dark mode_ | _Main caller interface in light mode_ |

| Card Generator | Player View |
| --- | --- |
| [![Card Generator](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/card-generator.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/card-generator.png) | [![Player View](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/player-view.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/player-view.png) |
| _Generate and print bingo cards_ | _Large-format player display_ |

| Winner Verification | Settings |
| --- | --- |
| [![Verification](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/verification.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/verification.png) | [![Settings](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/settings.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/settings.png) |
| _Verify winning cards instantly_ | _Customize your event_ |

| Manage | Reset Confirmation |
| --- | --- |
| [![Manage](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/manage.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/manage.png) | [![Reset confirmation](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/reset-dialog.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/reset-dialog.png) |
| _Backup, reset and clear options_ | _Dialog showing what is cleared and kept_ |

| Clear Confirmation |
| --- | --- |
| [![Clear confirmation](https://github.com/commputethis/Bingo_Master/raw/main/screenshots/clear-dialog.png)](https://github.com/commputethis/Bingo_Master/blob/main/screenshots/clear-dialog.png) |
| _Dialog showing what is deleted when nothing is kept_ |

---

## Overview

Bingo Master is a fully-featured bingo management system designed for charity events, community gatherings, and bingo nights. It generates unique bingo cards, calls numbers, verifies winners, and displays game information - all running locally in your web browser.

## Recent Changes

### Pop-ups replaced with inline messages

Every remaining browser alert is gone. Storage failures, failed saves, rejected logos, import errors, generation limits, print warnings and the "all numbers called" notice now appear in a bar under the tabs, which stays in view as you scroll. Errors persist until replaced; other messages clear after eight seconds or when you change tabs. Two native `confirm()` prompts remain, for Import and Reset Called Numbers.

### Card packets replace the freeform card prefix

Cards are now generated as **packets** across **rounds**, and the old Card ID Prefix field is a **Card ID Stem**.

- A packet is one card per round, all sharing a serial number. Packet 14, round 1 and packet 14, round 5 are the same player, so a packet can be handed out once and played across the whole event.
- Set **Rounds** to 1 to generate a plain card set with no round number. Use this when you only need a batch of cards and the round doesn't matter — enter the stem, set 1 round, and generate.
- At one round the round segment is dropped from the ID entirely, giving `A-001` rather than `A1-001`.
- The serial counter is shared across rounds and never reuses a number, so a cleared card's ID cannot collide with one already in a player's hands.
- **Reprint Selected Cards** honors the selection, so a single round of a single packet can be reproduced on its own.

### Printing is fixed-size, four cards per sheet

- Cards are a constant size and never shrink or grow to fit. Four cards fill a sheet and a packet continues onto the next: 1–4 cards take one sheet, 5–8 take two, 9–12 take three.
- A packet's first sheet carries a header such as `Packet 003 · 5 rounds`. Overflow sheets carry none, because every card already shows the packet serial in its own ID.
- Single-round sets print as a flat run at the same card size, with no headers.
- The page is set to US Letter portrait in the stylesheet, so the browser no longer scales the sheet down and leaves wide white borders.

### Five new winning patterns, Martini Glass removed

The pattern list now includes **Big Diamond**, **Kite**, **Postage Stamp**, **Heart** and **Inside 4 Corners**. **Martini Glass** has been removed, and the dropdown is now sorted alphabetically by pattern name.

- **Postage Stamp** is a 2x2 block in the top-right corner, where a stamp goes on an envelope.
- **Kite** points to the upper-left corner, with the head in the top-left and the tail running down the diagonal.
- **Heart** is an outline rather than a filled shape.
- **Inside 4 Corners** is the four corners of the inner 3x3 square, a deliberate sibling to the existing 4 Corners.

That makes 16 patterns. A saved game using the removed Martini Glass falls back to Normal when loaded.

### Confirmation dialogs replace browser pop-ups

Both destructive actions in the Danger Zone now open a styled dialog instead of a browser `confirm()` box. Each lists exactly what is cleared and what survives, and offers an **Export backup first** button. The Clear All Data dialog notes that nothing is kept and points to Reset Game as the lighter option.

### Export confirmation no longer covers the save dialog

Exporting used to raise an alert that sat on top of the browser's save-location prompt. The confirmation is now a line of text under the button you clicked, and it clears itself after a few seconds.

### Reset Game (Keep Settings)

The Danger Zone on the Manage tab now offers **Reset Game (Keep Settings)** alongside **Clear All Data**.

- Clears all generated cards, called numbers, board progress, the winning pattern (back to Normal) and the calling mode (back to Automatic), and stops the auto-call timer.
- Keeps everything on the Settings tab: event name, sponsor name, card ID stem, all four logos, auto-call interval, audio preferences and dark/light mode.
- Shows a confirmation dialog listing exactly what will be cleared and what will be kept before anything is deleted.
- Includes an **Export backup first** button inside the dialog.

### Card IDs no longer repeat after a reset

Card numbering used to be derived from how many cards currently existed, so clearing cards meant the next batch reused IDs like `A-001` and collided with cards already in players' hands. A saved counter now continues from the highest number used, including across resets and page reloads. The counter travels with exported backups.

### Reset button renamed

The Caller tab's reset button is now **Reset Called Numbers**. It still only clears called numbers and keeps cards. It previously shared the name "Reset Game" with the full reset action.

### Blank event and sponsor names persist

Clearing the Event Name or Sponsor Name field and saving used to restore the default text on the next page load. Both now stay blank until you type something.

### Failed saves are reported

Saving used to fail silently when browser storage filled up. A failed save now shows an inline message explaining the cause. The Settings tab also displays current storage usage and turns red past 80%, and logo uploads are checked against the recommended file size before being accepted.

## Features

### Card Management

- **Generate unique bingo cards** in packets, with a serial shared across rounds
- **Card ID stem** to identify the event or round series on every card
- **Print 4 cards per sheet** on US Letter paper, with packets continuing across sheets at a fixed card size
- **Reprint specific cards** as needed, including a single round of a packet
- **Track card inventory** with generated count display
- **Export/Import** - Transfer cards and settings between computers
- **Limits**: 20 rounds per packet, 5000 cards per session

### Game Play Modes

- **Automatic Mode**: Computer generates random numbers
- **Manual Mode**: Click numbers on the board to call them (for use with physical bingo equipment)
- **Auto Call**: Configurable interval for automatic calling
- **Undo**: Remove last called number if entered by mistake

### Audio Calling

- **Text-to-speech** announces numbers aloud
- **Smart audio**: Only plays during Auto Call (configurable to speak during manual calls)
- **Voice selection**: Choose from available system voices
- **Clear pronunciation**: "B... 12" or "N... 34"

### Winner Verification

- **16 winning patterns**, each shown in the [Pattern Previews](#pattern-previews) section
- **Visual pattern display** showing required spaces
- **Instant card verification** by ID, including the round
- **Fraud prevention** with unique card tracking

### Display Options

- **Dark mode** (default) and light mode
- **Player view** with current number and called history
- **Separate player window** for projection/display
- **Fullscreen support** with toggle button
- **Customizable event name and sponsor** on cards and displays
- **Optional logos** for event branding (left and right of header)

  - See [Logo Specifications](#logo-specifications) below

### Data Management

- **Export/Import** - Backup or transfer to another machine via JSON file
- **Reset Game (Keep Settings)** - Clear the game while keeping event info, logos and preferences
- **Clear All Data** - Wipe everything, including settings and logos
- **Local storage** - All data saved in your browser
- **No Internet required** after initial load (downloadable version)

## System Requirements

- Modern web browser (Chrome, Firefox, Edge, Safari)
- Computer with 4GB+ RAM recommended for large card sets
- Printer (for printing bingo cards)
- Optional: Projector or large screen for player view
- Optional: Speakers for audio calling

## Logo Specifications

### Display Sizes

| Location | Max Width | Max Height | Notes |
| --- | --- | --- | --- |
| Bingo Cards | 80px per logo | 40px | Positioned left/right above card grid |
| Player View Window | 400px per logo | 160px | Larger display for projection |
| Settings Preview | 150px | 100px | Thumbnail preview in settings panel |

### Recommended Upload Specs

- Format: PNG (with transparency recommended) or JPG
- Recommended Size: 200-400px width, proportional height
- Aspect Ratio: Wide/horizontal orientation works best
- File Size: Under 500KB per logo (stored in browser localStorage)
- Style: Simple, high-contrast logos work best for both dark and light modes

### Important Notes

- Logos are automatically scaled to fit while maintaining aspect ratio (object-fit: contain)
- Upload separate versions for Light Mode and Dark Mode for best visibility
- Logos are stored locally in your browser (base64 encoded) - they are not uploaded to any server
- Maximum recommended total storage: ~5MB for all logos combined (browser localStorage limit)
- Files over 500KB are rejected at upload with a reminder of the specs above

### Suggested Logo Dimensions

For best results across all displays, upload logos approximately:

- Width: 200-400 pixels
- Height: 100-160 pixels
- Transparent background: Recommended for seamless integration

This gives you flexibility while ensuring the logos look crisp when scaled down on cards and up in the player view.

## Installation Options

### Option 1: Use Online (Easiest)

Simply visit: **[https://commputethis.github.io/Bingo\_Master/bingo.html](https://commputethis.github.io/Bingo_Master/bingo.html)**

Your data is stored in your browser's local storage just like the downloaded version.

### Option 2: Download for Offline Use

1. Download `bingo.html` from the repository
2. Double-click the file to open in your web browser
3. No installation required - works completely offline!

## Quick Start Guide

### Before Your Event

1. **Open Bingo Master**:
   - **Online**: Visit [https://commputethis.github.io/Bingo\_Master/bingo.html](https://commputethis.github.io/Bingo_Master/bingo.html)
   - **Offline**: Double-click `bingo.html`
2. **Configure Settings** (Settings tab):
   - Enter your **Event Name**
   - Enter **Sponsor Name** (appears on cards)
   - Set the **Card ID Stem** (e.g., "A", "GAME")
   - Upload **logos** (optional - left and right sides)
   - Adjust **Auto-Call Interval** if needed
   - Configure **Audio** settings
   - Choose **Dark Mode** or **Light Mode**
3. **Generate Cards** (Generate Cards tab):
   - Enter the **stem**, the **number of packets** and the **number of rounds**
   - Set rounds to **1** if the round doesn't matter
   - Click **Generate Cards**
   - Click **Print All Cards**
   - Distribute printed cards to players, one packet per player
4. **Export Backup** (Manage tab - recommended):
   - Click **Export All Data**
   - Save the `.json` file as backup

### During Your Event

#### Automatic Mode (Computer Calls Numbers)

1. **Open Caller** (Caller tab):
   - Select **Calling Mode: Automatic**
   - Select **Winning Pattern** from dropdown
   - Click **Call Next Number** or enable **Auto Call**
2. **Display for Players** (Player View Window):
   - **Opened in a New Window**
   - Drag window to projector/second screen
   - Click **Full Screen** button if desired

#### Manual Mode (Using Physical Bingo Caller)

1. **Open Caller** (Caller tab):
   - Select **Calling Mode: Manual**
   - Select **Winning Pattern**
2. **Call Numbers**:
   - When physical caller announces a number, click it on the board
   - Or use **Auto Call** with audio if desired
3. **Undo if needed**:
   - Click **Undo Last Call** if wrong number entered
4. **Display for Players** (same as automatic mode)

### Verify Winners

1. Go to **Verify Winner** tab
2. Enter the full **Card ID**, including the round, when player calls bingo
3. Click **Verify Card**
4. System confirms if pattern is complete

### After Your Event

- **Export Data** (Manage tab) to save for next time
- **Reset Game (Keep Settings)** (Manage tab) to clear cards and called numbers for another round while keeping your event branding and preferences
- **Clear All Data** when ready to start completely fresh, settings and logos included

## Calling Modes Explained

### Automatic Mode

- Computer generates random numbers
- Use "Call Next Number" button or Auto Call
- Audio speaks numbers (if enabled)

### Manual Mode

- Click numbers directly on the board
- Use with physical bingo cage/caller
- Audio only speaks if "Speak Manual Calls" setting is ON
- Undo button available for mistakes

## Card Packets and Rounds

A packet is one card per round of the event, and every card in it shares a serial number. Hand one packet to one player and their card stays consistent across rounds — packet 14 round 1 and packet 14 round 5 are the same person.

| Setting | What it does |
| --- | --- |
| Card ID Stem | Front text on every ID, such as `R` |
| Packets | One serial per player |
| Rounds | Rounds covered by each packet |

IDs read `A3-014` — stem `A`, packet 14, round 3. At 1 round the round segment is dropped, giving `A-014`, for when the round doesn't matter.

Cards are a fixed size, so a ten-round packet prints as sheets of 4, 4 and 2, and only the first sheet is headed. Select individual cards in the reprint list to reproduce a single round.

## Audio Settings

| Setting | Description |
| --- | --- |
| Enable Audio Calling | Master on/off switch for all audio |
| Voice | Select system voice to use |
| Speak Manual Calls | When OFF: Audio only during Auto Call. When ON: Audio for all calls |

**Default**: Audio ON, Speak Manual Calls OFF (audio only during auto-call)

## Transferring to Another Computer

### Export (Source Computer)

1. Go to **Manage** tab
2. Click **Export All Data**
3. Save the `.json` file

### Import (Destination Computer)

1. Copy the `.json` file to the new computer
2. Open Bingo Master (online or offline version)
3. Go to **Manage** tab
4. Click **Import Data** and select the `.json` file
5. Confirm to replace current data

## Printing Tips

- Use **Portrait orientation**. The stylesheet sets US Letter portrait itself, so match your paper to it.
- Leave browser margins on **Default**. The stylesheet supplies its own side and top margins.
- Set the print scale to **100%** if your browser offers one.
- Disable **"Print headers and footers"** so the page title and URL don't appear on cards.
- Cards are a fixed size and never shrink to fit. A long packet simply uses more sheets.
- **Card stock** recommended for durability.
- **Color printing** optional - works in grayscale.
- Each card shows: Event Name, Sponsor, Card ID, logos if uploaded, and bingo grid.

## Winning Patterns

Listed alphabetically, matching the dropdown order.

| Pattern | Description |
| --- | --- |
| 4 Corners | All four corner spaces |
| Big Diamond | Widest diamond that fits the card |
| Bow Tie | Hourglass bow tie shape |
| Checkerboard | Alternating pattern |
| Cover All | Every space marked |
| Heart | Outline of a heart |
| Inner Frame | 3x3 center square |
| Inside 4 Corners | Four corners of the inner 3x3 square |
| Kite | Arrow pointing to the upper-left corner |
| Normal | Any horizontal, vertical, or diagonal line |
| Outside Edge | Perimeter of the card |
| Plus | Center row and column |
| Postage Stamp | 2x2 block in the top-right corner |
| Smiley Face | Eyes and smile pattern |
| Windmill | Windmill shape pattern |
| X | Both diagonals |

## Pattern Previews

Each preview shows the spaces that must be marked. The centre space is always free.

| | | | |
| --- | --- | --- | --- |
| [![4 Corners](screenshots/pattern-4-corners.png)](screenshots/pattern-4-corners.png) | [![Big Diamond](screenshots/pattern-big-diamond.png)](screenshots/pattern-big-diamond.png) | [![Bow Tie](screenshots/pattern-bow-tie.png)](screenshots/pattern-bow-tie.png) | [![Checkerboard](screenshots/pattern-checkerboard.png)](screenshots/pattern-checkerboard.png) |
| 4 Corners | Big Diamond | Bow Tie | Checkerboard |
| [![Cover All](screenshots/pattern-cover-all.png)](screenshots/pattern-cover-all.png) | [![Heart](screenshots/pattern-heart.png)](screenshots/pattern-heart.png) | [![Inner Frame](screenshots/pattern-inner-frame.png)](screenshots/pattern-inner-frame.png) | [![Inside 4 Corners](screenshots/pattern-inside-4-corners.png)](screenshots/pattern-inside-4-corners.png) |
| Cover All | Heart | Inner Frame | Inside 4 Corners |
| [![Kite](screenshots/pattern-kite.png)](screenshots/pattern-kite.png) | [![Normal](screenshots/pattern-normal.png)](screenshots/pattern-normal.png) | [![Outside Edge](screenshots/pattern-outside-edge.png)](screenshots/pattern-outside-edge.png) | [![Plus](screenshots/pattern-plus.png)](screenshots/pattern-plus.png) |
| Kite | Normal | Outside Edge | Plus |
| [![Postage Stamp](screenshots/pattern-postage-stamp.png)](screenshots/pattern-postage-stamp.png) | [![Smiley Face](screenshots/pattern-smiley-face.png)](screenshots/pattern-smiley-face.png) | [![Windmill](screenshots/pattern-windmill.png)](screenshots/pattern-windmill.png) | [![X](screenshots/pattern-x.png)](screenshots/pattern-x.png) |
| Postage Stamp | Smiley Face | Windmill | X |

## Data Storage

All data is stored locally in your browser using LocalStorage:

- Generated cards
- Game history (called numbers)
- Settings (event name, sponsor, audio preferences, etc.)
- Logos (if uploaded)
- Dark/light mode preference

**Important**: Clearing browser data will delete all cards and history. Use **Export** to create backups!

**Note for Private/Incognito Mode**: Data may not persist between sessions in private browsing mode.

Browsers cap LocalStorage at roughly 5MB per site. The Settings tab shows current usage, and saving fails with a visible message rather than silently once that limit is reached.

## Troubleshooting

### Cards not printing correctly?

- If cards print small with wide white borders, the browser is scaling the sheet. Set the print scale to 100% and check that the paper size is US Letter.
- Disable "Print headers and footers" in browser print settings
- Try Chrome or Edge for best print compatibility

### Player view not updating?

- Check that LocalStorage is enabled in browser
- Refresh the player view window
- Ensure both windows are from the same browser instance

### Lost all my cards?

- Check if you exported a backup (Manage tab)
- Data may have been cleared by browser cleanup
- Regular exports recommended

### Save Settings does nothing?

- Check the storage meter on the Settings tab. If it is red, remove a logo or export and clear old data.
- Oversized logo files are the usual cause. Resize them to the specs in [Logo Specifications](#logo-specifications).

### Fullscreen not working?

- Some browsers require user interaction before allowing fullscreen
- Try clicking the board first, then the fullscreen button

### Audio not working?

- Check that browser allows audio playback
- Verify "Enable Audio Calling" is checked in Settings
- Try selecting a different voice

## Browser Compatibility

| Browser | Support Level |
| --- | --- |
| Chrome | ✅ Full support |
| Firefox | ✅ Full support |
| Edge | ✅ Full support |
| Safari | ✅ Full support |
| Internet Explorer | ❌ Not supported |

## Keyboard Shortcuts

- **ESC**: Exit fullscreen
- **ESC**: Close a confirmation dialog

## Source Code

View the source code or contribute on GitHub:

[https://github.com/commputethis/Bingo\_Master](https://github.com/commputethis/Bingo_Master)

## License

AGPL-3.0-or-later — See [LICENSE](https://github.com/commputethis/Bingo_Master/blob/main/LICENSE) for details.

Copyright (c) 2026 David Prows

---

**Happy Bingo Calling!**
