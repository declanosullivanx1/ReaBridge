# ReaBridge

A lightweight, Git-based configuration and workflow setup for synchronizing REAPER scripts, JSFX plugins, themes, shortcuts, and projects seamlessly between **macOS (Apple Silicon / Intel)** and **Windows**.

---

## 📋 Summary

Synchronizing REAPER across different operating systems requires separating **portable, platform-independent assets** (JSFX code, ReaScripts, FX chains, themes, project files) from **OS-specific binaries and hardware configs** (compiled VST3/AU binaries, `reaper.ini` audio driver settings, and plugin scan caches). 

**ReaBridge** provides a clean `.gitignore` architecture and workflow blueprint to keep your creative environment identical across machines without breaking audio device routing or plugin paths.

---

## ✨ Features

* **Version-Controlled Configuration:** Track changes to custom JSFX plugins, Lua/EEL2 ReaScripts, FX Chains, and Track Templates via Git.
* **OS Isolation Guardrails:** Automatically excludes hardware-specific configuration files (`reaper.ini`, `reaper-midihw.ini`) and OS-specific plugin caches (`reaper-vstplugins*.ini`) to prevent cross-platform crashes or path conflicts.
* **Cross-OS Plugin Compatibility:** Enforces VST3/CLAP plugin standards so projects saved on macOS load identically on Windows with full parameter states intact.
* **Clean Media & Cache Management:** Separates project audio assets (via relative paths) from local waveform peak caches (`.reapeaks`) to keep cloud storage sync fast and conflict-free.

---

## 🚀 Setup & Installation Instructions

### 1. Prepare Your Primary Machine (e.g., macOS)
1. Open REAPER and navigate to **Options > Show REAPER resource path in explorer/finder**:
   * **macOS:** `~/Library/Application Support/REAPER/`
   * **Windows:** `%APPDATA%\REAPER\`
2. Initialize a Git repository inside the resource directory:
   ```bash
   cd ~/Library/Application\ Support/REAPER
   git init
   ```
3. Add a `.gitignore` file to exclude OS-specific files, binary extensions, and peak caches:
   ```gitignore
   # OS-specific hardware & window state configs
   reaper.ini
   reaper-hwoutfx.ini
   reaper-midihw.ini
   reaper-vstplugins*.ini
   reaper-auplugins*.ini
   reaper-clapplugins*.ini
   reaper-fxfolders.ini

   # Caches and backups
   *.bak
   *.reapeaks

   # OS-specific binary extensions (install separately via ReaPack/SWS)
   UserPlugins/*.dylib
   UserPlugins/*.dll
   UserPlugins/*.so
   ```
4. Stage, commit, and push your portable assets (`Effects/`, `Scripts/`, `FXChains/`, `TrackTemplates/`, `ColorThemes/`, `reaper-kb.ini`, `reaper-menu.ini`) to your private **ReaBridge** GitHub repository:
   ```bash
   git add .
   git commit -m "Initial cross-platform REAPER config"
   git branch -M main
   git remote add origin [https://github.com/](https://github.com/)<your-username>/ReaBridge.git
   git push -u origin main
   ```

---

### 2. Configure Your Secondary Machine (e.g., Windows)
1. Install **REAPER** along with native versions of **SWS Extension** and **ReaPack** (`.dll` for Windows / `.dylib` for macOS).
2. Back up your default Windows REAPER resource folder, then clone your repository into `%APPDATA%\REAPER\`:
   ```powershell
   cd $env:APPDATA\REAPER
   git init
   git remote add origin [https://github.com/](https://github.com/)<your-username>/ReaBridge.git
   git pull origin main
   ```
3. Install matching major versions of your third-party **VST3** or **CLAP** plugins on both machines. *(Avoid macOS-only AU plugins in shared projects.)*

---

### 3. Configure Project & Media Syncing
1. **Enforce Relative Paths:** In REAPER, go to **File > Save project as...** and enable:
   * `Create subdirectory for project`
   * `Copy all media into project directory`
2. **Offload Peak Caches:** Go to **Preferences > General > Paths** and set **Store all peak caches (.reapeaks) in alternate path** to a local, non-synced directory (e.g., `~/Documents/REAPER_Cache` on macOS, `C:\REAPER_Cache` on Windows).
3. **Sync Project Folders:** Store your master project directory in a cloud folder (Google Drive, OneDrive, Dropbox) or sync peer-to-peer via **Syncthing** or **`rclone`**.

---

## 🔄 Daily Sync Workflow

* **Before switching machines:** Save your project, close REAPER, and push any new scripts or FX chains:
  ```bash
  git add . && git commit -m "Update scripts/chains" && git push
  ```
* **When arriving at the second machine:** Pull the latest changes before launching REAPER:
  ```bash
  git pull
  ```

---

## 🗺️ Roadmap

- [ ] **Automated Sync Scripts:** Add pre-launch and post-exit wrapper scripts (`.sh` for macOS / `.ps1` for Windows) to automatically run `git pull` on REAPER startup and `git push` on exit.
- [ ] **ReaPack Package List Sync:** Automate syncing `reapack-registry.db` or export scripts so third-party ReaPack repositories auto-install across OSes.
- [ ] **Plugin Audit Utility:** Add a Python CLI tool to parse `.rpp` project files and flag any macOS-only Audio Unit (`.component`) instances or missing VST3 plugins before opening on Windows.
- [ ] **Cross-OS Keymap Translator:** Build a helper script to automatically remap `Cmd` (`SUPER`) modifiers in `reaper-kb.ini` to `Ctrl` when pulling onto Windows without triggering Git merge conflicts.
- [ ] **Headless Project Backup Hook:** Integrate `rclone` with SHA-256 checksum verification to mirror archived `.rpp` project directories to object storage (e.g., Backblaze B2).
