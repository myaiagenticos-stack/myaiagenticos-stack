<div align="center">

<img src="banner.svg" alt="Usman Mirza — Mirza Cyber Hub" width="100%" />

# Usman Mirza

### Mirza Cyber Hub

**Linux Systems Engineer · Autonomous AI Agent Builder · Cyber Security**

*I build agents that control real Linux desktops — semantic APIs first, verified on real hardware, no screenshot guessing and no fake demos.*

<br/>

[![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](https://www.linux.org/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Qt / PySide6](https://img.shields.io/badge/Qt%20%2F%20PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white)](https://www.qt.io/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Gemini Live](https://img.shields.io/badge/Gemini%20Live-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![LiveKit](https://img.shields.io/badge/LiveKit-002CF2?style=for-the-badge)](https://livekit.io/)
[![AppImage](https://img.shields.io/badge/AppImage-2C2C2C?style=for-the-badge&logo=appimage&logoColor=white)](https://appimage.org/)

<br/>

🇵🇰 Pakistan &nbsp;·&nbsp; Zorin OS + X11 &nbsp;·&nbsp; Building in public, one verified fix at a time

</div>

---

## 👤 About

I'm **Usman Mirza**, building under **Mirza Cyber Hub**. My work sits at the intersection of **Linux internals, autonomous desktop agents, and cyber security**.

- 🐧 **Linux, deeply** — 7+ years on Kali Linux, 100+ distributions tested, currently daily-driving **Zorin OS 18.2 Core on X11** (GNOME-based). Debian-family first: stability, `.deb`, AppImage, and Wine where it counts.
- 🛡️ **Security mindset** — penetration testing, hacking, cyber security, and networking are my core interests, and they shape how I design agent permissions and safety gates.
- 🤖 **Agents that actually act** — not chatbots with a terminal skin. Real OS control through native APIs, accessibility trees, D-Bus, and virtual input devices — with an audit trail.
- ✅ **Honest engineering** — if it isn't tested on a real machine, I say so. Internal tests are not live proof.

---

## 💀 Flagship Project — Grim

<div align="center">

### [🦾 Grim — Voice OS Agent](https://github.com/myaiagenticos-stack/grim)

**A voice agent for deep, autonomous control of a real Linux desktop.**

`myaiagenticos-stack/grim` · Active development · Live testing on Zorin OS (X11)

[![Repository](https://img.shields.io/badge/GitHub-myaiagenticos--stack%2Fgrim-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/myaiagenticos-stack/grim)
[![Platform](https://img.shields.io/badge/Platform-Zorin%20OS%20%2F%20X11-0CC1F3?style=for-the-badge&logo=linux&logoColor=white)](https://zorin.com/os/)
[![Status](https://img.shields.io/badge/Status-Active%20Development-orange?style=for-the-badge)](https://github.com/myaiagenticos-stack/grim)

</div>

Grim listens, reasons, and operates the desktop itself — opening apps, controlling the browser, reading mail and weather, managing files, and reporting back by voice in a Roman Urdu + English mix. It runs from a small, self-installing **Lite AppImage**: first run creates its own venv and installs its dependencies; API keys are pasted inside Grim's own ENV dialog, never shared in chat.

### ✨ Features

| Feature | What it does | Built with |
|---|---|---|
| 🎙️ **Real-time voice** | Live voice conversation with tool calling — speak a task, Grim executes it | LiveKit + Gemini Live (`gemini-3.1-flash-live-preview`) |
| 🧠 **Custom harness** | Scratch-built agent core — no pre-built harness in the critical path | Python |
| 🖥️ **Semantic desktop control** | Reads and acts on the real GUI structure instead of guessing pixel coordinates | AT-SPI · D-Bus · desktop portals · X11 |
| ⌨️ **True virtual input** | Human-motion keyboard/mouse at the kernel input layer when semantics aren't enough | Linux `uinput` |
| 🏝️ **Dynamic Island UI** | Small, premium PySide6/QML island that expands per real tool event — a distinct animation phase per feature | PySide6 · QML · Qt |
| 🔐 **4-layer permission gate** | Once-confirm → session-allow → persistent full access → manual Autonomous mode. Full access given once means no repeated asks — except shutdown / restart / payment, which always confirm | Custom gate + audit log |
| 🛑 **Autonomous, with a stop** | Autonomous mode is switched on manually only — never by default, never by voice — with a visible red STOP dot and a voice kill-switch | Manual toggle + kill-switch |
| 🌐 **Grim Browser** | One window, tab reuse, YouTube search / play / quality / subtitle control | agent-browser · Chromium (auto-downloaded on first run) |
| 📬 **Mail & weather** | Gmail inbox and OpenWeather for Pakistani cities, by voice | Gmail · OpenWeather |
| 🗂️ **Memory** | RAM cache for speed, durable local memory with full-text search, daily diary | SQLite (WAL + FTS5) |
| 🧰 **Capability departments** | 37 voice tools over 439 department capabilities (30 departments) and 600+ module actions | Modular Python departments |
| 🧪 **Self-testing** | Built-in auto-test mode so Grim tests itself instead of long manual retests | Auto-test suite |
| 📦 **Lite AppImage** | Small download, self-installing on first run, in-app ENV key dialog (`0600` config) | AppImage · venv bootstrap |

> **Honest status:** Grim is in active development and live testing on my own Zorin OS machine. Features land, get tested live, break, get diagnosed, and get fixed — that loop is the project. I don't claim "100% working" for anything that hasn't survived a real desktop session.

### 🎯 How Grim controls the desktop

Semantic first, pixels last:

```text
Native app APIs
  → Accessibility tree (AT-SPI)
    → D-Bus & desktop portals
      → X11-native APIs
        → uinput virtual keyboard / mouse
          → Vision — only if permitted and unavoidable
```

---

## 🔧 Stack

| Layer | Technologies |
|---|---|
| **Languages** | Python · Rust · C / C++ · Node.js · Go |
| **Linux & Desktop** | Zorin OS · Ubuntu · Debian · Kali Linux · GNOME · X11 · AT-SPI · D-Bus · systemd · `uinput` · AppImage |
| **AI & Voice** | LiveKit · Gemini Live · custom agent harness · tool calling |
| **Frontend** | PySide6 · QML · Qt — design-token-driven, premium native UI |
| **Data** | SQLite (WAL, FTS5) · RAM caching |
| **Browser Automation** | agent-browser · Chromium |
| **Security** | Penetration testing · networking · permission-gate & audit-log design |

<div align="center">

[![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white)](https://www.debian.org/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com/)
[![GNOME](https://img.shields.io/badge/GNOME-4A86CF?style=flat-square&logo=gnome&logoColor=white)](https://www.gnome.org/)
[![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/)
[![Chromium](https://img.shields.io/badge/Chromium-4285F4?style=flat-square&logo=googlechrome&logoColor=white)](https://www.chromium.org/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/myaiagenticos-stack/grim)

</div>

---

## 🛡️ Focus Areas

- **Autonomous desktop agents** — reliable OS control without screenshots or vision models in the loop
- **Linux systems engineering** — kernel interfaces, IPC, accessibility, input, packaging
- **Cyber security** — penetration testing, networking, and safe-by-design agent permissions
- **Premium native UI** — small, fast, honest interfaces that reflect real backend state

## ⚙️ Engineering Principles

```text
RECALL → CLASSIFY → DISCOVER → RESEARCH → ARCHITECT
       → IMPLEMENT → TEST → DEBUG → VERIFY
```

- 🔬 Research and official docs before code
- 🧩 Architecture before implementation, backend sync before UI polish
- 🧪 Loop testing — a command issued is not a success; a test passed is one that actually ran
- 🚫 No fake functionality, no decorative dead controls, no invented stats
- 📣 Report implemented / tested / failed / incomplete honestly

---

<div align="center">

**Usman Mirza — Mirza Cyber Hub** 💀

*Curious, not assumptive. Analytical, not superficial. Precise, not generic.*

[🦾 Grim on GitHub](https://github.com/myaiagenticos-stack/grim)

</div>
