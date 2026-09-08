# Lumo Browser

**The AI-native, privacy-first desktop browser.**

Lumo is a production-ready browser built for the zero-trust era. It combines an autonomous AI agent with native Rust ad-blocking, zero-trust tab isolation, and an AES-256-GCM password vault — all designed to put you in control, not advertisers.

---

## ✨ Features

| Feature | Description |
|---|---|
| **AI-Native Agent** | Autonomous agent with Dual-Mode DOM interaction (Text & Vision). Navigate sites, extract structured e-commerce data, compare products, and automate complex tasks. Guarded by `request_user_confirmation` for irreversible actions. |
| **Rust AdBlocker** | Native NAPI-RS addon with zero GC overhead and sub-microsecond URL matching. Blocks ads, trackers, and cryptominers across all sites including YouTube. |
| **Three-Phase Security** | Monitor → Detect → Mitigate pipeline intercepts clipboard hijacks and malicious scripts in real-time. |
| **Zero-Trust Tabs** | Partition-isolated tabs and strict Agent Guards sandbox scripts. Restricts background processes and limits injection to 50KB per tab. |
| **AES-256 Vault** | OS keychain-integrated password manager using AES-256-GCM encryption with per-profile vault files. Securely stored and never leaves your device. |
| **Lumo Search** | Private, independent search engine with its own index and AI-answer engine. No profiling, no selling of data. |
| **Dev Tools** | Built-in tech stack detection, DNS resolution, WHOIS lookups, and deep SSL certificate inspection. |

---

## 🏁 Getting Started

Lumo is available for **desktop** (Windows and Linux). There is currently no release for Android or Mac.

1. Download Lumo Browser for your platform from the [official website](https://lumo.app)
2. Run the installer
3. Launch Lumo and start browsing privately

---

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, vanilla JavaScript
- **Animation**: GSAP with ScrollTrigger
- **Icons**: Phosphor Icons
- **Fonts**: Inter Tight, Archivo Black, Instrument Serif
- **Concept**: AI-native browsing, zero-trust architecture, Rust-powered ad-blocking

---

## 🔒 Privacy Philosophy

Lumo is built on the principle that **you should own your data**. Unlike other browsers:

- No tracking — Lumo Search doesn't profile or sell your data
- Ads are blocked at the network level, not just hidden
- Tabs are isolated so one compromised site can't affect others
- Your passwords are encrypted with AES-256-GCM and stored locally
- The AI agent operates under strict safety constraints

---

## 📦 Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Build for production |
| `npm test` | Run test suite |

---

## 🐛 Issues & Contributing

Found a bug? Have a feature request? [Open an issue](https://github.com/lumosoft/lumo-browser/issues) or [fork the repo](https://github.com/lumosoft/lumo-browser/pulls) to contribute.

---

## 📜 License

© 2026 Lumo Software, Inc. All rights reserved.

Supported by [ExploitX](https://exploitx.io).

---

*Lumo Browser — Speed-Powered Browsing, Reclaim Your Digital Sovereignty.*