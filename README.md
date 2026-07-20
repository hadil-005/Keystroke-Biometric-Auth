<div align="center">

# ⌨️ Keystroke Dynamics — Behavioral Biometric Authentication

### A browser-based demo of user authentication via typing rhythm, using DTW + HMM score fusion

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![No Backend](https://img.shields.io/badge/backend-none%20(client--side%20only)-lightgrey?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)

</div>

---

## 📖 About

This is a self-contained, single-page demo of **keystroke dynamics** — a behavioral biometric technique that authenticates a user based on *how* they type (inter-key timing, rhythm) rather than *what* they type. It runs entirely in the browser with no backend or external dependencies: enrollment, scoring, and visualization are all handled client-side in vanilla JavaScript.

The demo implements two independent scoring algorithms and fuses their results:

- **DTW (Dynamic Time Warping)** — measures similarity between two timing sequences while allowing elastic alignment, so typing slightly faster or slower than the enrolled profile is still recognized as a match.
- **HMM (Hidden Markov Model)** — models hidden typing-speed states (slow / normal / fast) from inter-key delays, using the Viterbi algorithm to find the most likely state sequence and compare it against the enrolled profile.

The two scores are combined via a weighted fusion: **`Score_final = 0.6 × DTW + 0.4 × HMM`**, with a 65% threshold determining whether the typing pattern matches the enrolled profile.

## 🎯 How It Works

1. **Enrollment** — the user types a fixed phrase 3 times; inter-key timing data from each session is recorded to build a reference profile.
2. **Authentication** — the user types the phrase again; the new timing sequence is scored against the enrolled profile using both DTW and HMM.
3. **Fusion & Decision** — the two scores are combined into a final weighted score; a match is declared if the fused score is ≥ 65%.
4. **Explain tab** — visualizes both algorithms' internals (DTW cost matrix / alignment path, HMM state transitions) so the scoring isn't a black box.

## 🚀 Try It

This is a static single-file app — no build step, no server required.

**Option A — open locally:**
```bash
git clone https://github.com/YOUR-USERNAME/Keystroke-Biometric-Auth.git
cd Keystroke-Biometric-Auth
open index.html   # macOS
# or just double-click index.html in your file explorer
```

**Option B — GitHub Pages (live demo link):**
Once pushed, enable GitHub Pages (Settings → Pages → deploy from `main` branch, root folder) and the demo will be live at:
```
https://YOUR-USERNAME.github.io/Keystroke-Biometric-Auth/
```

## 🌲 Repository Structure

```text
Keystroke-Biometric-Auth/
├── README.md
├── LICENSE
├── .gitignore
└── index.html   # entire app: markup, styles, and logic (DTW, HMM, UI, charts)
```

## 🧠 Concepts Demonstrated

- Behavioral biometrics / keystroke dynamics as an authentication factor
- Dynamic Time Warping for elastic time-series comparison
- Hidden Markov Models (state modeling + Viterbi decoding) applied to timing data
- Weighted multi-algorithm score fusion for decision-making
- Client-side data visualization (canvas-based charts for DTW alignment / HMM states) with no external charting library

## ⚠️ Disclaimer

This is an **educational demo**, not a production-grade authentication system. Keystroke dynamics as implemented here is a simplified illustration of the technique for learning purposes — a real biometric authentication system would need much larger enrollment samples, anti-spoofing considerations, and rigorous false-accept/false-reject rate testing before being trusted for real security decisions.

## 👤 Author

**[Your Name]**

- GitHub: [@your-username](https://github.com/your-username)

## 📄 License

MIT — see [`LICENSE`](./LICENSE).
