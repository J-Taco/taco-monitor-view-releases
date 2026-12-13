# Taco Monitor View downloads

Use your Mac or iPad as another display for a Windows PC over your local network.

TMV 0.3.0 supports a Mac and iPad connected to the same PC simultaneously, giving you three independent displays including the PC screen. Up to four viewers can connect. Each uses its own resolution and scale; disconnecting one leaves the others connected. Keep **Extend desktop automatically** selected in Windows connection options.

[Download the latest release](https://github.com/J-Taco/taco-monitor-view-releases/releases/latest)

- Windows x64: download and run **TacoMonitorView-Windows-x64.exe**. Select **Set up display driver** once and approve the Windows administrator prompt.
- Mac, macOS 14 or newer, Intel or Apple silicon: unzip **TacoMonitorView-macOS.zip**, then copy **Taco Monitor View.app** to Applications.

Quit any older copy before replacing it with the update-enabled version. After that, choose **Check for Updates** in the Mac application menu or the Windows tray menu. Both apps also check daily. Updates preserve saved pairing and display settings.

Mac builds currently use ad-hoc code signing and are not notarized by Apple. For first launch, macOS may require **System Settings → Privacy & Security → Open Anyway**. See [Apple's instructions](https://support.apple.com/en-us/102445). Update archives have separate cryptographic signatures that the apps verify before installing.

Pair once using the code shown by the Windows app. Verify the PC fingerprint on first connection. Keep both devices on the same local network. Windows driver setup requires x64 Windows and administrator approval. The screen stream currently runs at up to 30 fps.

The Mac **Display → Display Settings** menu includes a saved resolution scale. Automatic uses the Mac screen's logical resolution; a custom percentage changes the resolution requested from Windows.

This repository contains downloadable apps and signed update metadata. The source repository is private. No GitHub login is needed to download or update. iPad distribution through TestFlight or the App Store is not configured yet.
