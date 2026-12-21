<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

{% prefspane Apps %} のオプション:

([追加のアプリサポート](Additional_Application_Support.html)を参照)

![設定：アプリ][1]

[1]: images/screenshots/preferences-Apps.jpg @2x width=689px height=1031px class=preferencepane-scroll

### 外部エディタ [external-editors]

テキストエディタ
: {% kbd cmd E %} と入力すると、現在のドキュメントを受け取るテキスト エディターを選択します。

テキストファイルへのリンクを開く場所
: プレビュー ウィンドウでリンクをクリックしてローカル テキスト ファイルにアクセスしたときの Marked の動作を決定します。

新しいファイルを自動的に編集する
: 「新規ファイル」コマンドを使用する場合、このオプションは、選択した外部エディタで作成されたファイルを自動的に開きます。

画像エディタ
: ローカル画像を右クリックして「画像編集」を選択したときに開くアプリケーションを選択します。

画像注釈/マークアップエディタ
: ローカル画像を右クリックして「画像に注釈を付ける」を選択したときに開くアプリケーションを選択します。

エディターが選択されていない場合、編集または注釈を付けるときに、Marked にはインストールされているアプリケーションのメニューが表示されます。メニューには、Mac にある一般的なマークダウン、画像、注釈ツール、`/Applications` から任意のアプリを選択する **その他…** オプション、選択したものをデフォルトとして保存する **常にこのアプリを使用する** (デフォルトで有効) が含まれています。 {% prefspane Apps %} の各選択コントロールの横にあるクリア ボタン (X の付いた丸) を使用して、選択を削除し、ピッカーに戻ります。

### アプリケーション固有の設定: [application-specific-settings]

デフォルトでコメントと注釈を表示する
: チェックすると、Scrivener、Fountain、Word、および CriticMarkup ドキュメントで作成された注釈がプレビューで強調表示されます。完全に非表示にするにはチェックを外します。これらは、文書の読み取り中に{% appmenu Gear, Proofing ({{ctrl}}{{cmd}}C)%} メニューから切り替えることもできます。
: コメントが有効になっている場合、コメントと脚注がサイドバーに表示されます。コメントの上にマウスを置くと、ドキュメント内のコメントが存在する場所が示されます。

#### Hookmark [hookmark]

画像/リンク内のhook:// URLを解決する
: Marked は、Hookmark によって作成された URL を読み取り、ディスク上のパスに解決できます。

#### Leanpub/GitBook [leanpubgitbook]

Leanpub サポートを有効にする
: `Book.txt` という名前のファイルをインデックス ファイルとして解釈し、特殊な Leanpub 構文を処理します。

GitBook サポートを有効にする
: `SUMMARY.md` という名前のファイルを GitBook ドキュメントのインデックス ファイルとして解釈します。

#### DocC [docc]

[(DocC サポートに関する情報)](DocC_Support.html)

DocC の画像参照を解決
: `.docc` ドキュメント カタログ内で、`~dark` および `@2x` バリアントを含む、カタログ `Resources` フォルダー内の画像への拡張子なしの `![](ImageName)` 参照を解決します。

~dark と @2x の画像バリアントを解決
: ファイル拡張子 (`images/icon.png`) を持つローカル画像の場合、同じフォルダー内のコンパニオン `~dark` および `@2x` ファイルを検出し、応答性の高い `<picture>` マークアップを生成します。 DocC カタログだけでなく、あらゆる Markdown または HTML ドキュメントでも機能します。 [画像バリエーション](Image_Variants.html)をご覧ください。

#### MarsEdit [marsedit]

投稿タイトルを H1 見出しとして含める
: 選択した投稿のタイトルをマークダウン ヘッダーとして使用します。

メタデータをテーブルとして表示する
: 有効にすると、カテゴリやタイトルなどのメタデータがマークダウン テーブルとしてプレビューに表示されます。

#### フォルダー: [folders]

これらの拡張子のみをプレビュー
: フォルダーを開くと、Marked は最後に変更されたドキュメントを検索します。デフォルトでは、`md`、`mmd`、`html` などの拡張子が使用されます。

フォルダープレビューの拡張子
: フォルダーを開くときに Marked が探す拡張子です。**これらの拡張子のみをプレビュー** がオンのときに使えます。ここでのリストはデフォルトを上書きします。

#### Scrivener [scrivener]

[(Scrivener サポートに関する情報)](Scrivener_Support.html)

ドキュメントのタイトルを見出しとして含める
: ページとネストされたページのタイトルを解析して、階層的な Markdown ヘッダーを作成します。

コンパイルメタデータが無い場合は追加
: Scrivener プロジェクトに `metadata` ドキュメントまたは既存の MultiMarkdown ヘッダーがない場合、プロジェクトのコンパイル設定 (`Settings/compile.xml`) からタイトルと作成者を先頭に追加します。

.scriv ファイルを Marked で開くと Scrivener で開く
: Scrivener ドキュメントを Marked で開くと、自動的に Scrivener でも開きます。

Markdown 形式を想定する
: バインダー ドキュメントを、Scrivener リッチテキスト構造単独ではなく、Scrivener (型付きリスト、テーブル、フェンス、段落間の空白行) で作成された Markdown として扱います。

Scrivener の改行を次として扱う
: Markdown に変換するときの Scrivener の Return の解釈方法です。**自動** は **Markdown 形式を想定する** に従います。Markdown を想定するときはソフト改行、想定しないときは段落区切りです。**ソフト改行（行を結合）** は、段落内の連続した Return をソフト改行にまとめます (空白行で新しい段落が始まります。**段落内の改行を保持する** の影響を受けます)。**段落区切り（分けたまま）** は、各 Return を Markdown の段落として残します。パイプ表とフェンス付きコードブロックは影響を受けません。

#### Word [word]

[(Microsoft Word について)](Microsoft_Word.html)

変更追跡 ↔ CriticMarkup を相互変換
: 有効にすると、Word ドキュメントの変更追跡はインポート時に CriticMarkup に変換され、DOCX ファイルのエクスポート時に CriticMarkup が Word の変更追跡に変換されます。

Custom Word Styles folder
: **Open Custom Word Styles Folder…** をクリックすると、Marked がカスタム DOCX 書き出しスタイルを探すフォルダー (`~/Library/Application Support/Marked/Custom Word Styles/`、Direct および Setapp ビルド) を開きます。Mac App Store ビルドでは、先にアクセスを求められることがあり、そのフォルダーを記憶します。[DOCX の操作](Working_With_DOCX.html#adding-custom-export-styles) を参照してください。

#### Tree Outliner [tree-outliner]

[(Tree Outliner について)](Tree_Outliner.html)

見出しにする階層
: 文書タイトルは見出し 1 です。アウトラインの階層はこのレベルまで見出しのまま続き、それより深いノードは入れ子のリストになります。ノートは段落になります。**Mermaid マインドマップの埋め込み** で **Tree Outliner アウトライン** がオフのときに使います。

#### マインドマップとアウトライン: [MindMapsOutlines]

Mermaid マインドマップの埋め込み
: 各チェックボックスは、含まれる 1 つの形式を制御します。 **オン**の場合、含まれているファイルは Mermaid マインド マップ図 (整頓されたツリー レイアウト) に変換されます。 **オフ**の場合、Marked はその形式の代替を使用します。
: **マインドマップ（iThoughts）** — iThoughts X (.itmz)、MindManager (.mmap)、FreeMind (.mm)。オンの場合: Mermaid マインド マップ。オフの場合: iThoughts はプレビュー画像を埋め込みます。 MindManager と FreeMind は、ネストされた Markdown リストに変換されます。
: **FerventMind ファイル** (.fvmd)。オンの場合: Mermaid マインドマップ。オフの場合: マップの `preview.png`。[FerventMind](FerventMind.html) を参照。
: **OPML ファイル** (.opml)。オンの場合: Mermaid マインド マップ。オフの場合: ネストされたマークダウン リスト。
: **OmniOutliner アウトライン** (.ooutline)。オンの場合: Mermaid マインド マップ。オフの場合: ネストされたマークダウン リスト (または該当する場合はチェックリスト)。
: **Bike アウトライン**。オンの場合: Mermaid マインドマップ。オフの場合: 入れ子の Markdown リスト。[Bike](Bike.html) を参照。
: **Tree Outliner アウトライン** (.treeoutline)。オンの場合: Mermaid マインドマップ。オフの場合: Markdown の見出しとリスト。[Tree Outliner](Tree_Outliner.html) を参照。

#### Markdownifier [markdownifier]

インラインリンクを使用する
: Web ページを Markdown に変換したあと、参照形式のリンクをインラインの `[text](url)` 形式に変換します。
