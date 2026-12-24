<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked では、同じファイルを複数の組み込み Markdown プロセッサでプレビューできます。各プロセッサは、**執筆の流れ**（書籍、ブログ、GitHub の README）と **出力の制御**（ID、クラス、メタデータ）のあいだで異なる判断をします。既定のプロセッサは {% prefspane Processor %} で選びます。文書ごとにプロセッサを上書きすることもできます。

ほかのプロセッサを選ぶ理由になる機能を、ひとつのプロセッサでまとめて使いたい場合は、**Apex** から始めてください。Marked では Apex が統合モードで動作するため、1 つの文書で CommonMark と GitHub Flavored Markdown の書き方に、MultiMarkdown と Kramdown の機能を組み合わせられます。Apex には、構文、引用、索引、関連する出力についての広範な設定オプションもあります。

このページでは、組み込みプロセッサの違いを要約します。構文の詳細は [Apex（ベータ）](Apex.html) と、**ヘルプ → Markdown リファレンス** の参照ページを見てください（例: [MultiMarkdown v5 仕様](MultiMarkdown_v5_Spec.html)、[Kramdown 仕様](Kramdown_Spec.html)、[CommonMark 仕様](CommonMark_Spec.html)、[Discount GFM 仕様](Discount_GFM_Spec.html)）。

---

## Apex（ベータ） [apex]

**最適な用途:** ほとんどの文書。あるプロセッサの構文を手放さずに、別のプロセッサの構文も使いたい場合、Apex が第一の選択です。

W> **Marked における Apex サポートはベータ版です。** 統合が進むにつれて動作が変更される可能性があります。

Apex は **統合 Markdown プロセッサ** です。Marked では、ほかのプロセッサができることをほぼすべて、同時に行います。CommonMark と GitHub Flavored Markdown、MultiMarkdown、Kramdown の機能を一緒に使えます。Marked の中で Apex を別の CommonMark モードや Kramdown モードに切り替えることはありません。

Marked で日常的に使う構文は [Apex（ベータ）](Apex.html) を、上流の完全な文書は [Apex の wiki](https://github.com/ApexMarkdown/apex/wiki) を参照してください。

### 強み [strengths-apex]

- **1 つの文書で複数のフレーバー:** フェンス付きコード、タスクリスト、取り消し線、GFM の表を、脚注、略語、メタデータ、定義リスト、数式、属性リストと並べて使えます。
- **メタデータと引用:** YAML フロントマター、MultiMarkdown 形式の `Key: Value` ヘッダー、Pandoc のタイトルブロックを認識します。値は `[%key]` で挿入できます。引用と参考文献にも対応し、Pandoc の `[@key]` と MultiMarkdown の `[#key]` の両方を使えます。
- **出力の制御:** Kramdown 形式のインライン属性リスト（`{: #id .class}`）、Pandoc 形式の属性（`{#id .class}`）、角括弧のスパン、フェンス付き div。
- **Marked の便利機能:** コールアウト、Critic Markup、目次マーカーがプレビューで動作します。

### 設定 [apex-configuration]

Apex には **広範な設定オプション** があります。Apex が既定のプロセッサのときは、{% prefspane Processor %} から **Apex を設定** を開き、構文機能のオンとオフ、引用ファイル、参考文献スタイル、索引、表、コールアウト、アクセシビリティのオプションを設定します。これらの設定は Apex だけに適用されます。[Apex の設定](Apex_Configuration.html) を参照してください。

`Processor: apex` のようなメタデータで、文書ごとにプロセッサを上書きすることもできます。

### ID と手動の見出し [apex-ids]

- 自動生成される見出し ID は、既定で **小文字とハイフン区切り** の単語です。GitHub と同じ一般的なスタイルです。ほかの ID 形式は、Apex wiki の [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs) ページに記載されています。
- 手動の見出し ID には、MultiMarkdown の末尾形式 `## Headline Text [my-id]`、または `## Headline Text {#my-id}` や `## Headline Text {: #my-id}` のような属性形式を使えます。

### ほかを選ぶ場合 [when-to-pick-something-else-apex]

そのプロセッサだけの狭い動作が必要で、Apex の組み合わせた機能セットを使いたくない場合は、単一フレーバーのプロセッサを選びます。GitHub の現在のパーサーだけに最も近づけたい場合は **CommonMark (GFM)** を使います。拡張の少ないクラシックな Markdown エンジンが必要な場合は **Discount** を使います。

---

## MultiMarkdown (v5) [multimarkdown-v5]

**最適な用途:** 長文、学術文書や技術文書、**メタデータ**、**引用**、**MultiMarkdown 固有** の機能に依存するもの。

Marked には **MultiMarkdown 5** が同梱されています（上流の文書は [MultiMarkdown ユーザーガイド](https://fletcher.github.io/MultiMarkdown-5/) を参照してください）。v6 と v7 の機能には Apex を使います。

### 強み [strengths]

- **物語や参考文献の多い文書:** 脚注、参考文献と引用、表が第一級の機能です。
- **メタデータ:** 標準の MultiMarkdown メタデータブロック（`Key: Value` ヘッダー）に加え、v5 ガイドで説明されている **トランスクルージョン** とその他の MMD の便利機能。
- **メタデータの置換:** メタデータのキーを `[%key]` 形式の置換で本文に挿入できるため、タイトル、著者名、同様の値がヘッダーと同期したままになります。
- **表、画像、相互参照:** MultiMarkdown 5 について文書化された機能に沿っています。

### ID と手動の見出し [ids-and-manual-headings]

- 見出し ID は、**小文字で連結された** スラッグ（スペースなしで単語が続く）になりやすい形に **正規化** されます。
- **手動の見出し ID** では、MultiMarkdown は `## Headline Text [my-id]` の形式を使います（見出しテキストの後の角括弧の識別子）。

### ほかを選ぶ場合 [when-to-pick-something-else]

MultiMarkdown の機能 **と**、GitHub 形式のタスクリストや Kramdown の属性リストを同じ文書で使いたい場合は、**Apex** から始めてください。**GitHub 形式** のタスクリストと、GitHub の現在のパーサーの正確な動作が必要な場合は、**CommonMark (GFM)** を優先します。任意の要素に **細かい HTML のクラスや ID** が必要な場合は、**Kramdown** を検討してください。

---

## Kramdown [kramdown]

**最適な用途:** **HTML 出力を細かく制御** したい文書。独自の **クラス**、**ID**、属性を付けて、CSS が特定のブロックやスパンを対象にできるようにします。

権威あるガイドは [kramdown の構文リファレンス](https://kramdown.gettalong.org/syntax.html) です。

### 強み [strengths-2]

- 日常の Markdown における MultiMarkdown 形式の書き方と **おおむね互換** で、独自の拡張も加えます。
- **インラインおよびブロックの属性リスト (IAL):** 段落、見出し、コードブロック、リンク、画像などに `{: #id .class key="value"}` を付けられます。Jekyll 形式のサイトや独自のスタイルシートに向いています。
- **見出し ID:** kramdown は自動生成の見出し ID を **小文字でハイフン区切り** の単語（例: `my-section-title`）に正規化します。**手動 ID** では、見出しテキストの後に `{#id}` 形式を使います。たとえば Setext では `My Section {#my-section}` のあとに下線、ATX では `# My Section {#my-section}` です（正確な位置と IAL の規則は kramdown の [headers](https://kramdown.gettalong.org/syntax.html#headers) を参照してください）。
- **定義リスト、脚注、スマートタイポグラフィ、数式ブロック:** 「素の」Markdown 以上が必要な出版向けの機能セットです。

### ほかを選ぶ場合 [when-to-pick-something-else-2]

Kramdown の属性リスト **と**、GitHub のタスクリストや MultiMarkdown のメタデータを同じ文書で使いたい場合は、**Apex** から始めてください。**MultiMarkdown だけ** のメタデータ置換（`[%key]`）や、MMD 固有の引用の流れに依存している場合は、**MultiMarkdown** のほうが合うことがあります。オンラインの GitHub と一致させる必要がある **README やリポジトリ文書** では、通常 **CommonMark (GFM)** のほうが近いです。

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**最適な用途:** **GitHub の現在の Markdown 動作** にできるだけ合わせたい **README ファイル**、**issue や PR の説明**、**プロジェクト文書**。

Marked は **GFM** 向けのエンジン（cmark-gfm）を使います。正式な仕様は、[CommonMark](https://commonmark.org/) の上に構築された [GitHub Flavored Markdown Spec](https://github.github.com/gfm/) です。

### 強み [strengths-3]

- **GitHub に最も近い:** 表、取り消し線、タスクリスト項目、言語タグ付きのフェンスコードブロック、自動リンクが、現在の GitHub の表示のように動作します。
- **曖昧さの少ない解析:** CommonMark はブロックとインラインの優先順位、およびリストの規則を正確に定義します。一部の境界的なケースでは「クラシックな」Markdown.pl の動作より厳格ですが、規則を覚えれば **より予測しやすく** なります。
- **折り返した文章に実用的:** 段落とリストの規則は、強制改行した文章でもうまく動くように作られています（遅延継続とリストについての仕様の節を参照してください）。

### 見出し ID [header-ids]

自動生成される見出しアンカーは、通常 **小文字でハイフン区切り** で、一般的な GitHub 形式のスラッグと一致します。

### ほかを選ぶ場合 [when-to-pick-something-else-3]

GitHub 形式の Markdown **と**、MultiMarkdown のメタデータ、引用、Kramdown の属性リストを使いたい場合は、**Apex** から始めてください。GFM だけでは、それらの流れは再現できません。書籍、論文、大量のメタデータには、必要に応じて **MultiMarkdown** または **Kramdown** を使います。

---

## Discount [discount]

**最適な用途:** **クラシックな Markdown** と **古い GitHub 形式** の機能セットに沿う、**高速な C 製** プロセッサ。CommonMark の規則全体を使わずに、**元の Markdown** に近い動作と、表、脚注、関連する拡張が必要なときに役立ちます。

プロジェクトのサイト: [Discount](https://www.pell.portland.or.us/~orc/Code/discount/)。

### 強み [strengths-4]

- **PHP Markdown Extra 形式の表** と多くの拡張（脚注、有効な場合のフェンスコードなど。Marked が有効にしている内容は、Marked の [Discount GFM 仕様](Discount_GFM_Spec.html) を参照してください）。
- 上流の Discount にある **任意の「GitHub」拡張**（適切なフラグでビルドした場合のチェックボックスリストなど）。Marked が同梱する組み合わせは、Discount の仕様ページに記載されています。
- Discount のサイトで説明されている **SmartyPants 形式のタイポグラフィ** とその他の便利機能（ただし、同梱のプロセッサはいずれもタイポグラフィ機能を備えています）。
- 完全な CommonMark テストスイートより、実用的な拡張を加えた **John Gruber の Markdown** に思想的に近いです。

### ほかを選ぶ場合 [when-to-pick-something-else-4]

クラシックな Markdown に、ほかのプロセッサのより広い機能セットを加えたい場合は、**Apex** から始めてください。**今日の github.com と細部まで一致** させたい場合は、**CommonMark (GFM)** を優先します。**MultiMarkdown のメタデータと引用** には、**MultiMarkdown** を使います。

---

## 簡単な比較 [quick-comparison]

| 項目 | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **主な用途** | 混在した文書向けの 1 つのプロセッサ | 散文、論文、書籍 | スタイル付き HTML、Jekyll のようなサイト | README、GitHub のような文書 | クラシック MD + 拡張 |
| **引用 / メタデータ** | 強い。MMD と Pandoc の形式を含む | 強い | 別の構文で対応 | なし | なし |
| **手動の見出し ID の形式** | `## Title [id]`、`{#id}`、`{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | 仕様と GitHub のスラッグ規則 | なし |
| **自動の見出し ID** | 既定では小文字のハイフン区切り | 小文字の連結 | 小文字のハイフン区切り | 小文字のハイフン区切り | 小文字のハイフン区切り |
| **追加の属性（クラス/ID）** | IAL、スパン、フェンス付き div | 限られた MMD の仕組み | **IAL**。非常に強い | 限定的 | 限定的 |
| **設定** | 広範な Apex のオプション | Marked のプロセッサ設定 | Marked のプロセッサ設定 | Marked のプロセッサ設定 | Marked のプロセッサ設定 |

---

## 関連項目 [see-also]

- [Apex（ベータ）](Apex.html): Marked で使う統合プロセッサの構文
- [Apex の設定](Apex_Configuration.html): 構文、引用、索引など、Apex のオプション
- [設定: プロセッサー](Settings_Processor.html): 既定のプロセッサと関連オプション
- [Markdown Dingus](Markdown_Dingus.html): Marked でプロセッサを並べて試す
- [カスタムプロセッサ](Custom_Processor.html): 必要なときに独自のツールチェーンを組み込む
