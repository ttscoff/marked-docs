# <%= @title %>

Options dans le {% prefspane Export %} :

(Voir [Exportation](Exporting.html) pour plus d'informations)

![Réglages : Exportation][1]

[1]: images/screenshots/preferences-Export.jpg @2x width=920px height=1031px class=preferencepane-scroll

### Profils d'exportation [export-profile]

Profil d'export
: Choisissez un profil enregistré dans le menu. Les profils conservent un jeu complet de préférences d'exportation pour passer d'un flux à l'autre (par exemple PDF d'impression ou HTML web). Le profil actuel est mis à jour quand les réglages changent. Voir [Profils d'exportation](Exporting.html#export-profiles).

Nouveau
: Crée un nouveau profil à partir des réglages actuels.

Gérer
: Ouvre le gestionnaire de profils pour renommer, dupliquer ou supprimer des profils.

### Impression et PDF [printpdf]

Désactiver les liens/surlignages pour les PDF/l'impression'
: Retire la mise en forme (soulignement et couleur) des liens à l'impression.

Inclure l'URL comme annotation de texte
: À l'impression ou à l'export PDF, l'URL d'un lien apparaît après le texte lié.

Intégrer les images lors de la copie de HTML
: Si cette option est activée, la copie de HTML dans le presse-papiers recherche les images locales et les encode en Base64 comme URL de données dans le code.

Imprimer les couleurs et les images d’arrière-plan
: Par défaut, Marked imprime ou exporte avec un fond blanc. Activez cette option pour inclure les couleurs et images d'arrière-plan des styles personnalisés.

Inclure les surlignages du mode lecture
: Inclure par défaut les surlignages de lecture enregistrés lors de l'impression ou de l'enregistrement en PDF.

Afficher les commentaires dans Print/PDF
: Inclut les commentaires CriticMarkup, Scrivener, Word et Fountain comme texte surligné à l'impression ou à l'export PDF. Les notes de bas de page figurent déjà dans le document et ne changent pas.

Empêcher les titres orphelins
: Empêche le titre de la section suivante de rester en bas de page sans le contenu qui le suit.

Utiliser le premier H1 comme titre par défault
: Avec des apps comme Bear ou l'aperçu en flux, cette option permet de remplacer le nom de fichier par le contenu du premier H1. Si des métadonnées « title » sont indiquées, elles ont toujours la priorité.

Ajouter un titre à la section des références
: Insère ce titre avant la liste des références lorsque le document n'en a pas déjà un.

Titre
: Texte du titre de la liste des références. La valeur par défaut est Références. Ce champ est disponible lorsque **Ajouter un titre à la section des références** est activé.

Notes avant les références
: Garde les notes au-dessus de la liste des références. Désactivé, la liste vient d'abord et les notes ensuite. Cela s'applique lorsque Apex place la liste automatiquement. L'option est indisponible tant que **Notes de bas de page en bas de page** est activé.

Notes de bas de page en bas de page
: Place les notes en bas de la page où elles apparaissent, plutôt qu'à la fin du document. Le PDF paginé et le mode livre utilisent ce placement. Tant que l'option est active, **Notes avant les références** et **Avant les notes de bas de page** sont indisponibles.

Taille de police personnalisée pour l'exportation/impression
: Si cette option est activée, tout le texte est mis à l'échelle selon la taille en points choisie (la base par défaut est 10 points).

Taille de police personnalisée pour l'exportation/impression
: Taille en points utilisée lorsque **Taille de police personnalisée pour l'exportation/impression** est activée. La plage va de 8 à 24.

### Table des matières [table-of-contents]

Imprimer la table des matières
: Inclut une table des matières automatique à l'impression ou dans le PDF.

Saut de page après
: Passe à une nouvelle page après une table des matières insérée. Disponible lorsque **Imprimer la table des matières** est activé.

Marqueur de niveau H1 de la TdM
: Choisit le marqueur de liste des entrées H1 de la table des matières. **Marqueur de niveau H2 de la TdM** jusqu'à **Marqueur de niveau H6 de la TdM** règlent le marqueur de chaque niveau plus profond. Les niveaux après H6 utilisent le marqueur H6.

### Définit les marges d'impression (précisées en points) [margins]

Marge supérieure
: Marge d'impression supérieure, en points. **Marge inférieure**, **Marge gauche** et **Marge droite** règlent les trois autres côtés.

### En-têtes et pieds de page : [headers-and-footers]

Configurez la police, le logo, les champs d'en-tête et de pied de page, les formats de date et d'heure, l'inclusion sur la première page, le décalage de numérotation et les bordures. Les espaces réservés comprennent `%title`, `%logo`, `%page`, `%total`, `%date`, `%time`, `%h1`, `%h2` et d'autres.

Voir [En-têtes et pieds de page](Exporting.html#headers-and-footers) dans [Exportation](Exporting.html) pour la référence des espaces réservés et des exemples. Voir [Formats de date et d'heure](Exporting.html#dateandtimeformats) pour les codes de `%date` et `%time`.

Fonte:
: Police des en-têtes et pieds de page.

Taille de la police des en-tête/pied de page
: Taille en points du texte d'en-tête et de pied de page.

En-tête à gauche
: Texte ou espaces réservés du côté gauche de l'en-tête. **En-tête au centre** et **En-tête à droite** règlent les autres champs d'en-tête. **Pied de page à gauche**, **Pied de page au centre** et **Pied de page à droite** règlent les champs de pied de page.

Format des dates
: Chaîne de format de type strftime pour `%date` dans les en-têtes et pieds de page. La valeur par défaut est `%m-%d-%Y`. Voir [Formats de date et d'heure](Exporting.html#dateandtimeformats).

Format des heures
: Chaîne de format de type strftime pour `%time` dans les en-têtes et pieds de page. La valeur par défaut est `%I:%M %p`. Voir [Formats de date et d'heure](Exporting.html#dateandtimeformats).

En-tête sur la première page
: Si la case est décochée, la première page n'imprime pas d'en-tête.

Pied de page sur la première page
: Si la case est décochée, la première page n'imprime pas de pied de page.

Décalage de la numérotation des pages :
: Ajuste le numéro auquel la numérotation commence. Par exemple, si la table des matières est sur la première page et que vous voulez que la numérotation commence à la deuxième, réglez le décalage sur -1. La page 2 devient la page 1 et le total des pages est ajusté.

Bordure en-dessous de l'en-tête
: Imprime une ligne horizontale sous l'en-tête.

Bordure au-dessus du pied de page
: Imprime une ligne horizontale au-dessus du pied de page.

Logo:
: Chemin de l'image utilisée pour `%logo` dans un en-tête ou un pied de page.

**Rétablir les formats par défaut** se trouve dans la fenêtre d'export PDF, sous En-têtes et pieds de page. Le bouton remet les chaînes de date et d'heure à `%m-%d-%Y` et `%I:%M %p`.

### Sauts de page : [page-breaks]

Remplacer les règles horizontales par des sauts de page
: Transforme les règles horizontales du document en sauts de page. Cela force aussi les notes sur une nouvelle page.

Avant les notes de bas de page
: Place les notes, s'il y en a, sur leur propre page à la fin du document imprimé. Indisponible tant que **Notes de bas de page en bas de page** est activé.

Avant les citations
: Commence la liste des références sur une nouvelle page. Un titre juste au-dessus reste avec la liste.

Avant les H1
: Utilise les titres de niveau 1 comme séparateurs de section, en les commençant toujours sur une nouvelle page.

Avant les H2
: Utilise les titres de niveau 2 comme séparateurs de section, en les commençant toujours sur une nouvelle page.

Exclure le premier H1
: Ignore le premier titre de niveau un du document lorsque les H1 servent de sauts de page. Cette case apparaît lorsque **Avant les H1** est activé.

Afficher les sauts de page dans l'aperçu
: Affiche une ligne pointillée claire là où les sauts sont insérés avec la syntaxe &lt;!\--BREAK\--&gt; ou en cochant les options de saut automatique dans les réglages d'exportation.
