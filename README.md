[![KhietLabs · Security Operations & Local-First Tools](https://khietlabs.github.io/banner.png)](https://khietlabs.github.io/)

# KhietLabs

Self-hosted security operations software and zero-telemetry desktop & browser utilities engineered for defensive reliability, local data ownership, and bilingual (English / Vietnamese) workflows.

[Product Catalog](https://khietlabs.github.io/) · [Trang chủ Tiếng Việt](https://khietlabs.github.io/vi.html) · [Support](mailto:khietlabs@gmail.com)

---

## Flagship Security & Operations Platform

| Platform | Overview | Links |
| --- | --- | --- |
| **[KhietLabs Ops](https://github.com/KhietLabs/KhietLabs-Ops)** (20.1) | Accountable **NOC/SOC shift handover, incident evidence reconciliation & SLA late-risk forecasting** (FastAPI, React 19, TypeScript, SQLite encrypted via Windows DPAPI & Linux AES-256-GCM, anti-SSRF Zabbix 7 / Wazuh connectors, mTLS 1.3 multi-station control plane, Webhook alerts, Ed25519 offline licensing, Docker & Windows x64). | [Live Demo](https://khietlabs-ops.khietlabs.workers.dev/) · [Architecture & Threat Model](https://github.com/KhietLabs/KhietLabs-Ops/blob/main/docs/ARCHITECTURE.md) · [Free Worksheet](https://khietlabs-ops.khietlabs.workers.dev/mau-ban-giao-ca) |

---

## Browser Security & Productivity Extensions (Chrome & Microsoft Edge)

All four extensions process data **100% locally on your device** without external accounts or analytics telemetry, with full Manifest V3 open-source code and automated CI on GitHub:

| Extension | Highlights (0.3.0) | Install & Source |
| --- | --- | --- |
| **[LinkCleaner](https://github.com/KhietLabs/LinkCleaner)** | Detect **Punycode/IDN homograph phishing domains**, unwrap redirects (Google, Outlook SafeLinks), and strip tracking parameters locally. | [Microsoft Edge Store](https://microsoftedge.microsoft.com/addons/detail/ndahmckhcgojhiiikgcahkmpdkmkpjmi) · [Release v0.3.0](https://github.com/KhietLabs/LinkCleaner/releases/tag/v0.3.0) · [Guide](https://khietlabs.github.io/linkcleaner/) |
| **[DownloadOrganizer](https://github.com/KhietLabs/DownloadOrganizer)** | **Quarantine disguised double-extension executables** (*.pdf.exe), preview deterministic routing rules, and export/import JSON rule backups. | [Release v0.3.0](https://github.com/KhietLabs/DownloadOrganizer/releases/tag/v0.3.0) · [Guide](https://khietlabs.github.io/downloadorganizer/) |
| **[TabManager](https://github.com/KhietLabs/TabManager)** | **1-click duplicate tab cleanup** (preserving pinned tabs), Markdown tab-list export, and selective session restore with pin states. | [Chrome Web Store](https://chromewebstore.google.com/detail/khietlabs-tabmanager/elpiimniechpoamkdiienpnhandfeidj) · [Release v0.3.0](https://github.com/KhietLabs/TabManager/releases/tag/v0.3.0) · [Guide](https://khietlabs.github.io/tabmanager/) |
| **[MediaControl](https://github.com/KhietLabs/MediaControl)** | Per-player playback speed & volume profiles, **Picture-in-Picture (PiP)** toggle, and local Web Audio EQ with **Speech & Night Limiter** presets. | [Chrome Web Store](https://chromewebstore.google.com/detail/khietlabs-mediacontrol/ipfiachkcgabdaeipipdmmcomigpnljo) · [Release v0.3.0](https://github.com/KhietLabs/MediaControl/releases/tag/v0.3.0) · [Guide](https://khietlabs.github.io/mediacontrol/) |

---

## Native Windows Desktop Utilities

| Application | Highlights (0.3.0) | Download & Source |
| --- | --- | --- |
| **[ImageFit](https://github.com/KhietLabs/ImageFit)** | Zero-dependency native Windows x64 (C# WPF) batch photo resizer, **EXIF/GPS metadata sanitizer**, marketplace 1:1 / 16:9 presets, and deterministic binary-search **Max-KB JPEG optimizer**. | [Download v0.3.0 ZIP](https://github.com/KhietLabs/ImageFit/releases/tag/v0.3.0) · [Guide](https://khietlabs.github.io/imagefit/) |

© 2026 KhietLabs. All rights reserved.

- **[KhietLabs DMARC Desk](https://github.com/KhietLabs/DMARC-Desk)** (1.0.0 · [Live Studio](https://khietlabs.github.io/dmarcdesk/)) — Local-first multi-tenant DMARC aggregate XML/GZ/ZIP period comparator & isolated client brief exporter for IT teams and MSPs (RFC 9989 alignment, zero cross-tenant contamination gate, Web Crypto Ed25519 offline licensing).
