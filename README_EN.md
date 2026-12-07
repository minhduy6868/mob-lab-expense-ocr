# Expense OCR — On-Device Receipt Scanner & Expense Tracker (Flutter + Cloudflare D1)

[Tiếng Việt README](README.md) · [Live Demo (`vku-expense-ocr.pages.dev`)](https://vku-expense-ocr.pages.dev) · [Commercial Bundle License ($39)](https://payhip.com/b/fmt0P) · [Author Portfolio (`minhduy.tech`)](https://minhduy.tech)

---

## Overview
An offline-first **Flutter 3.x / Dart 3** personal finance and receipt scanning application powered by **on-device Google ML Kit Text Recognition** and **Cloudflare Pages + D1** sync:

- **On-Device Receipt OCR (`google_mlkit_text_recognition`):** Scans receipts offline and extracts Total, Date, Merchant Name, and Expense Category automatically via a multi-stage heuristic regex engine.
- **Offline-First Storage + Cloud Sync:** Local `sqflite` SQLite persistence synced to **Cloudflare D1** via Pages Functions (`functions/api/[[path]].js`) keyed by `X-Device-Id`.
- **120 FPS Custom Visualizations:** Hand-crafted `CustomPainter` Animated Donut Category Chart & Weekly Bar Chart.
- **Modern Flutter Architecture:** `flutter_riverpod` (`AsyncNotifierProvider`) + declarative `go_router` (`ShellRoute`).

---

## Commercial License Bundle (`$39`)
Need commercial rights to rebrand and ship **Expense OCR** (bundled with [PeerTask P2P Client/Server](https://github.com/minhduy6868/peer_task_client)) plus email setup guidance?

- **Payhip Bundle ($39 one-time):** [https://payhip.com/b/fmt0P](https://payhip.com/b/fmt0P)
- **Custom Receipt Rules & Deployment ($149):** [minhduyy4167@gmail.com](mailto:minhduyy4167@gmail.com?subject=Expense%20OCR%20Custom%20Build%20(%24149))

See [COMMERCIAL-LICENSE.md](COMMERCIAL-LICENSE.md) for full terms.
