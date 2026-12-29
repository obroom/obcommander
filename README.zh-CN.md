<p align="center">
  <img src="assets/logo.svg" width="96" alt="ObCommander logo">
</p>

<h1 align="center">ObCommander</h1>

<p align="center">
  Windows 和 macOS 上快速的双栏文件管理器，Total Commander 那一路。
</p>

<p align="center">
  <a href="README.md">English</a> · <b>简体中文</b> ·
  <a href="https://obcommander.com">官网</a> ·
  <a href="https://github.com/obroom/obcommander/releases">下载</a>
</p>

---

## 亮点

- **文件操作能撤销 / 重做**（Ctrl+Z / Ctrl+Y，Mac 上 ⌘Z / ⇧⌘Z）—— 复制、移动、删除、重命名都能撤，多级。
  撤销删除是从回收站 / 废纸篓原路还原；Windows 上撤销记录跟资源管理器共用。
- **文件夹大小** —— 一次算完列表里所有文件夹（Alt+Shift+Enter，Mac 上 ⌥⇧↩），再按大小排序。按空格只算光标所在的那个。
  专业版会记住算过的结果，重启后还在。
- **即时预览**（Ctrl+Q / F3，Mac 上 ⌘Y / F3）*（专业版）*—— 图片、文本代码、Markdown、PDF、Office 文档、SQLite 数据库等，
  F3 窗口里还是一个完整的文本编辑器。
- **比较目录**（Shift+F2）*（专业版）*—— 两个文件夹连同子文件夹并排对齐：相同、不同、只有一边有，一眼看完。
- **查找重复文件** —— 按内容比对，清理完也能撤销。
- **压缩包当文件夹逛** *（专业版）*—— zip、7z、rar、tar、iso 等像普通文件夹一样浏览。
- **远程 SFTP 标签** —— 服务器上的文件像本地文件夹一样操作 *（专业版）*。
- **快速搜索** —— Windows 上用 Everything，Mac 上用 Spotlight。还有标签页、目录树、批量重命名、校验和、自定义命令 *（专业版）*。
- **配置就是一个文本文件** `config.toml`。Windows 上在便携的 exe 旁边，保存即生效；
  Mac 上在 `~/Library/Application Support/ObCommander`，在 ObCommander 里保存或重新打开后生效。
  装上 [AI skill](#ai-skill) 后，可以直接用聊天改配置。

## 下载

在[官网](https://obcommander.com)或 **[Releases](https://github.com/obroom/obcommander/releases)** 下载最新版：
标签以 `win-` 开头的是 Windows 版，`mac-` 开头的是 macOS 版。

**Windows** —— Windows 10 / 11，x64

- 便携版：不用安装，不写注册表。
- Markdown、HTML、PDF 预览用的是微软 Edge WebView2，Windows 11 自带。

**macOS** —— macOS 13 及以上，Apple 芯片和 Intel 都支持

- 打开 dmg，把 ObCommander 拖进「应用程序」。由 Obroom 签名，并经过苹果公证。

| 平台 | 状态 |
|---|---|
| Windows | 已发布 |
| macOS | 已发布 |
| Linux | 计划中 |

## 价格

- **个人和家庭使用免费**（非商业使用），不用注册账号。
- **商业使用**可免费试用 30 天，之后需要按使用人数购买授权 —— 凡是为公司、组织或为工作而用，包括自由职业，都算商业使用。
- **专业版功能**需要购买授权，个人使用也一样：F3 查看和 Ctrl+Q 快速查看、压缩包当文件夹逛、记住文件夹大小、比较目录、自定义命令、远程 SFTP、内嵌终端、解锁器（仅 Windows）、插件，以及两栏以上的多面板布局。在程序里就能免费试用 30 天，不用绑卡、不用注册。
- 一份授权可以在 **2 台电脑**上用，Windows 和 Mac 随意搭配，含以后的更新。购买授权可获得**邮件支持**。
- 激活或开始试用时连一次授权服务器，之后授权在本机离线验证。（启动时的检查更新是另一回事：不发送个人信息，可以关掉。）

各项的准确定义以 [LICENSE](LICENSE) 为准。价格见 [obcommander.com](https://obcommander.com)。

## AI skill

`skills/obcmd-config` 教 AI 怎么改 ObCommander 的 `config.toml` —— 配色、主题、字体、列、快捷键、工具栏、菜单等。
它用的是开放的 [Agent Skills](https://agentskills.io) 格式，支持这个格式的 AI 工具都能直接用同一个文件夹。

**Claude Code**

```
/plugin marketplace add obroom/obcommander
/plugin install obcmd@obcommander
```

**其他 AI 工具** —— 把 `skills/obcmd-config` 文件夹复制到对应的 skills 目录：

| 工具 | skills 目录 |
|---|---|
| OpenAI Codex | `~/.codex/skills/` |
| Gemini CLI | `~/.gemini/skills/`（或 `~/.agents/skills/`） |
| Claude Code（手动安装） | `~/.claude/skills/` |
| 其他支持 Agent Skills 的工具 | 见各自的文档 |

```powershell
git clone --depth 1 https://github.com/obroom/obcommander "$env:TEMP\obcommander"
Copy-Item -Recurse "$env:TEMP\obcommander\skills\obcmd-config" "$HOME\.codex\skills\"
```

MCP 服务在计划中，以后用同样的方式安装。

## 翻译

内置 English 和简体中文，其余 24 门在程序里「选项 > 语言 > 管理语言…」下载。
完整列表、断网时怎么装、怎么自己加一门，见 [`lang/`](lang)。欢迎提 PR 贡献新语言或修正翻译。

## 反馈

问题反馈和功能建议：[Issues](https://github.com/obroom/obcommander/issues)。
授权相关：[support@obcommander.com](mailto:support@obcommander.com)。

这个仓库只放发布版本、文档和 AI 工具集成，不公开源代码。

## 许可

ObCommander 是专有软件，个人和家庭使用免费。详见 [LICENSE](LICENSE)。
