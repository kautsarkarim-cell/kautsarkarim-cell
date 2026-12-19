![Kautsar — AI & Automation Systems Architect](assets/profile-banner.png)

### AI & Automation Systems Architect

Building **local-first Edge AI systems**, **resilient production automation pipelines**, and **pragmatic full-stack software**—engineered for zero unnecessary cloud spend, strict on-device privacy, and unattended reliability.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kautsarmahdan/)
![Focus: Edge AI & MLX/ONNX](https://img.shields.io/badge/Focus-Edge%20AI%20%28MLX%20%2F%20ONNX%29-111827?style=flat-square)
![Focus: Production Automation](https://img.shields.io/badge/Focus-Production%20Automation-059669?style=flat-square)
![License: MIT](https://img.shields.io/badge/Open%20Source-MIT-3B82F6?style=flat-square)

---

### Core Engineering Focus

- **Local Edge AI & FinOps:** Eliminating recurring cloud API bottlenecks and third-party data egress by moving inference (neural voice synthesis, speaker biometrics) to 100% on-device Apple Silicon (`MLX`, `ONNX`, `Metal GPU`).
- **Resilient Production Orchestration:** Designing event-driven automation pipelines with idempotent queues, least-privilege sandboxing, synthetic health checks, and automated recovery.
- **Pragmatic Full-Stack & Native Tooling:** Shipping lean, zero-bloat Web PWAs, Python/SQLite WAL backends, native macOS Swift utilities (`AXUIElement`, Cocoa), and automated E2E QA suites.

---

### Featured Open-Source Systems

| Repository | Problem Solved | Core Stack | Highlights |
| :--- | :--- | :--- | :--- |
| [**apple-silicon-voice-studio**](https://github.com/kautsarkarim-cell/apple-silicon-voice-studio) | Eliminates recurring cloud TTS bills (`-100% OPEX`) & `429` rate limits with broadcast-grade audio mixing | Python, Apple Silicon MLX (`OmniVoice-bf16`), FFmpeg Sidechain | Offline batch 1× model load, 4-voice EN/ID rotation, automated HPF/compressor/ducking, ADR, CI |
| [**macos-voiceprint-wake-trigger**](https://github.com/kautsarkarim-cell/macos-voiceprint-wake-trigger) | 100% offline hands-free macOS wake-word daemon locked strictly to the owner's voice (`0 bytes` cloud egress) | Python, `sherpa-onnx` KWS, `openWakeWord`, NVIDIA NeMo `TitaNet-Small`, Swift (`AXUIElement`, Cocoa) | Split Raw/AGC audio paths, 192-D cosine biometric lock, native Menu Bar `.app`, LaunchAgent, hardened security tests |

---

### Engineering Standards

- **Privacy & Security by Design:** Zero hardcoded paths or secrets, `chmod 600` local state, `allow_pickle=False`, TarSlip-safe extraction, and static CI hygiene gates.
- **Reproducible out of the Box:** Every flagship repository ships with Architectural Decision Records (`docs/architecture.md`), automated unit & security regression tests, GitHub Actions CI, and a 1-command zero-download `--demo`.

---

Open to **Staff / Principal AI & Automation Systems** conversations (Europe / Switzerland / Global Remote) and high-leverage systems architecture collaborations → [Connect on LinkedIn](https://www.linkedin.com/in/kautsarmahdan/).
