# 设置样式面板中的选项：

![Settings: Style][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### 样式 [styles]

Default style
: 除非[文档元数据中指定了专属样式](Per-Document_Settings.html)（例如 "Marked Style: Grump"），否则所有新窗口都会加载此处选择的样式。

Default preview font size (px)
: 留空则使用样式自身的字号。正数会将预览的根字号设为 CSS 像素。图片尺寸保持不变。导出和打印不使用此字号。

管理样式
: 打开[样式管理器](Style_Manager.html)窗口。将磁盘上的 CSS 文件添加进来，即可使其出现在样式选择菜单中。使用 `Add New Style` 按钮，或将 CSS 文件拖入此窗口即可添加。拖动可调整顺序，使用复选框可启用或禁用样式。

More Themes
: 打开在线主题库，浏览并安装更多样式。

Track CSS changes
: 启用后，Marked 会监视当前样式文件在磁盘上的更改，便于自定义样式编辑和 Web 开发。

额外 CSS
: 此处添加的 CSS 会附加在每个主题的常规样式表之后。它只是局部叠加层，并非完整主题的替代品。
: Marked 会重写此字段中的选择器（例如，打印规则应使用 `body.mkprinting #wrapper …`）。此处没有大小或有效性限制 —— 参见[创建自定义 CSS](Writing_Custom_CSS.html#additional-css-settings)。
: 这会应用于所有文档和所有样式，包括在导出 HTML 时包含样式的情况。如果想根据条件对文档应用自定义 CSS，请使用 {% prefspane Processor %} 下的自定义规则。

### 数学和代码 [math-and-code]

Syntax highlighting
: 为代码块开启 highlight.js [语法高亮](Syntax_Highlighting.html)功能。

语法主题
: 语法高亮代码块使用的主题。当 **Syntax highlighting** 开启时可用。

Only if language specified
: 语法高亮仅应用于指定了语言的围栏代码块。

显示代码块中的行号
: 当语法高亮开启时，在高亮块上显示行号（可用每块的 `linenums` / `nolinenums` 覆盖）。

MathJax
: 加载 [MathJax](MathJax.html) 以显示 MathML 公式。

MathJax 来源
: 选择 **Local**（内置）或 **CDN**。当 **MathJax** 开启时可用。

KaTeX
: 加载 [KaTeX](MathJax.html#katex) 作为 MathJax 的替代方案。两者只能选择其一。

公式编号
: 若适用，Marked 会为渲染的公式添加图号。

公式编号位置
: 选择**左侧**或**右侧**进行编号。当 **公式编号** 开启时可用。

AMS only
: 使用 MathJax 时，仅对 AMS 公式编号。当 **公式编号** 开启时可用。

高级 MathJax 配置（JSON）
: 点击 **Advanced Configuration** 打开自定义 MathJax 配置表单。参见 [MathJax](MathJax.html)。

Pan and zoom diagrams
: 当页面中存在 Mermaid 图表时，可通过 {% kbd cmd %} 滚动进行缩放，点击并拖动进行平移。

渲染围栏 SVG
: 将 ```svg 代码块绘制为图像。关闭后显示 SVG 源代码。

### 布局和排版 [layout-and-typography]

Style verbatim (code) blocks as poetry
: 勾选后，制表符缩进、围栏或包含的代码将以诗歌样式显示，而非代码块样式（无语法高亮，样式因主题而异）。

Allow themes to wrap text inside code blocks
: 勾选后，允许主题在 `pre>code` 块内换行显示文本。取消勾选则始终以横向滚动方式处理溢出内容。

Always wrap code
: 强制代码块换行，无论主题设置如何（会覆盖主题的换行行为）。

Detect and style RTL text
: 按文档中每个元素检测语言，并相应地以从右到左方式显示。

Enable Outline for extensions
: 对列出扩展名的文件自动开启大纲模式。

Use APA Style
: 使用 APA 样式大纲，而非默认的十进制格式。

Surround footnote markers with square brackets
: 勾选后，使用 MultiMarkdown 默认格式显示脚注标记（[1]）。取消勾选可去除方括号。

Generate typographically correct quotes and punctuation
: 使用 SmartyPants 实现智能引号、省略号转换及其他排版功能（MultiMarkdown）。

Prevent widows in headlines and paragraphs
: 在标题和段落最后两个词之间强制插入不换行空格，防止单个词单独换到下一行。

Auto-hyphenate in paragraphs
: 允许单词自动使用连字符换行。

Limit text width in Preview to
: 设置预览正文的最大宽度。

最大文本宽度（像素）
: 当 **Limit text width in Preview to** 开启时，预览正文宽度（以像素为单位）。
