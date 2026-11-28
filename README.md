# Arm Control for Arctos

A desktop app for the Arctos 6-axis robot arm. It talks to the MKS SERVO42D / SERVO57D drivers over a CANable adapter.
You can jog each joint, home the arm, move the tool in straight lines, and record and play back programs. A live 3D view shows the arm as it moves, in the white or black edition.

> **Beta.** This version has been tested on a simulated arm only, not on a real one yet. Start slowly, keep the belts off for the first run, and keep a hand on STOP. Read [SAFETY.md](SAFETY.md) before you connect an arm.

## Download

Get the latest version from the [Releases](../../releases/latest) page.

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Arm-Control-windows.zip` |
| macOS, Apple Silicon (M1 and later) | `Arm-Control-mac-arm64.zip` |
| macOS, Intel | `Arm-Control-mac-x86_64.zip` |
| Linux (x86_64) | `Arm-Control-linux.zip` |

Each file has a `.sha256` file next to it, so you can check that the download is complete.

## Install

**Windows.** Unzip the file and run `Arm Control.exe`. The app is not signed, so Windows SmartScreen says "Windows protected your PC". Click **More info**, then **Run anyway**. The app needs Microsoft WebView2, which Windows 11 and most Windows 10 PCs already have.

**macOS.** Unzip the file and move **Arm Control** to Applications. The app is not signed. The first time you open it, macOS blocks it. Go to **System Settings > Privacy & Security**, scroll down and click **Open Anyway**. On older macOS you can right-click the app and choose **Open** instead.

**Linux.** Unzip the file and run `./Arm Control/Arm Control`. Add yourself to the `dialout` group so the app can open the CANable (`sudo usermod -aG dialout $USER`, then log out and back in). If ModemManager grabs the port, run `sudo systemctl disable --now ModemManager`. Without GTK or Qt, the app opens in your web browser instead.

## What you need

- An Arctos arm with MKS SERVO42D / SERVO57D drivers on CAN. Driver firmware 1.0.9 is best. Older firmware works, but some safety features are missing, and the app tells you which ones.
- A CANable (or a clone) with **slcan** firmware. candleLight (gs_usb) firmware is not supported yet.
- A CAN bus at 500 kbit/s, with a 120 Ω terminator at each end and nowhere else.
- Close every other CAN tool before you connect, because only one program can use the CANable at a time.

## First run

1. Read [SAFETY.md](SAFETY.md). The app asks you to agree to it on first start.
2. Press **Use simulated arm** first. It works exactly like the real arm, but nothing moves.
3. Connect the real arm. Connecting only reads from the drivers, so nothing moves.
4. Go through the **Setup** screen from top to bottom: direction, gear ratio, wrist, limits and the 3D check. Until a joint is verified, it moves only in small, slow steps.
5. On the **Control** screen, enable the joints, jog them and run **Home all**.
6. On the **Program** screen, record points, preview them in 3D, step through at 10 % speed, then run the program.

## Features

- Joint jog (hold − / +), keyboard (Shift + arrow keys) and gamepad (hold LB). STOP on the screen, on Space or Esc, and on gamepad B.
- Home all, in the order the profile sets.
- Tool moves in the base frame or the tool frame, and straight-line moves. Collision checks use the real part shapes, the table and the reach of the arm.
- Programs: record, edit, go to a point, loops, preview, 10 % step run, run, pause, and export / import to a file.
- Setup wizards for direction, gear ratio, wrist mixing, soft limits, the 3D check, the 42D input remap, driver settings and gripper bytes.
- Diagnose: bus scan, driver health page, bus speed finder, a raw console (safe commands only) and log export.
- An event log of every stop, warning and job result, and a guided Setup that shows the next step.
- Update check once a day. You can turn it off in Setup.

## Problems

- **Nothing answers on Connect.** Check the bus speed (500 kbit/s on every driver), CAN H and L on every driver, and the two terminators. With only one driver connected, use **Diagnose bus > Bus speed finder**.
- **One driver connected and the whole bus goes silent.** A driver with the wrong CAN speed, or with a damaged CAN chip, can block everyone. Unplug the drivers one at a time to find it.
- **Stop the motors before you pull the 24 V power.**
- For a bug report, use **Diagnose bus > Export logs** and attach the zip to a [GitHub issue](../../issues).

## Licence

Arm Control is free to use, but it is not open source. See [TERMS.md](TERMS.md). The 3D arm model comes from the Arctos project (MIT licence); see [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt). Arm Control is not made, approved or supported by Arctos Robotics.
