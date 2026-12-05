# 第一次进来的那一层：列哪几种，每一句怎么写

规则在 [form.md 的「开始用和反馈」](../product/form.md#开始用和反馈)。这一页只管两件事：各设备上列哪几种存入的办法，和这一层上的每一句话。用词出自[界面用词](terms.md)。

## 各设备列哪几种

只列官网安装清单（`site` 仓库的 `install.json`，一份清单，官网安装页由它生成）里标为可用的。清单里一条的状态变了，这张表跟着改；这一层自己不判断一种办法能不能用。

| 办法 | 清单里的条目和状态 | 在哪些设备上列 |
|---|---|---|
| 在这个网页上存入 | `web`、`iphone-safari`：可用 | 所有设备 |
| 从安卓的分享菜单存入 | `android`：可用，带一条已知限制（从 Chrome 的网页里分享图片） | 安卓 |
| 用浏览器扩展存入 | `extension`：已发布，可下载；电脑上 Chromium 内核的浏览器 | 电脑上 Chromium 内核的浏览器，并且这台设备是管理档 |

不列，也不提：

| 清单里的条目 | 状态 |
|---|---|
| `shortcuts-iphone`（iPhone 快捷指令） | 列入计划 |
| `mac-menubar`（Mac 菜单栏应用） | 列入计划 |
| `iphone-home`（iPhone 加到主屏幕） | 尚未验证 |
| `iphone-app`（iPhone App） | 暂无公开下载 |
| `zen`（Zen、Firefox） | 暂无 |

### 按设备和档位，各看到什么

| 设备 | 管理档 | 读档 | 只存入档 |
|---|---|---|---|
| 安卓 | 网页、分享菜单 | 网页、分享菜单 | 不出现 |
| iPhone、iPad | 网页（只有一种，不让选） | 网页（只有一种，不让选） | 不出现 |
| 电脑，Chromium 内核的浏览器 | 网页、扩展 | 网页（只有一种，不让选） | 不出现 |
| 电脑，别的浏览器 | 网页（只有一种，不让选） | 网页（只有一种，不让选） | 不出现 |

- **档位只限制扩展这一种。** 存入只要「只存入」档（契约里 `POST /v1/items` 是 `x-tier: save`），读档和管理档都能存入。安卓的分享菜单是装成应用的这个网页，用的就是这个浏览器里的这台设备，所以读档的安卓和管理档的安卓看到的一样：两种。扩展不同：它装好后要用短码允许，允许短码在「助手设置 › 设备」里，只有管理档能做（契约里 `x-tier: manage`），读档的设备走不通，所以不列。
- **只存入档的设备没有「今天」**，只有存入的那一页，这一层不出现。
- 顺序：先是在这个网页上存入（哪台设备都立刻能用），再是这台设备特有的那一种。
- 设备按浏览器自己报的来认：安卓、iPhone 和 iPad、其余算电脑。

### 「从没存入过」怎么认

**由核心说了算，读的是状态里的 `ever_saved`**（`GET /v1/status`）：这个账户从来没有成功存入过一条，才是 `false`。

- 和哪个月建的号、这个月存了几条、列表里现在还剩几条都无关。存过以后又删光的，也算存过：首存已经完成。
- 不用月历的 `previous_month`：它只按建号的月份算，说的是「能不能翻到上个月」，不是「从前存入过没有」。也不用这个月的存入数和当前的列表。
- 例：A 在 11 月 30 日建号，12 月第一次打开，一条没存：**出**。B 在 11 月建号，当月存过，12 月一条没存：**不出**。C 存过一条又删了：**不出**。
- 核心没有给出 `ever_saved` 的（还没带这一项的旧核心），不算「从没存入过」，这一层不出现。

### 「关掉」记在哪

记在这个浏览器里，一个账户一份。同一个浏览器上换一个账户，那个账户另算；换回来，原来那个账户关掉的还是关掉的，选过的那一种还是那一种。

## 每一句话

标题用「开始用 / Getting started」，和账户入口旁边那个入口同名：关掉之后，用户认得出去哪里找。

| 位置 | 中文 | English |
|---|---|---|
| 开头（选之前；只有一种时在步骤上面） | KeepEssence 接住你一天里碰到的东西，用几行字告诉你每一条是什么，没用上的就放手。先存入第一条。 | KeepEssence takes what you come across during the day, tells you in a few lines what each thing is, and lets go of what you did not need. Start by saving one thing. |
| 选的那一行 | 选一种办法 | Pick one way |
| 办法一 | 在这个网页上存入 | Save on this page |
| 办法一的一句 | 把链接、文字或图片复制下来，在这里存入。 | Copy a link, some text or a picture, and save it here. |
| 办法二 | 从安卓的分享菜单存入 | Save from Android's Share menu |
| 办法二的一句 | 先把 KeepEssence 装成应用，之后在别的应用里分享给它。 | Install KeepEssence as an app first, then share to it from other apps. |
| 办法三 | 用浏览器扩展存入 | Save with the browser extension |
| 办法三的一句 | 给电脑上 Chromium 内核的浏览器。在 Google Chrome 上存入尚未验证。 | For Chromium-based browsers on a computer. Saving from Google Chrome has not been verified yet. |
| 换一种 | 换一种办法 | Pick another way |
| 最下面一行，后面是「开始用」的链接 | 别的办法和完整的说明随时可以打开： | Other ways and the full guide can be opened at any time: |

### 在这个网页上存入

| 位置 | 中文 | English |
|---|---|---|
| 第 1 步 | 复制一个链接、一段文字或一张图片。 | Copy a link, some text or a picture. |
| 第 2 步 | 点下面的「从剪贴板存入」。浏览器不让读剪贴板时，会打开一个框：把内容贴进去，再按「存入」。 | Press “Save from clipboard” below. If the browser will not hand over the clipboard, a box opens: paste into it, then press Save. |
| 两个按钮 | 「从剪贴板存入」和「输入或粘贴内容」，就是「今天」底部那两个控件的名字 | “Save from clipboard” and “Type or paste something”, the names of the two controls at the bottom of Today |
| 按钮下面一句 | 以后每天用的，就是「今天」底部的这两个按钮。 | From then on, these are the two buttons at the bottom of Today. |

按下任何一个，这一层让开，由页面自己的控件存入，结果照旧是顶部那一句（「已存入。」等）。

### 从安卓的分享菜单存入

| 位置 | 中文 | English |
|---|---|---|
| 第 1 步 | 用 Chrome 打开 keepessence.app，在浏览器菜单里选「安装应用」。 | Open keepessence.app in Chrome and choose Install app from the browser menu. |
| 第 2 步 | 装好后从主屏幕或应用列表打开。系统分享菜单里会出现 KeepEssence。 | Open it from your app list afterwards. KeepEssence then appears in the system Share menu. |
| 第 3 步 | 在别的应用里，把一个网页或链接分享给 KeepEssence。 | From another app, share a page or a link to KeepEssence. |

前两步是清单里 `android` 那一条的原话。第 3 步只写网页或链接：清单里那条已知限制说的是从 Chrome 的网页里分享图片，这一层不带人走那条路，也不重复那段限制（它在安装页上）。

### 用浏览器扩展存入

| 位置 | 中文 | English |
|---|---|---|
| 第 1 步，后面是下载的链接 | 下载、解压。还没上架任何商店。 | Download it and unpack it. It is not in any store yet. |
| 第 2 步 | 在浏览器的扩展页打开开发者模式后加载。 | Load it from the browser's extensions page with developer mode on. |
| 第 3 步，后面是「助手设置 › 设备」的链接 | 扩展会显示一个短码。用它在这里允许扩展： | The extension shows a short code. Allow the extension with it here: |
| 第 4 步 | 打开一个网页，点浏览器工具栏上的扩展按钮，就存入当前网页。 | Open a page and press the extension's button in the browser toolbar: the page you are on is saved. |

不点名 Chrome、Edge、Brave 是「支持的浏览器」：只写 Chromium 内核，并照实写 Google Chrome 上存入尚未验证（internal-qa #87 的裁定）。

### 等第一条，和第一条到了

| 位置 | 中文 | English |
|---|---|---|
| 不在这个网页上存入的两种，步骤下面 | 第一条存入后，它会出现在「今天」里。 | Once your first item is saved, it appears in Today. |
| 核心收到了从别处存入的第一条，这一层让开，顶部说一句 | 第一条已存入。 | Your first item is saved. |
| 这一层后面，空的「今天」 | 还没有存入过任何东西。 | Nothing has been saved yet. |

「第一条已存入。」只在核心已经有这一条时说（B2）。在这个网页上存入的，说的是页面自己那一句，不说两遍。
