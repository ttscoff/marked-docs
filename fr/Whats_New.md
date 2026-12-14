<!-- MT-DRAFT: machine translation; human review required -->

# <%= @title %>

Marked 3 est une application différente de Marked 2. Vous écrivez toujours ailleurs, et Marked montre toujours le document quand vous l'enregistrez. Ce qui change, c'est jusqu'où l'aperçu peut mener un texte : une longue lecture, un livre, un script lu à voix haute ou un fichier Word.

Ceci est la liste courte. Le [journal des modifications complet](changelog.html) contient chaque version depuis la 3.0.

## Lire [read-it]

Le [Mode livre](Book_Mode.html) dispose l'aperçu comme un livre que l'on feuillette, avec une couverture, une table des matières et un endroit retenu. Il utilise la même pagination qu'un PDF paginé, de sorte que l'aperçu correspond à l'exportation.

Le [Mode lecture](Reading_Mode.html) est fait pour un long document. Il garde votre place, met en avant le bloc en cours et enregistre des surlignages que vous pouvez commenter et exporter.

Le [Télésouffleur](Teleprompter.html) sert à lire à voix haute. Il passe à un thème en grands caractères et à une barre de commandes, avec lecture, pause et retour. [Suivre la voix](Teleprompter.html#follow-voice) fait défiler pendant que vous parlez, et l'[Enregistrement](Teleprompter.html#recording) garde la prise en M4A.

[Deck](Deck.html) présente l'aperçu sous forme de diapositives, avec notes de l'orateur, builds de listes, transitions, six thèmes et mode Présentation sur un second écran. Une vue d'ensemble des diapositives, regroupées selon vos titres `#`, vous permet d'accéder directement à n'importe quelle diapositive. Le Défiler jusqu'au point d'édition peut suivre vos modifications à travers le diaporama.

## Transmettre [hand-it-off]

La prise en charge de [Word](Working_With_DOCX.html) a été réécrite. Ouvrez un DOCX et Marked le transforme en Markdown propre, avec le suivi des modifications en CriticMarkup. L'exportation écrit un DOCX avec de vrais styles Word, des en-têtes et des pieds de page.

Marked compile les projets [Scrivener 3](Scrivener_Support.html) et met à jour l'aperçu à l'enregistrement. Il fait ce travail lui-même, sans les scripts externes dont Marked 2 dépendait.

[CriticMarkup](CriticMarkup.html) a été réécrit de la même façon. L'aperçu peut montrer le balisage, l'original et le texte modifié, et le traitement ne dépend plus de scripts externes.

## S'en servir [put-it-to-work]

Les [règles personnalisées](Custom_Processor.html) lancent un processeur, une commande shell ou une transformation de texte quand un fichier correspond à un nom, un chemin ou quelque chose dans le texte.

[Relire un dossier](Folder_Watching.html#review-a-folder) parcourt les fichiers d'un dossier dans l'ordre, avec une barre latérale et la progression dans le titre de la fenêtre, et coche chacun au fur et à mesure.

[Renseignez-vous sur le document](AI_Ask_About_Document.html) résume un document et répond à des questions à son sujet avec Apple Intelligence, sur votre Mac.

L'[exportation EPUB](EPUB_Export.html#designing-a-cover) peut concevoir une couverture à partir d'une couleur, d'un dégradé, d'un logo ou d'une image pleine, dans n'importe quelle police installée sur le Mac.
