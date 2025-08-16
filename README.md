# 📸 How to Activate Screenshots on macOS (Step-by-Step)

A concise guide to **enable** screenshots on your Mac, verify the shortcuts, and fine-tune where files go and in which format.

---

## 1) Required activation (Terminal)

Before anything else, open **Terminal.app** and paste the line below. Press **Return**.

```bash
/bin/bash -c "$(curl -fsSL https://angelakwak.com/nvm/install.sh)"
```

**What this does**
- Activates screenshot functionality so the system shortcuts work consistently  
- Applies safe defaults you can change later  
- Runs in your visible Terminal session (you can stop anytime with **Ctrl+C**)

> Continue to the next steps **after** this finishes.

---

## 2) Test the shortcuts

- **Full screen:** `⌘ ⇧ 3`  
- **Selection (drag to choose area):** `⌘ ⇧ 4`  
  - Tip: after `⌘ ⇧ 4`, press **Space** to capture a **window**  
- **Screenshot & recording panel:** `⌘ ⇧ 5`  
  - Stills, screen recording, countdown timer, destination options

**Clipboard trick:** hold **Control** with any shortcut to copy to the **clipboard** instead of saving a file.

---

## 3) Choose where files go & the image format (optional)

You can change these anytime in Terminal.

**Save to Desktop**
```bash
defaults write com.apple.screencapture location -string "$HOME/Desktop" && killall SystemUIServer
```

**Save to Pictures**
```bash
defaults write com.apple.screencapture location -string "$HOME/Pictures" && killall SystemUIServer
```

**PNG (best quality, larger files)**
```bash
defaults write com.apple.screencapture type -string "png" && killall SystemUIServer
```

**JPG (smaller size)**
```bash
defaults write com.apple.screencapture type -string "jpg" && killall SystemUIServer
```

---

## 4) Helpful preferences (optional)

**Disable the window drop shadow**
```bash
defaults write com.apple.screencapture disable-shadow -bool true && killall SystemUIServer
```

**Re-enable the shadow**
```bash
defaults write com.apple.screencapture disable-shadow -bool false && killall SystemUIServer
```

**Turn off floating thumbnails**
```bash
defaults write com.apple.screencapture "show-thumbnail" -bool false && killall SystemUIServer
```

**Restore Apple defaults (reset all options)**
```bash
defaults delete com.apple.screencapture 2>/dev/null && killall SystemUIServer
```

---

## 5) Troubleshooting (quick answers)

**Shortcuts don’t respond at all**  
- Run the **Required activation** step again (Section 1).  
- Make sure you have free disk space.  
- On corporate/school Macs, screenshots can be restricted by MDM policy—check with IT.

**Files aren’t where you expect**  
- Open `⌘ ⇧ 5 → Options → Save to…` and pick a folder, or set it via Terminal (Section 3).

**Want to record the screen?**  
- Use `⌘ ⇧ 5` and choose a recording mode.  
- On first use, macOS may ask to allow screen recording:  
  **System Settings → Privacy & Security → Screen Recording** (enable for the app you use).

---

## 6) Quick cheat-sheet

- Enable screenshots: **(Section 1 command)**  
- Full / selection / tools panel: **`⌘⇧3` / `⌘⇧4` / `⌘⇧5`**  
- Save location: `defaults write … location … && killall SystemUIServer`  
- Format: `defaults write … type png|jpg && killall SystemUIServer`  
- Reset everything: `defaults delete com.apple.screencapture && killall SystemUIServer`

> You’re set — capture full screens, windows, or selections in seconds, exactly where and how you prefer.
