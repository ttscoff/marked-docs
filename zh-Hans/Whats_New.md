<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked 3 和 Marked 2 不是同一个应用。你仍然在别处写作，Marked 仍然在你保存时显示文档。变的是预览能把一篇文字带到多远：一段长读、一本书、一篇大声读出的稿子，或一份 Word 文件。

这是一份短清单。[完整更新日志](changelog.html)收录 3.0 以来的每个版本。

## 阅读 [read-it]

[图书模式](Book_Mode.html)把预览排成可以翻阅的书，带封面、目录和记住的位置。它使用与分页 PDF 相同的分页，所以预览和导出一致。

[阅读模式](Reading_Mode.html)用于长文档。它记住你的位置，突出当前块，并保存可以加注释和导出的高亮。

[提词器](Teleprompter.html)用于大声朗读。它换成大字主题和控制条，可以播放、暂停和回到开头。[跟随语音](Teleprompter.html#follow-voice)在你说话时滚动，[录音](Teleprompter.html#recording)把这一次存成 M4A。

[Deck](Deck.html) 将预览以幻灯片形式呈现,支持演讲者备注、列表逐项构建、转场效果、六种主题,还能在第二块显示器上进行演示。幻灯片概览按 `#` 标题分组,可让你跳转到任意位置。「滚动到编辑位置」功能可让幻灯片跟随你的编辑同步定位。

## 交出 [hand-it-off]

[Word](Working_With_DOCX.html) 支持已重写。打开一份 DOCX，Marked 把它转成干净的 Markdown，修订记录变为 CriticMarkup。导出写出带真正 Word 样式、页眉和页脚的 DOCX。

Marked 自己编译 [Scrivener 3](Scrivener_Support.html) 项目，并在你保存时更新预览。它不再依靠 Marked 2 所依赖的外部脚本。

[CriticMarkup](CriticMarkup.html) 也以同样方式重写。预览可以显示标记、原文和编辑后的文本，处理不再依赖外部脚本。

## 用起来 [put-it-to-work]

[自定义规则](Custom_Processor.html)在文件匹配某个名称、路径或正文中的内容时，运行处理器、shell 命令或文本变换。

[审阅一个文件夹](Folder_Watching.html#review-a-folder)按顺序走过文件夹里的文件，侧边栏和窗口标题显示进度，并在你阅读时逐个勾掉。

[询问文档](AI_Ask_About_Document.html)用 Apple Intelligence 在你的 Mac 上总结文档并回答关于它的问题。

[EPUB 导出](EPUB_Export.html#designing-a-cover)可以用一种颜色、一段渐变、一个标志或一整张图设计封面，并使用 Mac 上安装的任何字体。
