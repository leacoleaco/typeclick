[English](README.md) · [**简体中文**](README.zh.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [Polski](README.pl.md) · [Nederlands](README.nl.md) · [Українська](README.uk.md) · [हिन्दी](README.hi.md) · [ไทย](README.th.md)

# typeclicker

<a href="https://github.com/leacoleaco/typeclicker/releases/download/latest/typeclicker-setup.exe"><img alt="下载 Windows 安装包" src="download-zh.png" width="359" height="72"></a>

[官网](https://typeclicker.com/)

**仅支持 Windows 10 / 11 64 位。** 安装包约 **238 MB**，因为内置了离线语音模型，所以 100% 在本机运行。安装和运行需要**管理员权限**，因为要在其他窗口上方绘制标签。

SHA256：`DB86B99407F1AE9951EA1E1B02B1E216385E831EEB3B37F5EAAF99C588FC3666`

[VirusTotal 检测](https://www.virustotal.com/gui/file/db86b99407f1ae9951ea1e1b02b1e216385e831eeb3b37f5eaaf99c588fc3666)

**7 天全功能免费试用**，从首次运行起算，无需注册。到期不扣费，自动回到普通版。[普通版与专业版的区别](https://typeclicker.com/pricing)：

敲完一句话，下一步只是点个按钮。为什么要让手从键盘上来回跑？

只需要左手就能操作移动鼠标、点击鼠标、快速跳转标签、切换窗口、语音输入……几乎所有操作都不用换手。

轻按 Caps Lock 进入操作模式，按 F 显示标签，按 Q 回到打字。在操作模式下按 F1 查看更多按键。

## 功能演示

### 看见哪里，就点哪里

标签点击 · `Caps Lock` + `F`

按下 Caps Lock 后点 F，屏幕上所有可点击的地方会出现字母标签。输入字母后光标立马就可以跳转过去，按 G 就可以点击鼠标左键，T 点击鼠标右键。

![看见哪里，就点哪里](demos/hints.gif)

### 读出数字，光标就到

语音跳转 · `Caps Lock`，按住 `R`

轻按 Caps Lock 进入操作模式，再按住 R。看到文件夹旁的「23」？念出数字再松开，typeclicker 就会把光标移过去。

![读出数字，光标就到](demos/numbers.gif)

### 按住说话，松开成文

离线听写 · 按住右 `Alt`

在光标所在的输入框里，按住右 Alt 说话，松开就能看到文字。中文、英文、日语可以混着说，语音识别在电脑本地完成。

![按住说话，松开成文](demos/dictate.gif)

### 给输入框加上 Vim

Vim 编辑 · `Caps Lock` + `I`

在已有文字的输入框里按 Caps Lock + I，调出内置 Vim 编辑器。移动、删除、改写，最后用 :wq 写回原处。无需来回复制长段文字。

![给输入框加上 Vim](demos/vim.gif)

### 复制那些选不中的字

图文复制 · `Caps Lock` + `Y`

按 Caps Lock + Y 打开复制菜单。挑出屏幕上的几个词，或框出一块画面复制为图片，再粘贴到你正在写的文档里。

![复制那些选不中的字](demos/copy.gif)

### 连空白处也能定位

四层识别 · `Caps Lock` + `F`，再按 `F`

按钮没有标签？继续按 F，在系统控件、画面、边缘与空白四层之间切换。即使软件没有提供标准控件，也能按画面来找目标。

![连空白处也能定位](demos/layers.gif)

### 从窗口列表一步跳转

窗口切换 · `Caps Lock` + `W`

可以点 Caps Lock 后点 W 即可列出窗口列表，敲出窗口旁边的字母就可以快速切到目标窗口，无需反复点 Alt + Tab 切换。

![从窗口列表一步跳转](demos/windows.gif)

### 为不同应用设置左手快捷键

应用菜单 · `Caps Lock` + `A`

按 Caps Lock + A，菜单跟着当前应用变。在 Chrome 里切换标签页，在 Cursor 里查找文字，常用命令就在眼前。

![换个应用，同一个键](demos/actions.gif)

### 从任何窗口发起搜索

快捷搜索 · `Caps Lock` + `S`

按 Caps Lock + S 调出搜索菜单，选择 Google、百度或其他入口。也可以先从屏幕上取词，再把这段文字送去搜索。

![从任何窗口发起搜索](demos/search.gif)

## 更多功能

### 左手操作鼠标

- **移动、点击和拖动。** 进入操作模式后，H 向左、J 向下、K 向上、L 向右。G 左击，T 右击。按住 G 再移动，松开就完成拖动。
- **滚动页面。** 按住 E 向上滚、D 向下滚。Shift + U 向左，Shift + O 向右。
- **本机多屏。** Caps Lock + C，每块显示器出现一个字母，敲对应字母跳过去。

### 定位

- **跳到文字。** Caps Lock + U。英文直接输入字母；中文可以用全拼或拼音首字母，例如「测试」输入 `ceshi` 或 `cs`。
- **网格与放大。** Shift + R 把当前屏幕分成格子，连续选三次定位。按住 M 或 Z 放大光标附近，再按 G 点击。

### 窗口、语音和输入

- **窗口摆放。** 在窗口列表里把窗口贴到左半屏或右半屏，移到另一块显示器，或最小化、还原、最大化、关闭。
- **语音修正。** 听写刚写入时连按两次右 Alt，只重说刚才认错的几个词。
- **常用输入。** Caps Lock + B。一条记录可以分成多行，填写时每次换行会切到下一个字段。

### 复制、截图与识字

- **精准截图。** Caps Lock + Y，再按 I。按标签选窗口或区域，用两个角框住表格，Space 复制，O 存成 PNG。
- **截图标注。** 选好范围后再按 I，可以画箭头、矩形、圆、椭圆、直线和文字。
- **滚动长图。** Caps Lock + Y，再按 L。框住会滚动的正文，边滚动边拼接。
- **图片取字。** Caps Lock + Y，再按 O。用 Windows 本机文字识别，从截图或远程桌面里抽出文字。

### 一套键鼠，操作两台电脑

最多四台电脑在局域网配对下，可以用一个键盘即可完成移动鼠标、点击鼠标、快速跳转、切换窗口等动作。文字、图片和文件可以通过同步剪贴板粘贴到另一台电脑。
