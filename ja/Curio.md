<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

[Curio][curio] は、編集中のアイテムを Marked の **ストリーミング プレビュー** チャンネルにストリーミングできる、ビジュアルなブレインストーミングとメモ取りのアプリです。

## 選択内容を Marked にストリーム [stream-selected-to-marked]

1. [Marked] で {% appmenu File, New, Streaming Preview %} を選択すると、ストリーミング プレビュー ウィンドウの準備が整います。
2. Curio で、**表示 → 選択したストリームを Marked に送信** をオンにします。

ダブルクリックして Curio 内の図、メモ、リスト、またはその他の項目を編集すると、そのマークダウンがストリーミング プレビューに流れ、書き込み中に更新されます。

他の統合アプリと同じ `mkStreamingPreview` クリップボード契約に従って、Marked はほぼリアルタイムで更新されます。[ストリーミング プレビュー](Streaming_Preview.html) の [技術詳細](Streaming_Preview.html#developers) を参照してください。

プレビューの更新が停止した場合は、[Marked] でストリーミング プレビュー ウィンドウが開いていることを確認し、Curio で **[選択されたストリームを Marked に送信]** に一度切り替えます。

[curio]: https://www.zengobi.com/products/curio/