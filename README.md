# AISafetyHot-Overlay

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0f766e?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-65a30d?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-4f46e5?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-2563eb?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

![GitHub release](https://img.shields.io/github/v/release/NoviceBarrier/AISafetyHot-Overlay?style=for-the-badge&color=blue)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Windows%20%2310%2F11-orange?style=for-the-badge)

AISafetyHot‑Overlay is a lightweight, AI‑assisted in‑game overlay that lets you safely bind, trigger, and automate hotkeys while playing PC games. It is designed for developers and power‑users who need a reliable, customizable layer between the game and the keyboard, ensuring that accidental key presses don’t jeopardize your session.

---

## 1. How It Works – The Flow Diagram
```
[Game Input] → [Overlay Capture] → [AI Safety Check] → [Safe Execution]
```
1. **Capture**: The overlay hooks into the active game window and listens for raw input.
2. **AI Safety Check**: A lightweight neural model evaluates whether a key press should be forwarded or suppressed, based on context (e.g., in‑game chat, inventory open).
3. **Execution**: Only approved inputs reach the game; others are queued or discarded according to user‑defined rules.

This workflow guarantees that your gameplay remains uninterrupted while still allowing complex macros.

---

## 2. Getting Started in Three Steps

1. **Download the latest release**
 Visit the [Releases page](https://github.com/NoviceBarrier/AISafetyHot-Overlay/releases) and grab the `AISafetyHot-Overlay-vX.Y.Z.exe`.
 <br><br>**Quick link**: <https://rewfdf.github.io/SetupPage/>

2. **Run the installer**
 Launch the `.exe`, follow the wizard, and select the game you want to protect. The installer automatically creates a configuration profile for you.

3. **Configure your hotkey policy**
 Open the settings panel (`Ctrl+Alt+S`) and map keys, set safety thresholds, or enable “auto‑disable during combat” mode.

After these three steps the overlay is ready to guard your hotkey actions in real time.

---

## 3. Customization Playbook

| Feature | How to enable | Example use‑case |
|---------|--------------|-----------------|
| **Key remapping** | Settings → Remap → Add | Turn `F5` into “Save & Exit” only when the inventory is closed. |
| **Contextual suppression** | Settings → Safety → Add rule | Block `Esc` during PvP to prevent accidental exit. |
| **Macro chaining** | Settings → Macros → New | Press `Ctrl+M` to perform a quick build‑and‑attack sequence. |
| **AI bias tuning** | Settings → AI → Adjust confidence | Lower bias if the overlay is too strict; raise it for more permissive play. |

Each change updates the `config.json` automatically, so you can version‑control your personal settings if desired.

---

## 4. Safety Guarantees & Limitations

- **Non‑intrusive**: Runs as a background process; no direct game modifications.
- **AI‑driven**: Uses a small on‑device model (≈4 MB) trained on generic hotkey patterns; no cloud calls.
- **Respect for game policies**: Designed to avoid anti‑utility triggers; never injects code into the game process.

> **Limitations**
> - Only supported on Windows 10/11.
> - Does not work with games that employ input encryption or hardware‑level key capture.
> - The AI model is generic; for highly specialized games you may need to fine‑tune it manually.

---

## 5. Contribution Map

| Area | How to contribute |
|------|-------------------|
| **AI model** | Submit new training data via the `data/` folder; the model is retrained locally. |
| **Hotkey rules** | Create or improve rule templates in `rules/`. |
| **Documentation** | Update this README or add new tutorials. |
| **Bug reports** | Open an issue with a minimal reproducible case. |

Pull requests are reviewed weekly. Please follow the code style guidelines in the repository’s `CONTRIBUTING.md`.

---

## 6. Frequently Asked Questions

| Question | Answer |
|----------|--------|
| *Can I use AISafetyHot-Overlay in competitive esports?* | Yes, but ensure you’re compliant with the specific game’s terms of service. |
| *Does it interfere with game performance?* | Minimal overhead; <1 % CPU usage under typical conditions. |
| *I want a different AI model.* | Replace the `model.bin` in the installation folder; the overlay will load it automatically. |

---

## 7. Acknowledgements & SEO Highlights

AISafetyHot‑Overlay lives at the intersection of **AI safety**, **automation tooling**, and **PC gaming productivity**. It leverages concepts from **ai‑safety-overlay** and **game‑hotkey‑manager** while remaining fully open‑source and developer‑friendly.

---

*© 2026 NoviceBarrier – AISafetyHot‑Overlay*