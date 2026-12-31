# WaveDeck

Preview a video, choose its resolution and frame rate, and save it with sound. WaveDeck also plays local audio and exports it to four formats on Windows.

**[Download WaveDeck.exe for Windows](https://github.com/ug-AYAN/WaveDeck/releases/latest/download/WaveDeck.exe)** · [Release notes and checksums](https://github.com/ug-AYAN/WaveDeck/releases/latest) · [Report a problem](https://github.com/ug-AYAN/WaveDeck/issues)

## First launch

1. On Windows 10 or 11 with .NET Framework 4.8, download and open **WaveDeck.exe**. The Daylight build is unsigned. You can compare its SHA-256 hash with the one on the release page.
2. Click the **gear** in the upper right. WaveDeck checks for [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg and FFprobe](https://ffmpeg.org/), and [Deno](https://deno.com/). Approve the prompt to install missing tools through Windows Package Manager.
3. Close and reopen WaveDeck after installation. Use **Change** beside the save folder to choose where files go. Click the folder path to open it.

Use the **moon** for dark mode and the **sun** for light mode. WaveDeck remembers your choice.

## Download a video

1. Open **Video**, paste a link from YouTube or another supported site, then click **Preview** or press Enter.
2. Check the thumbnail, title and duration. Choose a resolution card or select **More** for additional sizes.
3. Choose a **Frame rate**. The list updates with the selected resolution. WaveDeck starts with the highest available resolution and frame rate for that size.
4. Click **Download video**. Keep WaveDeck open until the status shows **Complete**.

WaveDeck uses the streams the source provides. It can combine separate audio and video into an MKV file without re-encoding. A silent source stays silent.

**Why does 4K sometimes show 3840 × 1576?** An ultrawide video can have the same width as 3840 × 2160 video with fewer rows. The card shows the exact dimensions so you can check before downloading.

## Use the Music tab

| Task | Steps |
| --- | --- |
| Save a lossless original | Paste a direct HTTPS link ending in `.flac` or `.wav` and click **Download original**. WAV must contain uncompressed PCM. Redirects and sharing pages are unsupported. |
| Stream on Spotify | Paste an `open.spotify.com` track or playlist link and click **Open Spotify**. Playback and offline listening are handled by Spotify. |
| Play or copy a local file | Click **Choose file** and select FLAC, WAV, M4A or MP3. Use **Save original copy** to keep the file unchanged in another folder. |
| Convert audio | Choose a local file or a downloaded original, pick a format, and click **Export audio**. Watch the progress bar for completion. |

Export options include **M4A** (AAC, 256 kbps), **Opus** (160 kbps), **MP3** (320 kbps) and **FLAC**. Converting lossy audio to FLAC cannot restore missing detail. Keep any companion artwork, tags and lyrics files with the exported track.

Only download content you own or have permission to save.

## Troubleshooting

- **Setup cannot find WinGet.** Install or update [App Installer](https://apps.microsoft.com/detail/9nblggh4nns1), reopen WaveDeck and click the gear again.
- **Preview fails.** Check that the video is available in your browser. Some sites restrict access. For a WinGet installation, update yt-dlp with `winget upgrade --id yt-dlp.yt-dlp --exact` and reopen WaveDeck.
- **A resolution or frame rate is missing.** Try another resolution card. WaveDeck does not upscale video or generate extra frames.
- **Export skipped a file.** A file with that output name already exists. Choose another folder to keep both copies.

## Build and test

Download [WaveDeck-Daylight.zip for v1.1.0](https://github.com/ug-AYAN/WaveDeck/releases/download/v1.1.0/WaveDeck-Daylight.zip) for the application source, build scripts and tests. Extract it and open PowerShell in the extracted folder.

```powershell
.\build.ps1
.\test.ps1
```

The build writes `Release\WaveDeck.exe`. The tests use FFmpeg and FFprobe to generate and check sample files. A successful run ends with `PASS`.

