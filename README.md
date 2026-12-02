# BARA for the Radtel RT-950 Pro (beta)

BARA is new firmware for the Radtel RT-950 Pro handheld radio, plus **BARA App (beta)**, a desktop app for Mac and Windows that works with it over the radio's USB programming cable.

BARA is created by Juan Pablo Pacheco, KG5ZZB.

> **Use BARA at your own risk.** BARA is experimental firmware and software, provided as is, with no warranty. Installing it or changing your radio is your own decision and responsibility.

> **Radtel RT-950 Pro only.** BARA does not run on the RT-950 (non-Pro) or any other model, and installing it there can leave the radio unable to start. BARA App asks you to confirm the model before every install.

BARA App speaks **English, Español, 日本語 and 中文**: pick a language in the top bar.

## Download

Get the files from the [latest release](../../releases/latest):

| File | What it is |
|---|---|
| `BARA-App-1.7.9-beta-Mac.zip` | BARA App for Macs with Apple silicon (M1 and newer). Signed and notarized by Apple. |
| `BARA-App-1.7.9-beta-Mac-Intel.zip` | BARA App for Macs with an Intel processor. Signed and notarized by Apple. |
| `BARA-App-1.7.9-beta-Windows.zip` | BARA App for Windows 10/11 (64-bit). |
| `BARA-App-1.7.9-beta-Linux-x86_64.tar.gz` | BARA App for 64-bit Linux (Ubuntu 22.04 / Mint 21 / Debian 12 / Fedora 36 or newer). See `README-LINUX.txt` inside. |
| `rt950-bara-1.6.31-en.btf`, `-es`, `-zh`, `-ja` | BARA firmware 1.6.31 for the radio, one file per screen language (English, Español, 中文, 日本語). Voice TX is on, over Radtel's own frequency coverage. |
| `SHA256SUMS.txt` | Checksums for all files. |

## What BARA App does

- **Analyzer:** a live spectrum and waterfall of the band you choose: Airband, 2 m, 70 cm, Marine, Weather, CB, FM Radio, or your own range. Click a signal and the radio tunes to it and plays it on its own speaker.
  - **Seek and Scan:** move between active signals inside the band.
  - **Bandwidth presets:** FM voice wide or narrow, Airband AM, CB AM, Data/APRS, or Auto.
  - **Waterfall:** Floor and Strength controls.
- **FM broadcast, AM broadcast and shortwave** play on the radio's own receivers. Click a broadcast station and the app hands it to the radio's FM Radio screen; buttons open the radio's AM Radio and HF screens.
- **Chat:** send and receive APRS messages through your radio.
- **FT8:** see the radio's FT8/FT4 decodes; your computer decodes as well.
- **Memories:** read, edit and write your channels and zone names.
- **Firmware:**
  - Back up your radio.
  - Install BARA firmware.
  - Go back to Radtel's software.
  - Check for updates.

## What it doesn't do

- **The app plays no radio audio on the computer.** All listening is on the radio's speaker.
- **The Analyzer is not an SDR.** It sweeps one frequency at a time with the radio's receiver, so very short transmissions can be missed between sweeps.
- **The Analyzer covers about 18-470 MHz, in FM and AM.** For AM broadcast and shortwave, use the radio's own AM Radio and HF screens.
- **Transmit is off by default.**

## Before you start: the Radtel file (your way back)

Your radio came with Radtel's own software inside, and Radtel publishes it as a file, for example `RT_950Pro_ICON_V0.30_261117.BTF`. Installing that file puts the radio back exactly as it came from the factory.

Why BARA asks for it: the radio's program can't be copied off the radio over the cable. Once BARA is installed, Radtel's own file is the only way back. So BARA App won't install BARA until you've chosen that file, and it keeps a copy. This project can't share Radtel's file, because it is Radtel's software.

**How to get it:** in BARA App's **Firmware** tab, click **Get Radtel's original file**. It opens Radtel's download page ([radtels.com/pages/software-download](https://www.radtels.com/pages/software-download)). Download the **RT-950 Pro** firmware (not the RT-950), unzip it, and you have a file ending in `.BTF`.

## Install

1. Download BARA App for your computer.
   - **Mac:** unzip it and move **BARA App** to Applications.
   - **Linux:** unpack it and run `./bara-app`. Follow `README-LINUX.txt` once to allow access to the radio's serial port.
   - **Windows:** unzip it and run **BARA App.exe**. Windows may show a SmartScreen warning because the app is new: choose **More info → Run anyway**. Windows 11 already has the Edge WebView2 runtime the app needs; on older PCs, install it from Microsoft.
2. Connect the radio's USB programming cable and turn the radio on.
3. Open BARA App and go to the **Firmware** tab. In step **1**, click **Back up my radio**. This saves your radio's calibration, settings, channels and zone names to your computer. Nothing on the radio is changed.
4. In step **2**, click **Choose Radtel file** and pick the Radtel `.BTF` file.
5. In step **3**, click **Install BARA**, choose the BARA file for your language (for example `rt950-bara-1.6.31-en.btf`), check the name and version, tick **My radio is a Radtel RT-950 Pro**, then click **Install on the radio**.
   - Don't unplug the cable or switch the radio off while it installs.
   - If the install is interrupted, the radio stays in update mode and you can simply install again.
6. To go back to Radtel's software at any time, install the Radtel file the same way.

## Reporting problems

Open an [issue](../../issues) and include:

- what you did and what happened;
- the app and firmware versions, shown on the Firmware tab;
- your computer and system version;
- a screenshot, if you can.
