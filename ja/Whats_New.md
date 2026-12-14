<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked 3 は Marked 2 とは別のアプリです。文章はこれまでどおり別の場所で書き、Marked は保存のたびに文書を表示します。変わったのは、プレビューが文章をどこまで運べるかです。長い読書、本、声に出して読む原稿、Word ファイルです。

これは短い一覧です。[完全な変更ログ](changelog.html)に 3.0 以降のすべての版があります。

## 読む [read-it]

[ブックモード](Book_Mode.html)はプレビューを、めくれる本として組版します。表紙、目次、覚えておく位置があります。ページ割りはページ付き PDF と同じなので、プレビューは書き出しと一致します。

[リーディングモード](Reading_Mode.html)は長い文書のためです。位置を保ち、今のブロックに焦点を合わせ、コメントや書き出しができるハイライトを保存します。

[テレプロンプター](Teleprompter.html)は声に出して読むためです。大きな文字のテーマと操作バーに切り替わり、再生、一時停止、先頭に戻すがあります。[音声に合わせる](Teleprompter.html#follow-voice)は話しているあいだスクロールし、[録音](Teleprompter.html#recording)はテイクを M4A として保存します。

[Deck](Deck.html)は、プレビューをスライドとして表示します。スピーカーノート、リストのビルド、トランジション、6種類のテーマに対応し、サブディスプレイでの「プレゼンテーション」表示も可能です。`#`の見出しでグループ化されたスライドオーバービューから、好きなスライドへすばやく移動できます。「編集位置へスクロール」を使えば、編集内容に合わせてデッキ内の表示位置も追従します。

## 渡す [hand-it-off]

[Word](Working_With_DOCX.html) への対応は書き直されました。DOCX を開くと、Marked は変更履歴を CriticMarkup にして、きれいな Markdown に変換します。書き出しは、本物の Word スタイルとヘッダー、フッターを持つ DOCX を作ります。

Marked は [Scrivener 3](Scrivener_Support.html) のプロジェクトを自分でコンパイルし、保存するとプレビューを更新します。Marked 2 が頼っていた外部スクリプトは使いません。

[CriticMarkup](CriticMarkup.html) も同じように書き直されました。プレビューはマークアップ、原文、編集後の文章を表示でき、処理は外部スクリプトに依存しません。

## 仕事に使う [put-it-to-work]

[カスタムルール](Custom_Processor.html)は、ファイルが名前、パス、または本文の何かに一致すると、プロセッサ、シェルコマンド、またはテキスト変換を実行します。

[フォルダを見直す](Folder_Watching.html#review-a-folder)は、フォルダ内のファイルを順番に進み、サイドバーとウインドウタイトルの進捗を表示し、読みながらそれぞれにチェックを付けます。

[文書について質問する](AI_Ask_About_Document.html)は、Apple Intelligence を使い、Mac 上で文書を要約し、その内容への質問に答えます。

[EPUB エクスポート](EPUB_Export.html#designing-a-cover)は、色、グラデーション、ロゴ、または全面の画像から表紙を作れます。Mac に入っているどのフォントでも使えます。
