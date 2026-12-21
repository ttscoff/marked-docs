<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked は、Markdown プレビューから完全に準拠した EPUB ファイルをエクスポートします。画面上で使用するのと同じ組み込みテーマおよびカスタム テーマでスタイル設定され、**Apple Books**、**Kobo**、およびその他の標準 EPUB リーダーで読むことができます。

一般的なワークフローは、*最初にプレビュー、2 番目に EPUB をエクスポート**です。Marked でドキュメントを開くかコンパイルし、テーマを選択し、ライブ プレビューで校正し、本の準備ができたらエクスポートします。

## EPUB のエクスポート [exporting-an-epub]

[エクスポートパネル](Exporting.html#drawer) ({% kbd shift cmd e %}) を開くか、歯車メニューから **名前を付けて保存**を使用して **EPUB** を選択します。

EPUB 保存ダイアログでは以下を設定できます。

* **タイトル** --- デフォルトは MultiMarkdown メタデータまたはファイル名です
* **Author** --- デフォルトは macOS ユーザー名です。最後に入力した作成者は次回のエクスポートのために記憶されます
* **日付** --- ISO 形式。保存時に編集可能
* **カバー画像** --- 任意の PNG または JPG。未設定のときは、Marked が生成した表紙を表示します。**Edit Cover…** で表紙を作るか、画像を枠にドロップします。作った表紙はその文書用に記憶され、次に書き出すとき再び表示されます。

Marked は、EPUB にローカル画像を埋め込み、リモート画像をダウンロードできるため、完成したファイルは自己完結型になります。エクスポートされた EPUB は保存前に整形式の XHTML として検証され、配布とアクセシビリティに関する EPUB 標準を満たすファイルが生成されます。

EPUB メタデータを保存し、繰り返し使用するために設定をエクスポートするには、[プロファイルのエクスポート](Exporting.html#export-profiles) を参照してください。

## 表紙を作る [designing-a-cover]

EPUB の保存ダイアログで **Edit Cover…** を押すと、ダイアログの上に表紙ウィンドウが開きます。このウィンドウのボタン名は、アプリ内ではまだ英語のままです。

* **Logo** は、タイトルと著者を色の上に置きます。**Solid** は 1 色です。**Gradient** は上の色と下の色です。下の色は、上の色の色相を暗くした色から始まり、自分で変えるとその色のままになります。**Font** は Mac に入っているフォントファミリーを 1 つ選びます。タイトルと著者は同じフォントを使います。ロゴと背景画像を加えられます。背景は **Tile**、**Fill**、**Stretch** のいずれかです。
* **Full Cover** は 1 枚の画像を表紙全体に使います。5:8 前後の縦長、たとえば 1600×2560 が、生成される表紙の大きさに合います。

**Use Cover** でデザインを表紙の枠に入れます。**Cancel**、またはウィンドウを閉じると、今の表紙はそのままです。

Marked は、その文書のスタイル、色、フォント、画像を保存します。同じファイルの EPUB を次に保存すると、Marked を終了して開き直したあとでも、枠にその表紙が表示されます。保存ダイアログでタイトルや著者を変えると、作った表紙の文字も更新されます。枠にドロップした画像は、そのファイルがディスク上にあるあいだ残ります。

## 組み込みテーマを使用したスタイル設定 [styling-with-built-in-themes]

ドキュメントに選択された**プレビュー スタイル**によって、EPUB の外観が決まります。すべての組み込みの Marked テーマ (Swiss、GitHub、Manuscript、その他) は、EPUB エクスポートに適用できます。

1. [プレビュー] ウィンドウのスタイル メニューからスタイルを選択します (または、{% prefspane Style %} でデフォルトを設定します)。
2. ライブ プレビューでタイポグラフィ、見出し、コード ブロック、画像を確認します。
3. EPUB にエクスポート --- Marked は、テーマの CSS を EPUB パッケージにバンドルします。

また、Marked はプレビュー テーマにエクスポート固有の CSS を適用するため、脚注、表、構文が強調表示されたコード ブロックなどの要素が電子書籍リーダーで正しく表示されます。アウトライン モードのドキュメントでは、アウトラインに最適化されたエクスポート スタイルが使用されます。 [Leanpub](Multi-File_Documents.html) `Book.txt` インデックスは、Leanpub 指向のエクスポート スタイルを自動的に使用します。

I> EPUB リーダーは、一部の Web 専用 CSS (固定位置、ビューポート トリックなど) を無視します。 Marked のプレビューに表示されるものが目標ですが、電子書籍リーダーのレイアウト エンジンによって間隔やフォントが簡素化される場合があります。出版する前に、Apple Books またはターゲット リーダーでテストしてください。

## カスタム テーマを使用したスタイリング [styling-with-custom-themes]

[カスタム スタイル](Custom_Styles.html) は、EPUB に対してもプレビューや PDF に対しても同じように機能します。

※{% prefspane Style %}または[スタイルマネージャー](Custom_Styles.html)にCSSファイルを追加します。
※エクスポートする前にカスタムテーマを選択してください。
* Marked は、エクスポートされた EPUB にスタイルシートを埋め込みます。

EPUB 対応のカスタム CSS に関するヒント:

* レイアウトを流動的に保ちます --- 画像には相対単位と `max-width: 100%` を使用します (`#wrapper img { max-width: 100%; }` が適切なベースラインです)。
* 電子書籍のスタイル設定については `@media print` ルールを避けてください。 EPUB は、メイン画面のスタイルに加えて、Marked のエクスポート スタイルシートを使用します。
* [ダーク モード] プレビューでの(Previewing.html) 反転は `@media screen` クエリを使用します。リーダー アプリが独自のダーク テーマを適用しない限り、ほとんどの EPUB リーダーはライト スタイルシートを使用します。
* スタイル設定の [追加 CSS](Custom_Styles.html) を使用して、すべてのテーマを一度に調整します (たとえば、エクスポート全体で本文のフォント サイズを統一するなど)。

オーサリングのガイダンスについては、「カスタム CSS の作成」(Writing_Custom_CSS.html) を参照してください。

## 構文の強調表示と計算 [syntax-highlighting-and-math]

{% prefspane Export %} で **エクスポートに構文の強調表示を含める** が有効になっている場合、コード ブロックはプレビューと同じ構文の色でエクスポートされます。 [MathJax](MathJax.html) でレンダリングされた Math は、電子書籍リーダーのサポートに応じて EPUB に含まれています。

## ソースファイル内のメタデータ [metadata-in-your-source-file]

保存ダイアログの代わりにドキュメントに EPUB メタデータを設定できます。 Markdown ファイルの先頭 (または Scrivener メタデータ ページ) で、MultiMarkdown スタイルのキーを使用します。

```yaml
title: Your Document Title
author: Your Name
cover image: path/to/image.jpg
```

`cover image` は、ドキュメントに対する相対パスまたは絶対パスを受け入れます。 PNG と JPG がサポートされています。ダイアログの値は、エクスポート時に欠落しているメタデータを上書きするか埋めます。

## 複数ファイルの書籍 [multi-file-books]

長い作品の場合は、[マルチファイル ドキュメント](Multi-File_Documents.html) --- インデックス ファイル、Scrivener エクスポート、Leanpub `Book.txt`、または GitBook スタイルのインデックスを使用して章をコンパイルします。Marked は、含まれているファイルを監視し、書籍全体をプレビューし、コンパイルされた HTML から 1 つの EPUB をエクスポートします。

コンパイルされたドキュメントの見出しは、Apple Books やその他のリーダーでのナビゲーション用の EPUB [目次](Document_Navigation.html) になります。

## 読書と出版 [reading-and-publishing]

エクスポートされた EPUB は **Apple Books** で直接開きます (ファイルをダブルクリックするか、**ファイル → ライブラリに追加** を使用します)。これらは、Kobo、Thorium、Calibre、およびほとんどの EPUB 3 互換アプリでも動作します。

### Apple Books [apple-books]

エクスポートした `.epub` をブック アプリにドラッグするか、**ファイル → インポート** を通じて追加します。 Marked テーマのカスタム タイポグラフィーとカバー アートが引き継がれます。 Mac、iPad、または iPhone で Apple Books を使用して、共有する前にレイアウトを確認します。

### Kindle ダイレクト パブリッシング (KDP) [kindle-direct-publishing-kdp]

EPUB は、[Kindle ダイレクト パブリッシング](https://kdp.amazon.com/) で受け入れられるアップロード形式です。 Marked からエクスポートし、`.epub` ファイルをアップロードします。 Amazon がそれを Kindle 配信用に変換します。 KDP は [DOCX](Working_With_DOCX.html) も受け入れます。現在の要件については、Amazon の [サポートされている電子書籍形式](https://kdp.amazon.com/en_US/help/topic/G200634390) を参照してください。

新しい KDP タイトルには **MOBI は必要ありません**。Marked は MOBI をエクスポートしません。

オプション: アップロードする前に、Amazon の無料 [Kindle Previewer](https://kdp.amazon.com/help/topic/G202131170) を使用して Kindle レイアウトをプレビューします。

## 関連 [related]

* [HTML エクスポート](HTML_Export.html) --- スタイルと画像が埋め込まれたスタンドアロン HTML
* [エクスポート](Exporting.html) --- パネル、プロファイル、その他の形式をエクスポートします
* [Mac でのライブ Markdown プレビュー](Live_Markdown_Preview_on_Mac.html) --- エクスポート前のワークフローのプレビュー
* [カスタムスタイル](Custom_Styles.html) と [カスタムスタイルジェネレーター](Custom_Style_Generator.html)
* [マルチファイルドキュメント](Multi-File_Documents.html) --- ブックと章のインデックス
* [AppleScript エクスポート](AppleScript_Support.html) --- EPUB エクスポートを自動化します