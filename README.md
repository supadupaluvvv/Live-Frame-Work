# Livestream Adaptive Framework

Interactive framework for planning, monitoring, and reviewing livestream commerce sessions.

## Features

- **Pre-Live Planning** — set target/floor for ERR/CTR/C_O/AOV funnels, select actions per funnel, upload product images for 5 product roles (Start-up / Hero / Traffic / Killer / Matching)
- **Live Sequence (MC View)** — timeline with script + mood & tone per slot, plus a circular wheel view for MC monitor screen
- **Live Monitor** — input real-time values, get red/yellow/green alerts, log adjustments
- **Post-Live Review** — final metrics + star rating per action + notes
- **Cross-stream Benchmark** — compare past streams
- **Real-time Sync** — Firebase Realtime Database integration so the whole team sees edits live

## Deploy to GitHub Pages

1. Create a new repo on GitHub (public)
2. Upload `index.html` (the file in this folder) to the root
3. Go to **Settings → Pages**
4. Under "Source", pick the `main` branch + `/ (root)` folder → **Save**
5. Wait ~1 minute, your site is live at `https://<username>.github.io/<repo-name>/`

## Firebase Setup (for real-time sync)

1. Open [console.firebase.google.com](https://console.firebase.google.com) → sign in with Google
2. **Add project** → name it anything → disable Analytics → Create
3. Left sidebar: **Build → Realtime Database** → **Create Database**
4. Pick a location (Singapore for Thailand) → **Start in test mode** → Enable
5. Copy the database URL (looks like `https://your-project-default-rtdb.asia-southeast1.firebasedatabase.app`)
6. In the app, click **⚙ Sync Setup** → paste URL → **💾 บันทึก + ทดสอบ**
7. Click **🟢 Live Sync** to start syncing the current stream
8. Click **🔗 แชร์ลิงก์** to get a link your team can open — they'll see real-time edits

## Local Usage

Open `index.html` (or `livestream-adaptive-framework.html`) directly in a browser. Data is saved in browser localStorage.
