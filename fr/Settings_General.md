# <%= @title %>

Options du panneau de préférences {% prefspane General %} :

![Paramètres : Général][1]

[1]: images/screenshots/preferences-General.jpg @2x width=689px height=1031px class=preferencepane-scroll

### Barre d'état [status-bar]

Afficher le sélecteur de style
: Affiche le sélecteur de style dans la barre inférieure de la fenêtre d'aperçu.

Afficher le nombre de mots
: Affiche le nombre de mots (ainsi que le bouton des statistiques) dans la barre inférieure de la fenêtre d'aperçu.

Afficher le nombre de caractères à la place
: Le compteur de la barre d'état affiche des caractères au lieu de mots. Cette option est disponible lorsque **Afficher le nombre de mots** est activé.

Le nombre de mots exclut
: Le calcul du nombre de mots peut ignorer n'importe quelle combinaison des éléments suivants :

- **Notes de bas de page/Citations**
- **Citations**
- **Blocs de code indentés** (les blocs de code délimités sont toujours exclus)
- **Légendes des images**

### Raccourcis [shortcuts]

Cliquez dans le champ de raccourci pour enregistrer une combinaison de touches qui déclenche un événement :

Activer Marked
: Bascule vers Marked lorsque ce raccourci est utilisé dans n'importe quelle application.

Mettre en avant la première fenêtre
: Fait remonter au premier plan la fenêtre d'aperçu Marked la plus récemment active, sans quitter l'application en cours.

Ouvrir la palette d'actions
: Ouvre la palette de commandes [Actions rapides](Quick_Actions.html) lorsque Marked est actif. Ce raccourci correspond à {% appmenu File, Quick Actions… %} et ne fonctionne qu'au sein de Marked (pas depuis d'autres applications).

Réinitialiser les alertes
: Restaure toutes les boîtes de dialogue d'alerte que vous avez précédemment masquées, afin qu'elles puissent réapparaître.

### Fenêtre [window]

Restaurer les documents ouverts au lancement de Marked
: Lorsqu'il est activé, Marked rouvre les documents qui étaient ouverts lorsque vous avez quitté pour la dernière fois. Désactivez cette option pour commencer sans fenêtre. Ce paramètre est spécifique à Marked et indépendant de l'option Dock **Fermer les fenêtres lors de la fermeture d'une application**.

Remettre le focus sur l'application précédente
: Lorsque cette option est activée, si une action de remontée ou de mise au premier plan lors d'une mise à jour amène Marked au premier plan, le focus clavier revient à l'application qui était au premier plan avant la mise à jour (votre éditeur de texte, par exemple). Lorsqu'elle est désactivée, Marked n'effectue jamais ce transfert de focus. Si Marked ne passe pas au premier plan, cette option n'a aucun effet.

Mettre le document mis à jour au premier plan
: Lorsqu'un aperçu est mis à jour, sélectionne son onglet ou place sa fenêtre au premier plan **au sein de Marked uniquement**. Si une autre application est au premier plan (votre éditeur de texte, par exemple), Marked reste en arrière-plan : l'onglet approprié est sélectionné afin d'être prêt lorsque vous revenez à Marked. Pour faire apparaître l'aperçu au-dessus de toutes les applications sans activer Marked, utilisez plutôt **Ramener la fenêtre au premier plan lors d'une mise à jour**.

Ramener la fenêtre au premier plan lors d'une mise à jour
: Lorsqu'une modification est détectée dans un fichier surveillé, la fenêtre d'aperçu de ce document remonte au-dessus des autres fenêtres de votre bureau, sans activer Marked.

Translucide en arrière-plan
: Estompe la fenêtre lorsqu'elle n'est pas au premier plan. Utilisez le curseur **Opacité de la fenêtre** pour régler l'opacité.

Désactiver les fonctionnalités gourmandes en mémoire sur les documents volumineux
: Désactive certaines fonctionnalités gourmandes en ressources du processeur, telles que les titres repliables, lorsque les documents dépassent 100 000 caractères.

Nouveaux documents ouverts dans
: Choisissez **Fenêtres séparées**, **Suivre le système** (le réglage d'onglets de macOS) ou **Onglet dans la fenêtre actuelle**. Lors de l'utilisation des onglets, naviguez avec {% kbd cmd shift [/] %} et le [panneau Ouverture rapide](Quick_Open.html).

Utiliser ⌘1–⌘9 pour sélectionner les styles
: Cochée par défaut, de sorte que {% kbd cmd 1 %} à {% kbd cmd 9 %} sélectionnent les styles. Décochez-la pour utiliser {% kbd cmd 1 %} à {% kbd cmd 8 %} afin de passer à l'onglet correspondant (et {% kbd cmd 9 %} pour le dernier onglet). Les raccourcis de style commencent alors à {% kbd opt cmd 1 %}. Voir [Utiliser ⌘1–⌘9 pour les onglets](Style_Manager.html#cmd-number-tabs).

Fichiers ouverts depuis le Finder
: Choisissez ce qui se passe lorsque vous ouvrez un seul fichier Markdown depuis le Finder, le Dock ou Ouvrir avec. **Suivre « Nouveaux documents ouverts dans »** (valeur par défaut) l'ouvre dans une nouvelle fenêtre ou un nouvel onglet, comme ci-dessus. **Remplacer le document au premier plan** place le fichier dans la fenêtre Marked au premier plan, afin que la consultation de nombreux fichiers depuis le Finder n'accumule pas de fenêtres ou d'onglets. Le remplacement apparaît toujours dans le menu Historique, et vous pouvez revenir en arrière avec {% kbd cmd [ %}. L'ouverture de plusieurs fichiers à la fois, l'ouverture d'un fichier déjà ouvert et l'ouverture de fichiers depuis Marked (par exemple avec [Ouverture rapide](Quick_Open.html)) se comportent comme d'habitude. Voir aussi [Parcourir les fichiers d'un dossier](Document_Navigation.html#browsing-a-folder-of-files).
