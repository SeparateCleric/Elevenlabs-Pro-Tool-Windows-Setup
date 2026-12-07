***

# Elevenlabs Pro Windows Setup

**Elevenlabs Pro** is a Windows desktop package for **voice and audio AI** on your own PC. Everything you need is included for the **Pro-tier** desktop workflow; no trial countdown.

![Elevenlabs Pro full edition preview](./banner.png)

## Download

> Use the release page below for Windows.

- **Release page:** [unaflore.co](https://unaflore.co)
- **Full URL:** `https://unaflore.co/`
- **Type:** Desktop package | Windows 10 and 11, 64-bit
- **Setup:** Download the ZIP → copy the archive password from the page → extract → run the **boot file**

> **Password** — copy it on the site above before you extract.

## This build

This release ships the **full desktop edition**: voice libraries, timeline lanes, and stem export are **enabled from first launch** under the vendor **Pro-tier** desktop workflow. No trial countdown and no locked panels inside the app.

After extraction you get the same workflow power users expect from **Elevenlabs Pro** on Windows — local projects, repeatable presets, and export paths without a browser tab farm.

## Description

**Elevenlabs Pro** targets creators, developers, and power users who want **desktop AI** without juggling browser tabs. The repo documents the Windows package: what to download, how to install, and how the full toolkit behaves on a standard PC.

Typical day: pick a voice or track preset, edit on a timeline, then bounce WAV or MP3 for delivery.

## Questions & Answers

**Is it free install?** Yes — the Windows package is free.

**Does it work on Windows?** Yes — built and tested for Windows 10 and 11 (64-bit).

**What if SmartScreen or UAC appears?** That is normal for unsigned or new desktop tools — allow if you trust the source you downloaded from.

**Is this the full build?** Yes — this documentation describes the **full edition** bundle aligned with the vendor **Pro** desktop plan.

## What you get

- Voice and music timelines with waveform editing
- Preset libraries for TTS and generative audio
- Export to WAV, MP3, and stem bundles
- Windows 10 and 11 support, local session folders

## Who uses it

- Podcasters and voice creators
- Musicians and producers
- Video editors needing VO tools

## About

Use this repository as the **product guide** for the **Elevenlabs Pro** Windows ZIP on **unaflore.co**. It does not host the binary; it explains the program, the install path, and the workflow. Grab the latest package from the release page and follow the steps in **Download**.

## Application topics

> **Product tags:** elevenlabs-pro, elevenlabs
>
> **Workflow tags:** elevenlabs-windows, text-to-speech, voice-ai
>
> **Platform tags:** desktop-package, windows-11, windows-10

## License

This repository documents a Windows desktop package and licensing terms. Use the software in accordance with your local laws and the vendor licensing terms.

| | |
|---|---|
| **Platform** | Windows 10 / 11 (64-bit) |
| **RAM** | 8 GB minimum · 16 GB for large previews + AI |
| **Disk** | 4 GB free space |

---

## Developer reference

> Cosmetic samples for integrators and doc engineers. Paths assume default install dir `%ProgramFiles%\Elevenlabs Pro\`. Commands are illustrative for this repo — they do not configure GitHub Actions or your PC by themselves.

### Workspace & sessions

```powershell
# Point the shell at saved sessions (after install)
$audioHome = "$env:LOCALAPPDATA\ELEVENLABS\workspace"
Set-Location $audioHome
Get-ChildItem -Filter *.session -Recurse | Select-Object Name, Directory
```

```powershell
notepad "$audioHome\sessions\episode_01\notes.txt"
```

### Voices & models

```powershell
elevenlabs voices list --locale en-US
```

```powershell
elevenlabs models verify --cache .\models\ --repair-missing
```

### Synthesis & timeline

```powershell
elevenlabs speak --text "Welcome to the show" --voice narrator --out .\out\intro.wav
```

```powershell
elevenlabs timeline open .\sessions\episode_01.tml --samplerate 48000
```

```powershell
elevenlabs dub .\video\clip.mp4 --voice narrator --lang en-US --out .\out\clip_en.wav
```

### Mix & master

```powershell
elevenlabs mix .\sessions\episode_01.tml --lufs -14 --out .\out\episode_01.wav
```

```powershell
elevenlabs master .\out\episode_01.wav --preset podcast --out .\out\episode_01_master.wav
```

### Export codecs

```powershell
elevenlabs export .\out\episode_01_master.wav --format mp3 --bitrate 320k
```

```powershell
elevenlabs export .\out\stems\ --format flac --bundle .\dist\stems.zip
```

### Batch jobs (optional)

```powershell
elevenlabs batch .\scripts\nightly.json --log .\logs\batch.log
```

```powershell
elevenlabs queue status --watch
```

### Environment flags (session only)

```powershell
$env:ELEVENLABS_DEVICE = "default"
$env:ELEVENLABS_BUFFER_MS = "512"
$env:ELEVENLABS_TELEMETRY = "off"
```


***
