**简体中文** ｜ [English](./README.en.md)

# LMU 扳机震动电竞版

**用手柄扳机感受刹车和给油时的轮胎状态。** 一款为 Le Mans Ultimate 玩家制作的免费 Windows 工具。

**[下载 Windows x64 单文件版](https://github.com/chokoreto365/LMU-Trigger-Esports/releases/download/v1.0.8/LMU-Trigger-Esports-v1.0.8-win-x64.exe)** · [所有版本](https://github.com/chokoreto365/LMU-Trigger-Esports/releases) · [☕ 支持作者](#支持作者)

<img src="zh.png" width="510" alt="中文主界面（模拟数据）">

*界面为模拟预览。*

## 快速上手

1. 在 **Releases → Assets** 下载 EXE，放在可写文件夹中运行。无需额外下载工具 DLL，也无需单独安装 GameInput 运行库。首次保存后程序会在同目录生成设置文件。
2. 连接手柄，确认选中正确的震动输出设备。建议关闭游戏自带的手柄震动，避免反馈叠加。不必关闭 ABS 或 TC。
3. 在未进入驾驶且实时输出关闭时，按住相应的实体扳机，再点击轻震、重震或对比测试。松开即停。
4. 点击 **开启实时输出**，进入赛道。紧急停振可点 **立即停振**、在窗口中按 Esc，或在注册成功后使用全局快捷键（默认 Ctrl+Shift+F8）。

### 震动是什么意思？

- **刹车（默认 LT）**：轻震增强提示制动滑移或失稳风险增加；重震时留意抱死或甩尾，考虑逐步松刹。
- **油门（默认 RT）**：轻震增强提示后轮接近驱动极限；重震时留意空转或侧滑，考虑收油。
- 震动是风险提示，不是精确的剩余抓地力读数。急剧失稳时可能没有明显的轻震过程。油刹同时踩下时优先刹车。
- 刹车和油门强度分别可调。支持圆滑波、持续峰值、LT/RT 峰值浮窗、交换左右震动。交换时强度跟随功能，不改变游戏按键。GT3 可选仅循迹刹车轻震，或分别关闭油门和刹车轻震。

## 兼容性

- Windows x64 · .NET Framework 4.8
- Xbox / GameInput：需要支持扳机马达的设备；已内置微软 GameInput 运行库，系统未安装时会在首次使用时自动释放到 `%LOCALAPPDATA%\LMUTriggerEsports\runtime`，无需单独安装。
- 标准版 PS5 DualSense：仅限 USB 有线，使用自适应扳机分档。
- 飞智黑武士 5 Pro：USB 或 2.4 GHz，二选一，仅支持固定峰值。

实际手感因硬件、固件及连接方式而异，尚未逐一验证所有设备与车型组合。

## 支持作者

如果扳机的那一下提醒帮你救回了一个弯，欢迎请我喝杯咖啡，支持下一轮上赛道测试。**所有功能免费，赞赏完全自愿。**

| 微信赞赏 | 支付宝 |
|:---:|:---:|
| <img src="support/wechat.png" width="210" alt="微信赞赏码"> | <img src="support/alipay.png" width="210" alt="支付宝收款码"> |

也欢迎给项目点一颗 ⭐，或告诉我哪台车、哪个弯的反馈还可以更好。

## 问题反馈

欢迎通过 [Issues](https://github.com/chokoreto365/LMU-Trigger-Esports/issues) 反馈问题。请附上软件版本、手柄型号、连接方式、车辆组别和复现步骤，不要附个人敏感信息。

此工具为非官方作品。仓库只发布程序和使用说明，不提供项目源码。
