<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

[アーカイブ][アーカイブ] は、メモをディスク上のファイルとして管理し、編集中のメモを Marked の **ストリーミング プレビュー** チャンネルに直接ミラーリングできます。

## Marked にプレビューをストリーム [stream-preview-to-marked]

1. [Marked] で、{% appmenu File, New, Streaming Preview %} を開きます (または、既存のストリーミング プレビュー ウィンドウを再利用します)。
2. アーカイブに切り替えて、**メモ → Marked にプレビューをストリーム** を選択します。これにより、アーカイブが Marked をアクティブ化し、最前面のノート テキストの送信を開始します。

他の統合アプリと同じ `mkStreamingPreview` クリップボード契約に従って、The Archive に入力すると Marked が更新されます。[ストリーミング プレビュー](Streaming_Preview.html) の [技術詳細](Streaming_Preview.html#developers) を参照してください。

プレビューが古いように見える場合は、ストリーミング ウィンドウがまだ Marked の最前面にあることを確認し、[アーカイブ] メニュー コマンドを 1 回切り替えます。

[archive]: https://www.zettelkasten.de/the-archive/