**BARA App (beta) 1.7.7** for Mac (Apple silicon and Intel), Windows and Linux, plus **BARA firmware 1.6.28** for the **Radtel RT-950 Pro only**.

> **Use BARA at your own risk.** BARA is experimental firmware and software, provided as is, with no warranty.

> **RT-950 Pro only.** BARA does not run on the RT-950 (non-Pro) or any other model. Installing it on another radio can leave it unable to start.

Read the [install guide](https://github.com/jeypnet/KG5ZZB-BARA-RT-950-Pro#install) first. **Back up your radio, and keep Radtel's original firmware file as your way back.**

### Downloads
- **Mac with Apple silicon** (M1 and newer), signed and notarized: `BARA-App-1.7.7-beta-Mac.zip`
- **Mac with Intel**, signed and notarized: `BARA-App-1.7.7-beta-Mac-Intel.zip`
- **Windows 10/11** (64-bit): `BARA-App-1.7.7-beta-Windows.zip`. Windows may show a SmartScreen warning; choose **More info → Run anyway**.
- **Linux** (64-bit x86, Ubuntu 22.04 / Mint 21 / Debian 12 / Fedora 36 or newer): `BARA-App-1.7.7-beta-Linux-x86_64.tar.gz`. Unpack it and run `./bara-app`; read `README-LINUX.txt` inside for the one-time serial port setup.
- **Radio firmware 1.6.28**, one file per radio language. Install it from BARA App's **Firmware** tab:
  - English: `rt950-bara-1.6.28-en.btf`
  - Español (with English too, in MENU › Setting › Language): `rt950-bara-1.6.28-es.btf`
  - 中文: `rt950-bara-1.6.28-zh.btf`
  - 日本語: `rt950-bara-1.6.28-ja.btf`
- **Checksums:** `SHA256SUMS.txt`

### New in BARA App 1.7.7
- **Quit works cleanly on the Mac.** Before, the app released the radio and then crashed while closing. Any way of closing (Quit, the close button, ⌘Q) releases the radio first.
- **A simpler Firmware tab:** three steps (1 Back up your radio, 2 Save a recovery file, 3 Install), with the safety notes folded under "How BARA protects your radio".
- **Memories:** you can turn TX on for a channel, and **Allow TX on all channels** turns it on for every channel inside the radio's TX range.

### New in firmware 1.6.28
- **PTT transmits from any screen**, like Radtel's own firmware: the radio closes what is open, goes back to your channel and talks on the same press.
- **TX power like the stock radio:** each channel transmits at its own power; the VFO starts at High.
- **Lower side key:** tap to change TX power Low → Mid → High (saved to the channel); hold for FM Radio. Upper side key: hold for Monitor. Both can be changed in MENU › User Key.
- Channels saved from the VFO allow TX.
- Outside the radio's TX range the screen says so plainly, e.g. "TX not allowed on 118.000 MHz".

### Firmware 1.6.27
- **Voice TX is on by default**, over the same frequency coverage as Radtel's own firmware (18–64, 137–175, 200–275 and 350–550 MHz). A radio upgraded from an older BARA comes up with Voice TX on once; after that your own choice in MENU › Radio › Voice TX is kept.
- **The radio's screen in your language:** English, Español, 中文 or 日本語, one firmware file each. Frequencies, callsigns, units and mode names stay as they are.
- Power never goes above the radio's factory level. APRS beacons stay off until you set them up.

### BARA App 1.7.6
- **Four languages:** English, Español, 日本語 and 中文. Pick one in the top bar; BARA App starts in your computer's language.
- **Model check:** before every install you confirm that your radio is a Radtel RT-950 Pro. Without that tick nothing is sent.
- **Getting Radtel's original file is easier:** the Firmware tab has a **Get the stock file from Radtel** button (it opens Radtel's own download page) and three short steps.
- **"Why BARA asks for this"** on the Firmware tab explains each protection in plain words:
  - the radio's program can't be copied off the radio, so Radtel's own file is the only way back;
  - BARA can't include Radtel's file, so you download it from Radtel;
  - every file is checked before it is sent;
  - a backup saves channels, settings and calibration, not the firmware;
  - BARA never writes over the calibration or the radio's start-up program;
  - if an install stops halfway, the radio waits in update mode and you can install again.

### Everything else in this beta
- **Analyzer:** live spectrum and waterfall per band; click a signal to listen on the radio's speaker; **Seek and Scan** inside each band; bandwidth presets (FM voice wide or narrow, Airband AM, CB AM, Data/APRS, or Auto); waterfall Floor and Strength.
- **FM broadcast** plays on the radio's own FM Radio receiver. Buttons open the radio's **AM Radio** and **HF** screens.
- **Chat** (APRS messages), **FT8** (decodes from the radio and the computer), and **Memories** (channels and zone names).
- **Firmware tab:** back up the radio, install BARA or go back to Radtel's software, and check for updates.

BARA is created by Juan Pablo Pacheco, KG5ZZB.
