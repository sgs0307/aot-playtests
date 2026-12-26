# AoT Playtests · Windows 64 位试玩版

本试玩版基于 **Guedin** 制作的 [Guedin's Attack on Titan Fan Game](https://www.indiedb.com/games/guedinaot) 修改。感谢 Guedin [公开 Unreal Engine 4.17 工程](https://forums.unrealengine.com/t/attack-on-titan-fan-game/2108/150)。

这是非官方的社区修改版。原工程、角色素材及第三方组件的权利归相应权利人所有。

## 选一个版本

每个版本都能独立运行。初次体验推荐 **07**，也可以用 05 和 06 对比巨人的外观和表情。

| 版本 | 主要变化 | 推荐入口 |
| --- | --- | --- |
| [07 · 战斗与救援](https://github.com/sgs0307/aot-playtests/releases/tag/playtest-07) | 加入切眼换侧、跟腱截停、换钩诱拍和 90 秒救援撤离。 | 救援撤离 |
| [06 · 眼神与表情](https://github.com/sgs0307/aot-playtests/releases/tag/playtest-06) | 加入视线跟随、独立眨眼和受击表情，调整皮肤、眼睛和发束的表现。 | 城区试飞 |
| [05 · 巨人面貌](https://github.com/sgs0307/aot-playtests/releases/tag/playtest-05) | 区分冲撞种、跃击种和震地种的脸型、发型与轮廓。 | 城区试飞 |

## 下载与启动

1. 打开本仓库的 [Releases](https://github.com/sgs0307/aot-playtests/releases)，选择一个版本。在 **Assets** 下载名为 `AoT-Playtest-XX-Win64.zip` 的文件。GitHub 自动生成的 Source code 压缩包只含仓库文档。
2. 将 ZIP 完整解压到单独的目录，保留 `Game` 文件夹与启动程序的相对位置。无需安装 Unreal Editor。
3. 双击 `01-城区试飞.exe` 直接进入城区，或用 `02-教学训练.exe` 熟悉机动。07 版还可运行 `07-救援撤离.exe`。

每个发布包都附有 `试玩说明.txt` 和 `CREDITS.txt`。下载后可用 PowerShell 检查 SHA-256，并与同名的 `.sha256` 文件核对。以 07 为例。

```powershell
Get-FileHash .\AoT-Playtest-07-Win64.zip -Algorithm SHA256
```

## 操作

| 按键 | 作用 |
| --- | --- |
| W / A / S / D | 移动和空中变向 |
| 鼠标左键 / 右键 | 按住发射对应侧抓钩，松开释放 |
| 空格 | 跳跃，挂钩后按住收绳 |
| 左 Shift | 闪避 |
| F | 空中按住蓄力，松开斩击 |
| Q | 固定或取消目标 |
| E | 在可用窗口反击或脱逃 |

## 测试范围

这些是面向 Windows 64 位、Direct3D 11 的单机测试版本。联机没有经过完整验证。部分背景音乐缺失，07 版救援队员使用简化模型。反馈问题时请说明版本、启动入口和复现步骤。

## Credits

These unofficial Windows playtests are community modifications of [Guedin's Attack on Titan Fan Game](https://www.indiedb.com/games/guedinaot) by Guedin. The changes were made independently. No official endorsement is implied.
