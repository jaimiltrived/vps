---
title: How to Launch a Free Cloud VPS with a 16GB Tesla T4 GPU & Web Terminal in 1 Click
published: false
description: Turn Google Colab or Docker into a full-featured cloud VPS with a browser terminal, file manager, Ace code editor, and security firewall for $0.
tags: opensource, python, googlecolab, selfhosted
---

If you've ever needed a quick Linux cloud workstation with a GPU for testing models, running Python scripts, or hosting dev tools, paying $40–$100/month for a GPU VPS isn't always practical.

I built **Tri-Cloud Hybrid VPS** — an open-source, self-contained FastAPI + Xterm.js web cockpit that turns **Google Colab** (or any Docker container) into a browser-accessible cloud workstation with **0% local laptop load**.

🔗 **GitHub Repository:** [github.com/jaimiltrived/vps](https://github.com/jaimiltrived/vps)

---

## ✨ What You Get

- **NVIDIA Tesla T4 GPU (16 GB VRAM)** via Google Colab's free tier
- **Full Web Root Terminal** powered by `Xterm.js` + Linux PTY
- **Visual File Manager & Ace Code Editor** (upload, download, edit, zip/unzip)
- **Built-in Security Firewall** with master password lock & brute-force IP lockout
- **1-Click Port Forwarding** via Cloudflare Tunnels for FastAPI, Streamlit, Jupyter, or Ollama
- **Docker & Docker Compose Support** for running anywhere

---

## ⚡ Launch in 30 Seconds (Google Colab)

1. Open the 1-click launcher:
   👉 **[Open Cloud_VPS_Server.ipynb in Google Colab](https://colab.research.google.com/github/jaimiltrived/vps/blob/main/Cloud_VPS_Server.ipynb)**
2. Sign in with your own Google account.
3. Click **Runtime → Run all** (`Ctrl + F9`).
4. Wait ~30 seconds for the public HTTPS URL to appear in the output cell.
5. Open the URL and unlock the Security Firewall (default password: `vpsadmin123`, configurable via `VPS_PASSWORD`).

---

## 🐳 Or Run with Docker Locally / Anywhere

```bash
git clone https://github.com/jaimiltrived/vps.git
cd vps
docker compose up -d
```

Then open `http://localhost:8000` in your browser!

---

## ⭐ Support the Project

If you find this useful for your workflow or experiments, check out the code and leave a star on GitHub:
👉 **[https://github.com/jaimiltrived/vps](https://github.com/jaimiltrived/vps)**
