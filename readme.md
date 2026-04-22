<div align="center">

```
██████╗  █████╗ ███████╗███████╗███████╗ ██████╗ ██████╗  ██████╗ ███████╗
██╔══██╗██╔══██╗██╔════╝██╔════╝██╔════╝██╔═══██╗██╔══██╗██╔════╝ ██╔════╝
██████╔╝███████║███████╗███████╗█████╗  ██║   ██║██████╔╝██║  ███╗█████╗  
██╔═══╝ ██╔══██║╚════██║╚════██║██╔══╝  ██║   ██║██╔══██╗██║   ██║██╔══╝  
██║     ██║  ██║███████║███████║██║     ╚██████╔╝██║  ██║╚██████╔╝███████╗
╚═╝     ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝      ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚══════╝
```

**A cyberpunk-styled, client-side password security tool.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-passforge.vercel.app-00ffaa?style=for-the-badge&logo=vercel&logoColor=black)](https://passforge.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-00cfff?style=for-the-badge)](LICENSE)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero-b57aff?style=for-the-badge)]()
[![Made with HTML](https://img.shields.io/badge/Built%20with-Vanilla%20JS-ff3d5a?style=for-the-badge&logo=javascript&logoColor=white)]()

</div>

---

## ✦ What is PassForge?

**PassForge** is a fully client-side password security tool with a live animated cyberpunk background. It runs entirely in your browser — no backend, no tracking, no data ever leaves your device.

Three tools in one:

| Feature | Description |
|---|---|
| 🔍 **Strength Analyzer** | Real-time entropy-based password scoring with visual feedback |
| ⏱ **Crack Time Estimator** | 5 attack scenarios from rate-limited login to nation-state supercomputers |
| ⚡ **Secure Generator** | Cryptographically random passwords from 8 to 128 characters |

---

## 🖥 Preview

> Live animated canvas background with matrix rain, drifting circuit nodes, data packets, hex grid, and scanlines — all rendered in real-time.

![PassForge Screenshot](https://i.imgur.com/placeholder.png)

---

## 🔐 Features

### Strength Analyzer
- Real-time scoring (0–4: Very Weak → Very Strong)
- Shannon entropy calculation in bits
- Character set size detection
- Animated 5-segment strength bar with neon glow
- **7-point checklist:**
  - ✓ Minimum 8 characters
  - ✓ Uppercase letters (A–Z)
  - ✓ Lowercase letters (a–z)
  - ✓ Numbers (0–9)
  - ✓ Special characters (!@#$...)
  - ✓ Not a common/leaked password
  - ✓ No repeated sequences (aaa, 123, qwerty...)

### Crack Time Estimator
Calculates time to brute-force across 5 realistic attack scenarios:

| Scenario | Speed | Example |
|---|---|---|
| Online Attack | 10³/s | Rate-limited web login |
| Offline · Slow Hash | 10⁶/s | bcrypt / Argon2 |
| Offline · MD5/SHA-1 | 10¹⁰/s | GPU hash cracking |
| Dedicated Cluster | 10¹³/s | Large-scale hardware |
| Nation-State Actor | 10¹⁵/s | Supercomputer array |

Results color-coded from **Instant** (red) → **∞ Uncrackable** (purple).

### Secure Password Generator
- Uses `crypto.getRandomValues()` — cryptographically secure, not `Math.random()`
- Configurable character sets: lowercase, uppercase, digits, symbols
- Length: 8 to 128 characters (quick-select: 8, 16, 24, 32, 64, 128)
- Guarantees at least one character from each selected type
- Color-coded output (white = letters, cyan = numbers, green = symbols)
- Instant strength analysis of the generated password

### Cyberpunk Background
- Animated matrix rain (Latin + Katakana characters)
- Drifting constellation graph with moving data packets
- Moving neon grid with scan pulse
- Floating particles
- Hex grid decorations with slow rotation
- Glitch effect on the title
- CSS scanlines + vignette overlay

---

## 🚀 Deploy

### Option 1 — Vercel (Recommended)

```bash
# 1. Clone the repo
git clone https://github.com/d0tahmed/passforge.git
cd passforge

# 2. Deploy with Vercel CLI
npm i -g vercel
vercel
```

Or just **drag and drop** the folder at [vercel.com/new](https://vercel.com/new). No config needed — it's a single static file.

### Option 2 — GitHub Pages

```bash
# In your repo settings → Pages → Source → main branch → / (root)
# Done. GitHub will serve index.html automatically.
```

### Option 3 — Self-hosted / Any Static Host

Just upload `index.html` anywhere. Netlify, Cloudflare Pages, Firebase Hosting, or your own VPS with nginx — it works everywhere.

---

## 📁 Project Structure

```
passforge/
├── index.html      ← Entire app (HTML + CSS + JS, zero dependencies)
├── README.md       ← You're reading this
└── LICENSE         ← MIT
```

That's it. One file. No build step, no node_modules, no bundler.

---

## 🧠 How Strength Scoring Works

PassForge uses a multi-factor entropy model:

```
Entropy (bits) = log₂(charset_size) × password_length
```

Where `charset_size` is the number of unique character categories used:
- Lowercase a–z → +26
- Uppercase A–Z → +26  
- Digits 0–9   → +10
- Symbols       → +32

**Score mapping:**

| Entropy | Base Score | Label |
|---|---|---|
| < 28 bits | 0 | Very Weak |
| 28–41 bits | 1 | Weak |
| 42–61 bits | 2 | Fair |
| 62–81 bits | 3 | Strong |
| ≥ 82 bits | 4 | Very Strong |

**Penalties applied:**
- Repeated sequences detected → score -1
- Length < 8 → capped at 1
- Matches common password list → score = 0

**Bonus:**
- All 4 character types + length ≥ 16 → score +1 (max 4)

---

## 🔒 Privacy

- **Zero network requests** for analysis (fonts load from Google Fonts on first visit only)
- **No analytics, no telemetry, no cookies**
- **No passwords stored** anywhere — everything lives only in browser memory while you're on the page
- Password input is `type="password"` by default
- Works fully **offline** after first load (just save the HTML file)

---

## 🛠 Tech Stack

| Layer | Tech |
|---|---|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, backdrop-filter, animations) |
| Logic | Vanilla JavaScript (ES6+) |
| Randomness | `crypto.getRandomValues()` Web Crypto API |
| Background | HTML5 Canvas 2D |
| Fonts | JetBrains Mono · Syne (Google Fonts) |
| Hosting | Vercel (static) |

**Zero runtime dependencies. Zero build tools.**

---

## 🤝 Contributing

Contributions welcome! Ideas for improvement:

- [ ] `zxcvbn`-style dictionary attack simulation
- [ ] HaveIBeenPwned API integration (k-anonymity check)
- [ ] Export generated passwords as encrypted file
- [ ] Dark/light theme toggle
- [ ] PWA support (offline-first service worker)
- [ ] More background animation themes

```bash
# Fork → clone → open index.html in browser → edit → PR
git clone https://github.com/d0tahmed/passforge.git
```

---

## 📄 License

MIT © [d0tahmed](https://github.com/d0tahmed)

Free to use, modify, and distribute. Attribution appreciated but not required.

---

<div align="center">

**Built with 🖤 by [d0tahmed](https://github.com/d0tahmed)**

*"Security is not a product, it's a process."*

</div>