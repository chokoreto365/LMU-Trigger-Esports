# LMU 扳机震动电竞版 · LMU Trigger Esports

**用手柄扳机感受刹车和给油时的轮胎状态。** 一款为 Le Mans Ultimate 玩家制作的免费 Windows 工具。

Feel braking and traction through your controller triggers in Le Mans Ultimate. Free to use, with a Chinese and English interface.

**[下载单文件 EXE · Download for Windows x64](https://github.com/chokoreto365/LMU-Trigger-Esports/releases/latest/download/LMU-Trigger-Esports-v1.0.7-win-x64.exe)** · [所有版本 / Releases](https://github.com/chokoreto365/LMU-Trigger-Esports/releases)

| 中文 | English |
|:---:|:---:|
| ![中文主界面](zh.png) | ![English interface](en.png) |

*界面为模拟预览。Screenshots show simulated data.*

## 中文使用指南

1. 在 **Releases → Assets** 下载 EXE，放在可写文件夹中运行。无需额外下载工具 DLL。首次保存后程序会在同目录生成设置文件。
2. 连接手柄，确认选中正确的震动输出设备。建议关闭游戏自带的手柄震动，避免反馈叠加。不必关闭 ABS 或 TC。
3. 在未进入驾驶且实时输出关闭时，按住相应的实体扳机，再点击轻震、重震或对比测试。松开即停。
4. 点击 **开启实时输出**，进入赛道。紧急停振可点 **立即停振**、在窗口中按 Esc，或在注册成功后使用全局快捷键（默认 Ctrl+Shift+F8）。

### 震动是什么意思？

- **刹车（默认 LT）**：轻震增强提示制动滑移或失稳风险增加；重震时留意抱死或甩尾，考虑逐步松刹。
- **油门（默认 RT）**：轻震增强提示后轮接近驱动极限；重震时留意空转或侧滑，考虑收油。
- 震动是风险提示，不是精确的剩余抓地力读数。急剧失稳时可能没有明显的轻震过程。油刹同时踩下时优先刹车。
- 刹车和油门强度分别可调。支持圆滑波、持续峰值、LT/RT 峰值浮窗、交换左右震动。交换时强度跟随功能，不改变游戏按键。GT3 可选仅循迹刹车轻震，或分别关闭油门和刹车轻震。

## English quick start

1. Download the **EXE** under **Releases → Assets**. Run it from a writable folder. No separate app DLL is required. Settings are saved next to the EXE. Click **EN** to switch languages.
2. Select your physical controller. Disable the game's built-in **controller vibration** to avoid overlapping effects. ABS and TC can stay on.
3. To test, leave the track and turn off live output. Hold the corresponding trigger, then click a test button. Release to stop.
4. Start live output and drive. Use **Stop Now**, Esc in the app, or the registered global stop shortcut (default Ctrl+Shift+F8).

**Brake (LT)** cues warn of increasing slip and possible lock-up or instability. **Throttle (RT)** cues warn of rear wheelspin or sliding. Stronger cues suggest easing off the corresponding pedal. These are risk indicators, not direct grip measurements. Sudden grip loss can jump straight to a strong cue. Braking takes priority when both pedals are pressed.

Adjust each pedal separately, choose Smooth Wave or Hold Peak, swap trigger outputs without remapping game inputs, or display target peaks in an overlay. GT3 drivers can limit light brake cues to trail braking and toggle light cues independently.

## 兼容性 · Compatibility

- Windows x64 · .NET Framework 4.8
- Xbox / GameInput：需要支持扳机马达的设备和系统 GameInput 运行库。Requires trigger-rumble hardware and the GameInput runtime.
- 标准版 PS5 DualSense：USB 有线，使用自适应扳机分档。Standard DualSense via USB only; stepped adaptive trigger effects.
- 飞智黑武士 5 Pro / Flydigi Vader 5 Pro：USB 或 2.4 GHz，固定峰值。Use one connection at a time; peak output only.

不同硬件、固件及连接方式的实际表现可能不同。硬件手感及全部车型尚未逐一验证。Actual feel varies; not every hardware and car combination has been tested.

## 反馈与支持 · Feedback & support

欢迎通过 [Issues](https://github.com/chokoreto365/LMU-Trigger-Esports/issues) 反馈问题。请附上软件版本、手柄型号、连接方式、车辆组别和复现步骤，不要附个人敏感信息。

Please include the app version, controller, connection type, car class and steps to reproduce in bug reports.

如果扳机的那一下提醒帮你救回了一个弯，欢迎在工具右下角请我喝杯咖啡。赞赏完全自愿，不影响任何功能。

If a little buzz helped you save a corner, you can buy me a coffee in the app. All features are free.

此仓库只发布程序和使用说明，不提供项目源码。非游戏官方产品。  
This is an unofficial community utility. This repository distributes binaries and documentation only.
