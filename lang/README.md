# ObCommander languages

[中文说明](#中文)

## Built in

English and 简体中文 are built in. By default ObCommander follows the display language of Windows or macOS.

## The `lang` folder

Downloaded languages and your own translations go into a folder named `lang`:

- **Windows**: next to `obcmd.exe`
- **macOS**: `~/Library/Application Support/ObCommander/lang`

(In Finder, choose **Go > Go to Folder…** and paste the path. Create the folder if it isn't there.)

## Download in the app

The other 24 languages are downloaded from inside the app: open **Options > Language > Manage Languages…**.
There you can download, switch to and delete languages.
A downloaded language is saved as `<tag>.toml` in the `lang` folder and then shows up directly in the **Options > Language** menu.

| | | | |
|---|---|---|---|
| Čeština | Dansk | Deutsch | Ελληνικά |
| Español | Suomi | Français | Magyar |
| Bahasa Indonesia | Italiano | 日本語 | 한국어 |
| Norsk (bokmål) | Nederlands | Polski | Português (Brasil) |
| Română | Русский | Svenska | ไทย |
| Türkçe | Українська | Tiếng Việt | 繁體中文 |

No internet connection from the app? The download error box shows the direct link
(`https://obcommander.com/lang/<version>/<tag>.toml`). Download that file in a browser, put it in the `lang` folder
and restart ObCommander.

## Fixing or adding a translation

The files in this folder are the current translations. Copy `en.toml`, rename it to a language tag (for example `ko.toml`) and
translate the text on the right-hand side of each `=`. Keep every `{placeholder}` and the shortcut text after `\t`.
Lines you haven't translated yet fall back to English. Put the file in the `lang` folder and restart ObCommander to try it.
A file with the same name as a language you already have replaces its text line by line.
Pull requests are welcome.

---

## 中文

**内置**：English 和简体中文，默认跟随 Windows 或 macOS 的显示语言。

**`lang` 文件夹**：下载的语言和自己做的翻译都放在这里。Windows 在 `obcmd.exe` 旁边；
macOS 在 `~/Library/Application Support/ObCommander/lang`（访达里选「前往 > 前往文件夹…」，粘贴这个路径；没有就新建一个）。

**在程序里下载**：其余 24 门在「选项 > 语言 > 管理语言…」里下载、使用、删除。
下载的语言存成 `lang` 文件夹里的 `<语言代码>.toml`，之后直接出现在「选项 > 语言」菜单里。

**程序连不上网时**：下载失败的提示框里有直接下载链接（`https://obcommander.com/lang/<版本>/<语言代码>.toml`），
用浏览器下载，放进 `lang` 文件夹，重启 ObCommander 就能用。

**修改或新增翻译**：这个文件夹里是当前的翻译。复制 `en.toml`，改名成语言代码（如 `ko.toml`），翻译每个 `=` 右边的文字。
`{占位符}` 和 `\t` 后面的快捷键要原样保留，没翻到的行会显示英文。放进 `lang` 文件夹，重启 ObCommander 就能试；
和已有语言同名的文件会逐行覆盖它的文字。欢迎提 PR。
