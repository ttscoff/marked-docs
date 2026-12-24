# <%= @title %>

Marked peut prévisualiser le même fichier avec plusieurs processeurs Markdown intégrés. Chacun fait des compromis différents entre le **flux de rédaction** (livres, blogs, README GitHub) et le **contrôle de la sortie** (ID, classes, métadonnées). Vous choisissez la valeur par défaut dans {% prefspane Processor %} ; vous pouvez aussi remplacer le processeur pour un document donné.

Si vous voulez un seul processeur qui couvre les fonctions pour lesquelles on choisit d'habitude les autres, commencez par **Apex**. Dans Marked, il fonctionne en mode unifié : un même document peut donc utiliser les habitudes de CommonMark et de GitHub Flavored Markdown avec les fonctions de MultiMarkdown et de Kramdown. Apex dispose aussi d'options de configuration étendues pour la syntaxe, les citations, les index et la sortie associée.

Cette page résume les différences entre les processeurs intégrés. Pour les détails de syntaxe, voir [Apex (bêta)](Apex.html) et les pages de référence sous **Aide → Référence Markdown** (par exemple [Spécification MultiMarkdown v5](MultiMarkdown_v5_Spec.html), [Spécification Kramdown](Kramdown_Spec.html), [Spécification CommonMark](CommonMark_Spec.html), [Spécification Discount GFM](Discount_GFM_Spec.html)).

---

## Apex (bêta) [apex]

**Idéal pour :** la plupart des documents. Apex est le premier choix lorsque vous ne voulez pas abandonner la syntaxe d'un processeur pour utiliser celle d'un autre.

W> **La prise en charge d'Apex dans Marked est en version bêta.** Le comportement peut évoluer à mesure que l'intégration arrive à maturité.

Apex est un **processeur Markdown unifié**. Dans Marked, il fait pratiquement tout ce que font les autres processeurs, en même temps : CommonMark et GitHub Flavored Markdown, MultiMarkdown et les fonctions de Kramdown sont disponibles ensemble. Dans Marked, vous ne basculez pas Apex vers un mode CommonMark ou un mode Kramdown séparé.

Voir [Apex (bêta)](Apex.html) pour la syntaxe que Marked utilise au quotidien, et le [wiki Apex](https://github.com/ApexMarkdown/apex/wiki) pour la documentation complète du projet d'origine.

### Avantages [strengths-apex]

- **Un document, plusieurs variantes :** le code délimité, les listes de tâches, le barré et les tableaux GFM cohabitent avec les notes de bas de page, les abréviations, les métadonnées, les listes de définitions, les maths et les listes d'attributs.
- **Métadonnées et citations :** le front matter YAML, les en-têtes MultiMarkdown `Key: Value` et les blocs de titre Pandoc sont reconnus. Les valeurs peuvent être insérées avec `[%key]`. Les citations et les bibliographies sont prises en charge, y compris les styles Pandoc `[@key]` et MultiMarkdown `[#key]`.
- **Contrôle de la sortie :** listes d'attributs en ligne de style Kramdown (`{: #id .class}`), attributs de style Pandoc (`{#id .class}`), spans entre crochets et divs délimités.
- **Commodités de Marked :** les callouts, Critic Markup et les marqueurs de table des matières fonctionnent dans l'aperçu.

### Configuration [apex-configuration]

Apex dispose d'**options de configuration étendues**. Lorsque Apex est le processeur par défaut, ouvrez **Configurer Apex** depuis {% prefspane Processor %} pour activer ou désactiver des fonctions de syntaxe et pour définir les fichiers de citations, le style de bibliographie, les index, les tableaux, les callouts et les options d'accessibilité. Ces réglages ne s'appliquent qu'à Apex. Voir [Configuration d'Apex](Apex_Configuration.html).

Vous pouvez aussi remplacer le processeur pour un document donné avec des métadonnées telles que `Processor: apex`.

### ID et titres manuels [apex-ids]

- Les ID de titre générés automatiquement sont, par défaut, des mots **en minuscules séparés par des traits d'union**, le même style général que GitHub. Les autres formats d'ID sont documentés sur la page wiki Apex consacrée aux [Header IDs](https://github.com/ApexMarkdown/apex/wiki/Header-IDs).
- Les ID de titre manuels peuvent utiliser la forme finale de MultiMarkdown, `## Headline Text [my-id]`, ou des formes d'attribut telles que `## Headline Text {#my-id}` et `## Headline Text {: #my-id}`.

### Quand choisir autre chose [when-to-pick-something-else-apex]

Choisissez un processeur à variante unique lorsque vous avez besoin de son comportement plus étroit et que vous ne voulez pas le jeu de fonctions combiné d'Apex. Pour la correspondance la plus proche avec l'analyseur actuel de GitHub seul, utilisez **CommonMark (GFM)**. Pour un moteur Markdown classique avec un jeu d'extensions plus réduit, utilisez **Discount**.

---

## MultiMarkdown (v5) [multimarkdown-v5]

**Idéal pour :** la prose longue, la rédaction académique ou technique, et tout ce qui repose sur des **métadonnées**, des **citations** et des fonctionnalités **spécifiques à MultiMarkdown**.

Marked embarque **MultiMarkdown 5** (voir le [guide utilisateur MultiMarkdown](https://fletcher.github.io/MultiMarkdown-5/) pour la documentation d'origine). Pour les fonctions de v6 et v7, utilisez Apex.

### Avantages [strengths]

- **Documents narratifs ou riches en références :** les notes de bas de page, la bibliographie et les citations, et les tableaux sont traités en priorité.
- **Métadonnées :** blocs de métadonnées MultiMarkdown standard (en-têtes `Key: Value`), plus la **transclusion** et d'autres commodités MMD décrites dans le guide v5.
- **Substitution de métadonnées :** les clés des métadonnées peuvent être insérées dans le corps du texte via un remplacement de type `[%key]`, afin que les titres, noms d'auteur et valeurs similaires restent synchronisés avec l'en-tête.
- **Tableaux, images et références croisées :** conformes aux fonctionnalités documentées pour MultiMarkdown 5.

### ID et titres manuels [ids-and-manual-headings]

- Les ID de titre sont **normalisés** de façon à produire généralement des slugs **en minuscules et concaténés** (pas d'espaces, les mots sont accolés).
- Pour les **ID de titre manuels**, MultiMarkdown utilise la forme `## Headline Text [my-id]` (l'identifiant entre crochets après le texte du titre).

### Quand choisir autre chose [when-to-pick-something-else]

Si vous voulez les fonctions de MultiMarkdown **et** des listes de tâches façon GitHub ou des listes d'attributs Kramdown dans le même document, commencez par **Apex**. Si vous avez besoin de listes de tâches **façon GitHub** et du comportement exact de l'analyseur actuel de GitHub, préférez **CommonMark (GFM)**. Si vous avez besoin de **classes et ID HTML précis** sur des éléments arbitraires, envisagez **Kramdown**.

---

## Kramdown [kramdown]

**Idéal pour :** des documents pour lesquels vous voulez **un contrôle précis de la sortie HTML** : **classes**, **ID** et attributs personnalisés, afin que votre CSS puisse cibler des blocs et des portions précises.

La [référence de syntaxe kramdown](https://kramdown.gettalong.org/syntax.html) fait autorité.

### Avantages [strengths-2]

- **Globalement compatible** avec les habitudes de style MultiMarkdown pour un usage Markdown courant, tout en ajoutant ses propres extensions.
- **Listes d'attributs en ligne et de bloc (IAL) :** associez `{: #id .class key="value"}` à des paragraphes, titres, blocs de code, liens, images, et plus encore. Idéal pour les sites de type Jekyll et les feuilles de style personnalisées.
- **ID de titre :** kramdown normalise les ID de titre générés automatiquement en mots **en minuscules, séparés par des traits d'union** (par exemple `my-section-title`). Pour les **ID manuels**, utilisez la forme `{#id}` après le texte du titre, par exemple en Setext : `My Section {#my-section}` puis la ligne de soulignement, ou en ATX : `# My Section {#my-section}` (voir la section [headers](https://kramdown.gettalong.org/syntax.html#headers) de kramdown pour le placement exact et les règles IAL).
- **Listes de définitions, notes de bas de page, typographie intelligente, blocs mathématiques :** riche ensemble de fonctionnalités pour les pipelines de publication qui nécessitent plus qu'un simple Markdown.

### Quand choisir autre chose [when-to-pick-something-else-2]

Si vous voulez les listes d'attributs de Kramdown **et** des listes de tâches GitHub ou des métadonnées MultiMarkdown dans le même document, commencez par **Apex**. Si vous dépendez de la substitution de métadonnées **propre à MultiMarkdown** (`[%key]`) ou de flux de citation spécifiques à MMD, **MultiMarkdown** conviendra probablement mieux. Pour les **README et docs de dépôt** qui doivent correspondre à GitHub en ligne, **CommonMark (GFM)** est généralement plus proche.

---

## CommonMark (GitHub Flavored Markdown / cmark-gfm) [commonmark-github-flavored-markdown-cmark-gfm]

**Idéal pour :** **fichiers README**, **descriptions d'issues ou de PR** et **documentation de projet** qui doivent correspondre le plus étroitement possible au **comportement Markdown actuel de GitHub**.

Marked utilise un moteur orienté **GFM** (cmark-gfm). La spécification formelle est la [GitHub Flavored Markdown Spec](https://github.github.com/gfm/), construite sur [CommonMark](https://commonmark.org/).

### Avantages [strengths-3]

- **Correspondance la plus proche de GitHub :** les tableaux, les barrés, les éléments de liste de tâches, les blocs de code clôturés avec des étiquettes de langue et les liens automatiques se comportent comme le rendu GitHub moderne.
- **Analyse sans ambiguïté :** CommonMark définit précisément la préséance bloc/inline et les règles de liste. Il est plus strict dans certains cas limites que le comportement Markdown.pl « classique », mais **plus prévisible** une fois les règles apprises.
- **Pratique pour le texte à retour à la ligne manuel :** les règles de paragraphe et de liste sont conçues pour bien se comporter avec une prose à retour à la ligne forcé (voir les sections de la spécification sur les continuations paresseuses et les listes).

### ID des titres [header-ids]

Les ancres de titre générées automatiquement sont généralement **en minuscules et séparées par des traits d'union**, conformément au slugging courant de style GitHub.

### Quand choisir autre chose [when-to-pick-something-else-3]

Si vous voulez du Markdown façon GitHub **et** des métadonnées MultiMarkdown, des citations ou des listes d'attributs Kramdown, commencez par **Apex**. GFM seul ne reproduit pas ces flux. Pour les livres, les thèses ou les métadonnées importantes, utilisez **MultiMarkdown** ou **Kramdown** selon le cas.

---

## Discount [discount]

**Idéal pour :** un processeur **rapide, écrit en C**, qui suit le **Markdown classique** et un ensemble de fonctionnalités **GitHub plus ancien**. Utile lorsque vous voulez un comportement plus proche du **Markdown original**, plus des tableaux, des notes de bas de page et des extensions associées, sans le livre de règles complet de CommonMark.

Site du projet : [Discount](https://www.pell.portland.or.us/~orc/Code/discount/).

### Avantages [strengths-4]

- **Tableaux de style PHP Markdown Extra** et de nombreuses extensions (notes de bas de page, blocs de code délimités si activés, etc. ; voir la [spécification Discount GFM](Discount_GFM_Spec.html) de Marked pour savoir ce que Marked active).
- **Extras « GitHub » optionnels** dans la version amont de Discount (par exemple les listes à cases à cocher, lorsqu'elles sont compilées avec les bons indicateurs) ; Marked documente la combinaison qu'il embarque dans la page des spécifications Discount.
- **Typographie de style SmartyPants** et autres commodités décrites sur le site Discount (bien que tous les processeurs inclus offrent en fait des fonctionnalités de typographie).
- Philosophiquement proche du **Markdown de John Gruber**, avec des extensions pratiques en plus, plutôt que la suite de tests complète de CommonMark.

### Quand choisir autre chose [when-to-pick-something-else-4]

Si vous voulez le Markdown classique plus le jeu de fonctions plus large des autres processeurs, commencez par **Apex**. Pour une **parité au pixel près avec le github.com d'aujourd'hui**, préférez **CommonMark (GFM)**. Pour les **métadonnées et citations MultiMarkdown**, utilisez **MultiMarkdown**.

---

## Comparaison rapide [quick-comparison]

| Critère | Apex | MultiMarkdown | Kramdown | CommonMark (GFM) | Discount |
|--------|------|---------------|--------|------------------|----------|
| **Usage principal** | Un processeur pour les documents mixtes | Prose, articles, livres | HTML stylisé, sites de type Jekyll | README, docs façon GitHub | Markdown classique + extensions |
| **Citations / métadonnées** | Fortes, y compris les styles MMD et Pandoc | Fortes | Via une autre syntaxe | Non | Non |
| **Style d'ID de titre manuel** | `## Title [id]`, `{#id}`, `{: #id }` | `## Title [id]` | `## Title {: #id }` (IAL) | Règles de slug de la spec et de GitHub | Aucun |
| **ID de titre automatiques** | Minuscules séparées par des traits d'union, par défaut | Minuscules concaténées | Minuscules séparées par des traits d'union | Minuscules séparées par des traits d'union | Minuscules séparées par des traits d'union |
| **Attributs supplémentaires (classes/ID)** | IAL, spans et divs délimités | Mécanismes MMD limités | **IAL**, très solides | Limités | Limités |
| **Configuration** | Options Apex étendues | Réglages du processeur de Marked | Réglages du processeur de Marked | Réglages du processeur de Marked | Réglages du processeur de Marked |

---

## Voir aussi [see-also]

- [Apex (bêta)](Apex.html) : syntaxe du processeur unifié utilisé dans Marked
- [Configuration d'Apex](Apex_Configuration.html) : options de syntaxe, de citations, d'index et autres options Apex
- [Paramètres : Processeur](Settings_Processor.html) : processeur par défaut et options associées
- [Markdown Dingus](Markdown_Dingus.html) : essayez les processeurs côte à côte dans Marked
- [Processeur personnalisé](Custom_Processor.html) : branchez votre propre chaîne d'outils si nécessaire
