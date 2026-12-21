# <%= @title %>

{% prefspane Style %}中的選項：

![設定：樣式][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Styles [styles]

Default style
: 這裡選取的樣式會套用於所有新視窗，除非[文件中繼資料另有指定專屬樣式](Per-Document_Settings.html)（例如「Marked Style: Grump」）。

Default preview font size (px)
: 留空則使用樣式自身的字級。正數會將預覽的根字級設為 CSS 像素。圖片尺寸保持不變。匯出和列印不使用此字級。

管理樣式
: 開啟[樣式管理員](Style_Manager.html)視窗。將硬碟中的 CSS 檔案加入，即可讓它們出現在樣式選單中。使用`Add New Style`按鈕，或將 CSS 檔案拖曳到此視窗中。拖曳可重新排序，並可使用核取方塊啟用或停用樣式。

More Themes
: 開啟線上主題藝廊，瀏覽並安裝其他樣式。

Track CSS changes
: 啟用後，Marked 會監看目前樣式的磁碟變更，方便自訂樣式編輯與網頁開發。

Additional CSS
: 這裡加入的 CSS 會附加在每個主題的一般樣式表之後，屬於部分覆蓋，而非完整主題替代方案。
: Marked 會重寫此欄位中的選擇器（例如，列印規則應使用`body.mkprinting #wrapper …`）。這裡不會進行大小或有效性檢查——請參閱[建立自訂 CSS](Writing_Custom_CSS.html#additional-css-settings)。
: 此設定適用於所有文件與所有樣式，包括匯出 HTML 時包含樣式的情況。若想依條件對文件套用自訂 CSS，請使用{% prefspane Processor %}下的自訂規則。

### Math and Code [math-and-code]

Syntax highlighting
: 為程式碼區塊開啟 highlight.js 的[語法醒目提示](Syntax_Highlighting.html)功能。

Syntax theme
: 語法醒目提示程式碼區塊使用的主題。當 **Syntax highlighting** 開啟時可用。

Only if language specified
: 語法醒目提示將只套用於已指定語言的圍籬程式碼區塊。

顯示程式碼區塊中的行號
: 當語法醒目提示開啟時，在醒目提示區塊上顯示行號（可用每塊的 `linenums` / `nolinenums` 覆寫）。

MathJax
: 載入 [MathJax](MathJax.html) 以顯示 MathML 方程式。

MathJax source
: 選擇 **Local**（內建）或 **CDN**。當 **MathJax** 開啟時可用。

KaTeX
: 載入 [KaTeX](MathJax.html#katex) 作為 MathJax 的替代方案。兩者只能擇一啟用。

Number equations
: 若適用，Marked 會為渲染後的方程式加上圖號。

Number equations on
: 選擇**Left**或**Right**作為編號位置。當 **Number equations** 開啟時可用。

AMS only
: 若使用 MathJax，只為 AMS 方程式編號。當 **Number equations** 開啟時可用。

Advanced MathJax configuration (JSON)
: 點按 **Advanced Configuration** 開啟自訂 MathJax 設定工作表。請參閱 [MathJax](MathJax.html)。

Pan and zoom diagrams
: 當文件中含有 Mermaid 圖表時，可透過{% kbd cmd %}+捲動來縮放，並以點按拖曳的方式平移畫面。

渲染圍欄 SVG
: 將 ```svg 程式碼區塊繪製為圖像。關閉後顯示 SVG 原始碼。

### Layout and typography [layout-and-typography]

Style verbatim (code) blocks as poetry
: 若勾選，以 Tab 縮排、圍籬或引入的程式碼會以詩體樣式顯示，而非程式碼區塊（不含語法醒目提示，並依主題套用特殊樣式）。

Allow themes to wrap text inside code blocks
: 若勾選，主題可在`pre>code`區塊內換行顯示文字。若未勾選，水平溢出的內容一律以捲動方式顯示。

Always wrap code
: 強制程式碼區塊換行，不論主題設定為何（會覆寫主題的換行行為）。

Detect and style RTL text
: 依文件中每個元素偵測語言，並依需要以由右至左（RTL）樣式呈現。

Enable Outline for extensions
: 對列出的副檔名自動開啟大綱模式。

Use APA Style
: 使用 APA 樣式大綱，取代預設的十進位格式。

Surround footnote markers with square brackets
: 若勾選，將使用 MultiMarkdown 預設的註腳標記格式（[1]）。取消勾選則移除方括號。

Generate typographically correct quotes and punctuation
: 使用 SmartyPants 產生智慧型引號、刪節號轉換及其他排版功能（MultiMarkdown）。

Prevent widows in headlines and paragraphs
: 在標題與段落最後兩個字之間強制加入不斷行空格，以避免單一字詞換到下一行。

Auto-hyphenate in paragraphs
: 允許文字以連字號自動換行。

Limit text width in Preview to
: 設定預覽內文的最大寬度。

Maximum text width (pixels)
: 當 **Limit text width in Preview to** 開啟時，預覽內文寬度（以像素為單位）。
