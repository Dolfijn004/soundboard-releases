# Soundboard downloads

Windows installers for Soundboard are published on the [Releases page](https://github.com/Dolfijn004/soundboard-releases/releases). The source code is maintained privately.

## Install

1. Open [Releases](https://github.com/Dolfijn004/soundboard-releases/releases) and download the latest `Soundboard-Setup-*.exe`.
2. Windows will probably show **“Windows protected your PC”**. Click **More info**, then **Run anyway**. The build is not code-signed, so this warning is expected.
3. Choose an install folder (the default is fine). No administrator rights are needed.
4. Start **Soundboard** from the Start menu or desktop shortcut.

The SmartScreen warning appears again for each new unsigned version.

## Sending sounds to Discord or a game

Install [VB-CABLE](https://vb-audio.com/Cable/) first. Then:

1. In Soundboard → **Audio routing**, set **Soundboard output** to `CABLE Input (VB-Audio Virtual Cable)`.
2. Keep **Local output** on your headphones or speakers so you still hear the sounds.
3. In Discord or the game, set the microphone/input to `CABLE Output (VB-Audio Virtual Cable)`.

To talk and play sounds through the same cable, select your mic under **Microphone** in Soundboard and enable **Pass my mic through to the soundboard output**.

## Notes

- **Windows 10 or 11, 64-bit.**
- Sounds and settings live in `%APPDATA%\Soundboard`; uninstalling keeps them.
- Close to tray is on by default; right-click the tray icon to quit.
- The installer is unsigned and privately shared, so antivirus tools may ask once.

See the release notes for the SHA-256 checksum of each download.
