# N+ GPU Drivers 🇧🇷

**Developed in Brazil. Built for the gaming community.**

N+ GPU Drivers is an independent Brazilian project focused on Android gaming performance, stability, frame pacing, and compatibility.

## 📖 Project Evolution

**N+ Turnip V11** is the latest evolution of N+ Turnip, building on **V10 Bandwidth** (which evolved from V8, previously released as part of my other project, N+ Recomp).

- [Original N+ Recomp Project](https://github.com/sinxzinho97/N-Plus-Recomp)
- [Previous N+ Turnip V8 Release](https://github.com/sinxzinho97/N-Plus-Recomp/releases/tag/v3.7.5)
- [N+ Turnip V10 Release](https://github.com/sinxzinho97/N-Plus-GPU-Drivers/releases/tag/v10)
- [Latest N+ Turnip V11 Release](https://github.com/sinxzinho97/N-Plus-GPU-Drivers/releases/tag/v11)

**V11** upgrades the driver base to **Mesa 26.3.2** (210 upstream fixes) and adds targeted fixes for **Adreno 8xx / 7xx** hardware quirks, `ir3` shader synchronization and correctness, `tu` descriptor/resolve handling, and compute shader performance — while preserving all V10 Bandwidth optimizations.

## 🚀 N+ Turnip V11 — Bandwidth

The main performance-oriented build (**ThinLTO + PGO**), tuned for **Snapdragon 8 Elite / Adreno 830**.

- Mesa 26.3.2 base + A830/A8xx hardware fixes (`pvtmem`, GPC hangs, dual-wave-pair FS).
- `ir3` shader sync and rendering correctness fixes.
- Improved frame pacing and stutter reduction.
- Optimizations designed to preserve graphical quality.

## 🌐 N+ Turnip V11 — Universal

An alternative build (**ThinLTO without PGO**) focused on broader compatibility across supported **Adreno 6xx, 7xx, and 8xx** Snapdragon GPUs.

- Includes all V11 Mesa 26.3.2, `ir3`, `tu`, A7xx (`ldc.k`), and A8xx fixes.
- Shared performance and stability optimizations without A830-specific PGO bias.
- Designed for different Snapdragon / Adreno generations and gaming workloads.

Both versions are worth trying, as performance may vary depending on your device and the game.

## 📱 GPU Compatibility

| GPU family | Compatibility |
|---|---|
| Adreno 6xx | Supported (community testing welcome) |
| Adreno 7xx | Supported (includes V11 A740/A7xx fix) |
| Adreno 8xx | Supported (includes V11 A830/A8xx fixes) |
| Adreno 830v1 | Primary target (real-hardware testing) |
| Mali / Immortalis | Not supported by Turnip (requires separate driver / System Vulkan) |
| Samsung Xclipse | Not supported by Turnip (requires separate driver / System Vulkan) |

Support for additional devices will be evaluated through community feedback.

## 📊 Gaming Performance

![N+ Turnip Performance](benchmarks.png)

Both builds are developed with a focus on smooth gameplay, consistent frame delivery, rendering correctness, and efficient GPU processing.

Results may vary depending on hardware, temperature, game settings, and shader cache.

## 📥 Downloads

[Download N+ GPU Drivers (Latest V11 Release)](https://github.com/sinxzinho97/N-Plus-GPU-Drivers/releases/latest)

## 💬 Community Feedback

I'm an independent Brazilian developer passionate about gaming, technology, and performance optimization.

Your feedback is extremely important for the future of this project. Feel free to report:

- Gaming performance.
- Device compatibility.
- Graphical issues or fixes.
- Stability and crashes.
- Suggestions for future improvements.

Both positive and negative feedback are welcome.

[Share your feedback here](https://github.com/sinxzinho97/N-Plus-GPU-Drivers/issues)

## ⭐ Support the Project

If you enjoy my work, consider leaving a star on GitHub and sharing the project with the gaming community.

Every test, suggestion, and report helps improve future versions.

**Made in Brazil with passion for gaming and technology. 🇧🇷**
