<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Mac の [下書き][下書き] は、**Marked ストリーミング プレビュー** ([ストリーミング プレビュー](Streaming_Preview.html) で説明したのと同じクリップボード ベースのチャネル) を使用して、アクティブな下書きを Marked にミラーリングできます。コミュニティ **アクション**を使用して現在のドラフトを 1 回送信することもできます (再度実行するまでライブ更新は行われません)。

## ストリーミング プレビュー (Mac 用の下書き) [streaming-preview-drafts-for-mac]

1. [Marked] で {% appmenu File, New, Streaming Preview %} を選択すると、ストリーミング プレビュー ウィンドウの準備が整います。
2. **Drafts for Mac** で、**設定**を開き、**Marked アプリのストリーミング プレビュー サポートを有効にする**を有効にします。
3. 下書きで Marked を前面に出せる場合は、**Marked を開く** を使用し、下書きで編集します。下書きが変更されるとプレビューも更新されます。

![][draftsprefs]

このオプションがオンの場合、Drafts は、Marked が (ディスク上のファイルの監視に依存するのではなく) ストリーミング プレビュー用に公開する統合を介して、Marked に Markdown をプッシュします。

### Marked を入手 [get-marked]

Drafts の設定シートに **Get Marked App** が表示されている場合は、Marked がまだインストールされていない場合に使用してください。

## Marked アクションでのプレビュー (手動更新) [preview-in-marked-action-manual-refresh]

下書きディレクトリからコミュニティ アクション [**Marked でプレビュー**](https://actions.getdrafts.com/a/11f) をインストールします。 **現在の下書きテキスト**を、`x-marked://preview?text=…` URL を使用して Marked に送信します (下書きの内容は下書きに置き換えられます)。 **コンテンツはライブ更新されません**: Marked を下書きと一致させたいときはいつでも、アクションを再度実行します。

このアプローチは、**ストリーミング プレビュー** が継続的な書き込みセッションに適している一方で、時折チェックする場合に便利です。

Draft は iPhone や iPad でも実行できます。ここに記載されているストリーミング プレビューの統合は、同じ Mac 上の Marked と **Drafts for Mac** に適用されます。

[draftsprefs]: images/Drafts_streaming_preview_preference.png width=842px height=182px class=center

[drafts]: https://getdrafts.com/