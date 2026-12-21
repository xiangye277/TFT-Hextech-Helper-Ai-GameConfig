<div align="center">

<img src="https://raw.githubusercontent.com/xiangye277/TFT-Hextech-Helper-Ai/main/public/icon.png" alt="TFT Hextech Helper" width="96" height="96" />

# TFT Hextech Helper · GameConfig

**云顶之弈客户端配置参考预设 · 主仓库 `public/GameConfig` 子模块**

![%E6%96%87%E4%BB%B6-3-f5c518](https://img.shields.io/badge/%E6%96%87%E4%BB%B6-3-f5c518?style=for-the-badge&logo=json&logoColor=white) ![%E4%BD%93%E7%A7%AF-66_KB-8957e5](https://img.shields.io/badge/%E4%BD%93%E7%A7%AF-66_KB-8957e5?style=for-the-badge) ![%E6%A0%BC%E5%BC%8F-cfg_%C2%B7_ini_%C2%B7_json-3178C6](https://img.shields.io/badge/%E6%A0%BC%E5%BC%8F-cfg_%C2%B7_ini_%C2%B7_json-3178C6?style=for-the-badge) ![%E7%9B%AE%E5%BD%95-TFTConfig%2F-2f81f7](https://img.shields.io/badge/%E7%9B%AE%E5%BD%95-TFTConfig%2F-2f81f7?style=for-the-badge)

[![%E4%B8%BB%E4%BB%93%E5%BA%93-TFT--Hextech--Helper--Ai-3fb950](https://img.shields.io/badge/%E4%B8%BB%E4%BB%93%E5%BA%93-TFT--Hextech--Helper--Ai-3fb950?style=for-the-badge&logo=github&logoColor=white)](https://github.com/xiangye277/TFT-Hextech-Helper-Ai) [![%E5%9F%BA%E7%BA%BF-377d6ae-6e7781](https://img.shields.io/badge/%E5%9F%BA%E7%BA%BF-377d6ae-6e7781?style=for-the-badge&logo=git&logoColor=white)](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/commit/377d6ae490438a280468a1fcb5b1f9642e4677ad) ![%E8%AE%B8%E5%8F%AF-%E6%9C%AA%E5%8D%95%E7%8B%AC%E5%A3%B0%E6%98%8E-9e9e9e](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF-%E6%9C%AA%E5%8D%95%E7%8B%AC%E5%A3%B0%E6%98%8E-9e9e9e?style=for-the-badge) ![%E5%AD%90%E6%A8%A1%E5%9D%97%E8%B7%AF%E5%BE%84-public%2FGameConfig-db61a2](https://img.shields.io/badge/%E5%AD%90%E6%A8%A1%E5%9D%97%E8%B7%AF%E5%BE%84-public%2FGameConfig-db61a2?style=for-the-badge&logo=git&logoColor=white)

<br>

[**🧭 概览**](#overview) · [**📄 文件清单**](#files) · [**🔍 内容说明**](#content) · [**🧷 与运行时的关系**](#runtime) · [**⚖️ 许可**](#license) · [**🔗 关联仓库**](#related)

</div>

---

## <a id="overview"></a>🧭 概览

| | |
|:--|:--|
| 📦 **内容** | 云顶之弈客户端配置参考预设，共 **3** 个配置文件：`TFTConfig/{game.cfg, input.ini, PersistedSettings.json}` |
| 🗜️ **体积** | 约 **66 KB**（67,282 字节） |
| 🗂️ **格式** | Unreal 引擎风格客户端配置：`.cfg`（图形/镜头参数）· `.ini`（按键绑定）· `.json`（持久化设置快照） |
| 🔗 **在主仓库中** | git submodule，挂载路径 `public/GameConfig` |

> [!NOTE]
> 本仓库是 [xiangye277/TFT-Hextech-Helper-Ai](https://github.com/xiangye277/TFT-Hextech-Helper-Ai) 的 `public/GameConfig` 目录独立版本化仓库，在主仓库中以 git submodule 固定到具体提交。
> `TFTConfig/` 是随应用分发的参考预设，不是个人配置的备份目录。

---

## <a id="files"></a>📄 文件清单

| 文件 | 大小 | 行数 | 说明 |
|:--|--:|--:|:--|
| [`TFTConfig/game.cfg`](TFTConfig/game.cfg) | 5,628 B | 278 | 游戏客户端配置：`[General]` 等节，含镜头偏移、边缘平移、镜头缩放、特效与画面开关等参数 |
| [`TFTConfig/input.ini`](TFTConfig/input.ini) | 5,387 B | 201 | 按键绑定：`[GameEvents]` 节，`evt…=[组合键]` 形式（未绑定项为 `[<Unbound>]`），如 `evtTFTRerollShop`、`evtTFTPurchaseXP` 等 |
| [`TFTConfig/PersistedSettings.json`](TFTConfig/PersistedSettings.json) | 56,267 B | 1,476 | 持久化设置快照：`files` → `sections` 结构，声明哪些设置项被持久化（自动生成，不建议手改） |

---

## <a id="content"></a>🔍 内容说明

- **`game.cfg`**：`[General]` 段记录 `CameraOffsetScale`、`OffsetEdgepanSpeed`、`DynamicCameraSpeed`、`CameraZoomOnMouseScroll`、`EnableChampionSpellPreview`、`EnableScreenShake` 等客户端画面/镜头选项。
- **`input.ini`**：`[GameEvents]` 段列出客户端事件对应的按键，例如 `evtReciprocityMyBadTrigger`、`evtChampionSpecificInteractionButton3Click`、`evtTFTRerollShop`、`evtTFTPurchaseXP`，大量条目为 `[<Unbound>]`（未绑定）。
- **`PersistedSettings.json`**：自动生成的持久化设置清单，首行说明其由服务端/客户端持久化机制生成，修改 `SettingsToPersist.json` 才是预期入口。

---

## <a id="runtime"></a>🧷 与运行时的关系

- 主程序运行时的客户端配置**备份/恢复**由 `src-backend/utils/GameConfigHelper.ts` 负责，目标是本机 `%LOCALAPPDATA%\TFT\Saved` 下的 `Config\WindowsClient`（`GameUserSettings.ini`、`Engine.ini` 等）与 `SaveGames`，不是本目录。
- 主程序通过 `TftWindowLocator` 在运行时把游戏客户区调整为 `1280×720`；对局结束后由 `EndState` 恢复窗口大小，不依赖本目录的配置文件。
- 本目录在打包时会被 `electron-builder.yml` 作为 `public/GameConfig` 复制到应用资源目录（`resources/GameConfig`），保持与主仓库一致的路径布局。

### 🛡️ M1.1 · 区分预设与个人备份

| 位置 | 用途 | 是否随本仓提交 |
|:--|:--|:--:|
| `TFTConfig/` | 版本化的参考预设 | 是 |
| `TFTUserConfig/` | 开发环境下的本机备份 | 否 |
| 应用用户目录的 `TFTConfigBackup/` | 备份位置不可写时的后备目录 | 否 |

在主仓根目录运行 `node scripts/verify-project.mjs source`，核对子模块提交并检查 `TFTConfig/game.cfg` 非空。该检查不会启动客户端，不覆盖用户设置，也不等于备份恢复测试。

> [!CAUTION]
> 本库忽略 `TFTUserConfig/`、`UserConfig/` 和 `TempConfig/`。请勿强制提交本机存档。Git 忽略规则不等于安装包排除规则，打包前请使用干净检出。参见[备份路径实现](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/blob/736c109eba67131211e80c560b21789ce624a7b7/src-backend/utils/GameConfigHelper.ts)与[源文件检查](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/blob/736c109eba67131211e80c560b21789ce624a7b7/scripts/verify-project.mjs)。

---

## <a id="license"></a>⚖️ 许可与权利

> [!CAUTION]
> 本仓库**未单独声明许可证**（GitHub 上 license 字段为空）。
> 内容为游戏客户端配置参考文件，原始权利归原权利人所有；**不因主仓库 `TFT-Hextech-Helper-Ai` 的 MIT 许可而改变**。对外再分发或商业使用前请自行核实授权与游戏条款。

---

## <a id="related"></a>🔗 关联仓库

| 仓库 | 角色 |
|:--|:--|
| 🧩 [TFT-Hextech-Helper-Ai](https://github.com/xiangye277/TFT-Hextech-Helper-Ai) | 主项目（Electron 应用，MIT） |
| 🗃️ [TFT-Hextech-Helper-Ai-TFTInfo](https://github.com/xiangye277/TFT-Hextech-Helper-Ai-TFTInfo) | `public/TFTInfo` 原始数据子模块 |
| 🎨 [TFT-Hextech-Helper-Ai-Resources](https://github.com/xiangye277/TFT-Hextech-Helper-Ai-Resources) | `public/resources` 模板、tessdata、阵容素材子模块 |
| ⚙️ **TFT-Hextech-Helper-Ai-GameConfig** | 本仓库：`public/GameConfig` 客户端配置参考预设子模块 |
| 🧪 [主仓开发与验收](https://github.com/xiangye277/TFT-Hextech-Helper-Ai/blob/main/docs/DEVELOPMENT.md) | 子模块检出、构建与离线回归 |

---

<div align="center">

**[⬆ 回到顶部](#tft-hextech-helper--gameconfig)**

<sub>客户端配置参考预设 · 仅为独立版本管理与子模块引用</sub>

</div>
