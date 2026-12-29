[简体中文](https://github.com/chokoreto365/LMU-Trigger-Esports) ｜ **English**

# LMU Trigger Esports

Feel braking and traction through your controller triggers in Le Mans Ultimate. Free to use, with a Chinese and English interface.

> **Car class note:** Currently only Hyper and GT3 cars are individually tuned and optimized through 50+ hours of real-car testing; actual experience on other car classes is not guaranteed.

> **V1.0.11 fixes missing light trigger vibrations.** Previously, strong vibrations could still be felt in game while light vibrations disappeared.

**[Download for Windows x64](https://github.com/chokoreto365/LMU-Trigger-Esports/releases/download/v1.0.11/LMU-Trigger-Esports-v1.0.11-win-x64.exe)** · [All releases](https://github.com/chokoreto365/LMU-Trigger-Esports/releases) · [Full LMU Gamepad Toolbox](https://github.com/chokoreto365/LMU-Gamepad-Toolbox) · [☕ Buy me a coffee](#support)

<img src="en-v1.0.11.png" width="100%" alt="English interface with simulated data">

*Screenshot shows simulated data.*

## Quick start

1. Download the **EXE** under **Releases → Assets**. Run it from a writable folder. No separate app DLL or GameInput runtime installation is required. Settings are saved next to the EXE. Click **EN** to switch languages. If Windows SmartScreen appears on first launch, choose **More info → Run anyway**.
2. Select your physical controller. Disable the game's built-in **controller vibration** to avoid overlapping effects. ABS and TC can stay on.
3. To test, leave the track and turn off live output. Hold the corresponding trigger, then click a test button. Release to stop.
4. Start live output and drive. Use **Stop Now**, Esc in the app, or the registered global stop shortcut (default Ctrl+Shift+F8).

**Brake (LT)** cues warn of increasing slip and possible lock-up or instability. **Throttle (RT)** cues warn of rear wheelspin or sliding. Stronger cues suggest easing off the corresponding pedal. These are risk indicators, not direct grip measurements. Sudden grip loss can jump straight to a strong cue. Braking takes priority when both pedals are pressed.

Adjust each pedal separately, choose Smooth Wave or Hold Peak, swap trigger outputs without remapping game inputs, or display target peaks in an overlay. GT3 drivers can limit light brake cues to trail braking and toggle light cues independently.

## Interface & updates

- Refreshed to match the **LMU Gamepad Toolbox** liquid-glass style: rounded outer frame, resizable bottom-right corner, segmented waveform buttons and consistent line icons.
- Click any value capsule to type a number directly; press Enter or click empty space in the app to save, or Esc to cancel. Hover over a question-mark icon to see its tooltip.
- **Check Updates** in the bottom-left queries the latest GitHub release and offers a download-page button when a new version is available.
- **Get Full LMU Toolbox** in the bottom-left opens the toolbox repository, which includes extra tools such as steering correction and roof camera.

## Compatibility

- Windows x64 · .NET Framework 4.8
- Xbox / GameInput: requires trigger-rumble hardware; the Microsoft GameInput runtime is bundled and extracted on first use to `%LOCALAPPDATA%\LMUTriggerEsports\runtime` when missing from the system, so no separate installation is required.
- Standard PS5 DualSense: USB only, with stepped adaptive trigger effects.
- Flydigi Vader 5 Pro: USB or 2.4 GHz, one connection at a time. Peak output only.

Feel varies by hardware, firmware and connection. Not every controller and car combination has been tested.

## Support

If a little buzz helped you save a corner, you can buy me a coffee for the next round of track testing. **All features are free. Tips are entirely optional.**

<img src="support/coffee.png" width="210" alt="Scan to support the project">

A ⭐ on GitHub or feedback about a tricky corner is always appreciated, too.

## Feedback

[Report an issue](https://github.com/chokoreto365/LMU-Trigger-Esports/issues) with your app version, controller, connection type, car class and steps to reproduce. Please leave out personal information.

This is an unofficial community utility. This repository distributes binaries and documentation only, not source code.