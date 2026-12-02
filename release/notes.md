**BARA App (beta) 1.7.9** for Mac (Apple silicon and Intel), Windows and Linux, plus **BARA firmware 1.6.31** for the **Radtel RT-950 Pro only**.

> **Use BARA at your own risk.** BARA is experimental firmware and software, provided as is, with no warranty.

> **RT-950 Pro only.** BARA does not run on the RT-950 (non-Pro) or any other model. Installing it on another radio can leave it unable to start.

Read the [install guide](https://github.com/jeypnet/KG5ZZB-BARA-RT-950-Pro#install) first. **Back up your radio, and keep Radtel's original firmware file as your way back.**

### Thanks
This one's built from your reports and ideas. Big thanks to:
- **AA5KD** for asking how to set up SSB, which turned into Easier SSB.
- **EA7KRS** for the key-bar labels that now sit right over their keys and the knob that turns the stock way (with a photo).
- **SP1ZS** for the APRS profiles and APRS map idea, via the BARA wish list.

And thanks to everyone in the Radtel 950 Pro Group and APRS Users who tried BARA and sent ideas: Herbert Davis, Robert Cash, Charlie Bones, Eric Apple, Tom C White, Chris Zollars, Lee, David Colburn and Alex Riggs.

### Downloads
- **Mac with Apple silicon** (M1 and newer), signed and notarized: `BARA-App-1.7.9-beta-Mac.zip`
- **Mac with Intel**, signed and notarized: `BARA-App-1.7.9-beta-Mac-Intel.zip`
- **Windows 10/11** (64-bit): `BARA-App-1.7.9-beta-Windows.zip`. Windows may show a SmartScreen warning; choose **More info → Run anyway**.
- **Linux** (64-bit x86, Ubuntu 22.04 / Mint 21 / Debian 12 / Fedora 36 or newer): `BARA-App-1.7.9-beta-Linux-x86_64.tar.gz`. Unpack it and run `./bara-app`; read `README-LINUX.txt` inside for the one-time serial port setup.
- **Radio firmware 1.6.31**, one file per radio language. Install it from BARA App's **Firmware** tab:
  - English: `rt950-bara-1.6.31-en.btf`
  - Español (with English too, in MENU › Setting › Language): `rt950-bara-1.6.31-es.btf`
  - 中文: `rt950-bara-1.6.31-zh.btf`
  - 日本語: `rt950-bara-1.6.31-ja.btf`
- **Checksums:** `SHA256SUMS.txt`

### New: APRS profiles (firmware 1.6.31)
- Four ready-made setups: **Base, Car, Hike and Bike**. Each keeps its own SSID, symbol, path, beacon mode and interval, message and Mic-E status.
- Switch in one step: **MENU › APRS › Profile**, or on the TNC screen hold **\***, then MENU on the profile name. The TNC screen always shows which profile is on.
- **MENU › APRS › Beacon Setup** edits the profile that's on, and now has **Stations Symbol**, **MIC-E Type**, **Message** and **Profile Name**.
- Your callsign, APRS frequency, TX switch and digipeater stay the same in every profile. Switching never turns APRS transmit on.
- Your current APRS setup becomes the **Base** profile, exactly as it was.

### New: APRS map
- **On the radio:** **MENU › APRS › Map**, or **V/M** on the heard list. You're in the middle, north is up, and two range rings scale themselves in your own units (mi, km or nm). Walk through the stations with UP/DOWN or the knob, MENU opens a station. It needs a GPS fix for your position.
- **In BARA App:** a new **Map** tab next to Chat. It works with no internet as a radar view. When you're online, tick **Street map** to see OpenStreetMap underneath (© OpenStreetMap contributors). Click a station for distance, bearing, path, comment and last packet, then **Message** to open it in Chat. Set your own position once with **Set** (a grid square or lat/lon).

### Keys that match the radio (firmware 1.6.31)
- Each label in the key bar now sits right over its key: the MENU action on the left, Back / Cancel on the right, A/B/C and V/M in the middle.
- Turning the knob clockwise steps up, like Radtel's own firmware.
- On standby the label over EXIT says **Scan**: hold EXIT to search for a nearby carrier.

### Your language, everywhere
- More of the radio's screens and BARA App now show in Español, 中文 and 日本語, including the TNC counters, the FT8 tab and the dates in Chat.

### Good to know
- Going back to 1.6.30 or older after using 1.6.31 brings back your previous saved settings or the defaults. Channels and calibration are not touched.

### Earlier releases
- **Easier SSB** (firmware 1.6.29, BARA App 1.7.8): BARA App sets up SSB for you from your saved Radtel file. Then open **Bands › HF / SSB**.
- **PTT from any screen**, TX power like the stock radio, Voice TX on by default over Radtel's own coverage, the radio in four languages, and BARA App's Analyzer, Chat, FT8, Memories and Firmware tabs. See the [1.7.8 release](https://github.com/jeypnet/KG5ZZB-BARA-RT-950-Pro/releases/tag/v1.7.8-beta) for details.

BARA is created by Juan Pablo Pacheco, KG5ZZB.
