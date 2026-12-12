<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Le télésouffleur est un mode d'aperçu pour lire un document à voix haute. Il charge un thème intégré en grands caractères, garde la ligne en cours dans une bande plus claire au milieu et place les commandes de lecture sur l'aperçu. Le thème appartient au mode. Il n'apparaît pas dans le menu des styles, et un style personnel installé sous le même nom reste intact.

## Entrer dans le télésouffleur [entering-teleprompter]

Choisissez {% appmenu Aperçu, Télésouffleur %}, ou cliquez avec le bouton droit sur l'aperçu et choisissez **Télésouffleur**. Marked passe au thème du télésouffleur et affiche la barre de commandes, en pause à l'endroit où vous lisiez déjà. Lecture ou Suivre la voix lance le mouvement. Entrer dans le mode ne saute pas au début et ne passe pas en plein écran.

Choisissez Télésouffleur à nouveau, cliquez sur le **X** de la barre ou appuyez sur {% kbd esc %} pour quitter. Si vous tapez dans un champ de texte, {% kbd esc %} reste dans ce champ. En quittant, Marked rétablit le style que vous utilisiez. Marked ne retient pas le télésouffleur après avoir quitté l'app.

Le télésouffleur a besoin d'un aperçu qui défile verticalement. Il n'est pas disponible pour les documents HTML ni pour les mises en page horizontales.

## Commandes [controls]

La barre reste sur l'aperçu, y compris lorsque la barre d'outils de la fenêtre est masquée.

- **Lecture / Pause** démarre ou suspend tout ce qui est en cours : le défilement, Suivre la voix et un enregistrement. {% kbd space %} fait la même chose. Maintenir la touche enfoncée ne continue pas à basculer. Lecture ramène ce qui tournait avant la pause. Si rien ne tournait, Lecture démarre le défilement.
- **Retour** met en pause le défilement, Suivre la voix et un enregistrement, puis saute au début. L'enregistrement reste en pause pour que vous puissiez reprendre la prise depuis le début. Vous restez dans le télésouffleur.
- **Enregistrer** capture votre voix en M4A. Voir [Enregistrement](#recording).
- **Suivre la voix** fait défiler l'aperçu pendant que vous lisez. Voir [Suivre la voix](#follow-voice).
- **−** et **+** ralentissent ou accélèrent le défilement. La barre indique la vitesse en mots par minute et un chronomètre. Tant qu'une prise est ouverte, l'horloge suit l'enregistrement. Sinon elle suit le défilement et Suivre la voix. Retour remet l'horloge à zéro lorsque vous n'enregistrez pas. Les touches du [défilement automatique](Autoscroll.html) changent la même vitesse.
- **X** quitte le télésouffleur.

## Suivre la voix [follow-voice]

Suivre la voix fait défiler l'aperçu pendant que vous lisez. La commande est sur la barre du télésouffleur. Cliquez sur le microphone : il devient rouge tant que Marked écoute. Lisez plus vite et l'aperçu suit. Ralentissez, butez ou arrêtez-vous, et il attend.

Lecture et Suivre la voix ne tournent pas en même temps. Lancer l'un arrête l'autre. Cliquez à nouveau sur le microphone pour cesser d'écouter. Cela n'arrête pas un enregistrement. {% kbd space %} met en pause le défilement, Suivre la voix et un enregistrement ensemble.

La première fois, macOS demande la reconnaissance vocale et le microphone. La reconnaissance reste sur ce Mac. Si la reconnaissance sur l'appareil n'est pas disponible pour la langue actuelle, ou si aucun microphone n'est branché, Marked vous le dit et laisse Suivre la voix désactivé.

Les pauses minutées dans la source Markdown servent au défilement régulier. Suivre la voix ne les utilise pas.

## Enregistrement [recording]

Le cercle à côté de Retour enregistre votre voix pendant que vous lisez. Le fichier est uniquement audio, enregistré en M4A.

Enregistrer ouvre les réglages avant le début de la prise :

- **Microphone** est le réglage système, ou celui que vous choisissez.
- **Démarrer avec** est le défilement automatique, Suivre la voix, ou rien d'autre. Rien d'autre attend que vous appuyiez sur Lecture ou que vous activiez Suivre la voix.
- **Compte à rebours** est aucun, 3, 5 ou 10 secondes. Le compte s'affiche sur l'aperçu, puis la prise commence.
- **Enregistrer la prise** demande où placer le fichier à la fin, ou enregistre dans un dossier que vous choisissez.
- **Arrêter l'enregistrement à la fin du texte** termine la prise lorsque le défilement ou Suivre la voix atteint la fin. Cette option est activée tant que vous ne la désactivez pas.

Pendant que l'audio s'écrit, le bouton est un carré rouge. En pause, il devient un cercle rouge atténué. Lecture, ou {% kbd space %}, suspend ensemble le défilement, Suivre la voix et l'enregistrement, puis les ramène. Désactiver Suivre la voix seul laisse l'enregistrement continuer. Retour met la prise en pause et saute au début, pour que vous puissiez relire sans jeter l'audio.

Cliquez à nouveau sur le bouton d'enregistrement pour terminer. Si vous aviez demandé à être interrogé, choisissez où enregistrer le M4A. Annulez et Marked conserve le fichier et le montre dans le Finder. Une prise sans audio est écartée, et Marked indique que rien n'a été enregistré.

Le chronomètre suit l'enregistrement tant qu'une prise est ouverte. Il ne tourne que pendant l'écriture de l'audio, et Retour ne le remet pas à zéro. Lorsque vous n'enregistrez pas, l'horloge suit le défilement et Suivre la voix, et Retour la remet à zéro.

La première fois que vous enregistrez, macOS demande le microphone. L'enregistrement n'a pas besoin de la reconnaissance vocale. C'est Suivre la voix qui en a besoin.

## Style et autres modes [style-and-other-modes]

Le menu des styles est estompé tant que le télésouffleur est actif, et les changements de style sont ignorés. Le style enregistré du document ne change pas, donc l'exportation réutilise ce style après la sortie. Imprimer pendant que le télésouffleur est actif utilise le thème du télésouffleur, parce que c'est l'aperçu à l'écran. Quittez d'abord le mode lorsque vous voulez le style habituel à l'impression.

Démarrer le télésouffleur désactive le mode livre, le mode lecture et la lecture rapide. Activer l'un de ces modes quitte le télésouffleur.

Si [CriticMarkup](CriticMarkup.html) est activé, le télésouffleur affiche la vue éditée et masque la barre Balisage, Original et Édité. En quittant, Marked rétablit la vue que vous utilisiez. Ce choix temporaire n'est pas enregistré comme réglage CriticMarkup.

## Pauses dans le texte [pauses-in-the-script]

Vous pouvez toujours insérer des pauses minutées dans la source Markdown. Lorsque ce point atteint le milieu de l'écran, le défilement attend le nombre de secondes indiqué. Voir [Pauses de défilement automatique](Special_Syntax.html#pauses).
