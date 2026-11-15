# NEXUS OS - Automated Deadlock Detection & Recovery System
CSE316 Operating Systems | Problem #16: Automated Deadlock Detection Tool

## Run (VS Code)
1. File > Open Folder > select `nexus-os`.
2. Install the extension **Live Server**, right-click `index.html` > **Open with Live Server**.
   (Or just double-click `run.bat` / `index.html`. No installation is needed.)
3. Optional terminal way: `python -m http.server 8000` then open http://localhost:8000

## Pages
Home | Auto Demo (9 steps, auto-scroll, voice, summary) | Simulation Lab (detection + recovery) | Learn (English/Hinglish) | Project

## 2-minute viva demo
1. Open Auto Demo > click **Presentation Mode** (fullscreen + voice).
2. Watch: init > allocation > requests > cycle > detection > pause at step 6.
3. Click **EXECUTE AUTOMATIC RECOVERY**, then read the summary.
4. Open Simulation Lab > load "Multiple instances" to show a cycle WITHOUT deadlock.

## Files
- `index.html` - everything (engine, UI, styles). Search for `function detect` for the algorithm,
  `function victim` for victim selection, `function autoRecover` for recovery.

## Git plan (do the commits yourself, minimum 7)
feature/engine, feature/detection, feature/recovery, feature/ui, feature/demo, feature/learn, docs/readme

## Known limits
No backend, no 3D graph, no PDF export, no persistence. State resets on refresh.
