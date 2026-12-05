<p align="center"><img src="assets/icon.png" width="128" height="128" alt="VFI"></p>

<h1 align="center">VFI</h1>
<p align="center">AI frame interpolation for Mac and After Effects</p>

<p align="center"><a href="../../releases/latest"><b>⬇ Download the latest beta</b></a></p>

---

VFI turns 24/30 fps footage into 60, 120 or any frame rate using the RIFE 4.25 AI model, running entirely
on your Mac's GPU. Nothing is uploaded anywhere.

- **Mac app:** drop a video in, pick 2× / 4× / 8× / custom / target fps, and export HEVC, H.264 or ProRes.
  Bitrate, colour and audio follow the source.
- **After Effects panel:** select layers, click Interpolate. The new footage is swapped into your layers,
  keeping timing, keyframes, effects, masks and expressions. One Cmd+Z undoes it.

## Requirements

- Mac with Apple Silicon (M1 or newer), macOS 13 or later
- After Effects 2022 or newer (for the panel)

## Install

1. Download **VFI-…dmg** from [Releases](../../releases/latest) and drag **VFI.app** to **Applications**.
2. VFI isn't notarized by Apple yet, so macOS blocks it the first time. Run this once in Terminal:
   ```sh
   xattr -dr com.apple.quarantine /Applications/VFI.app
   ```
   Or open VFI, click **Done**, then go to **System Settings ▸ Privacy & Security ▸ Open Anyway**.
3. Open VFI once. If After Effects is installed, the panel installs itself (also under
   **Tools ▸ Install After Effects Panel**). Restart After Effects and open **Window ▸ Extensions ▸ VFI**.

ffmpeg and the AI model are included, so there's nothing else to install.

## Feedback

This is a beta. Please [open an issue](../../issues/new) with what you did, your Mac model and macOS version.
If a render failed, attach the log from the panel's **Settings ▸ Last run log**.

## Credits

Built on [RIFE / Practical-RIFE](https://github.com/hzwer/Practical-RIFE) by hzwer (MIT), plus FFmpeg and
x264 (GPL). See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
