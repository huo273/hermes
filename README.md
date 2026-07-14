<p align="center">
  <img src="assets/banner.png" alt="Hermes Agent" width="100%">
</p>

# Hermes Agent Desktop · DeepSeek

一个基于 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) 的 Windows 本地部署与 Electron GUI 构建项目，默认接入 DeepSeek Chat。

> [!IMPORTANT]
> 本仓库是学习、配置与本地部署版本，并非 Nous Research 官方仓库。Hermes Agent 原始项目及相关版权归其原作者所有；本仓库继续遵循项目根目录中的 [MIT License](LICENSE)。

## 实际运行效果

<p align="center">
  <img src="docs/screenshots/hermes-desktop-deepseek.png"
       alt="Hermes Agent Windows Electron GUI（DeepSeek Chat）"
       width="100%">
</p>

图中为本项目在 Windows 上编译并启动后的真实 Electron 桌面界面，右下角模型已切换为 **DeepSeek Chat**。

### Windows Portable 单文件版

<p align="center">
  <img src="docs/screenshots/hermes-portable-windows.png"
       alt="Hermes Agent Windows Portable EXE 实际运行效果"
       width="100%">
</p>

上图由 `apps/desktop/release/Hermes-0.17.0-win-x64.exe` 实际启动后截取。该 Portable 文件可以单独运行，无需保留 `win-unpacked` 目录；界面右下角显示当前使用的 **DeepSeek Chat** 模型。

## 项目特性

- Electron 桌面 GUI：支持会话、能力管理、消息渠道和产物浏览。
- DeepSeek 接入：通过 OpenAI 兼容接口使用 `deepseek-chat`。
- 本地隔离运行：Python 环境位于 `.venv/`，用户配置与运行数据位于 `workspace/`。
- 完整 Agent 能力：工具调用、记忆、定时任务、Gateway、多会话与原生终端。
- Windows 原生构建：可生成 `win-unpacked` 解压目录版、Portable 单文件 EXE，也可进一步构建 NSIS/MSI 安装包。

## 技术栈与版本

| 组件 | 版本或要求 |
| --- | --- |
| Hermes Agent | 0.18.2 |
| Desktop Shell | 0.17.0 |
| Python | `>=3.11,<3.14`，推荐 3.12 |
| Node.js | `^20.19.0 || >=22.12.0` |
| Electron | 40.10.2 |
| 前端 | React、TypeScript、Vite |

## 目录说明

```text
apps/desktop/       Electron 桌面端源码与构建脚本
agent/              Agent 核心运行逻辑
gateway/            Gateway 与消息通信
hermes_cli/         命令行入口
workspace/          本地配置及运行数据
docs/screenshots/   README 实际效果截图
```

`.venv/`、`node_modules/`、`workspace/.env`、运行数据库以及 Electron 构建产物均已通过 `.gitignore` 排除。

## 快速开始（Windows PowerShell）

### 1. 克隆项目

```powershell
git clone https://github.com/huo273/hermes.git
Set-Location .\hermes
```

### 2. 安装 Python 与 Node.js 依赖

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -e ".[all,dev]"

# 必须在仓库根目录安装完整 npm workspace
npm.cmd ci
```

仓库根目录的 `.npmrc` 已配置国内镜像 `https://registry.npmmirror.com/`，克隆后执行 `npm.cmd ci` 会自动使用该镜像。可通过以下命令验证：

```powershell
npm.cmd config get registry --location=project
```

使用 `npm.cmd` 可以避免部分 Windows 机器的 PowerShell 执行策略拦截 `npm.ps1`。

### 3. 配置 DeepSeek

复制仅包含变量名的安全模板：

```powershell
Copy-Item .\workspace\.env.example .\workspace\.env
notepad .\workspace\.env
```

在 `workspace/.env` 中填写自己的密钥，不要将真实密钥写入 README 或其他源码文件：

```dotenv
DEEPSEEK_API_KEY=your_deepseek_api_key_here
```

确认 `workspace/config.yaml` 中的模型配置如下：

```yaml
model:
  provider: deepseek
  default: deepseek-chat
  base_url: https://api.deepseek.com/v1
```

> [!WARNING]
> `workspace/.env` 包含真实凭据，绝对不要使用 `git add -f` 强制提交。如果密钥曾出现在公开仓库、聊天记录、日志或截图中，请立即在 DeepSeek 控制台撤销并重新生成。

### 4. 环境自检

```powershell
$env:HERMES_HOME=(Resolve-Path ".\workspace").Path
.\.venv\Scripts\hermes.exe doctor
```

## 启动 Electron GUI

### 开发模式

```powershell
# 以下命令在项目根目录执行
$env:HERMES_HOME=(Resolve-Path ".\workspace").Path
$env:HERMES_DESKTOP_HERMES_ROOT=(Resolve-Path ".").Path

Set-Location .\apps\desktop
npm.cmd run dev
```

### 启动解压目录版（win-unpacked）

```powershell
# 以下命令在项目根目录执行
$env:HERMES_HOME=(Resolve-Path ".\workspace").Path
$env:HERMES_DESKTOP_HERMES_ROOT=(Resolve-Path ".").Path

Start-Process ".\apps\desktop\release\win-unpacked\Hermes.exe"
```

不要只移动 `Hermes.exe`；它依赖 `win-unpacked` 同目录下的 DLL 与 `resources/`。

### 启动 Portable 单文件版

```powershell
# 以下命令在项目根目录执行
# 部分 IDE 会注入该变量，使 Electron 误以 Node.js 模式启动
Remove-Item Env:ELECTRON_RUN_AS_NODE -ErrorAction SilentlyContinue

$env:HERMES_HOME=(Resolve-Path ".\workspace").Path
$env:HERMES_DESKTOP_HERMES_ROOT=(Resolve-Path ".").Path

Start-Process ".\apps\desktop\release\Hermes-0.17.0-win-x64.exe"
```

文件名中的版本号来自 `apps/desktop/package.json`，升级版本后请使用实际生成的文件名。Portable EXE 启动时会解压到系统临时目录；配置和运行数据仍由 `HERMES_HOME` 指向 `workspace/`，API Key 不会被打包进 EXE。

## 编译 Electron GUI

打包脚本会写入真实 Git 提交信息，因此请从 GitHub 克隆项目，或先在本地完成至少一次 Git commit。

### 构建解压目录版

```powershell
# 以下命令在项目根目录执行

$env:CSC_IDENTITY_AUTO_DISCOVERY="false"
$env:WIN_CSC_LINK=""
$env:WIN_CSC_KEY_PASSWORD=""

Set-Location .\apps\desktop
npm.cmd run pack
```

免安装版输出位置：

```text
apps/desktop/release/win-unpacked/Hermes.exe
```

### 构建 Portable 单文件版

```powershell
# 以下命令在项目根目录执行
$env:CSC_IDENTITY_AUTO_DISCOVERY="false"
$env:WIN_CSC_LINK=""
$env:WIN_CSC_KEY_PASSWORD=""

Set-Location .\apps\desktop
npm.cmd run build
npm.cmd run builder -- --win portable --x64
```

当前版本的单文件输出位置：

```text
apps/desktop/release/Hermes-0.17.0-win-x64.exe
```

如需同时构建 Windows NSIS 与 MSI 安装包：

```powershell
Set-Location .\apps\desktop
npm.cmd run dist:win
```

`apps/desktop/release/` 已被 Git 忽略。请通过 GitHub Releases 发布编译产物，不要把整个构建目录提交到源码分支。未签名的本地构建可能触发 Windows SmartScreen 提示。

## 更新 GitHub 仓库

目标仓库：[huo273/hermes](https://github.com/huo273/hermes)

在项目根目录同步远端、检查凭据文件并提交改动：

```powershell
Set-Location "E:\shengchanshixi\day_6\RuyiHermesAgent_v0.1.0"

git pull --rebase origin main

# 确认真实密钥文件已被忽略；该命令应显示 .gitignore 中的匹配规则
git check-ignore -v workspace/.env

git add README.md .npmrc docs/screenshots/hermes-portable-windows.png
git status --short
git diff --cached --check

# 只检查高风险文件名，不回显任何文件内容
$sensitiveFiles = git diff --cached --name-only | Where-Object {
    $_ -match '(?i)(^|/)(\.env($|\.)|auth\.json$|.*\.(pem|ppk|key)$)' -and
    $_ -notmatch '(?i)\.env\.example$'
}
if ($sensitiveFiles) {
    $sensitiveFiles
    throw "暂存区中检测到可能包含凭据的文件，请移除后再提交"
}

git commit -m "docs: add portable desktop screenshot and setup"
git push origin main
```

如果 `git commit` 提示尚未配置作者身份，可仅为当前仓库设置：

```powershell
git config user.name "huo273"
git config user.email "你的 GitHub 邮箱"
```

通过 HTTPS 首次推送时，Git Credential Manager 通常会打开浏览器要求登录 GitHub。GitHub 不再接受账户密码作为 Git 推送凭据，请使用浏览器授权或 Personal Access Token。不要使用 `git push --force` 覆盖远端分支。

## 上游项目与许可证

- 上游源码：[NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- 上游文档：[Hermes Agent Documentation](https://hermes-agent.nousresearch.com/docs/)
- 本项目许可证：[MIT License](LICENSE)

感谢 Nous Research 与 Hermes Agent 社区的开源工作。
