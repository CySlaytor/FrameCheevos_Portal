# FrameCheevos Portal

Official public portal, runtime releases, and technical documentation for **FrameCheevos**; a standalone RetroAchievements integration framework for 32-bit Windows PC games (DirectX 9, 10, and 11).

> **Documentation Site:** [View the FrameCheevos Technical & Security Paper](https://cyslaytor.github.io/FrameCheevos_Portal/)  

---

## About This Repository

`FrameCheevos_Portal` serves as the public-facing home for the FrameCheevos project:

- **Technical Documentation:** Architecture, evaluation model, runtime safeguards, and standalone policy alignment for RetroAchievements administration (RAdmin) and prospective developers.
- **Releases:** Public runtime binaries (`d3d9.dll` / `dxgi.dll`) and versioned changelogs (when published).
- **Issue Tracking:** Bug reports, compatibility feedback, and overlay/UX reports.

### Source Code Availability

The FrameCheevos source code repository is currently **private** to avoid unnecessary exposure of potential user mode security vulnerabilities while the framework is under administrative review.

- **RAdmin:** Have access to the source code.
- **Standalone Set Developers:** Controlled access to the source repository and the FrameCheevos Developer Toolkit is available for vetted RetroAchievements developers working on eligible standalone PC titles.

---

## Current Technical Scope

- **Supported Platform:** 32-bit (`x86`) Windows PC games using DirectX 9, DirectX 10, or DirectX 11.
- **Memory Requirement:** Tracked game state and static pointer roots must reside in the main game executable rather than external game DLLs.
- **Standalone Policy:** Every game utilizing FrameCheevos remains subject to RetroAchievements' [Standalone Support Policy](https://docs.retroachievements.org/general/standalone-support.html) and requires explicit RAdmin approval.