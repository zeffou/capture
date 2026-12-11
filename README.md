# Capture

A clean macOS menu-bar app for screenshots, markup and screen recordings —
with an optional one-click upload to **your own** Cloudflare R2 bucket and a
short link copied to your clipboard.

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
- While recording, the menu-bar icon becomes a timer — click it to stop.

**Library** (menu-bar icon → Library…)
- **On this Mac**: thumbnails of everything in your save folder. Search (`⌘F`),
  press Space for the native preview (with Live Text), edit images again, copy,
  upload, open or trash.
- **Video editor**: trim, crop and add the same backgrounds as screenshots.
- **Cloud**: your uploads with a storage meter and a delete-after countdown.

**Everything else**
- Light, dark (Midnight) or automatic theme.
- In-app updates from this repository's GitHub Releases.

## Install

1. Download `Capture-<version>-arm64-mac.zip` from the
   [latest release](https://github.com/zeffou/capture/releases/latest)
   (Apple Silicon Macs).
2. Unzip it and drag **Capture** into your Applications folder.
3. **First open:** the app isn't signed with an Apple Developer ID, so macOS
   will block a normal double-click. Right-click **Capture** → **Open** →
   **Open**. You only need to do this once. (If macOS still refuses, go to
   System Settings → Privacy & Security and click **Open Anyway**.)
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

Uploads go to a [Cloudflare R2](https://developers.cloudflare.com/r2/) bucket
in **your** Cloudflare account. R2's free tier (10 GB storage, no egress fees)
is plenty for screenshots; Capture stops uploading at 9 GB so you stay free.

**One-time setup (about 5 minutes):**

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
encrypted by the macOS Keychain. Nothing is sent anywhere except to your own
bucket.

**How it behaves**
- **Upload** in the markup window (`⇧⌘U`) uploads and copies a short
  [spoo.me](https://spoo.me) link that opens the image directly. If spoo.me is
  unreachable, the full bucket link is copied instead.
- File names in links are random 7-character names (no dates or titles).
- Uploads are deleted automatically after the number of days you set in
  Settings (default 30). You can also delete them anytime in Library → Cloud.
- Without cloud settings, the upload buttons are simply hidden.

## Third-party software

- [Electron](https://www.electronjs.org) (MIT).
- **FFmpeg** — used by the video editor to save trimmed, cropped or framed
  videos. It isn't stored in this repository: `npm install` downloads a macOS
  build through the [`ffmpeg-static`](https://github.com/eugeneware/ffmpeg-static)
  package, and the app bundles it with its license (`ffmpeg.LICENSE`, GPL).
  FFmpeg's source code is available at <https://ffmpeg.org/download.html> and
  the build scripts at <https://github.com/eugeneware/ffmpeg-static>.
- Short links: [spoo.me](https://spoo.me) (free, open-source URL shortener).

## License

© 2026 zeffou. All rights reserved. Capture is free to download and use; the source code is not published.
