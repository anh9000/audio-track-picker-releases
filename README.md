# Audio Track Picker

An Adobe After Effects panel for video files that contain more than one embedded audio track. It reads the audio tracks from a selected clip, lets you preview each one synced with the video, and extracts or rebuilds the clip with the track you choose.

## Features

- Reads every audio track from a selected footage item (language, codec, channels, sample rate, bitrate)
- Video preview with the selected audio track synced to it; per-track play and pause, a seekable bar, and a volume control
- Extract a track to .wav, or rebuild the clip (lossless stream copy) keeping only the chosen track
- Output saved next to the source clip or a chosen folder, named after the clip plus its language tag
- Stats overlay (right-click the video) showing resolution, frame rate, codec, and bitrates
- Settings panel, a log panel with copy and export, and an in-app update check

## Requirements

- After Effects 15.0 or newer (CEP 6)
- Windows or macOS. macOS support is new and not yet tested on real hardware.
- Nothing else to install. FFmpeg and the panel fonts are bundled in the extension.

On Apple Silicon Macs, the bundled FFmpeg is Intel and runs under Rosetta 2. If it does not launch, install Rosetta (`softwareupdate --install-rosetta`) or point the Settings folder at a native FFmpeg.

## Download

Get the latest signed `.zxp` from the [Releases page](https://github.com/anh9000/audio-track-picker-releases/releases/latest).

## Install

Choose one:

- Install the `.zxp` with a ZXP installer (for example ZXPInstaller or Anastasiy's Extension Manager).
- Or unzip the `.zxp` into the CEP extensions folder:
  - Windows: `%APPDATA%\Adobe\CEP\extensions\AudioTrackPicker`
  - macOS: `~/Library/Application Support/Adobe/CEP/extensions/AudioTrackPicker`

Then open it from After Effects: Window > Extensions > Audio Track Picker.

## Usage

1. In the Project panel, select a video footage item that has two or more audio tracks.
2. Click Read selected clip.
3. Preview each track, then Extract audio to .wav or Rebuild clip to keep only the track you picked. The result imports into your project.

## Reporting issues

macOS support is new. If a track will not read or anything looks wrong, please open an issue with:

- The panel log: open Log in the header, then Copy or Export, and paste or attach it.
- A screenshot of the panel.
- Your system (Windows or macOS, and Intel or Apple Silicon) and After Effects version.

Open issues at https://github.com/anh9000/audio-track-picker-releases/issues
