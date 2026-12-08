# TH Meter

Live DPS meter and "Get Stronger" coach for **AION 2** on Windows.

## ⬇️ Download

**[Download the latest THMeter.exe](https://github.com/Thauderdk/thmeter/releases/latest/download/THMeter.exe)**

It is a single file with nothing to install. Put `THMeter.exe` in a folder you own, such as your Desktop or Documents, and double-click it.

> **Windows warning:** The first time, Windows may say "Windows protected your PC" because the app is not signed.
> Click **More info** → **Run anyway**. You only see this once: updates are installed by the app itself and do not trigger the warning.

## Features

- **Live DPS:** your damage and your party's, live and as an overlay on top of the game. The overlay resets itself after combat.
- **Get Stronger:** your character compared with the current meta build, step by step. It covers gear, soul binding lines, Daevanion and skills.
- **Soul binding:** shows which lines to keep and which to reroll, and updates as soon as you change a line in the game.
- **HP / MP:** your HP and MP live, plus a reading every 30 seconds of a fight, so you can see whether your rotation runs out of mana.
- **Game update warning:** if a game patch may have made the numbers wrong, the app tells you.

## Requirements

- Windows 10 or 11 (64-bit).
- The free **[Npcap](https://npcap.com/#download)** driver. Tick **"WinPcap API-compatible mode"** when you install it.
- Start TH Meter, then log in to AION 2. Your character is detected automatically.

## Updates

TH Meter updates itself:

- It checks this page for a new version when it starts and every 6 hours.
- Each download is verified against its checksum before it is installed.
- The new version starts the next time you open the app. You can also click **Restart now**.

You can turn this off under *Settings → TH Meter updates*.

## Your data

All your data stays on your own PC, in `%LocalAppData%\THMeter`. The exe contains no personal data, so it is safe to share.

## Important

TH Meter reads the game's network traffic passively through Npcap. Nothing is sent to the game or changed in it. Reading the game's traffic may still break the game's terms of service, so **use it at your own risk**.

This repository contains only the releases. License notices for the open-source components are included in the app (Settings).
