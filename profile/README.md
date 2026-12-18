# MirrorPCE — AI on your side of the glass

> **Ten thousand models on the other side. One Mirror on yours. An extension of your will, never a stand-in.**  
> *Wear the AI. Keep the say. The final tap is always yours.*

**Mirror PCE (Personal Cognitive Exoskeleton)** is AI built to sit on *your* side of the glass—outside someone else's signup funnel. One side speaks plain language and keeps the dated verbatim log you asked it to keep; the other side interfaces with cloud or local models while keeping human intent and veto power intact.

- **Local-first defaults on Android 12+**: No silent full-screen uploads to cloud models by default.
- **Visible outbound rules**: When cloud assistance is enabled, common phone, email, and ID formats are locally rule-masked before leaving the device, with masking counts shown on screen.
- **Dated, exportable memory**: Remembered entries stay stored locally by date, can be recalled with one prompt, and export in open formats.
- **Deterministic last tap**: Money, irreversible deletions, passwords, one-time codes, and first-time consent dialogs stop for your direct confirmation; outbound messages are read back for confirmation first.

---

## Architecture & Three-Layer Licensing

We separate the consumer shell, swappable interface contracts, and proprietary edge engines cleanly:

| Layer | Scope | Ownership & License | Availability |
|---|---|---|---|
| **1. App Shell & Deterministic Gates (`Mirror Origin` / `镜·始`)** | Android 12+ UI, local verbatim ledger, privacy masking wrapper, deterministic safety gates | Source-available, free for personal use under **PolyForm Noncommercial 1.0.0** (**not** an OSI open-source license; user data export format specs under **CC BY 4.0**; architecture specs under **CC BY-NC 4.0**). Commercial/OEM use requires written consent (`contact@mirrorpce.com`). | Opens for download (CN & upcoming EN editions) after multi-step runs & safety gates close |
| **2. Narrow Interface Contracts (`router-api` & `Mirror-Sash`)** | `MirrorRouter` & `MirrorPilot` interfaces, `MirrorSashController` & `ChatSurf` safety invariants, JSON Schemas (`ActionPacket v1.1`, `PilotDecision v1`, `UserOverlaySnapshot`, `sash_session_v1`), and fallback stubs | **Apache License 2.0** (swappable backend; zero vendor lock-in) | Public at [`MirrorPCE/router-api`](https://github.com/MirrorPCE/router-api) & [`MirrorPCE/Mirror-Sash`](https://github.com/MirrorPCE/Mirror-Sash) |
| **3. Tri-Core On-Device Engines (`Mirror-Router`, `Mirror-Pilot` & `Mirror-Sash`)** | On-device semantic routing, enforced egress masking, bounded single-step perception (`~1.07 GiB` `.mrpack`), and `ChatSurf` dual-channel smart pop-up & blindfold engine (`mirror-sash-release.aar`) | Proprietary closed-source assets owned by **JadeAurum** and licensed to official `Mirror Origin` builds | Not distributed as a standalone public binary SDK (enterprise/OEM: `contact@mirrorpce.com`) |

---

## Repositories

| Repository | Purpose | License |
|---|---|---|
| [`MirrorPCE/Mirror-Sash`](https://github.com/MirrorPCE/Mirror-Sash) | **Mirror-Sash (`推窗`) · `ChatSurf`** open Android interface contract, `sash_session_v1` JSON Schema, in-place password blindfold invariants, and fallback stub | Apache 2.0 |
| [`MirrorPCE/router-api`](https://github.com/MirrorPCE/router-api) | Narrow routing & perception interfaces (`9-method` contract), JSON Schemas, safety tier specs, and fallback stubs | Apache 2.0 |
| [`MirrorPCE/pce-spec`](https://github.com/MirrorPCE/pce-spec) | Personal Cognitive Exoskeleton architecture specifications, `ChatSurf` safety spec, and privacy model | CC BY-NC 4.0 |
| `MirrorPCE/mirror-origin` *(Wave 3)* | Android 12+ exoskeleton app shell (`镜·始 / Mirror Origin`) | PolyForm NC 1.0.0 |

---

## Real-Device Benchmarks & Explicit Limits

Published with real devices separated and untested scopes clearly marked:

- **Shared memory footprint**: Combined `.mrpack` is `~1.07 GiB` (`Pilot` delta `<2%`); combined resident PSS stays `~1.5–1.7 GiB` on both OnePlus 13 (Snapdragon 8 Elite) and 2021 Galaxy Z Fold3 (Snapdragon 888).
- **Desktop Router quality**: `<0.5%` misroute rate on our held-out desktop routing benchmark; `1.31%` on `~1,000` unseen spoken prompts.
- **Fast-path latency check** *(12 scripted cases, 12/12 routed right — latency check only, not an accuracy claim)*: `17.3 ms` median on OnePlus 13 vs `21.9 ms` on 2021 Fold3.
- **Deep slow-path (`300` prompts)**: `1.58 s` median on OnePlus 13 vs `3.60 s` median on 2021 Fold3 (`2.14–2.40 s` cold, throttling after `~45s` sustained load).
- **Pilot single-step median**: `2.08 s` on OnePlus 13 (`~1.48 s` simple screens) vs `6.94 s` on 2021 Fold3.
- **Zero-shot 8-app single-step blind test (`n=138`, OnePlus 13 only; untested on Fold3)**: `94.2%` overall precision, `>98%` high-confidence lane with `0` misclicks on pay, delete, send, or permission; `~99%` correct abstention on controlled bilingual prompts (`n>1,800`); `n=60` cross-chip parity is consistent.
- **`Mirror-Sash` (`ChatSurf`) dual-device benchmarks**: Reuses system Chromium (`0 MB` bundled browser kernel; `< 5 MB` engine footprint); blocks aggressive mobile pop-ups & app-jump traps while preserving first-party store coupons, and raises hardware `FLAG_SECURE` (`0x00002000`) with zero DOM/OCR capture on password, OTP, and checkout views (`28/28` local safety checks + `40/40` live mobile web pages on OnePlus 13 & Fold3).
- **Not yet tested / not claimed**: Broad third-party commercial app compatibility audits are ongoing prior to Wave 3 release; one scoped internal review passed with open prerequisites—we explicitly do **not** claim an independent third-party security audit.

---

## Links & Chinese Overview

- **Website**: [mirrorpce.com](https://mirrorpce.com/en) ([中文官网](https://mirrorpce.com))
- **X (Twitter)**: [@MirrorPCE](https://x.com/MirrorPCE)
- **WeChat Official Account (中文公众号)**: `Mirror镜认知外骨骼`
- **Contact**: `contact@mirrorpce.com` (Licensing & OEM) · `feedback@mirrorpce.com` (Feedback) · `security@mirrorpce.com` (Security)

> **中文简介**：**MirrorPCE（个人认知外骨骼 / 镜甲）** 为一般人配一副站在自己这一边的随身 AI——**万千 AI 在外，一副镜甲随身；是你意志的延伸，不是你的替身**。本组织随官网 [mirrorpce.com](https://mirrorpce.com) 公开极窄接口仓 [`router-api`](https://github.com/MirrorPCE/router-api) 与推窗/对话式上网契约仓 [`Mirror-Sash`](https://github.com/MirrorPCE/Mirror-Sash)（均采用 Apache 2.0，用户记忆导出格式规范采用 CC BY 4.0）；外壳应用 **`镜·始（Mirror Origin）`**（PolyForm Noncommercial 1.0.0，源码公开、个人免费、商用须经书面同意）将在整机安全门禁全部收齐后开放下载；底层三颗闭源引擎 `Mirror-Router`、`Mirror-Pilot` 与 `Mirror-Sash` 由 JadeAurum（玉可金）独立持有并授权官方版本沿用，不单独发放外部二进制包。
