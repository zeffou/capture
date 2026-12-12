# Capture

A clean macOS menu-bar app for screenshots, markup and screen recordings —
with an optional one-click upload to **your own** cloud storage and a short link
copied to your clipboard.

Everything works offline. Cloud uploads are optional and use storage you own:
the app ships with no accounts, keys or servers of its own.

## Features

**Screenshots and markup**
- `⇧⌘S` (default) opens macOS's own selection tool; press Space for a window.
- The markup window appears right away: pen, highlighter, arrow, line,
  rectangle, ellipse, text and blur, with colors and three sizes.
- Everything you draw stays editable: hover to move, drag corners to resize,
  double-click text to edit, `Delete` to remove. Undo covers all of it.
- Background frame: gradients, a solid color or your own image, with padding,
  rounded corners and a shadow.
- Nothing is saved until you choose: **Clipboard** (`⌘C`, works the instant
  the screenshot snaps), **Upload** or **Save As…**. Close or `Esc` discards it.
- **Scrolling capture**: pick an area, scroll down slowly, press `Return` — the
  pages are stitched into one tall image.

**Screen recording**
- `⇧⌘R` (default): record an area, a window or the whole screen as MP4
  (H.264, up to 60 fps, native Retina resolution).
- Toggles for **Microphone**, **System Audio** (macOS 13+) and a **Camera**
  bubble that you can drag to any corner.
- While recording, the menu-bar icon becomes a timer — click it to stop,
  discard, pause or draw.
- **Pause and resume** (`⌥⇧⌘P`). The paused time is left out of the video.
- **Draw on screen** (`⌥⇧⌘D`, then drag; `Esc` to stop). Lines fade after a few
  seconds. Works in area and screen recordings, not window recordings.

**Library** (menu-bar icon → Library…)
- **On this Mac**: thumbnails of everything in your save folder. Search (`⌘F`),
  press Space for the native preview (with Live Text), edit images again, copy,
  upload, open or trash. Select several files to delete them together.
- **Copy text from an image**: the **Aa** button reads the text with Apple's
  on-device text recognition.
- **Video editor**: trim, cut parts out of the middle, play at 1.25×, 1.5× or
  2×, crop and add the same backgrounds as screenshots.
- **Add Commentary**: record your camera and voice over a video you already
  have, choose the camera corner and how loud the original sound stays, and
  get a new file. The original is left as it is.
- **Cloud**: your uploads with a storage meter and a delete-after countdown.

**AI agents (optional, off by default)**
- A built-in MCP server lets Claude Code, Claude Desktop, Cursor and other apps
  take, mark up, crop, record and upload captures.
- Turn it on in **Settings → Agents → Allow agents to connect**. It accepts
  connections from your own Mac only, and only with your access token.
- By default Capture asks you before an agent uploads, deletes or records, and
  notifies you when one takes a screenshot.

**Everything else**
- Light, dark (Midnight) or automatic theme, with your own window color, tint
  and see-through level.
- Change both shortcuts in Settings.
- Opens at login (turned on at first launch; change it in System Settings →
  General → Login Items) and can optionally show in the Dock.
- In-app updates from this repository's GitHub Releases.

## Install

Requires macOS 12 or later. Recording system audio needs macOS 13.

1. Download Capture from the
   [latest release](https://github.com/zeffou/capture/releases/latest):
   `Capture-<version>-arm64-mac.dmg` for Apple silicon Macs, or
   `Capture-<version>-x64-mac.dmg` for Intel Macs.
2. Open it and drag **Capture** into your Applications folder.
3. Open it.
4. Look for the Capture icon in the menu bar.

macOS asks for permissions the first time you use each feature:
**Screen Recording** (screenshots and recordings), and **Camera** /
**Microphone** only if you turn those toggles on. After granting Screen
Recording, quit and reopen Capture.

### Updates

Capture checks this repository's GitHub Releases a few times a day. When a
newer version is published it downloads it to your Downloads folder and shows
a notification — click it, or choose **Install Update** in the menu-bar menu,
and Capture swaps itself out and restarts.

## Cloud uploads (optional, bring your own storage)

Uploads go to a bucket in **your** account with the storage provider you pick in
Settings → Cloud Uploads:

| Provider | What Capture asks for, besides the two keys and the bucket |
| --- | --- |
| Cloudflare R2 | Account ID, Public URL |
| Amazon S3 | Region |
| Backblaze B2 | Endpoint, Public URL |
| Google Cloud Storage | nothing else (HMAC keys) |
| Hetzner Object Storage | Location |
| Supabase Storage | Project ID, Region |
| Other (S3-compatible) | Endpoint, Region, Public URL |

Files must be publicly readable, or the links will not open. **Test Connection**
checks listing, uploading, the public link and deleting. Capture stops uploading
at the storage limit you set. It starts at 9 GB, which keeps you inside R2's
free 10 GB.

**Setting up Cloudflare R2 (about 5 minutes):**

1. Create a free Cloudflare account and open **R2 Object Storage**. Activate
   R2 (a payment method may be required even on the free tier, but you're not
   charged within the free limits).
2. **Create a bucket**, e.g. `captures`.
3. Bucket → **Settings** → **Public Development URL** → **Allow access**, and
   copy the URL (`https://pub-….r2.dev`).
4. R2 overview → **Manage API tokens** → **Create API token** with
   **Object Read & Write**, limited to that bucket. Copy the **Access Key ID**
   and **Secret Access Key** (the secret is shown only once).
5. In Capture: menu-bar icon → **Settings…** → **Cloud Uploads**. Paste your
   Account ID (shown in the R2 overview), the Access Key ID, the Secret, the
   bucket name and the public URL → **Test Connection** → **Save**.

Where these are stored: in Capture's settings file on your Mac
(`~/Library/Application Support/capture/config.json`), with the secret
encrypted by the macOS Keychain. The keys are only used with the provider you
pick.

**How it behaves**
- **Upload** in the markup window (`⇧⌘U`) uploads and copies a short
  [spoo.me](https://spoo.me) link that opens the image directly. If spoo.me is
  unreachable, the full bucket link is copied instead.
- File names in links are random 7-character names (no dates or titles).
- Uploads are deleted automatically after the number of days you set in
  Settings (default 30). Only files Capture uploaded are deleted, never other
  files in the bucket. You can also delete anytime in Library → Cloud.
- Without cloud settings, the upload buttons are simply hidden.

## Third-party software

- [Electron](https://www.electronjs.org) (MIT).
- **FFmpeg**: used by the video editor. The app bundles a macOS build from the
  [`ffmpeg-static`](https://github.com/eugeneware/ffmpeg-static) package with
  its license (`ffmpeg.LICENSE`, GPL). FFmpeg's source code is available at
  <https://ffmpeg.org/download.html> and the build scripts at
  <https://github.com/eugeneware/ffmpeg-static>.
- Short links: [spoo.me](https://spoo.me) (free, open-source URL shortener).

## License

© 2026 zeffou. All rights reserved. Capture is free to download and use; the
source code is not published.
