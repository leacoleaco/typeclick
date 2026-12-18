[English](README.md) · [简体中文](README.zh.md) · [**繁體中文**](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · [Русский](README.ru.md) · [Français](README.fr.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Português](README.pt.md) · [Italiano](README.it.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [Türkçe](README.tr.md) · [Polski](README.pl.md) · [Nederlands](README.nl.md) · [Українська](README.uk.md) · [हिन्दी](README.hi.md) · [ไทย](README.th.md)

# typeclicker

<a href="https://github.com/leacoleaco/typeclicker/releases/download/latest/typeclicker-setup.exe"><img alt="↓ 下載 Windows 安裝程式" src="https://img.shields.io/badge/%E2%86%93%20%E4%B8%8B%E8%BC%89%20Windows%20%E5%AE%89%E8%A3%9D%E7%A8%8B%E5%BC%8F-f95619?style=for-the-badge"></a>

[網站](https://typeclicker.com/)

**僅限 Windows 10 / 11、64 位元。** 安裝程式約 **238 MB**，因為內建了離線語音模型，所以 100% 在本機執行。安裝與使用需要**系統管理員權限**，因為標籤會畫在其他視窗上方。

SHA256：`DB86B99407F1AE9951EA1E1B02B1E216385E831EEB3B37F5EAAF99C588FC3666`

[VirusTotal 檢測](https://www.virustotal.com/gui/file/db86b99407f1ae9951ea1e1b02b1e216385e831eeb3b37f5eaaf99c588fc3666)

**7 天全功能免費試用**，從第一次啟動開始。不必註冊帳號。試用結束不會收費，程式會回到免費版。[比較免費版與專業版](https://typeclicker.com/pricing)。

只用左手就能移動滑鼠、點擊、跳到標籤、切換視窗、語音輸入……幾乎所有事情都不必換手。

一句話剛打完。只為了按一個按鈕，為什麼還要伸手去拿滑鼠？

輕按 Caps Lock 進入操作模式，按 F 顯示標籤，按 Q 離開。在操作模式按 F1，可以查看更多按鍵。

## 示範

### 看見什麼，就打什麼

點擊 · `Caps Lock` + `F`

先按 Caps Lock，再按 F，畫面上每個可點的位置都會出現字母標籤。輸入字母，指標立刻跳到那裡。按 G 左鍵點擊，按 T 右鍵點擊。

![看見什麼，就打什麼](demos/hints.gif)

### 說出數字就能跳過去

語音 · `Caps Lock`，然後按住 `R`

輕按 Caps Lock，再按住 R。資料夾旁邊看到「23」？說出數字，放開 R，指標就會移到那裡。

![說出數字就能跳過去](demos/numbers.gif)

### 按住說話，放開就輸入

聽寫 · 按住右 `Alt`

在文字欄位裡按住右 Alt 說話。放開後，說的話就會插入。中文、英文和日文可以混著說，語音辨識在本機執行。

![按住說話，放開就輸入](demos/dictate.gif)

### 把 Vim 帶進文字欄位

Vim · `Caps Lock` + `I`

在已有文字的欄位按 Caps Lock + I。用內建的 Vim 編輯器移動、刪除、改寫。用 :wq 把修改寫回去，不必自己整段複製。

![把 Vim 帶進文字欄位](demos/vim.gif)

### 複製選不到的文字

複製 · `Caps Lock` + `Y`

用 Caps Lock + Y 打開複製選單。挑選畫面上的字，或把一塊區域複製成圖片，再貼進文件。

![複製選不到的文字](demos/copy.gif)

### 空白處也點得到

圖層 · `Caps Lock` + `F`，再按一次 `F`

按鈕上沒有標籤？再按 F，在系統控制項、畫面目標、邊緣和空白之間輪流切換。就算應用程式用的是自訂控制項，也能找到元素。

![空白處也點得到](demos/layers.gif)

### 直接切到某個視窗

視窗 · `Caps Lock` + `W`

按 Caps Lock，再按 W，就會列出視窗。輸入視窗旁邊的字母就能切過去，不必用 Alt + Tab 一個一個翻。

![直接切到某個視窗](demos/windows.gif)

### 為不同的應用程式設定左手快捷鍵

動作 · `Caps Lock` + `A`

Caps Lock + A 會打開目前最前面那個應用程式的動作。在 Chrome 裡切換分頁，或在 Cursor 裡尋找文字，不必另外記住各自的快捷鍵。

![一個鍵，不同的應用程式](demos/actions.gif)

### 從任何視窗開始搜尋

搜尋 · `Caps Lock` + `S`

按 Caps Lock + S，選擇 Google、Baidu 或其他目的地。也可以先選畫面上的文字，再直接送去搜尋。

![從任何視窗開始搜尋](demos/search.gif)

## 更多

### 移動指標

- **移動、點擊與拖曳。** 在操作模式裡，H 向左、J 向下、K 向上、L 向右。按 G 左鍵點擊，按 T 右鍵點擊。移動時按住 G，放開就放下。
- **捲動。** 按住 E 向上捲，按住 D 向下捲。Shift + U 向左捲，Shift + O 向右捲。
- **本機顯示器。** Caps Lock + C。每台顯示器顯示一個大字母。輸入該字母就能移過去。

### 目標

- **跳到文字。** Caps Lock + U。輸入英文單字，或中文的拼音、拼音首字母，例如 `ceshi` 或 `cs` 代表 测试。
- **網格與放大。** Shift + R 在目前的螢幕上畫出網格。連續選三次，指標就會定在那個位置。按住 M 或 Z 放大指標周圍，再用 G 點擊。

### 視窗、語音與書寫

- **排列視窗。** 在視窗清單裡，把視窗貼齊左半邊或右半邊、移到另一台螢幕，或最小化、還原、最大化、關閉。
- **語音修正。** 聽寫文字一出現，就連按兩次右 Alt，只把認錯的詞再說一遍。
- **快速填入。** Caps Lock + B。一筆已存的內容可以填進好幾個欄位。每次換行會送出 Tab，並移到下一個欄位。

### 複製與擷取

- **精準擷取。** Caps Lock + Y，再按 I。選一個視窗或一塊區域，調整兩個角，按 Space 複製，或按 O 存成 PNG。
- **標註。** 區域選好後再按一次 I，可以加上箭頭、矩形、圓形、橢圓、直線和註記。
- **捲動擷取。** Caps Lock + Y，再按 L。鎖定會捲動的窗格，你捲動時 typeclicker 會把畫面拼成一張圖。
- **圖片轉文字。** Caps Lock + Y，再按 O。Windows OCR 在本機辨識圖片、暫停的影片或遠端桌面。

### 一組鍵盤和滑鼠，兩台電腦

在區域網路上最多配對四台電腦，用一個鍵盤移動指標、點擊、快速跳轉、切換視窗。開啟剪貼簿同步後，文字、圖片和檔案可以貼到另一台電腦。
