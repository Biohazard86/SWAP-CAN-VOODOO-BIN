# SWAP CAN VOODOO — Firmware Binaries

Pre-built firmware binaries for the SWAP CAN VOODOO system.

This repository hosts the **latest stable binaries** for end users. No build tools required — just flash and go.

---

## What's in here

The system runs on two boards, each with its own firmware:

| It is for | Version | Latest binary | Board |
|-----------|---------|---------------|-------|
| **Screen (front display)** | V 1.0.0 | [Download](https://github.com/Biohazard86/SWAP-CAN-VOODOO-BIN/raw/refs/heads/main/releases/SCREEN_BIN/SCREEN_Swap-Can-VOODOO-V1.0.0.bin) | Display unit on the front (use left USB-C) |
| **Back (white PCB)** | V 1.0.0 | [Download](https://github.com/Biohazard86/SWAP-CAN-VOODOO-BIN/raw/refs/heads/main/releases/BACK_PCB_BIN/BACK_PCB_Swap-Can-VOODOO-V1.0.0.bin) | ECU communication board on the back of the gauge |
| **Voodoo Flasher** | V 1.3 | [Download](https://swap-parts.es/es/attachment/6-swap-can-flasherexe)/[Download](https://drive.google.com/file/d/11TRuvLS6OlX_AXNk9NLp1do04aYSGvMT/view?usp=sharing) | Program to update the boards. Runs on Windows 11 |
> Both boards must run **matching firmware versions** from the same release. Mismatched versions may use incompatible data framing.

---

## Changes
- V1.0.0
  - Trionic 7 support with the same firmware as Trionic 5: the gauge detects the ECU by itself at every start-up.
  - ECU detection: listens to the bus at 500 kbit/s without transmitting (Trionic 7) and otherwise tries a Trionic 5 at 615 kbit/s; it never transmits at 615 kbit/s on a bus where it has heard Trionic 7 traffic.
  - Trionic 7 backend on the CAN board: KWP2000 session with seed/key, compressed symbol table (LZHUF), all values read with a single request list, calibration values (rev limiter, max speed, map axes) read when connecting, and DTC read/clear.
  - New Trionic 7 screens: AIRMASS (requested vs actual airmass and what is limiting it), ECU (status pills and REASON line) and DTC. With T7 they replace Boost and Status, and the common screens show T7 data (airmass, commanded AFR, injector duty, ignition offset, misfire and knock counters).
  - Ethanol % on Trionic 7 BioPower ECUs (AFR / Knock screen and logs).
  - New NO ECU screen (T5 and T7): with no ECU the gauge keeps showing its own sensors and the battery voltage, keeps searching by itself and has a RETRY button, instead of restarting.
  - New loading messages: Detecting ECU..., Connecting to T7 ECU, Downloading symboltable from T5/T7 ECU, Loading T5/T7 data, No ECU found, ECU not responding.
  - Per-car profiles identified by the ECU software number: alarms, SSR conditions, MAP sensor and acceleration BEST times are stored for each car; the CAN board keeps one symbol table per ECU. Settings from 0.9.x move to the first car connected and the BEST times to the first Trionic 5 car.
  - SD card: logs go to /logs and diagnostic tables to /maps, with a T5_ or T7_ prefix on every file (.t7l logs with Trionic 7). Files from earlier versions stay in the root folder.
  - Acceleration and leaderboard: BEST times per car with a car selector in UPLOAD; every time stores its ECU type and software number (QR formats 3 and 4).
  - More robust ECU software version reading: old frames are drained from the bus before asking, and a different ECU is only accepted after two matching reads, so a bad read no longer triggers a new symbol table download.
  - Trionic 5 start-up fixes: only text frames are acknowledged (the T5 could get stuck in an FF 04 loop), time-limited version loops, read_apc_status() fixed and APC/Diag loops bounded.
  - PC mode: with the gauge connected to a computer through the CAN board USB-C, SWAP-CAN Flasher can read, back up, flash and verify the ECU flash (T5 and T7), show live data and listen to the CAN bus. The display shows a PC MODE screen with the gauge sensors, the operation and its progress; it is refused with the engine running, the SSR outputs are switched off, and the gauge restarts when the program disconnects or goes silent for 5 s (never during an operation).
  - CAN board FreeRTOS tick raised to 1000 Hz for the PC mode transfers.
  - Display: LVGL in direct mode (33 FPS, ~30% CPU when idle) and with malloc (it could freeze out of memory with the new screens); fixed stripes next to the arcs and the off-centre LOCK ring; KNOCK in the quick panel saves the gauge knock map with Trionic 7.
  - Diagnostic traces behind DIAG_VERBOSE and framebuffer dump behind SCV_FB_DUMP, both off by default.
  - SWAP-CAN Flasher 1.3 (tools/swapcan_flasher): one PC program that replaces the Voodoo Updater, with the gauge update in the new Update gauge tab plus the PC mode tabs (Flasher, Live data, CAN monitor), in English and Spanish.
  - Leaderboard website swap-lb 1.6.0 (web/leaderboard): every time shows whether it was set with T5 or T7, and one account can have several cars.
  
- V0.9.3
  - New interface made with EEZ Studio (LVGL 8.4), with a minimalist redesign of all the screens. The old limit on screens and widgets is gone.
  - ECU status flags are shown as coloured pills (green, amber or red depending on the meaning, grey when inactive).
  - New Tools menu: Data log, G-meter, Acceleration and Last log.
  - New Settings menu: Alarms, SSR outputs, General and Documentation.
  - Sub-screens are closed with the BACK button. Swiping is only used to move between the data screens.
  - Add acceleration timer (Tools > Acceleration):
    - 0-100, 0-200, 80-150 and 100-200 km/h, 400 m (time and speed at the line) and 100-0 km/h braking (metres and time).
    - The test is detected automatically, and all of them can be done in a single run. Standing starts are detected with the accelerometer, no calibration needed.
    - Last and Best times. Best is saved in memory and shown in green if it was set in this session.
  - Add online leaderboard:
    - UPLOAD a Best time by scanning a QR code with the phone. Each time is signed with a key unique to the display.
    - REGISTER links the display with your profile (car, engine, drivetrain, tyres, power, mods...).
    - Brightness doesn't go below 40% while a QR code is shown.
  - Add G-meter (Tools > G-meter): 0.5, 1 and 1.5 G rings, peak values with the speed where they were reached, and mounting calibration saved in memory. G-forces are not logged on the SD.
  - Add Last log (Tools > Last log): duration, max boost, max RPM, max speed and the moments with knock of the last log on the SD.
  - Add charts in the Sensors screen: oil and fuel pressure and oil temperature, last 30 seconds, updated every 0.5 seconds.
  - Add quick panel: swipe down from the top edge on any screen.
    - Brightness bar.
    - LOG: start or stop the SD log.
    - KNOCK: reads the knock_count_map from the ECU right now and saves it on the SD.
    - RESET MAX: clears the Boost, HP, Nm and G-meter peaks.
    - ALARMS: mutes the buzzer for 1 minute (tap) or 10 minutes (long press). The mute is not saved, so a restart removes it.
    - OFF: turns off the backlight until you touch the screen or an alarm goes off.
    - LOCK: locks the touch screen. Hold 2 seconds to unlock. Alarms keep working.
  - Add ERASE MEMORY (Settings > General): erase the screen memory (NVS), the symboltable of the CAN board, or both.
    - The CAN board downloads the symboltable again from the ECU after restarting.
    - If the screen memory is erased, to register it again on the leaderboard send the display ID (shown before erasing) to swap-parts.es.
  - Add About screen (Settings > Documentation > About): screen and CAN board versions, ECU SW version, SD free space, uptime and last reset reason.
  - Add QR codes in Documentation: manuals (EN/ES), how to update, repository and leaderboard.
  - Add SSR test switches: force each output ON while enabled. They switch off when you leave the screen.
  - Add animation while the symboltable is downloaded from the ECU, and new start-up animation.
  - Sustained knock alarm renamed from ">3s" to "Sustained (+2s)". Now it triggers after 2 seconds of knock.
  - No more screen flicker.
  - More reliable touch screen. 
 
- V0.9.2
  - Oil and fuel pressure measurements improve (accurate and speed) also, CPU usage for performing these measurements has been reduced.
  - Improved disconnection detection for oil pressure, fuel pressure, or oil temperature sensors.
  - Brightness dimming with position lights (+58)
  - Reduced CPU usage for the display; now, only the parts that change are redrawn.
  - Atomic log writing: either an entire line is written, or nothing is written at all.
  - More reliable detection via the Voodoo Updater. The display announces its identification every 3 seconds and does not restart if connected via USB without the CAN board.
  
- V0.9.1.9
  - Fixed the axis on the knock feedback map
  - Added the feature to download the knock_count_map from the ECU. This is fully downloaded at the startup of the gauge, and then the download is split in frames during 5 minutes, so updates came every 5 minutes. 
  This map is saved in the microSD card under the name "Knock_Count_ECU_..." in a CSV format.  
  - Added the symbols Knock_count_cyl1 to 4. Downloaded every 1 minute and also saved in the same CSV file as knock_count_map.
  - "Knock feedback reset" on the gauge does not clear "Knock_Count_ECU_...", because is data from the ECU.
  
  
- V0.9.1.8
  - Add AFR feedback table (saved in the SD) and can be reset with a long press button in the Settings screen.
    Fuel_map_xaxis! and Fuel_map_yaxis! is taken  from the NVS or the symboltable to represent the AFR feedback table.
  - Add Knock feedback table (saved in the SD) and can be reset with a long press button in the Settings screen.
    Ign_map_0_x_axis! and Ign_map_0_y_axis! is taken from the NVS or the symboltable to represent the Knock feedback table.
  - The name in the LOG includes the SW version of the ECU, just in case you use the gauge in different vehicles.
  - Knock indicator changed from 10 seconds to 20 seconds.
  - New Knock alarm: more than 2.5 seconds of knock activates the alarm.
  - Automatic brightness reduction when a +12v is applied to the PIN for the position lights.
  - Fix minor bugs.
 
- V0.9.1.7
  - Not released, just for internal testing
 
- V0.9.1.6
  - Fix the SD bug
  - Fix the freeze bug
  - Fix other bugs
  - Add handshake to start the communication from the CAN board to the Screen.

- V0.9.1.5
  - Fixed the TPS measurement, now reads like T5Suite.
  
- V0.9.1.4
  - Fixed the bug that only reads the 2.5 MAP sensor. Now you can select your sensor type from the 'Settings' screen.

- V0.9.1.3
  - Add autodetect to the Voodoo Updater
  
- V0.9.1
  - Add alarms control
  - Add buzzer
  - Add SSR control
  - Remember the position of the brightness slider
  - Add units to 'speed' tag on the logs
  - Add missfire for each cyl for Miss200 and Miss1000 on the logs
  - No alarms when data can can't be trusted on startup
  - Add a semaphore to fix the bug during logs
  - Bug fix
 
- V0.9
  - Base release 


---

## How to update

Use the **Voodoo Updater** (Windows 11). It finds the board, downloads the latest binary from this repository and flashes it. You don't need to download the `.bin` files yourself.

1. Download [SwapCANVoodooUpdater1.3.exe](https://github.com/Biohazard86/SWAP-CAN-VOODOO-BIN/raw/refs/heads/main/SwapCANVoodooUpdater1.3.exe).
2. Take the gauge out of the car (see *Notes & safety*).
3. Connect one board to the computer with a USB **data** cable:
   - **Screen:** left USB-C of the display unit.
   - **Back PCB (white):** its USB-C. If it isn't detected, hold the **BOOT** button while you plug the cable in.
4. Run the updater, let it detect the board and start the update. Wait until it says it has finished (the screen takes longer than the back PCB).
5. Unplug the board and repeat with the other one.

Your settings (alarm thresholds, brightness, SSR conditions), the acceleration Best times, the G-meter calibration and the leaderboard registration are **kept**: the updater doesn't erase the memory of the boards.

> **Update both boards** to the same version, one after the other.

---

## IMG




---

## Notes & safety

- **Match versions.** Always flash the Screen and Back PCB with binaries from the same release.
- **DO NOT upload the bin while still connected to the car** Take the display out of the car and use a good data cable. Random states of the pins (SSRs, CAN communication, etc) can be activated during the upload.
- **First boot.** After flashing fresh firmware, the device may take a few seconds to start. Configuration (alarm thresholds, screen brightness, SSR conditions) is stored on-device and persists across reboots.
- **SSR outputs.** If the link between the two boards is lost, the Back PCB drives all SSR outputs to a safe state. Keep both boards connected and powered for normal operation.
- **Wrong binary on wrong board** won't damage anything, but the device won't work correctly — just reflash with the right one.


---

## Troubleshooting

| Symptom | Try this |
|---------|----------|
| Board not detected by the updater | Hold **BOOT** while connecting, try a different USB cable/port (must be a data cable, not charge-only) |
| Windows blocks the updater ("Windows protected your PC") | Click **More info** → **Run anyway** |
| Update fails partway | Use a shorter/better USB cable or another USB port, and run the updater again |
| Screen boots but shows no data | Check the wiring between the two boards; make sure the Back PCB is powered and flashed with a matching version |
| Settings reset after reboot | Update again with the Voodoo Updater; if it persists, use Settings > General > ERASE MEMORY and set it up again |

---

*This repo contains binaries only. Flash at your own risk on your own hardware.*
