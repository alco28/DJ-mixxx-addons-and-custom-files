# DJ-mixxx-addons-and-custom-files
My custom files and configurations voor DJ mixxx software

# Numark DJ2GO - Custom Mixxx Mapping (by Alco & Gemini AI)

This repository contains a highly optimized, custom MIDI mapping for the **Numark DJ2GO** in Mixxx. The standard mapping can feel a bit sluggish; this custom version uses advanced script logic to significantly improve jog wheel sensitivity and workflow efficiency.

---

## ✨ Custom Features

### 1. Intelligent Jog Wheels (Scratching & Scrolling)
* **During Play:** The jog wheels switch automatically into an aggressive **'Scratch Mode'** with vastly increased sensitivity, allowing for tight, direct, and responsive live scratching.
* **During Pause:** When the track is stopped, the jog wheels automatically morph into a high-precision **scroll-wheel**, allowing you to frame-accurately seek through the track to set the perfect Cue point.

### 2. Smart Playlist Navigation (Auto-Advance)
* Designed for a faster workflow: when you press the **Load** buttons using the central **Rotary Selector**, loading a track into Deck A or Deck B automatically advances the playlist selection down by one row. You never have to manually scroll down to pick the next track.

### 3. Loop Control
* Custom loop behaviors have been mapped under the physical buttons, allowing you to easily shorten loops on the fly or perform seamless loop in- and out-fades.

---

## 💾 Installation

To use this mapping, you need both files from this repository:
1. The `.midi.xml` file (handles the basic button and fader linkages).
2. The `.js` script file (handles the smart JavaScript logic behind the jog wheels and navigation).

### Step 1: Copy the files
Place both files into your Mixxx controller directory:
* **Windows:** `%USERPROFILE%\Documents\Mixxx\controllers\` or `%LOCALAPPDATA%\Mixxx\controllers\`
* **Linux:** `~/.mixxx/controllers/`
* **macOS:** `~/Library/Application Support/Mixxx/controllers/`

### Step 2: Activation in Mixxx
1. Connect your **Numark DJ2GO** to your computer via USB.
2. Launch **Mixxx**.
3. Open **Options > Preferences** (or press `Ctrl + P` / `Cmd + P`).
4. Click on **Controllers** in the left-hand menu.
5. Select **Numark DJ2GO** from the list.
6. Check the **Enabled** box at the top.
7. In the **Load Preset** dropdown menu, select the profile named **"Numark DJ2GO"** (the one indicated with a **gear/cog icon** ⚙️ in front of it).
8. Click **Apply**, then click **OK**.

---

## 🔄 Reverting to Factory Settings
If you ever wish to switch back to the stock Mixxx behavior:
1. Return to the **Controllers** menu in Preferences.
2. Under **Load Preset**, choose the standard Numark DJ2GO profile (indicated with a standard controller/waveform icon instead of the gear icon).
3. Click **Apply**.

---

## 🤝 Credits & Support
Custom optimization coded by **Alco**, developed with assistance from **Gemini AI**. For questions or feedback regarding setup, feel free to open an issue or reach out directly!