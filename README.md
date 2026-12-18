# Mic Switcher

Switch between two microphones and two playback devices independently on Windows x64. The app interface is in German.

[Download MicSwitcher.exe](https://github.com/TiiTime/MicSwitcher/releases/latest/download/MicSwitcher.exe) · [Release notes and checksums](https://github.com/TiiTime/MicSwitcher/releases) · [Trailer](https://tiitime.github.io/Tii/?lang=en#mic)

## Get started

1. Save the standalone executable in a folder where you want to keep it. The build is unsigned.
2. Open it and select two different active microphones and two different playback devices. Choose **Speichern**.
3. Click A or B, or press **Ctrl + Alt + N** for the microphone and **Ctrl + Alt + M** for playback.
4. Switch between Studio and Compact using the palette icon.

Mic Switcher changes the Windows default and communications devices. Apps with their own fixed device selections may stay on that device. If a shortcut is already taken, the app displays a warning.

Closing the window hides it in the system tray. To quit, right-click the tray icon and select **Beenden**. Windows autostart is enabled by default. Turn it off in the app before moving or removing the executable.

Settings are stored locally under `%LOCALAPPDATA%\MicSwitcher`. The app does not send analytics or record microphone audio.

## Deutsch

Je zwei aktive Mikrofone und Wiedergabegeräte zuordnen und speichern. Mit **Strg + Alt + N** das Mikrofon wechseln, mit **Strg + Alt + M** die Wiedergabe. Der Windows-Autostart ist anfangs eingeschaltet und lässt sich unten im Fenster deaktivieren. Zum vollständigen Beenden im Infobereich **Beenden** wählen.

This repository contains downloads and documentation. See [third-party notices](THIRD-PARTY-NOTICES.txt) for bundled components.
