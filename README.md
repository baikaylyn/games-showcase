<h1 align="center">游戏台</h1>

<p align="center">macOS 上运行 Windows 游戏的构建方法与实操记录。</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/platform-macOS-lightgrey">
  <img alt="license" src="https://img.shields.io/badge/license-Proprietary-red">
</p>

> 本仓库仅用于展示与问题反馈，**不包含构建脚本、游戏本体与存档**。

---

## 是什么

游戏台记录在本机 macOS 上用 Wine 与 MacNativeGames 运行 Windows 游戏的完整流程：从工具链准备、各游戏的重建步骤，到常见故障的排查方法。每一步都来自实操，不是泛泛的教程。

## 覆盖的游戏

| 游戏 | 方案 |
|---|---|
| 塞尔达传说：旷野之息 | MacNativeGames 原生重建 |
| MilkGame | Wine 重建 |
| 霍格沃茨之遗 | Wine 重建 + MOD 制作留档 |
| 鬼泣 4 | Wine 重建 |
| 港诡实录 | Wine 重建 |
| 虐杀原形 | Wine 重建 |

## 能解决什么

- 从零搭好工具链，按游戏逐步重建可运行版本
- 白窗口、崩溃、图标缺失等常见问题的定位思路
- MOD 制作过程的成功与失败记录，少走重复弯路
- 打包与迁移时的路径注意事项

## 边界

- 不提供游戏本体、存档、MOD 文件或任何破解资源，只记录本机环境的重建方法
- 不同 macOS 版本、芯片与游戏版本下，步骤可能需要微调
- 当前展示仓暂无截图；后续补充实机图时只放游戏窗口本身，不含桌面与其他应用

## 版本记录

见 [CHANGELOG.md](CHANGELOG.md)。

## 许可与反馈

见 [LICENSE](LICENSE)。这是专有内容，不是开源项目；问题与建议请通过 Issues 反馈。
