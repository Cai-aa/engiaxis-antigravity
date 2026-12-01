> [!IMPORTANT]
> **仓库已统一迁移 / Repository Consolidated**
>
> EngiAxis Connector 现已整合 **ChatGPT Desktop、DeepSeek Harness、Antigravity 2.0、WorkBuddy Desktop** 四端至单一官方仓库：**https://github.com/Cai-aa/EngiAxis-Connector**。
> 新用户请直接使用 https://github.com/Cai-aa/EngiAxis-Connector（本仓库将继续保留 1.1.8 成品以兼容旧链接）。

<div align="center">
  <img src="assets/logo.png" width="76" height="76" alt="EngiAxis Connector — All-in-One Suite (CAD + CAE + EDA) Logo" />
  <h1>EngiAxis 工程连接器 · 全能版（CAD + CAE + EDA）</h1>
  <p><strong>Antigravity 2.0 原生工程软件连接插件（EA-CONN-SUITE）</strong></p>
  <p>v1.1.8 | Antigravity 2.0+ | Node.js &gt;= 20.17 / 内置 agy-node | Windows / macOS / Linux / WSL2</p>
  <p>
    <a href="#主要功能">主要功能</a> |
    <a href="#支持工程软件">支持工程软件</a> |
    <a href="#安装与卸载">安装与卸载</a> |
    <a href="#插件结构与路径说明">插件结构与路径说明</a>
  </p>
</div>

> 基于 Antigravity 2.0 官方插件清单（`plugin.json`）、原生 MCP 配置（`mcp_config.json`）与官方伴生 Web UI（`sidecars/connector/sidecar.json`）构建。**不修改客户端安装文件，不注入 Electron 页面，不依赖调试端口。**

---

## 主要功能

- **右侧辅助面板可视化工作区（Official Sidecar Web UI）**：直接在 Antigravity 右侧面板中查看本机已安装的 CAD / CAE / EDA 软件、桥接端口在线状态与工具数，一键配置、启停、探测与卸载。
- **真实工程案例空间（Case Space）**：内置可复现真实工程案例库（画廊 / 分栏双视图），激活商业授权后支持一键复制提示词或直接发送到当前 Antigravity 对话执行。
- **一键商业授权与 10+ 宿主同步**：支持在线卡密（`EA-...`）与离线 Ed25519 授权码（`EA1.xxx`），并可将已配置的工程软件 MCP 一键同步至 Antigravity 2.0 / IDE、ChatGPT Desktop、Cursor、VS Code、Claude Desktop、Claude Code、WorkBuddy、DeepSeek Harness、Windsurf、Trae 等客户端。
- **独立运行环境隔离**：每个工程软件自动创建独立 Python 虚拟环境或 Node 运行时（位于 `~/.engiaxis-connector/runtimes/`），不污染系统环境。

---

## 支持工程软件

当前版本包含 **25** 款软件条目（**16** 款已支持一键接入，9 款规划中）：

| 工程软件 | 类别 | 支持状态 | 连接方式 |
| :--- | :---: | :---: | :--- |
| **SolidWorks** (SolidWorks) | CAD | 已支持（一键配置） | 直接启动 / Stdio |
| **CATIA V5** (CATIA V5) | CAD | 已支持（一键配置） | 直接启动 / Stdio |
| **UG / Siemens NX** (UG / Siemens NX) | CAD | 已支持（一键配置） | 本地桥接 :48161 |
| **Creo Parametric** (Creo Parametric) | CAD | 已支持（一键配置） | 本地桥接 :9056 |
| **Inventor** (Inventor) | CAD | 规划中（即将支持） | 直接启动 / Stdio |
| **AutoCAD** (AutoCAD) | CAD | 规划中（即将支持） | 直接启动 / Stdio |
| **Autodesk Fusion** (Autodesk Fusion) | CAD | 规划中（即将支持） | 直接启动 / Stdio |
| **EPLAN** (EPLAN) | CAD | 已支持（一键配置） | 直接启动 / Stdio |
| **Abaqus** (Abaqus) | CAE | 已支持（一键配置） | 本地桥接 :48152 |
| **Ansys Workbench** (Ansys Workbench) | CAE | 已支持（一键配置） | 本地桥接 :9885 |
| **Ansys Fluent** (Ansys Fluent) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **Ansys Electronics Desktop** (Ansys Electronics Desktop (AEDT)) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **COMSOL Multiphysics** (COMSOL Multiphysics) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **CST Studio Suite** (CST Studio Suite) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **BETA CAE ANSA** (BETA CAE ANSA) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **HyperWorks** (HyperWorks) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **STAR-CCM+** (STAR-CCM+) | CAE | 规划中（即将支持） | 直接启动 / Stdio |
| **FloTHERM** (FloTHERM) | CAE | 规划中（即将支持） | 直接启动 / Stdio |
| **Adams** (Adams) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **FLAC3D** (FLAC3D) | CAE | 规划中（即将支持） | 直接启动 / Stdio |
| **CalculiX** (CalculiX (开源有限元)) | CAE | 已支持（一键配置） | 直接启动 / Stdio |
| **EasyEDA Pro (JLC EDA)** (嘉立创EDA 专业版 (EasyEDA Pro)) | EDA | 规划中（即将支持） | 直接启动 / Stdio |
| **KiCad** (KiCad) | EDA | 规划中（即将支持） | 直接启动 / Stdio |
| **Altium Designer** (Altium Designer) | EDA | 规划中（即将支持） | 直接启动 / Stdio |
| **Keysight ADS** (Keysight ADS (先进设计系统)) | EDA | 已支持（一键配置） | 本地桥接 :48326 |

---

## 安装与卸载

> 环境要求：先安装并启动过一次 Antigravity 2.0。安装器优先使用本机 Node.js `>= 20.17`，未安装时自动调用 Antigravity 自带的 `agy-node`，无需 `npm install` 或管理员权限。

### 方式一：发给 Agent 自动安装（推荐）

把下面这段话直接发给 Antigravity 或其他可执行本地命令的 Agent：

> 请帮我安装 EngiAxis Connector（Antigravity 版）：https://github.com/Cai-aa/engiaxis-antigravity 。先阅读 README.md 和 docs/INSTALL_AGENT.md，使用项目提供的统一安装器（install.ps1 / install.sh），优先使用已有 Node.js 或 Antigravity 自带运行环境。保留其他插件、账号设置和聊天记录，不要强制退出当前客户端。安装后核对 .agy-install.json 版本并告诉我结果；需要重启时最后提醒我。

若已下载本地压缩包并解压，将上述链接替换为本地文件夹路径即可。详细步骤见 [Agent 安装指南](docs/INSTALL_AGENT.md)。

### 方式二：命令行一键安装

从 [Releases](https://github.com/Cai-aa/engiaxis-antigravity/releases) 下载对应版本的最新 ZIP 解压（全能版也可直接克隆本仓库），在插件目录中运行：

| 版本 | Release 安装包 |
| :--- | :--- |
| **全能版 Suite (CAD + CAE + EDA)** | `engiaxis-connector-suite-v1.1.8-antigravity.zip`（本仓库默认） |
| **CAD 专版** | `engiaxis-connector-cad-v1.1.8-antigravity.zip` |
| **CAE 专版** | `engiaxis-connector-cae-v1.1.8-antigravity.zip` |
| **EDA 专版** | `engiaxis-connector-eda-v1.1.8-antigravity.zip` |

```powershell
# Windows (PowerShell)
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1

# 如需同时激活商业授权：
powershell -NoProfile -ExecutionPolicy Bypass -File .\install.ps1 -LicenseKey EA-XXXX-XXXX-XXXX
```

```sh
# macOS / Linux / WSL2
sh ./install.sh

# 如需同时激活商业授权：
sh ./install.sh --license EA-XXXX-XXXX-XXXX
```

覆盖安装会自动校验全部文件 SHA-256 并保留已有授权与配置，不会强制关闭客户端。完成当前任务后重新打开 Antigravity，即可在右侧辅助面板打开 **EngiAxis** 工作区，或在对话中直接调用 `connector_*` 工具。

### 更新与卸载

- **覆盖更新**：从 [Releases](https://github.com/Cai-aa/engiaxis-antigravity/releases) 下载新版 ZIP 解压（或 `git pull` 后）重新运行 `install.ps1` / `install.sh` 即可原子替换升级（失败自动回滚）。
- **一键卸载**：
  - Windows：`powershell -NoProfile -ExecutionPolicy Bypass -File .\uninstall.ps1`
  - macOS / Linux / WSL2：`sh ./uninstall.sh`
  - 也可直接从已安装目录运行：`node ~/.gemini/config/plugins/engiaxis-connector-suite/scripts/uninstall.mjs`
  - 末尾加 `--keep-settings` 可保留插件数据目录；卸载不会删除原生聊天记录、其他插件或 `~/.engiaxis-connector/` 商业授权与已配置运行环境。

---

## 插件结构与路径说明

| 路径 | 说明 |
| :--- | :--- |
| `plugin.json` | Antigravity 2.0 原生插件清单（含 `displayName`、`logo`、`suggestedPrompts`） |
| `mcp_config.json` | Antigravity 原生 MCP 服务配置（安装时自动写入绝对路径） |
| `sidecars/connector/` | 官方 Sidecar Web UI 伴生服务（挂载到 Antigravity 右侧辅助面板） |
| `skills/` & `rules/AGENTS.md` | 工程软件连接与排障技能及工作流规则 |
| `~/.gemini/config/plugins/engiaxis-connector-suite/` | 插件安装目录与 `.agy-install.json` SHA-256 安装凭证 |
| `~/.gemini/config/config.json` | Antigravity 插件启用状态（仅更新本插件条目） |
| `~/.gemini/config/mcp_config.json` | 一键配置后的工程软件 MCP 同步写入位置（同时兼容 IDE 版 `~/.gemini/antigravity/mcp_config.json`） |
| `~/.engiaxis-connector/` | 商业授权、软件源码缓存与独立隔离运行环境 |

---

## 免责声明 / Trademark Notice

EngiAxis Connector 为独立第三方工程软件连接工具，与上述 CAD / CAE / EDA 软件厂商无隶属、赞助或官方授权关系；相关软件名称仅用于说明兼容性，其商标归各自权利人所有。
