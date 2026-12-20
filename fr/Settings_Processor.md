# <%= @title %>

Options du panneau de préférences {% prefspane Processor %} :

![Paramètres : Processeur][1]

[1]: images/screenshots/preferences-Processor.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Traiter Markdown avec [process-markdown-with]

Traiter Markdown avec
: Le processeur CommonMark est préférable pour les utilisateurs de GitHub, MultiMarkdown est idéal pour les rédacteurs, et Discount et Kramdown ont des usages spécialisés. **Apex (béta)** couvre les fonctions pour lesquelles on choisit d'habitude CommonMark, GitHub Flavored Markdown, MultiMarkdown ou Kramdown. Voir [Apex (bêta)](Apex.html). Marked compense certaines différences de syntaxe. Voir __Aide->Référence Markdown__ pour plus d'informations.

Options Apex
: Lorsque **Apex (béta)** est le processeur par défaut, cliquez sur **Configurer Apex** pour définir la syntaxe, les fichiers de citations et les options d'index. Voir [Configuration d'Apex](Apex_Configuration.html).

Règles personnalisées
: Cliquez sur le bouton Règles personnalisées pour ouvrir l'éditeur de règles, où vous pouvez définir différents processeurs et transformations de document à exécuter selon des critères de correspondance. Voir [Processeur personnalisé](Custom_Processor.html) pour plus de détails.

Accès complet au disque
: Cliquez sur **Autoriser** pour accorder à Marked la permission de lire des fichiers en dehors de son bac à sable lors de l'utilisation de processeurs personnalisés ou d'autres fonctionnalités nécessitant un accès étendu aux fichiers.

Pour explorer les différences entre les processeurs, consultez le [Markdown Dingus](Markdown_Dingus.html).

### HTML [html]

Générer des identifiants sur les titres
: Génère des ID d'en-tête à partir du contenu des balises h1 à h6.

Utiliser des identifiants de notes de bas de page aléatoires
: Génère des ID de notes de bas de page aléatoires pour éviter les conflits lorsque plusieurs documents sont affichés sur une même page.

Traiter le Markdown à l'intérieur du HTML
: Par défaut, le Markdown à l'intérieur de balises HTML est généralement ignoré. Cette option force Marked à continuer de le traiter au sein des éléments de bloc. Notez que certaines balises peuvent poser problème.

### Rendu [rendering]

Conserver les sauts de lignes dans les paragraphes
: Respecte les sauts de ligne dans le texte des paragraphes, en les remplaçant par des sauts forcés plutôt qu'en les concaténant à la ligne précédente.

Afficher les cases à cocher GitHub
: Rend `- [ ]` et `- [x]` pour créer des cases à cocher dans les listes. Les cases à cocher sont affichées dans l'aperçu mais ne sont pas fonctionnelles dans Marked.

Rendre les :emoji:  GitHub
: Rend les codes courts `:nom:` sous forme d'émojis façon GitHub dans l'aperçu.

\#Le texte est une balise
: Permet d'interpréter les hashtags (un `#` immédiatement suivi de texte, sans espace) comme des balises plutôt que comme des titres. Cette fonctionnalité est activée par défaut pour les utilisateurs de Bear.

Balises de style
: Lorsque **#Le texte est une balise** est activé, affiche les balises reconnues avec un style en capsule. Les balises peuvent être affichées ou masquées depuis {% appmenu {{gear}}, Proofing, Show Comments %}.

![#Le texte est une balise activé][textistag]

[textistag]: images/textistag.jpg @2x width=896px height=274px class=center

Rend ==mettre en surbrillance== et ~~supprimer~~
: Si cette option est activée, le texte `==surlignage==` sera rendu avec une balise HTML `<mark>`, qui apparaîtra en surbrillance jaune sauf modification par un style. De plus, la syntaxe `~~suppression~~` sera rendue avec une balise `<del>`.

Rendre au format CriticMarkup
: Si cette option est activée, la syntaxe `==surlignage==` et `~~suppression~~` sera convertie en CriticMarkup, qui peut alors être affichée dans les vues originale, balisée et éditée. Disponible lorsque **Rend ==mettre en surbrillance== et ~~supprimer~~** est activé.

Rendre le ~texte~ sous forme de trait de soulignement
: Si cette option est activée, `~texte~` entouré de tildes simples sera affiché souligné. Cela entre en conflit avec la syntaxe MultiMarkdown pour l'indice, et est désactivé par défaut.

Traitez +++ comme des sauts de page
: Lorsqu'elle est activée, une ligne de trois caractères `+` ou plus est traitée comme un saut de page (identique à `<!--BREAK-->`). Compatible avec iA Writer. Désactivé par défaut.

Convertir // les lignes en commentaires
: Lorsque cette option est activée, les lignes commençant par `//` sont converties en commentaires CriticMarkup. Compatible avec iA Writer. Désactivé par défaut.

Supprimer les annotations iA Writer
: Si l'option est activée, Marked retire le bloc d'annotations iA Writer à la fin du fichier avant l'aperçu. Ce bloc est une ligne `Annotations:` contenant un hachage SHA-256, puis des lignes de plages `@nom` et `&nom`, souvent précédées d'un `---` seul. Désactivé par défaut. Si du texte ordinaire suit la ligne `Annotations:`, le fichier n'est pas modifié.

Compatibilité iA Writer
: Lorsque cette option est activée, Marked prend en charge les blocs de contenu d'iA Writer. Une ligne qui commence par `/` suivi d'un chemin de fichier (jusqu'à trois espaces en tête autorisés) inclut ce fichier : les fichiers texte et Markdown sont insérés, les fichiers de code deviennent des blocs de code, et les images sont affichées. Un titre facultatif peut suivre le chemin entre guillemets ou entre parenthèses. Une ligne ne contenant que l'URL d'une image affiche l'image. Les lignes situées dans des blocs de code délimités et des blocs `<pre>` ne sont jamais converties. Désactivez cette option si des lignes commençant par un chemin sont remplacées de façon inattendue. Activée par défaut.
