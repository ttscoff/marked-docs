<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Deck transforme un document Markdown en diapositives dans l'aperçu. Les sauts, les notes de l'orateur et les constructions utilisent la même syntaxe que Deckset et Pandoc. Marked continue d'exécuter le processeur actuel du document, y compris un processeur personnalisé. Le thème de Deck appartient au mode. Il ne figure pas dans le menu des styles, et le style du document revient quand vous quittez Deck.

## Entrer dans Deck [entering-deck]

Choisissez {% appmenu Aperçu, Deck %}. Si un fichier commence par `deck: true` et que ce document n'a pas de choix enregistré, il s'ouvre dans Deck. Un choix que vous avez déjà fait pour le document l'emporte sur le fichier. `deck: false` ne maintient Deck désactivé que s'il n'y a pas de choix enregistré.

Pour chaque document, Marked mémorise si Deck était activé, la diapositive où vous vous trouviez et si vous avez activé le [Défiler jusqu'au point d'édition](#deck-scroll-to-edit) pour le deck. La diapositive est mémorisée par la ligne où elle commence. Si vous quittez Marked pendant Présenter, le lancement suivant s'ouvre en répétition, et non en mode Présenter.

Deck n'est pas disponible pour un aperçu HTML. Si le thème de Deck ne peut pas être chargé, Deck reste désactivé et la barre d'état indique que le thème n'a pas pu être chargé.

Choisissez à nouveau **Deck**, ou cliquez sur **Quitter** dans la bande, pour quitter. Si Présenter est en cours, il se termine d'abord. En quittant, le style du document est rétabli et le menu des styles est de nouveau activé.

## Répétition [rehearsal]

L'aperçu affiche une diapositive dans un cadre 16:9, ou 4:3 quand le fichier indique `ratio: 4:3`. Le cadre est placé en boîte aux lettres sur une scène sombre et mis à l'échelle pour tenir dans la fenêtre. Une bande au bas affiche **Deck**, le nombre de diapositives (`3 / 12`), les chevrons précédent et suivant, un bouton d'aperçu général, les menus de thème et d'apparence, un bouton de lecture pour **Présenter**, et **Quitter**. Survolez un bouton pour voir son nom. Les notes de l'orateur de la diapositive actuelle se trouvent dans cette bande et peuvent défiler. Si la diapositive est plus haute que le cadre, la bande affiche **Débordement**. La vue du public ne l'affiche pas.

Le menu des styles est grisé tant que Deck est activé, et les changements de style sont ignorés. Le style enregistré de votre document reste inchangé.

Quand l'aperçu est le premier répondeur :

- {% kbd right %}, {% kbd down %}, {% kbd space %} ou {% kbd pgdn %} : étape suivante, puis diapositive suivante.
- {% kbd left %}, {% kbd up %} ou {% kbd pgup %} : étape précédente. Depuis la première étape d'une diapositive, cela affiche la diapositive précédente entièrement construite.
- {% kbd cmd left %} ou {% kbd home %} : première diapositive.
- {% kbd cmd right %} ou {% kbd end %} : dernière diapositive, entièrement construite.
- {% kbd o %} : ouvrir l'[aperçu général des diapositives](#overview). {% kbd o %} ou {% kbd esc %} le referme.
- {% kbd e %} et {% kbd shift E %} : diapositive suivante et précédente comportant une modification, quand le [Défiler jusqu'au point d'édition](#deck-scroll-to-edit) est activé pour le deck.
- {% kbd esc %} ne quitte pas Deck.

Ces touches gardent leur signification habituelle lorsque vous saisissez du texte dans l'éditeur de source ou dans un autre champ de texte.

Si [CriticMarkup](CriticMarkup.html) est activé, Deck affiche le texte accepté pendant toute la durée du mode. En quittant, la vue que vous utilisiez est rétablie. Ce choix temporaire n'est pas enregistré comme votre réglage CriticMarkup.

Un enregistrement pendant la répétition reconstruit le deck et reste sur la diapositive qui contient la ligne mémorisée.

### Aperçu général des diapositives [overview]

Appuyez sur {% kbd o %} ou cliquez sur le bouton d'aperçu général de la bande pour voir chaque diapositive sous forme de vignette, dans le thème et l'apparence actuels. Le numéro de la diapositive en cours est mis en évidence. Les flèches déplacent le contour, {% kbd home %} et {% kbd end %} passent à la première et à la dernière vignette, et {% kbd return %} ou {% kbd space %} ouvre la diapositive entourée. Vous pouvez aussi cliquer sur une vignette. Appuyez sur {% kbd o %} ou {% kbd esc %}, ou cliquez en dehors des vignettes, pour fermer l'aperçu général sans changer de diapositive.

Si au moins deux diapositives commencent par un titre de niveau 1 (`# Title`), l'aperçu général regroupe les vignettes en sections. Chaque section a un en-tête avec le texte du titre et le nombre de diapositives, et commence sur une nouvelle ligne. Les diapositives qui précèdent la première diapositive `# ` forment un groupe sans libellé en haut. Cliquez sur un en-tête pour aller à la première diapositive de cette section. Appuyez sur {% kbd [ %} ou {% kbd ] %} pour déplacer le contour vers la section précédente ou suivante, et les flèches haut et bas se poursuivent dans la section voisine. Pour obtenir des sections utiles, utilisez un titre `#` sur la diapositive qui ouvre chaque partie de votre exposé, et `##` ou plus petit sur les diapositives qu'elle contient. Un deck qui met `#` sur chaque diapositive obtient un en-tête pour chacune d'elles.

L'aperçu général fonctionne en répétition et dans la vue de l'orateur, qui a son propre bouton d'aperçu général. Dans la vue de l'orateur, choisir une diapositive déplace aussi l'écran du public. L'écran du public n'affiche jamais l'aperçu général.

### Défiler jusqu'au point d'édition dans un deck [deck-scroll-to-edit]

Choisissez **Défiler jusqu'au point d'édition** dans le menu contextuel de l'aperçu ou dans la barre des menus pendant que Deck est activé, pour l'activer pour le deck. Après chaque enregistrement, le deck saute alors à la diapositive contenant la première modification, ou la dernière si les Paramètres inversent l'ordre des différences. Appuyez sur {% kbd e %} pour aller à la diapositive suivante comportant une modification, et sur {% kbd shift E %} pour revenir en arrière. Les deux reviennent au début ou à la fin quand on atteint une extrémité. La diapositive sur laquelle vous arrivez s'affiche entièrement construite.

Le deck utilise les mêmes marqueurs de modification que l'aperçu normal. Activez **Afficher tous les marqueurs d'édition** dans {% prefspane Preview %} pour avoir un marqueur, et donc un arrêt pour {% kbd e %}, sur chaque diapositive modifiée. Ce choix est distinct du Défiler jusqu'au point d'édition de l'aperçu normal, et il est désactivé par défaut. Il est enregistré avec le document, et il reste donc activé quand vous rouvrez le fichier. Les marqueurs de modification ne sont jamais dessinés sur une diapositive. Dans Présenter, le deck ne saute pas et {% kbd e %} ne fait rien.

## Présenter [present]

**Présenter** est le bouton de lecture de la bande, et se trouve dans le menu Aperçu sous le nom **Présenter le deck**. Cet élément de menu n'est disponible que lorsque Deck est activé.

Avec au moins deux écrans, le public voit le cadre sur l'autre écran, sans notes ni bande. La fenêtre de votre document reste en place et affiche les notes, la diapositive suivante, un chronomètre et le nombre de diapositives. Sur la dernière diapositive, la zone de diapositive suivante indique **Fin**. Le chronomètre démarre au début de Présenter. Cliquez sur le chronomètre pour le réinitialiser. Cliquez sur le cadre du public ou sur la vignette de la diapositive suivante pour avancer. Cliquer sur les notes ne fait pas avancer.

Avec un seul écran, la fenêtre du document remplit l'écran avec le cadre du public. Les notes, la bande et le chronomètre sont masqués. {% kbd esc %} quitte Présenter et revient à la répétition. Cela ne quitte pas Deck. {% kbd esc %} ne fait rien tant qu'un champ de texte a le focus.

Si l'écran du public est déconnecté, la fenêtre du public se ferme et la présentation continue sur le seul écran qui vous reste.

Un enregistrement pendant Présenter ne modifie pas ce que voit le public. La vue de l'orateur affiche **Mis à jour** quand une nouvelle version est prête. Acceptez-la pour reconstruire les deux vues et rester sur la diapositive qui contient la ligne mémorisée. En quittant Présenter, une reconstruction en attente est appliquée au retour en répétition.

## Thèmes et apparence [themes]

Deck propose six thèmes : **Standard**, **League**, **Night**, **Solarized**, **Paper** et **Dracula**. Chacun a une apparence claire et une apparence sombre, que vous choisissez séparément. **Automatique** suit votre Mac et change avec lui, même pendant une présentation.

Vous pouvez les définir à quatre endroits. Du plus prioritaire au moins prioritaire :

1. {% appmenu Aperçu, Deck Theme %} et {% appmenu Aperçu, Deck Appearance %}, ou les deux menus contextuels de la bande pendant la répétition. Marked mémorise le choix pour ce document. Choisissez **Valeur par défaut du document** pour l'effacer.
2. `theme:` et `appearance:` dans le fichier.
3. **Default deck theme** et **Default deck appearance** dans {% prefspane Preview %}.
4. Standard, avec l'apparence qui suit votre Mac.

Le thème et l'apparence sont déterminés séparément : choisir une apparence sombre laisse donc intact le thème défini dans le fichier. Les anciennes commandes `theme: light` et `theme: dark` fonctionnent toujours et signifient Standard dans cette apparence. Une ligne `appearance:` dans le même fichier l'emporte sur elles. Une modification s'applique immédiatement à l'aperçu et à l'écran du public, et vous maintient sur la même diapositive.

## Écrire des diapositives [writing-slides]

Un saut de diapositive est une ligne contenant uniquement `---`, avec une ligne vide au-dessus et en dessous, en dehors d'un bloc de code délimité. Un `---` sans ces lignes vides reste un trait horizontal. Le code délimité n'est jamais un saut, une note ou une commande. Un document sans saut forme une seule diapositive. Une diapositive vide est ignorée.

Les commandes se placent en haut du fichier, une par ligne, sans ligne vide entre elles. Une ligne vide termine le bloc. Les mêmes clés sont lues dans l'en-tête YAML quand Marked a déjà retiré ce bloc.

| Commande | Valeurs |
|---|---|
| `deck` | `true` ou `false` |
| `build-lists` | `true`, `false`, `all` (identique à `true`) ou `notFirst` |
| `ratio` | `16:9` ou `4:3` |
| `theme` | `standard`, `league`, `night`, `solarized`, `paper` ou `dracula` |
| `appearance` | `light`, `dark` ou `auto` |
| `transition` | `none`, `fade`, `push`, `cover`, `zoom`, `star` ou `cube` |

Les valeurs sont comparées sans tenir compte de la casse. Une valeur inconnue est ignorée. Par défaut : deck désactivé sauf si le menu l'a activé, listes sans construction, 16:9, thème Standard, apparence qui suit le système et aucune transition. Une ligne avec toute autre clé termine le bloc de commandes et reste dans la diapositive.

```markdown
deck: true
build-lists: true
ratio: 16:9
theme: league
appearance: dark
transition: fade

# Quarterly review

Ship status, then the ask.

^ Open by thanking the support crew.

---

## Where we are

- Preview is solid
- Export profiles need a pass

^ Pause after the first bullet.
```

Un paragraphe qui commence par `^` est une note de l'orateur. Le caret et l'espace qui le suit sont supprimés. Les notes peuvent se trouver n'importe où dans la diapositive et apparaissent dans cet ordre. Elles ne font pas partie de la diapositive.

Une ligne contenant uniquement `. . .` marque une pause avant le bloc suivant. Une ligne contenant uniquement `[.build-lists: notFirst]` (ou `true`, `false` ou `all`) définit la construction de liste pour cette diapositive. C'est la dernière ligne de ce type dans la diapositive qui l'emporte, et la ligne n'est pas affichée. Une ligne qui commence par `[fit]` suivi d'une espace met cette ligne à l'échelle de la largeur de la colonne de contenu.

## Couleurs des diapositives [slide-colors]

Une diapositive peut définir ses propres couleurs avec des lignes contenant uniquement une commande entre crochets. Les lignes ne sont pas affichées, et c'est la dernière ligne de chaque clé qui l'emporte.

| Ligne | Effet |
| --- | --- |
| `[.alt]` | Utilise la palette alternative du thème actuel, pour que la diapositive se démarque du reste du deck. Chaque thème a la sienne, en clair et en sombre. |
| `[.background: #102030]` | Définit l'arrière-plan de la diapositive. |
| `[.color: #ffffff]` | Définit la couleur du texte. |
| `[.accent: #ff8800]` | Définit l'accent utilisé pour le filet sous un titre, les puces, les liens et la barre des citations. |

Les couleurs s'écrivent `#rgb` ou `#rrggbb`. Une valeur qui n'est pas une couleur est ignorée. Si vous définissez un arrière-plan sans couleur de texte, le texte devient blanc ou presque noir, selon ce qui se lit le mieux. L'accent n'est jamais deviné : une diapositive avec seulement un arrière-plan personnalisé garde l'accent du thème, qui peut être peu lisible dessus. Les lignes explicites remplacent la palette alternative, donc `[.alt]` avec `[.accent: #00ff00]` donne les couleurs alternatives avec un accent vert.

Les couleurs ne s'appliquent qu'à cette diapositive, y compris sa vignette dans l'aperçu et son aperçu dans la fenêtre du présentateur. Les lignes à l'intérieur d'un bloc de code délimité ne sont pas modifiées.

## Transitions [transitions]

Une transition anime le passage d'une diapositive à la suivante. Définissez-en une pour tout le deck avec `transition:` dans le bloc de commandes ou l'en-tête, et remplacez-la pour une diapositive avec une ligne contenant uniquement `[.transition: push]`. La ligne n'est pas affichée, et la dernière de la diapositive l'emporte. `[.transition: none]` désactive les transitions pour cette diapositive.

| Nom | Mouvement |
|---|---|
| `fade` | L'ancienne diapositive disparaît en fondu pour laisser voir la nouvelle. |
| `push` | La nouvelle diapositive repousse l'ancienne vers la gauche. |
| `cover` | La nouvelle diapositive glisse par-dessus l'ancienne. |
| `zoom` | L'ancienne diapositive grandit et disparaît en fondu pendant que la nouvelle se met en place. |
| `star` | Un balayage en étoile. La nouvelle diapositive s'ouvre à travers une étoile à cinq branches qui grandit. En revenant en arrière, l'étoile se referme sur la diapositive que vous quittez. Une plaisanterie, mais ça fonctionne. |
| `cube` | La diapositive tourne vers la suivante comme une face de cube. Le cadre recule pour que le tour tienne, puis revient. |

La transition d'une diapositive est celle utilisée quand vous y arrivez. Le retour en arrière joue le mouvement à l'envers, avec la transition de la diapositive que vous quittez. Chacune dure environ 0,4 seconde. Les constructions de liste et les pauses ne sont pas animées, pas plus que l'entrée dans Deck, une reconstruction après un enregistrement ou un saut vers une ligne. Les deux écrans sont animés pendant Présenter. Quand Réduire les animations est activé dans les Réglages Système, les diapositives changent instantanément.

## Mise en page [layout]

Les diapositives de type titre sont centrées : un titre, ou un titre plus un paragraphe de 240 caractères au maximum, une seule citation ou une seule image. Toutes les autres diapositives sont alignées en haut, avec les listes, le code et les tableaux alignés à gauche.

Les images et les vidéos restent à l’intérieur de la diapositive. Une image ou un clip seul remplit le cadre sans être rogné, et celui placé sous un titre ou à côté d’une ligne de texte occupe l’espace restant. Utilisez une balise d’image Markdown pour une image. Une vidéo fonctionne de la même manière : lorsque le fichier est d’un type vidéo connu (`mp4`, `m4v`, `mov`, `webm` ou `ogv`), `![](clip.mp4)` devient un lecteur vidéo dans Deck, et votre Markdown reste tel quel. Une balise HTML `<video>` fonctionne aussi. Une vidéo constitue une étape de construction. Avancez une fois pour la lancer ; l’étape suivante l’arrête et passe à la suite, si bien que vous n’avez jamais besoin de cliquer sur le lecteur. Reculer rembobine le clip, et un clip s’arrête également lorsque vous quittez sa diapositive. Dans la vue présentateur, le clip est lu sans le son, et la zone de la diapositive suivante affiche « Lire la vidéo » avant son démarrage. Conservez les fichiers dans un dossier situé à côté du document et liez-les avec des chemins relatifs.

Quand la construction de liste est activée, les éléments apparaissent dans l'ordre de la source. `notFirst` laisse le premier élément visible et construit le reste. Une pause `. . .` est une étape à part entière, et une liste placée après cette pause se construit toujours élément par élément.

## Autres modes [other-modes]

Démarrer Deck désactive le mode Livre, Teleprompter, le mode Lecture et Speed Read. Activer l'un d'eux quitte d'abord Deck.
