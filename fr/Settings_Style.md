Options dans le {% prefspane Style %} :

![Settings: Style][1]

[1]: images/screenshots/preferences-Style.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Styles [styles]

Style par défaut
: Le style sélectionné ici sera chargé pour toutes les nouvelles fenêtres, à moins qu'un [style spécifique au document ne soit indiqué dans les métadonnées](Per-Document_Settings.html) (par exemple « Marked Style: Grump »).

Default preview font size (px)
: Un champ vide utilise la taille du style. Un nombre positif définit la taille de police racine de l'aperçu en pixels CSS. Les images conservent la même taille. L'export et l'impression n'utilisent pas cette taille.

Gérer les styles
: Ouvre la fenêtre du [Gestionnaire de styles](Style_Manager.html). Ajoutez des fichiers CSS depuis votre disque pour les faire apparaître dans les menus du sélecteur de style. Utilisez le bouton `Add New Style` ou faites glisser des fichiers CSS vers cette fenêtre. Faites glisser pour réorganiser, et utilisez les cases à cocher pour activer ou désactiver les styles.

Plus de thèmes
: Ouvre la galerie de thèmes en ligne pour parcourir et installer des styles supplémentaires.

Suivre les modifications CSS
: Lorsque cette option est activée, Marked surveille les modifications sur le disque du style actuel, ce qui facilite l'édition de styles personnalisés et le développement web.

CSS supplémentaire
: Le CSS ajouté ici est ajouté à la suite de la feuille de style normale pour chaque thème. Il s'agit d'une superposition partielle, pas d'un thème complet de remplacement.
: Marked réécrit les sélecteurs de ce champ (par exemple, les règles d'impression doivent utiliser `body.mkprinting #wrapper …`). Il n'y a aucune limite de taille ni contrôle de validité --- voir [Créer du CSS personnalisé](Writing_Custom_CSS.html#additional-css-settings).
: Cela s'applique à tous les documents et à tous les styles, y compris à l'export HTML lorsque les styles sont inclus. Si vous souhaitez appliquer du CSS personnalisé aux documents selon certaines conditions, utilisez les Règles personnalisées sous {% prefspane Processor %}.

### Maths et Code [math-and-code]

Coloration syntaxique
: Active la [coloration syntaxique](Syntax_Highlighting.html) highlight.js pour les blocs de code.

Thème pour la coloration syntaxique
: Le thème utilisé pour les blocs de code avec coloration syntaxique. Disponible lorsque **Coloration syntaxique** est activée.

Seulement si la langue est spécifiée
: La coloration syntaxique ne s'appliquera qu'aux blocs de code en clôture avec un langage spécifié.

Afficher les numéros de ligne dans les blocs de code
: Lorsque la coloration syntaxique est activée, affiche les numéros de ligne sur les blocs en surbrillance (avec des remplacements `linenums` / `nolinenums` par bloc).

MathJax
: Charge [MathJax](MathJax.html) pour afficher les équations MathML.

Source MathJax
: Choisissez **Locale** (intégré) ou **CDN**. Disponible lorsque **MathJax** est activé.

KaTeX
: Charge [KaTeX](MathJax.html#katex) comme alternative à MathJax. Un seul des deux peut être sélectionné à la fois.

Numéro des équations
: Le cas échéant, Marked ajoute des numéros de figure aux équations affichées.

Équations numériques sur
: Choisissez **Gauche** ou **Droite** pour la numérotation. Disponible lorsque **Numéro des équations** est activé.

AMS uniquement
: Si vous utilisez MathJax, ne numérote que les équations AMS. Disponible lorsque **Numéro des équations** est activé.

Configuration MathJax avancée (JSON)
: Cliquez sur **Configuration avancée** pour ouvrir une feuille de configuration MathJax personnalisée. Voir [MathJax](MathJax.html).

Pan and zoom diagrams
: Lorsque des diagrammes Mermaid sont présents, active le zoom avec {% kbd cmd %}-défilement et le déplacement en cliquant-glissant.

Afficher le SVG délimité
: Dessine les blocs de code ```svg comme des images. Désactivez cette option pour afficher le code source SVG.

### Mise en page et typographie [layout-and-typography]

Styliser les blocs verbatim (code) comme de la poésie
: Si cette option est cochée, le code indenté par tabulation, en bloc ou inclus est affiché comme de la poésie plutôt que comme un bloc de code (pas de coloration syntaxique, avec une mise en forme spéciale selon le thème).

Autoriser les thèmes à renvoyer le texte à la ligne dans des blocs de code
: Si cette option est cochée, les thèmes sont autorisés à provoquer un retour à la ligne dans les blocs `pre>code`. Si elle est décochée, le débordement horizontal donnera toujours lieu à un défilement.

Toujours renvoyer le code à la ligne
: Force les blocs de code à revenir à la ligne quels que soient les réglages du thème (remplace le comportement de retour à la ligne défini par le thème).

Détecter et styliser le texte RTL
: Détecte la langue de chaque élément du document et applique le style approprié pour l'écriture de droite à gauche.

Activer le plan pour les extensions
: Active automatiquement le mode Plan pour les fichiers ayant les extensions listées.

Utiliser le style APA
: Utilise des plans au style APA au lieu du format décimal par défaut.

Entourer les marqueurs de note de bas de page par des crochets
: Si cette option est cochée, utilise le format MultiMarkdown par défaut pour les marqueurs de notes de bas de page ([1]). Décochez pour retirer les crochets.

Génère des guillemets et des signes de ponctuation typographiquement corrects
: Utilise SmartyPants pour les guillemets typographiques, la conversion des points de suspension et d'autres fonctions typographiques (MultiMarkdown).

Empêcher les veuves dans les titres et les paragraphes
: Force une espace insécable entre les deux derniers mots des titres et des paragraphes pour éviter qu'un mot isolé ne passe seul à la ligne.

Césure automatique dans les paragraphes
: Autorise la coupure automatique des mots par césure.

Limiter la largeur du texte dans Aperçu à
: Définit une largeur maximale pour le corps de l'aperçu.

Largeur maximale du texte (pixels)
: La largeur du corps de l'aperçu, en pixels, lorsque **Limiter la largeur du texte dans Aperçu à** est activé.
