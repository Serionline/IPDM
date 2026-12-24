<p align="center">
  <img src="./assets/banner.png" alt="IPM — iPhone Download Manager" width="100%" />
</p>

<p align="center">
  <img src="./assets/icon.png" alt="IPM App Icon" width="96" />
</p>

<h1 align="center">IPM 🚀 — iPhone Download Manager</h1>

<p align="center">
  <strong>One-tap universal video, Reel, Short, photo, and carousel downloader for iPhone.</strong><br/>
  No third-party apps, no ads, no Turnstile walls — powered by Apple Shortcuts + your own free Cloudflare Worker.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-Shortcuts-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="iOS Shortcuts" />
  <img src="https://img.shields.io/badge/Backend-Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Dependencies-Zero-10B981?style=for-the-badge" alt="Zero Dependencies" />
  <img src="https://img.shields.io/badge/Cost-Free%20Tier-6366F1?style=for-the-badge" alt="Free Tier" />
</p>

---

## Why IPM 🚀?

Most public iOS downloader shortcuts rely on overloaded third-party APIs that constantly break or get blocked by Cloudflare Turnstile. **IPM (iPhone Download Manager)** pairs a lightweight native iPhone Shortcut (**Royal / Deep Blue** card + download-tray icon) with a **zero-dependency Cloudflare Worker** you own — saving videos and photos directly into **Photos → Recents** straight from the iOS Share Sheet.

---

## Supported Platforms

| Platform | Supported Media |
| :--- | :--- |
| **Instagram** | Reels, Videos, Single Photos, Multi-photo/video Carousels, `share/` links |
| **Threads** | Videos, Single Photos & Multi-item Carousels (`threads.net`, `threads.com`) |
| **Facebook** | Reels, Watch, HD/SD Videos, `fb.watch`, `m.facebook.com`, Photos & Multi-photo posts |
| **TikTok** | No-watermark Videos, Photo Slideshows, `vm.tiktok.com` / `vt.tiktok.com` short links |
| **YouTube** | Videos, Shorts, `youtu.be`, and Mix playlists (`list=RD...`) *(optional `YT_COOKIES` secret for music/age-restricted videos)* |
| **X / Twitter** | Videos, GIFs, Photos & Multi-image tweets |
| **Reddit** | Videos, Photos & Galleries |
| **All Other Websites** | Direct `.mp4`/`.mov`/`.jpg`/`.png` links + generic `og:video` / `<video>` / `og:image` extraction |

---

## How It Works

```text
iPhone (Share Sheet from any app — or Clipboard)
        │
        ▼
CoderGrab.shortcut
  1. Extracts the link from Share Sheet (accepts Any input type) or Clipboard
  2. Sends POST / { "url": "..." } to your Cloudflare Worker
        │
        ▼
Cloudflare Worker (worker/src/index.js)
  3. Detects platform & resolves short/redirect links
  4. Extracts direct media URL(s) using multi-strategy fallbacks
  5. Streams media through /proxy with Gallery-safe Content-Type (video/mp4 or
     image/jpeg), filename, and required session headers (e.g. TikTok cookies)
        │
        ▼
CoderGrab.shortcut
  6. Downloads single media ("redirect") or loops all carousel items ("picker")
  7. Saves every video & photo straight to iPhone Photos → Recents
```

---

## Quick Install on iPhone (Windows / No Mac Required)

<p align="center">
  <a href="https://coder-ig-fb-worker.a-saeed-02b.workers.dev/download?src=qr">
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=10&data=https%3A%2F%2Fcoder-ig-fb-worker.a-saeed-02b.workers.dev%2Fdownload%3Fsrc%3Dqr" alt="Scan QR to download IPM shortcut on iPhone" />
  </a><br/>
  <sub><strong>Scan with your iPhone Camera</strong> to download <code>CoderGrab.shortcut</code> directly (or open <a href="https://coder-ig-fb-worker.a-saeed-02b.workers.dev/">coder-ig-fb-worker.a-saeed-02b.workers.dev</a>)</sub>
</p>

Starting with iOS 15, Apple requires `.shortcut` files to be cryptographically signed before importing. You can sign **`CoderGrab.shortcut`** in seconds using **[https://sign.shortcuty.app/](https://sign.shortcuty.app/)**:

1. Open **[https://sign.shortcuty.app/](https://sign.shortcuty.app/)** in your browser.
2. Upload **`CoderGrab.shortcut`** from this repository.
3. Download the **signed** `.shortcut` file it returns.
4. Transfer the signed file to your iPhone (via **iCloud Drive**, **Telegram**, **WhatsApp**, **Email**, or **Google Drive → Save to Files**).
5. On your iPhone, tap the signed file in the **Files** app → tap **Add Shortcut**.
6. On first run, tap **Always Allow** for connecting to your Worker URL and saving to **Photos** (if your Photos app has Face ID lock enabled, tap **Unlock Action** once).

### Set the Custom CoderGrab Icon on Your Home Screen (Optional)
1. Save **`assets/icon.png`** to your iPhone's **Photos** app.
2. Open **Shortcuts** → tap **`...`** on **CoderGrab** → tap **Share** (bottom) → **Add to Home Screen**.
3. Tap the icon preview → **Choose Photo** → select **`assets/icon.png`** → tap **Add**.

---

## How to Use

- **From Any App (Share Sheet):** Tap **Share** on any public Reel, Video, Short, TikTok, Thread, Tweet, or Photo → tap **More / Other** → select **CoderGrab**.
- **From Clipboard:** Copy any link → tap **CoderGrab** on your Home Screen or in Shortcuts.
- Everything saves automatically to **Photos → Recents**.

---

## Deploy Your Own Cloudflare Worker (Free)

Cloudflare Workers gives you **100,000 free requests/day** with zero external dependencies.

### Via Wrangler CLI (PowerShell)
```powershell
cd worker
npm.cmd install
.\node_modules\.bin\wrangler.cmd login
.\node_modules\.bin\wrangler.cmd deploy
```

### Optional: Unlock YouTube Music & Age-Restricted Videos
YouTube blocks some music/age-restricted tracks from datacenter IPs unless authenticated. Add your YouTube `Cookie` header as a private Cloudflare secret (never committed to Git):
```powershell
cd worker
.\node_modules\.bin\wrangler.cmd secret put YT_COOKIES
```

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `IPM 🚀.shortcut` | Unsigned Apple Shortcut (sign at [https://sign.shortcuty.app/](https://sign.shortcuty.app/) if editing) |
| `assets/icon.png` | Custom 1024×1024 iOS Home Screen app icon |
| `assets/banner.png` | GitHub README hero banner |
| `worker/src/index.js` | Universal Cloudflare Worker backend (extractor + Gallery-safe `/proxy`) |
| `worker/wrangler.jsonc` | Cloudflare Wrangler configuration |
| `worker/DEPLOY.md` | Quick Worker deployment notes |
| `iPhone-Setup-Guide.md` | Manual step-by-step iPhone Shortcuts builder guide |
