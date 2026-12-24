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

## What You Can Download
- **Social & Short Video:** Instagram, Threads, Facebook, TikTok, YouTube, X / Twitter, Reddit
- **Web Media:** Direct video/image links and pages with embedded media

---

## Quick Install on iPhone

<p align="center">
  <a href="https://coder-ig-fb-worker.a-saeed-02b.workers.dev/download?src=qr">
    <img src="https://api.qrserver.com/v1/create-qr-code/?size=180x180&margin=10&data=https%3A%2F%2Fcoder-ig-fb-worker.a-saeed-02b.workers.dev%2Fdownload%3Fsrc%3Dqr" alt="Scan QR to download IPM shortcut on iPhone" />
  </a><br/>
  <sub><strong>Scan with your iPhone Camera</strong> to download directly (or open <a href="https://coder-ig-fb-worker.a-saeed-02b.workers.dev/">coder-ig-fb-worker.a-saeed-02b.workers.dev</a>)</sub>
</p>

1. Open **[coder-ig-fb-worker.a-saeed-02b.workers.dev](https://coder-ig-fb-worker.a-saeed-02b.workers.dev/)** (or scan the QR code above) to download the shortcut.
2. If your `.shortcut` file is unsigned, sign it at **[sign.shortcuty.app](https://sign.shortcuty.app/)**, send it to your iPhone, open it in **Files**, and tap **Add Shortcut**.
3. On your first run, tap **Always Allow** for network access and saving to **Photos**.

---

## How to Use
- **Share Sheet:** Tap **Share** on a post → **More** → **IPM 🚀**.
- **Clipboard:** Copy a link → open **IPM 🚀** from Shortcuts or your Home Screen.

---

## Add the IPM Icon to Your Home Screen
1. Save the **IPM icon image** (`assets/icon.png`) to your iPhone's **Photos** app.
2. Open the **Shortcuts** app and tap **`...`** on the **IPM 🚀** shortcut.
3. Tap the **Share** icon at the bottom, then choose **Add to Home Screen**.
4. Tap the icon preview, select **Choose Photo**, and pick the saved IPM icon.
5. Tap **Add** in the top-right corner.

You can now tap the **IPM 🚀** icon right from your Home Screen to download whatever link you've copied.
