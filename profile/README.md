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
| **1. App Shell & Deterministic Gates (`Mirror Origin` / `镜·始`)** | Android 12+ UI, local verbatim ledger, privacy masking wrapper, deterministic safety gates | Source-available, free for personal use under **PolyForm Noncommercial 1.0.0** (**not** an OSI open-source license; specs under **CC BY-NC 4.0**). Commercial/OEM use requires written consent (`contact@mirrorpce.com`). | Opens for download (CN & upcoming EN editions) after multi-step runs & safety gates close |
| **2. Narrow Interface Contracts (`router-api`)** | `MirrorRouter` & `MirrorPilot` interfaces, `ActionPacket v1.1` / `PilotDecision v1` / `UserOverlaySnapshot` schemas, `T0/T1/T2/RULE_CARD` safety tiers, `FallbackRouter` / `FallbackPilot` stubs | **Apache License 2.0** (swappable backend; zero vendor lock-in) | Public at [`github.com/MirrorPCE/router-api`](https://github.com/MirrorPCE/router-api) |
| **3. Twin On-Device Engines (`Mirror-Router` & `Mirror-Pilot`)** | On-device semantic routing, enforced egress masking, and bounded single-step perception sharing one `0.8B`-class base (`~1.07 GiB` `.mrpack`) | Proprietary closed-source assets owned by **JadeAurum** and licensed to official `Mirror Origin` builds | Not distributed as a standalone public binary SDK (enterprise/OEM: `contact@mirrorpce.com`) |

---

## Repositories

| Repository | Purpose | License |
|---|---|---|
| [`MirrorPCE/router-api`](https://github.com/MirrorPCE/router-api) | Narrow routing & perception interfaces, JSON Schemas, safety tier specs, and fallback stubs | Apache 2.0 |
| [`MirrorPCE/pce-spec`](https://github.com/MirrorPCE/pce-spec) | Personal Cognitive Exoskeleton architecture specifications and privacy model | CC BY-NC 4.0 |
| `MirrorPCE/mirror-origin` *(Wave 3)* | Android 12+ exoskeleton app shell (`镜·始 / Mirror Origin`) | PolyForm NC 1.0.0 |

---

## Real-Device Benchmarks & Explicit Limits

Published with real devices separated and untested scopes clearly marked:

- **Shared memory footprint**: Combined `.mrpack` is `~1.07 GiB` (`Pilot` delta `<2%`); combined resident PSS stays `~1.5–1.7 GiB` on both OnePlus 13 (Snapdragon 8 Elite) and 2021 Galaxy Z Fold3 (Snapdragon 888).
- **Desktop Router quality**: `0.44%` misroute rate on `8,822` prompts; `1.31%` on `993` unseen spoken prompts.
- **Fast-path latency check** *(12 scripted cases, 12/12 routed right — latency check only, not an accuracy claim)*: `17.3 ms` median on OnePlus 13 vs `21.9 ms` on 2021 Fold3.
- **Deep slow-path (`300` prompts)**: `1.58 s` median on OnePlus 13 vs `3.60 s` median on 2021 Fold3 (`2.14–2.40 s` cold, throttling after `~45s` sustained load).
- **Pilot single-step median**: `2.08 s` on OnePlus 13 (`~1.48 s` simple screens) vs `6.94 s` on 2021 Fold3.
- **Zero-shot 8-app single-step blind test (`n=138`, OnePlus 13 only; untested on Fold3)**: `94.2%` overall precision, `>98%` high-confidence lane with `0` misclicks on pay, delete, send, or permission; `~99%` correct abstention on controlled bilingual prompts (`n>1,800`); `n=60` cross-chip parity is consistent.
- **Not yet tested / not claimed**: Multi-step closed-loop runs on real phones are untested; first-launch privacy consent dialogs need deterministic hardening; spoofed consent popups are untested; one scoped internal review passed with open prerequisites—we explicitly do **not** claim an independent third-party security audit.

---

## Links & Chinese Overview

- **Website**: [mirrorpce.com](https://mirrorpce.com/en) ([中文官网](https://mirrorpce.com))
- **X (Twitter)**: [@MirrorPCE](https://x.com/MirrorPCE)
- **WeChat Official Account (中文公众号)**: `Mirror镜认知外骨骼`
- **Contact**: `contact@mirrorpce.com` (Licensing & OEM) · `feedback@mirrorpce.com` (Feedback) · `security@mirrorpce.com` (Security)

> **中文简介**：**MirrorPCE（个人认知外骨骼 / 镜甲）** 为一般人配一副站在自己这一边的随身 AI——**万千 AI 在外，一副镜甲随身；是你意志的延伸，不是你的替身**。本组织先随官网 [mirrorpce.com](https://mirrorpce.com) 公开极窄接口仓 `router-api`（Apache 2.0）与双真机实测成绩单；外壳应用 **`镜·始（Mirror Origin）`**（PolyForm Noncommercial 1.0.0，非 OSI 开源）将在多步真实流程与安全门禁测试全部收齐后开放下载；底层双引擎 `Mirror-Router` 与 `Mirror-Pilot` 由 JadeAurum 独立持有并授权官方版本沿用，不单独发放外部二进制包。
