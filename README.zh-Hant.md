[English](README.md) | [简体中文](README.zh-Hans.md) | **繁體中文**

# AsciiDoc Live

AsciiDoc Live 是為長篇技術文章設計的極簡 Hugo 主題。視覺風格參考 PaperMod 的簡潔感，版面由頂欄導覽、內文欄與頁內目錄組成。主題支援的 Asciidoctor HTML5 元素以[官方預設樣式說明](https://docs.asciidoctor.org/asciidoctor/latest/html-backend/default-stylesheet/)與[預設樣式原始碼](https://github.com/asciidoctor/asciidoctor/blob/v2.0.x/src/stylesheets/asciidoctor.css)為依據。

主題不依賴前端框架。即使停用 JavaScript，仍可閱讀內文、使用網站導覽，並透過 Asciidoctor 原生連結往返註腳與引用處。JavaScript 提供閱讀設定、程式碼複製、目前章節的醒目標示、重複引用的返回連結與超寬螢幕邊註。

實際版面可參考 [blog.rhanqtl.com](https://blog.rhanqtl.com)。

## 亮點

### 閱讀與版面

- 預設版面為長篇技術文章設計，提供內文欄、頁內目錄、文章中繼資料、標籤、上一篇與下一篇連結，以及列印樣式。
- 主題的設定、archetype、範例網站及 CSS 與 JavaScript 均支援 `.adoc` 寫作流程。
- 保持輕量：不依賴前端框架，核心閱讀、導覽、註腳跳轉和 Asciidoctor 原生返回連結在禁用 JavaScript 時仍可用。
- 讀者體驗完整：內建明暗模式、閱讀進度、手動字級縮放、醒目標示目前章節、程式碼複製、reduced-motion 和行動裝置折疊目錄。
- 更適合中英文技術內容：內文預設使用 Inter + Noto Sans SC 字型組合，程式碼區塊保留 Maple Mono，並為 CJK 網站給出直接可用的設定。
- 技術文章常用能力開箱即用：LaTeX 數學公式、Chroma 語法醒目提示、Compiler Explorer 與 C++ Insights 嵌入都已有主題級整合。
- 採用 Hugo 0.146+ 的新範本目錄約定，主題資源和 `exampleSite` 邊界清晰，便於作為現代 Hugo 主題維護和覆蓋。

### AsciiDoc 支援

- 支援 Asciidoctor HTML5 的語意結構，包括 admonition、sidebar/example/open block、callout、各類清單、表格、註腳和參考文獻。
- 直接直接為 Asciidoctor 輸出套用樣式，讓 Hugo 頁面保留 AsciiDoc 原生結構，方便閱讀、導覽與列印。
- 註腳體驗更完整：保留 Asciidoctor 原生註腳跳回，並為重複具名註腳補充每一處引用位置的返回連結。
- 文獻引用可往返：Asciidoctor 原生 bibliography 負責前向跳轉，主題腳本為同一文獻的多次引用補充返回連結。
- 數學公式沿用 Asciidoctor 原生 `latexmath` / `stem` 語法；主題按頁面自動判斷是否載入 MathJax，普通頁面不會額外載入數學腳本。
- 跨頁面引用使用 Hugo Page 解析：`xref` shortcode 生成 符合永久連結設定的連結，目標不存在時建置失敗，避免產生失效連結。
- AsciiDoc 原始碼區塊會在範本層接入 Hugo Chroma，同時保留 Asciidoctor callout 標記，不需要額外安裝 Rouge 才能得到主題一致的語法配色。
- sidebar 與 `sidenote` role 有響應式佈局：寬螢幕時邊註進入內文右側，窄螢幕時回到內文流，不犧牲行動裝置閱讀順序。
- README 和範例站覆蓋 `toc = "auto"`、`workingFolderCurrent`、`security.exec.allow`、擴充套件載入等 Hugo + Asciidoctor 關鍵設定，便於把真實文件站遷移到主題上。

## 功能

- 頂欄主導覽、約 47rem 的內文欄、超寬螢幕左側頁內目錄；平板和手機使用內文前的折疊目錄。
- 頂欄與頁腳社交連結圖示，內建 GitHub、Twitter、Reddit、Stack Overflow 和 RSS 訂閱入口。
- Inter + Noto Sans SC 內文字型組合，範例使用 Google Fonts；程式碼區塊保留 Maple Mono。
- 流式字級、讀者手動縮放、跟隨系統的明暗模式、閱讀進度、列印樣式與 reduced-motion 支援。
- Asciidoctor HTML5 內建結構：section anchor、admonition、sidebar/example/open block、source/literal/callout、quote/verse、image/audio/video、stem、所有清單與 marker、definition/horizontal list、checklist、UI macro、內建 role、表格 frame/grid/stripes/halign/valign、註腳和 bibliography。
- LaTeX 行內/區塊級公式：使用 Asciidoctor 原生 `latexmath` / `stem` 語法，主題按頁面自動載入 MathJax，並處理長公式的橫向捲動。
- 註腳跳轉/跳回；同一具名註腳被多次引用時，為每處引用補充返回連結。
- 文獻引用跳轉；同一條文獻被多次引用時，在文獻條目後生成 `↩1`、`↩2` 返回連結。
- 文內交叉引用沿用 AsciiDoc 原生語法，跨 Hugo 頁面使用 會解析永久連結的 `xref` shortcode。
- 普通 sidebar 和 `sidenote` 邊註；邊註只在有足夠空間時進入右欄，否則保持內文流。
- Compiler Explorer、C++ Insights 響應式 iframe shortcode，支援延遲載入與 sandbox，並提供在新視窗開啟的連結。

## 環境要求

- Hugo 0.146 或更新版本；標準版與 Extended 均可。
- Ruby 與 Asciidoctor 2.0。Hugo 使用外部 `asciidoctor` 執行檔渲染 `.adoc`，它必須在 `PATH` 中。

確認環境：

```sh
hugo version
asciidoctor --version
```

## 主題目錄結構

主題採用 Hugo 0.146 引入的範本目錄結構。頁面範本直接位於 `layouts` 根目錄，partial 與 shortcode 分別放在 `_partials` 和 `_shortcodes`。`exampleSite` 收錄範例網站的設定、內容和靜態檔案。

```text
adoc-live/
├── archetypes/
│   └── default.adoc
├── assets/
│   ├── css/main.css
│   └── js/main.js
├── layouts/
│   ├── _partials/
│   ├── _shortcodes/
│   ├── baseof.html
│   ├── home.html
│   ├── page.html
│   ├── section.html
│   ├── taxonomy.html
│   ├── term.html
│   └── 404.html
├── exampleSite/
│   ├── content/
│   ├── static/
│   └── hugo.toml
├── hugo.toml
└── theme.toml
```

根目錄 `hugo.toml` 宣告相容的 Hugo 版本，`theme.toml` 儲存主題展示中繼資料；建置結果不會提交到主題目錄。

## 安裝

把主題放在網站的 `themes/adoc-live`：

```sh
git submodule add YOUR_THEME_REPOSITORY themes/adoc-live
```

在 `hugo.toml` 中啟用主題和 Asciidoctor。`toc = "auto"` 很重要：Hugo 預設會從 Asciidoctor 輸出中提取 TOC，再透過 `.TableOfContents` 交給主題；沒有這個屬性，寬螢幕左側目錄和窄螢幕折疊目錄都將為空。

```toml
theme = "adoc-live"
locale = "zh-CN"
hasCJKLanguage = true

[params]
description = "網站簡介"
dateFormat = "2006-01-02"
repositoryURL = "https://github.com/you/repo" # 可刪除
enableRSS = true
fontCSS = "https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+SC:wght@400;500;600;700;800&display=swap"
mapleFontCSS = "https://fontsapi.zeoseven.com/442/main/result.css"

# 可選：啟用 Disqus 評論；範例網站未設定此項。
[services.disqus]
shortname = "your-forum-shortname"

[[params.socialIcons]]
name = "github"
url = "https://github.com/you"

[[params.socialIcons]]
name = "twitter"
url = "https://twitter.com/you"

[[params.socialIcons]]
name = "reddit"
url = "https://www.reddit.com/user/you"

[[params.socialIcons]]
name = "stackoverflow"
url = "https://stackoverflow.com/users/123456/you"

[markup.asciidocExt]
backend = "html5"
failureLevel = "warn"
noHeaderOrFooter = true
safeMode = "safe"
workingFolderCurrent = true

[markup.asciidocExt.attributes]
icons = "font"
sectanchors = ""
experimental = ""
stem = "latexmath"
toc = "auto"
idprefix = ""
idseparator = "-"
imagesdir = "/images"

[markup.tableOfContents]
startLevel = 2
endLevel = 4

[markup.highlight]
noClasses = false
style = "onedark"

[security.exec]
allow = ["^asciidoctor$"]
```

`failureLevel = "warn"` 會讓損壞的引用、棄用語法等 warning 直接使建置失敗，適合文件站 CI。如果已有網站需要漸進遷移，可以先使用 Asciidoctor 預設的 `fatal`。

內文使用 Inter + Noto Sans SC，範例透過 Google Fonts 載入；程式碼區塊使用 Maple Mono，範例透過 ZeoSeven Fonts 載入。正式環境也可以自行託管字型：刪除 `fontCSS` / `mapleFontCSS`，把字型檔與 `@font-face` CSS 放進網站 `static/fonts` / `static/css`，再將對應參數指向自行託管 CSS。主題不會把體積很大的完整字型檔提交到倉庫中。

## Disqus 評論

在 Disqus 註冊 forum 後，將其 shortname 寫入 `[services.disqus]`。發佈前還應在 Disqus 管理介面的 **Settings → General → Trusted Domains** 加入正式網域（需要預覽時也加入預覽網域），並在 **Appearance** 中選擇 **Auto**，讓首次載入的評論框跟隨讀者當前的明暗模式。

設定 Disqus 後，主題會在文章末尾顯示載入評論的按鈕。讀者按下按鈕時才會連線至 Disqus。在頁面的 front matter 設定 `comments = false` 即可關閉評論入口。預設討論串識別碼由語言前綴與內容檔案的唯一 ID 組成。移動頁面或變更永久連結時，可固定對應欄位以保留原有的討論串。

```toml
comments = false # 可選：關閉本頁評論
disqus_identifier = "zh:legacy-lowering-lifecycle"
disqus_url = "https://example.com/old/lowering-lifecycle/"
disqus_title = "一次 lowering 的生命週期"
```

`disqus_identifier`、`disqus_url` 和 `disqus_title` 分別覆蓋預設的討論串識別碼、canonical URL 和頁面標題；通常只需在遷移舊 URL 或內容檔案時設定前兩項。Disqus iframe 由服務方託管，主題只能透過外層容器、首次載入時的色系和連結色與網站保持協調，不能用主題 CSS 深度重寫 iframe 內部樣式。

## 寫一篇文章

Hugo front matter 後保留 AsciiDoc 文件標題。嵌入式 Asciidoctor 不會重複渲染這個文件標題，頁面上的 `h1` 由 Hugo 範本生成。

```asciidoc
+++
title = "一次 lowering 的生命週期"
date = 2026-09-05
description = "從語意綁定到 IR 生成。"
showReadingTime = true
tags = ["compiler", "IR"]
+++

= 一次 lowering 的生命週期

[.lead]
這是導語。

[#binding]
== 語意綁定

內文 footnote:scope[註腳會自動出現在文章末尾。]
```

也可以用主題的 archetype：

```sh
hugo new content guide/my-pass.adoc
```

## 跳轉與返回

### 頁內章節

明確 ID 最穩定，尤其適合中文標題：

```asciidoc
參見 <<lowering-contract,lowering 契約>>。

[#lowering-contract]
== Lowering 契約
```

### 跨 Hugo 頁面

直接寫 `xref:other.adoc[]` 時，Asciidoctor 生成的 `.html` 路徑可能與 Hugo pretty URL 不一致。主題 shortcode 在建置時解析目標 Page：

```go-html-template
{{< xref page="/guide/asciidoctor-tour.adoc" id="pipeline" text="編譯流程" >}}
```

目標不存在時建置會失敗，以免產生失效連結。

### 註腳

```asciidoc
第一次出現 footnote:latency[端對端回應時間。]，稍後再次引用 footnote:latency[]。
```

Asciidoctor 自帶第一次引用的來回連結；主題腳本偵測重複具名註腳，並在定義末尾補上每一處引用的返回連結。

### 參考文獻

```asciidoc
經典教材給出了定量方法 <<hennessy2019>>，後文再次引用 <<hennessy2019>>。

== 參考文獻

[bibliography]
* [[[hennessy2019,Hennessy & Patterson 2019]]] John L. Hennessy and David A. Patterson. _Computer Architecture: A Quantitative Approach_. 2019.
```

瀏覽器端會在對應文獻後補充所有引用位置的返回連結。

## LaTeX 數學公式

主題直接支援 Asciidoctor 原生 STEM 語法，不需要 Markdown 風格的 `$` 或 `$$`。行內公式寫成：

```asciidoc
圓的面積是 latexmath:[A = \pi r^2]，歐拉恆等式也可以寫成 stem:[e^{i\pi}+1=0]。
```

區塊級公式使用 passthrough 區塊，以免 AsciiDoc 解釋 LaTeX 中的字元：

```asciidoc
[latexmath]
++++
\begin{aligned}
T_p &= T_s + \frac{T_\parallel}{p} \\
S_p &= \frac{T_1}{T_p}
\end{aligned}
++++
```

需要編號和公式引用時，在文件頭啟用 AMS 編號，並使用 LaTeX 的 `\label` / `\eqref`：

```asciidoc
:eqnums: AMS

[latexmath]
++++
\begin{equation}
S(N) = \frac{1}{(1-P) + \frac{P}{N}}
\label{amdahl-speedup}
\end{equation}
++++

由 latexmath:[\eqref{amdahl-speedup}] 可知並行部分存在收益上限。
```

只要原始檔出現 `latexmath:`、`[latexmath]`、`stem:` 或 `[stem]`，主題就會為該頁自動載入 MathJax；普通頁面不載入數學腳本。也可以設定網站級 `params.math = true` 強制全站載入，或在某一頁設定 `math = false` 明確禁用。預設使用 MathJax 4 的官方 jsDelivr 網址；離線部署時，將 `params.mathJaxURL` 指向自行託管的 `tex-chtml.js`。

完整範例見 [`exampleSite/content/guide/latex.adoc`](exampleSite/content/guide/latex.adoc)。

## Sidebar 與邊註

標準 sidebar 保持內文寬度：

```asciidoc
.背景
****
這是不會打斷主線的背景資訊。
****
```

增加 `sidenote` role 後，在至少 87.5rem（通常為 1400px）寬的視窗進入右側頁邊；較窄視窗自動恢復為內文區塊：

```asciidoc
.實作細節
[.sidenote]
****
這條資訊在手機上仍按正常閱讀順序出現。
****
```

超寬螢幕頁內目錄會放在左側並跟隨捲動；sidenote 保持在內文右側，貼近關聯內容，避免目錄和邊註在同一側互相搶空間。

## 嵌入互動式工具

Compiler Explorer 的 `/e` 頁面是嵌入界面。也可以傳入儲存後的連結或自建執行個體網址：

```go-html-template
{{< compiler-explorer
  src="https://godbolt.org/e"
  title="比較 Clang 與 GCC"
  height="640"
>}}
```

C++ Insights 使用相同介面：

```go-html-template
{{< cppinsights
  src="https://cppinsights.io/"
  title="觀察 range-for 展開"
  height="620"
>}}
```

瀏覽器是否允許顯示第三方頁面由對方的 CSP / `X-Frame-Options` 決定，所以 shortcode 始終顯示「在新視窗開啟」。iframe 預設允許腳本、同源存取、表單、彈出式視窗、下載與剪貼簿；如果內容不可信，請複製 shortcode 到網站 `layouts/_shortcodes` 並進一步收緊 `sandbox`。

## 語法醒目提示和 Asciidoctor 擴充套件

主題使用 Hugo 內建的 Chroma 語法醒目提示。普通 Markdown code fence 和 Hugo `highlight` shortcode 按 `[markup.highlight]` 設定輸出；AsciiDoc 的 `[source,lang]` 區塊會在範本中後處理為 Hugo Chroma HTML，因此不需要額外安裝 Rouge。

```toml
[markup.highlight]
noClasses = false
style = "onedark"
```

主題 CSS 預設提供接近 VS Code One Dark+ 的深色程式碼區塊；Chroma 支援的語言會顯示 token 色彩，不支援的語言會以純文字顯示，但仍保留語言標籤和 Asciidoctor callout。需要 `asciidoctor-diagram`、`asciidoctor-bibtex` 等 Ruby 擴充套件時，將 gem 安裝到 Asciidoctor 所在環境，再設定：

```toml
[markup.asciidocExt]
extensions = ["asciidoctor-diagram"]
workingFolderCurrent = true
```

擴充套件的可執行權限和檔案存取範圍仍由 Hugo `[security]` 與 Asciidoctor `safeMode` 控制。

## 執行完整範例

倉庫內的 `exampleSite` 覆蓋註腳、重複引用、bibliography、章節跳轉、邊註、admonition、表格、清單、callout、LaTeX 行內/區塊級/編號公式和兩個 iframe：

```sh
hugo server --source exampleSite
```

做一次嚴格的靜態建置：

```sh
hugo --source exampleSite \
  --destination /tmp/adoc-live-public \
  --cleanDestinationDir \
  --logLevel info
```

主題已使用 Hugo `v0.164.0+extended` 與 Asciidoctor `2.0.26` 驗證。

## 自訂選項

### 從文章清單隱藏「關於我」

在頁面的 front matter 加入 Hugo 的[建置選項](https://gohugo.io/content-management/build-options/)。`about.adoc`、`about-me.adoc`、`info.adoc` 等檔名都可以使用相同設定。

```toml
+++
title = "關於我"

[build]
list = "never"
render = "always"
+++
```

頁面仍以原本的網址發布，主選單可透過 `pageRef` 連結到該頁。Hugo 會將它排除在頁面集合之外，因此產生的 RSS 和主題的搜尋索引也會略過該頁。

### 設定項目

- `params.description`：網站說明與 meta description。
- `params.eyebrow`：首頁標題上方的小字。
- `params.dateFormat`：日期格式，預設 `2006-01-02`。
- `params.repositoryURL`：頁腳原始碼連結；省略即隱藏。
- `params.socialIcons`：社交連結陣列，形如 `name = "github"` 與 `url = "https://..."`；內建圖示包括 `github`、`twitter`、`reddit`、`stackoverflow` 和 `rss`，未知名稱會使用通用連結圖示。
- `params.enableRSS`：是否顯示自動 RSS 訂閱入口，預設開啟；當 Hugo 當前頁面沒有 RSS 輸出時使用首頁的 RSS。
- `params.fontCSS`：內文字型 CSS URL；省略時只使用本機 Inter / Noto Sans SC 與系統 sans-serif 備用字型。
- `params.mapleFontCSS`：程式碼字型 CSS URL；省略時只使用本機 Maple Mono 與系統 monospace 備用字型。
- `params.math`：強制全站載入 MathJax；未設定時按頁面中的 AsciiDoc 數學語法自動判斷。
- 頁面 `math = true` / `math = false`：強制啟用或禁用當前頁面的 MathJax。
- `params.mathJaxURL`：MathJax `tex-chtml.js` 網址，預設使用 jsDelivr 上的 MathJax 4 主要版本，也可改用自行託管的檔案。
- `params.customCSS`：網站 `static` 下額外 CSS 路徑陣列。
- 頁面 `navHidden = true`：從首頁清單隱藏。
- 頁面 `showReadingTime = true`：顯示 Hugo 計算的閱讀時間；預設不顯示。
- 頁面 `source`：在內文末尾顯示「編輯本頁」。

Hugo 的查找順序允許網站用同路徑的檔案覆蓋主題範本、partial、shortcode 和 asset，方便套用自訂的網站風格。

## 授權條款

主題程式碼採用 MIT 授權。Inter、Noto Sans SC 與 Maple Mono 使用 SIL Open Font License 1.1；字型由設定的 CDN 或你的自行託管位置單獨提供。
