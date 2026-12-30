# Notice de re-play

Version décrite : 0.9.55.

re-play est un lecteur d'images et de vidéos pour les plans VFX et d'animation. Il sert à regarder, comparer, vérifier, noter, conformer un
montage et préparer des envois. Cette notice décrit les fonctions disponibles, dans l'ordre où vous les rencontrez.

**Comment la lire**

- Les mots entre « guillemets » sont ceux de l'interface.
- « Fichier > Ouvrir… » se lit : menu Fichier, ligne Ouvrir….
- Sur Windows et Linux, la barre de menus s'ouvre par le bouton aux trois traits, en haut de la fenêtre. Sur Mac, c'est la barre du système.
- Les raccourcis sont ceux du jeu re-play, réglé au départ. Sur Mac, la touche Cmd remplace Ctrl.
- Les exemples utilisent un projet fictif, DEMO, avec les plans SH010 et SH020 et la séquence COSMOS.

**Trois règles valables partout**

- Regarder, comparer ou régler l'image ne change jamais le fichier d'origine.
- Rien ne part à l'extérieur (outil de suivi, client, messagerie) sans un clic de votre part dans une fenêtre de confirmation.
- Les gestes de montage et de dessin s'annulent avec Ctrl+Z.

## Sommaire

1. [Premier lancement et projets](#1-premier-lancement-et-projets)
2. [Regarder et naviguer](#2-regarder-et-naviguer)
3. [Comparer](#3-comparer)
4. [Vérifier l'image et la couleur](#4-vérifier-limage-et-la-couleur)
5. [Bibliothèque et versions](#5-bibliothèque-et-versions)
6. [Créer et régler un projet](#6-créer-et-régler-un-projet)
7. [Ingest : ranger les médias](#7-ingest--ranger-les-médias)
8. [Montage et conformation](#8-montage-et-conformation)
9. [Distribuer et suivre le travail](#9-distribuer-et-suivre-le-travail)
10. [Revue : dessin, note, statut](#10-revue--dessin-note-statut)
11. [Publier vers l'outil de suivi](#11-publier-vers-loutil-de-suivi)
12. [Playlists et supervision](#12-playlists-et-supervision)
13. [Boîte de réception](#13-boîte-de-réception)
14. [Transcoder et exporter](#14-transcoder-et-exporter)
15. [Envois au client](#15-envois-au-client)
16. [Voir et revoir de la 3D](#16-voir-et-revoir-de-la-3d)
17. [IA (facultative) et serveur MCP](#17-ia-facultative-et-serveur-mcp)
18. [Réglages](#18-réglages)
19. [Connecteurs, plugins et ferme de rendu](#19-connecteurs-plugins-et-ferme-de-rendu)
20. [Ligne de commande](#20-ligne-de-commande)
21. [Mac et Linux](#21-mac-et-linux)
22. [Aide et dépannage](#22-aide-et-dépannage)

Annexes : [A. Tous les raccourcis](#annexe-a--tous-les-raccourcis) · [B. Tous les menus](#annexe-b--tous-les-menus)

---

## 1. Premier lancement et projets

### Installer sur Windows

- **Installation.** Lancez l'installeur : il ne demande pas de droits administrateur. Le programme n'est pas signé ; Windows peut afficher un
  avertissement. Certains postes d'entreprise bloquent les programmes non signés. Pour Mac et Linux, voir le chapitre 21.

### L'assistant et la page de démarrage

- **Assistant de configuration.** Il s'ouvre au premier lancement, en cinq pages : votre nom, les dossiers des projets, le cache, les outils de
  suivi, puis « C'est prêt ». Tout est facultatif : « Plus tard » le ferme. Pour le rouvrir : « Aide > Assistant de configuration… ».
- **Votre nom.** Il signe vos notes, vos verdicts et vos dessins. Il se saisit dans l'assistant ou dans « Préférences > Studio ».
- **Projet de démonstration.** Si le pack de démonstration est trouvé sur le poste, la dernière page de l'assistant propose
  « Ouvrir le projet Demo… ». Le pack est fourni à part.
- **Page de démarrage.** Elle s'affiche quand rien n'est ouvert. Vous pouvez y glisser des médias, reprendre un montage récent
  (« Montages récents ») ou ouvrir un projet.
- **Actions rapides.** Six cartes mènent aux tâches courantes : « Regarder un média », « Comparer deux versions », « Faire une revue »,
  « Préparer un envoi », « Boîte de réception » et « Démarrer un projet ».
- **Mes projets.** Une carte par projet connu montre ses plans, les versions qui viennent d'arriver et l'état de sa fiche. Les projets qui ont du
  nouveau passent en premier. Le clic droit donne les réglages, le dossier et « Oublier ce projet… ».
- **Oublier un projet.** re-play retire le projet de ses listes. Le dossier et les médias ne sont pas touchés.
- **Astuce du jour.** Un court conseil sur la page de démarrage. Elle se coupe dans « Préférences > Apparence » (« Afficher l'astuce du jour »).

### Ouvrir un projet et le comprendre

- **Ouvrir un projet.** « Fichier > Projet > Ouvrir un projet… », puis choisissez son dossier. La bibliothèque montre ses plans.
- **Dossiers de projets.** Dans « Préférences > Projets », « + Ajouter un dossier… » indique où sont vos projets. Un dossier peut être marqué
  « Tests » : ses projets ne se relient alors pas seuls à un outil de suivi.
- **Profil de studio.** Il dit comment lire les dossiers : séquences, plans, étapes, versions. Le profil « Vierge » n'impose rien : re-play est alors
  un simple lecteur de dossiers. La liste des profils dépend du paquet installé.
- **Comprendre un projet.** Dans « Préférences > Projets », re-play lit un projet et montre ce qu'il a compris, niveau par niveau. Vous corrigez, puis
  cliquez « Utiliser cette structure ». Rien n'est écrit dans le projet.
- **Apprendre un rangement.** « Apprendre ce rangement… » sert quand la lecture automatique se trompe. Vous validez dossier par dossier, avec une case
  « OK » ; « Valider ce rangement » garde le résultat comme profil, réutilisable pour les projets rangés pareil.
- **Aperçu du renommage.** Au même endroit, re-play peut proposer des noms conformes au rangement choisi. Rien n'est renommé sans votre
  confirmation, et « Annuler le dernier renommage » revient en arrière.

### L'accord d'écriture

- **Lecture seule ou écriture.** Un projet que re-play n'a pas créé s'ouvre en lecture seule. Avant d'y écrire pour la première fois, la fenêtre « Écrire
  dans ce projet ? » demande votre accord : « Rester en lecture seule » ou « Autoriser pour ce projet ».
- **Portée de l'accord.** Il vaut pour un projet, sur ce poste. Un cadenas ou un crayon, à côté du nom du projet en haut de la fenêtre, montre l'état.
- **Changer d'avis.** « Fichier > Projet > Réglages du projet… », puis « Passer en lecture seule » ou « Permettre d'écrire dans ce projet ».
- **Limite.** Cet accord concerne re-play. Un logiciel ouvert depuis re-play (Nuke, Blender…) écrit selon ses propres règles.

## 2. Regarder et naviguer

### Les quatre espaces de travail

- **Changer d'espace.** Quatre boutons en haut de la fenêtre. Changer d'espace ne ferme rien.
  - « Regarder » (F2) : voir et comparer les médias.
  - « Montage » (Maj+F2) : conformer un montage et suivre le film.
  - « Revues » (F3) : noter et décider.
  - « In/Out » (F4) : ce qui arrive et ce qui part.
- **Panneaux.** « Affichage > Panneaux » ouvre ou ferme la bibliothèque, l'inspecteur, le panneau revue, la loupe et les effets. « À gauche » et
  « À droite » déplacent les panneaux ; « Disposition d'origine » remet l'espace comme au départ.

### Ouvrir des médias

- **Ouvrir.** « Fichier > Ouvrir… » (Ctrl+O) accepte vidéos, images, séquences, timelines `.repl`, montages, revues et tags.
- **Glisser-déposer.** Déposez des fichiers ou des dossiers sur la fenêtre. Si plusieurs genres arrivent ensemble, de petits pictos demandent quoi faire.
  Les fichiers non reconnus sont signalés avec la raison.
- **Coller un chemin.** Copiez un ou plusieurs chemins, ou un lien `replay://`, puis Ctrl+V dans la fenêtre. re-play dit ce qu'il n'a pas pu ouvrir.
- **Importer à la suite.** « Fichier > Importer > Un média… » ajoute des médias après ceux déjà ouverts.
- **Nouvelle timeline.** « Fichier > Nouvelle timeline (vide) » (Ctrl+N).
- **Onglets.** « Nouvel onglet de timeline » (Ctrl+T) ouvre une timeline à côté ; celle en cours ne change pas. Ctrl+Tab passe à la suivante,
  Ctrl+Maj+Tab à la précédente. « Fermer l'onglet de timeline » (Ctrl+W) l'enregistre d'abord dans son projet.
- **Enregistrer.** « Enregistrer dans le projet » (Ctrl+S) range la timeline dans le projet, dans un dossier `re-play` au jour du jour. « Enregistrer
  la timeline sous… » (Ctrl+Maj+S) demande l'endroit. « Enregistrer comme bout-à-bout » garde les médias à la suite.
- **Média hors ligne.** Un média introuvable garde sa place avec une image « MÉDIA HORS LIGNE ». « Édition > Re-lier les médias introuvables… » le cherche
  dans un dossier de votre choix.

### Lire

- **Lecture.** Espace lance et arrête. L lit en avant, J en arrière, K met en pause. Entrée arrête et revient au point In.
- **Image par image.** Flèches ← et →.
- **Points In et Out.** I et O les posent, Maj+I et Maj+O les effacent. Maj+← et Maj+→ (ou Début et Fin) y emmènent la tête de lecture. La lecture
  tourne en boucle entre les deux.
- **Clip précédent ou suivant.** Flèches ↑ et ↓. Dans une conformation, elles vont de coupe en coupe. Ctrl+← et Ctrl+→ posent aussi In et Out sur
  les bords du clip.
- **Cadence.** Le bouton de cadence, dans la barre du bas, change le nombre d'images par seconde. Si le média a une autre cadence que le projet, son
  infobulle le dit et propose de lire à la cadence du fichier.
- **Timecode.** Un clic sur le timecode bascule entre celui de la timeline et celui du fichier.
- **Images manquantes.** Une séquence incomplète se lit quand même. Une pastille compte les images absentes ; un clic va à la première.
- **Mise en cache.** « Outils > Mémoire > Mettre tout le clip affiché en cache » prépare le clip pour une lecture fluide. « Vider le cache RAM » libère la
  mémoire.
- **Garder en local.** Clic droit sur un clip, « Garder en local (lecture plus rapide) » : le média est copié sur ce poste et lu depuis cette copie.
  « Épingler en RAM (tout le clip, jamais vidé) » le garde en mémoire.

### Le son

- **Volume et sortie.** Le bouton de son est dans la barre du bas ; le clic droit choisit la sortie audio.
- **Son de référence.** « Affichage > Son de référence (piste sous les plans) » place sous les plans le son de la vidéo du monteur ou un fichier audio.
  Volume, décalage et solo se règlent. Ctrl+Maj+M le coupe et le rétablit.

### L'image à l'écran

- **Zoom.** F ajuste l'image à la fenêtre, 1 l'affiche à 100 %. La molette zoome.
- **Miroirs.** M retourne à l'horizontale, Maj+M à la verticale. L'affichage seul change.
- **Canaux.** R, G, B, A et Maj+L montrent le rouge, le vert, le bleu, l'alpha et la luminance.
- **Couches EXR.** Quand un EXR a plusieurs couches, une petite barre apparaît au-dessus de l'image. Cliquez pour choisir la couche, ou utilisez [ et ].
  Le choix est retenu pour chaque média.
- **Passes d'un plan.** La pastille « calques » d'un clip montre ses passes (Z, normales, masque…). La passe choisie remplace l'image, calée sur les
  mêmes images. Pour un Z, vous réglez le minimum et le maximum ; un masque s'affiche en gris, superposé ou en découpe.
- **Infos sur l'image.** Touche H : nom, numéro d'image, résolution, cadence, espace couleur.
- **Bandeau d'image.** « Affichage > Sur l'image > Bandeau d'image » : plan, numéro d'image et timecode en bas de l'image, dans un montage ou sur une
  proposition. Il est allumé au départ.
- **Infos du média.** Ctrl+I ou le picto i : chemin complet, format, caméra, objectif, timecode et tous les champs de l'en-tête. « Copier le chemin » le
  met dans le presse-papiers ; un clic sur une valeur la copie.
- **Guides de cadrage.** Touche C, ou « Affichage > Sur l'image » : masques 2.39, 2:1, 1.85, 16:9, 9:16, 1:1 ou libre, bandes noires, zones de
  sécurité et croix centrale. Ils restent à l'écran : ils ne vont ni dans une capture, ni sur la sortie vidéo.
- **Loupe de timeline.** Maj+B montre les images voisines et l'onde du son sous l'image. Elle peut se détacher.
- **Vue 360°.** Touche U, pour une image panoramique (équirectangulaire, cube en croix, bandes, sphère miroir). « Format 360° » choisit le format,
  « Recentrer la vue » revient de face.
- **Effets du clip.** Maj+F ouvre un panneau : flip, flop, transformation, recadrage, opacité, flou et titre. Ils ne changent que l'affichage ;
  un transcodage peut les inclure. Les dessins de revue ne les suivent pas.

### Montrer à d'autres

- **Plein écran.** Ctrl+F. Échap en sort.
- **Mode présentation.** F5 : image seule, sans interface, pilotée au clavier. « Présenter sur un écran » choisit l'écran et ce qui reste visible.
- **Sortie vidéo.** « Affichage > Démarrer la sortie vidéo » (Ctrl+Maj+F) envoie l'image sur un autre écran. L'écran se choisit dans « Sortie vidéo
  (autre écran) ».
- **Partage d'écran.** Au même endroit, « Fenêtre image seule 1080p (partage d'écran) » ouvre une fenêtre à partager dans votre outil de visio. Elle ne
  transmet pas le son.
- **Capturer l'image.** « Édition > Capturer l'image » (Ctrl+Maj+C) enregistre un PNG dans le plan et le copie. La case « Captures : image seule, sans
  infos » retire ce qui est affiché par-dessus.

### Petits montages

- **Couper et raccourcir.** Maj+C coupe le clip à la tête de lecture. Q raccourcit son début, Maj+Q sa fin.
- **Supprimer l'intervalle.** Maj+Suppr retire ce qui est entre In et Out.
- **Retirer un clip.** Choisissez-le, puis Suppr. Le fichier n'est pas touché.
- **Remplacer le média.** « Édition > Remplacer le média du clip… » met un autre fichier à la même place. Les notes ne suivent pas.
- **Annuler et rétablir.** Ctrl+Z et Ctrl+Y. « Édition > Historique » liste les derniers gestes.

## 3. Comparer

- **Volet A/B.** Touche W. A est l'image affichée, B celle de comparaison ; tirez la séparation sur l'image. W l'enlève.
- **Modes de comparaison.** Un clic sur la pastille du mode propose « Volet ↔ (gauche / droite) », « Volet ↕ (haut / bas) », « Côte à côte »,
  « Différence |A − B| » et « Empiler (A au-dessus, B dessous) ».
- **Forme du volet.** Touche Z : droit, en biais ou loupe.
- **Comparer à la version précédente.** Dans le panneau « Vérifier le plan » : « Différence » ou « Volet ». « Image normale » arrête la comparaison.
- **Comparer deux versions choisies.** Touche V, puis Ctrl+clic sur deux lignes. Depuis la bibliothèque : clic droit, « Comparer à l'image affichée (B)… ».
- **Changer la version de B.** Même geste depuis la bibliothèque. A reste l'image affichée ; la version choisie s'ajoute aussi à la suite dans la timeline.
  Ctrl+↑ et Ctrl+↓ changent A, pas B. Avant d'ouvrir un autre plan, cliquez « Image normale ».
- **Comparer au plan sans effet.** « Différence V000 » et « Volet V000 » comparent au V000, le plan sans effet au format de livraison. Il faut que ce V000
  existe dans le projet.
- **Comparer à une source.** « Source… » compare à un média source du plan, choisi dans une liste.
- **Formats différents.** Si A et B n'ont pas la même taille, le même ratio ou la même cadence, une pastille « ≠ » le dit. Un clic choisit : ajusté,
  remplir, 1:1 pixels, étiré ou manuel. Pour deux cadences différentes, on compare à l'image n° ou au même instant.
- **Décaler B.** Alt+← et Alt+→ glissent B d'une image. Sur deux clips empilés, un bouton synchronise B sur A d'après le timecode, l'image ou le son ; si
  rien n'est trouvé, re-play le dit.
- **Fusion A/B.** Dans « Vérifier le plan », « FUSION A / B » mélange les deux images : Over, Add, Multiply, Screen, Difference, avec l'opacité de A.
- **Mosaïque.** De 3 à 9 médias dans une grille, lus ensemble. Un clic sur une case l'agrandit, Échap revient à la grille. Une case reçoit un autre média
  par glisser-déposer.
- **Mosaïque d'images fixes.** Quand vous ouvrez plusieurs images fixes, re-play propose cette vue. Vous y choisissez une ou plusieurs cases pour valider,
  demander une reprise, noter ou étiqueter ; « Capture » photographie l'ensemble.
- **Avec et sans look.** Maj+W compare l'image avec et sans son look.

## 4. Vérifier l'image et la couleur

### Régler l'affichage

Ces réglages ne changent que l'affichage, jamais le fichier.

- **Réglages au geste.** Maintenez E (exposition), G (gamma), S (saturation) ou N (niveaux) et glissez sur l'image. Maj + la même touche remet à zéro.
- **Exposition par pas.** + et − changent l'exposition de 0,5.
- **Inspecteur.** Touche P : curseurs d'exposition, gamma, saturation, niveaux de noir et de blanc. « Réinitialiser la colorimétrie » remet tout à zéro.
- **Filtres d'image.** « Couleur > Filtres d'image » : netteté, flou, vibrance, température, ombres, hautes lumières, rotation et courbes RGB. Ils
  n'entrent dans les captures que si « Inclure les filtres dans les captures » est cochée. Les courbes s'exportent en `.cube`.
- **Pastille des réglages.** Elle apparaît quand un réglage d'image est en cours. Un clic remet tout à zéro.

### Contrôler

- **Panneau « Vérifier le plan ».** Il réunit les contrôles qui suivent et les comparaisons à la version précédente.
- **Vue grain.** Montre seulement le détail fin, amplifié, pour juger le grain ou le bruit. « Force » règle l'amplification.
- **Écrêtage.** Rayures rouges sur les blancs brûlés, bleues sur les noirs bouchés.
- **Fausses couleurs.** Touche T : l'exposition en bandes de couleur. Elles ne vont dans les captures que si « Graver dans les captures » est cochée.
- **Pipette de pixel.** Touche X : les valeurs du pixel sous la souris.
- **Scopes.** Le bouton de scopes, dans la barre d'infos, affiche forme d'onde, parade, vectorscope ou histogramme. On peut tirer une zone d'intérêt sur
  l'image, lire les valeurs de scène et choisir le côté A ou B.
- **Fenêtres EXR.** Maj+T dessine la fenêtre d'affichage en bleu et la fenêtre de données en rouge. La ligne est grisée si l'image n'a pas de fenêtres
  différentes.
- **Pixel anamorphique.** Maj+P, ou la pastille Pixel : pixel automatique, carré, anamorphique ou celui du projet. Au départ, captures et exports sont
  remis en pixels carrés ; « Sorties : garder l'anamorphique » change ce choix.

### Gérer la couleur

- **Couleur OCIO.** Dans un projet, la configuration, l'affichage et la vue viennent du projet. Hors projet, ils se choisissent dans « Préférences >
  Couleur (OCIO) ». La case « Couleur OCIO du contexte » coupe la gestion couleur.
- **Affichage et vue.** Deux listes, dans la barre du bas, choisissent l'écran et la vue OCIO.
- **Médias prêts pour l'écran.** La case « Source : médias prêts pour l'écran tels quels » montre vidéos et images fixes sans transformation.
- **Couleur du clip.** « Couleur > Couleur du clip… » règle au même endroit la source, le look du plan, le look de revue et l'écran.
- **Copier la couleur.** Ctrl+Alt+C copie la couleur du clip affiché, Ctrl+Alt+V la colle sur les clips choisis. Au clic droit : « Coller sur toute la
  séquence » et « Remettre comme le projet ».
- **Look du plan.** « Look du plan (tous les clips) » applique le look trouvé dans le plan. S'il n'y en a pas, rien ne change.
- **Look de revue.** « Couleur > Look de revue » charge un LUT (`.cube`, `.3dl`, `.csp`, `.spi1d`, `.spi3d`, `.clf`) ou un CDL (`.cc`, `.ccc`, `.cdl`), ou
  règle un CDL à la main. On choisit à quel moment de la chaîne il s'applique, et on peut garder des préréglages.
- **Look dans les exports.** Le look de revue ne part dans un export ou un envoi que si vous cochez « Inclure le look de revue ».

## 5. Bibliothèque et versions

### Parcourir

- **Bibliothèque.** Ctrl+B. Ses onglets : « Plans », « Dossiers », « Chargés », « Timelines » et « Playlists ». Double-clic : ouvrir. Maj+double-clic :
  ajouter à la suite.
- **Onglet « Plans ».** Séquences, plans, tâches et versions, lus dans les dossiers. re-play lit : il ne déplace et ne renomme rien.
- **Onglet « Timelines ».** Les timelines, montages et revues déjà enregistrés dans le projet.
- **Onglet « Playlists ».** Les playlists de l'outil de suivi (ShotGrid, Kitsu). Clic droit sur une playlist, « À la suite » : ses plans se chargent dans la timeline. Il faut une connexion liée au projet. Si un média n'est pas sur le disque,
  re-play propose de télécharger son aperçu dans le cache.
- **Filtrer.** Tapez un nom, ou un mot-clé : `task:comp`, `id:alpha`, `#urgent`, `status:retake`, `is:latest`, `is:new`, `is:offline`, `is:mine`, `is:sent`,
  `is:unsent`. Un `-` devant exclut.
- **Pastilles de filtre.** Un clic montre ou enlève une tâche, Ctrl+clic montre tout sauf elle, Alt+clic seulement elle.
- **Tags.** Clic droit sur un plan, « Tags » : posez un tag existant ou « Nouveau tag… ». Un tag peut lancer une action (voir le chapitre 18).
- **Frise du plan.** Clic droit, « Frise du plan (V000, versions, envois, retours)… » : l'histoire du plan dans le temps.
- **Toutes les versions à la suite.** Clic droit : re-play met les versions d'un plan l'une après l'autre dans la timeline.

### Changer de version

- **Version suivante ou précédente.** Ctrl+↑ et Ctrl+↓. La version prend la place du clip ; réglages et dessins restent.
- **Panneau « Versions ».** Touche V : toutes les versions du plan, avec tâche, date et auteur s'il est connu. Un clic y passe. Les variantes (v06a,
  v06b) ont chacune leur ligne.
- **Tâche suivante ou précédente.** Alt+↑ et Alt+↓ : la même image dans une autre étape du plan.
- **Nouvelle version disponible.** Une pastille sur le clip prévient. Un clic propose d'y passer ou de comparer. Rien ne change tout seul.
- **Écarter une version.** Clic droit, « Écarter cette version » : elle n'est plus proposée, son fichier ne bouge pas.
- **Corbeille du projet.** « Mettre à la corbeille du projet… » déplace la version dans un dossier du projet. Rien n'est effacé.
- **Retrouver une version.** « Versions écartées… » permet de la remettre ou de la restaurer. re-play refuse d'écarter le V000, une version validée ou un
  média utilisé par le montage.

### Revenir au logiciel

- **Source de l'image.** « Pipeline > Source de l'image affichée » : ouvrir la scène d'origine, la reprendre dans Nuke ou ComfyUI, comparer à la source ou
  au V000. Le menu dépend de ce que re-play retrouve et des logiciels installés.
- **Envoyer vers un logiciel.** « Outils > Envoyer l'image affichée vers » : Nuke, Blender, After Effects, Photoshop, Resolve ou ComfyUI, selon ce qui est
  installé. Vous pouvez ajouter un logiciel. Avec la version gratuite de Resolve, re-play prépare un fichier à importer.

## 6. Créer et régler un projet

### Nouveau projet

- **Créer un projet.** « Fichier > Projet > Nouveau projet… » (Ctrl+Maj+N). La fenêtre montre « CE QUI VA ÊTRE CRÉÉ » ; rien n'est écrit avant
  « Créer le projet ».
- **Point de départ.** « Un devis » (fichier Excel du modèle ou PDF), « Rien pour l'instant », « Un montage reçu » ou « Des premiers médias ». re-play
  pré-remplit ce qu'il peut ; vérifiez les champs, surtout ceux lus dans un PDF.
- **Cadence.** Vérifiez-la avant de créer le projet. Si le point de départ ne la donne pas (un devis ne la dit pas toujours), re-play propose 25 images par seconde.
- **Partir des médias.** « Choisir un dossier de médias… (scanner) » ou « Choisir des fichiers… » : taille, cadence et pixel sont proposés d'après eux.
- **Type de projet.** Test, développement ou production. La fiche demandée s'adapte.
- **Noms et numéros.** « Première image des plans », poignées avant et après, « Exemple de nom de plan » (par exemple SQ01_SH020).
- **Rangement des dossiers.** Comme un projet déjà présent, ou un modèle. L'aperçu montre les dossiers.
- **Plans prévus.** Un tableau liste les plans à créer. Il peut rester vide.
- **Création dans l'outil de suivi.** Une case crée aussi le projet dans l'outil relié. Il faut une connexion qui permet d'écrire.
- **Dossier déjà pris.** Si un dossier du même nom existe, re-play propose « Ouvrir le projet existant » et ne le modifie pas.

### Réglages du projet

- **Ouvrir les réglages.** Cliquez sur le nom du projet en haut à gauche, ou « Fichier > Projet > Réglages du projet… ».
- **Fiche du projet.** Type, client, livraison, échéance… Chaque réponse porte une marque : ● confirmée, ◐ supposée, ○ à demander. Cochez
  « Confirmé » quand vous êtes sûr.
- **Remplir la fiche.** « Remplir d'après le projet » propose des réponses lues dans le projet. Vérifiez, puis « Appliquer ».
- **Questions à poser.** « Copier les questions à poser » met dans le presse-papiers ce qui reste à demander à la production. Rien n'est envoyé.
- **Réglages techniques.** Pixel du projet, format et cadence de livraison, préfixe du numéro client, liste des tâches et rôle des étapes.
- **Où c'est écrit.** Dans le seul fichier `.re-play/projet.json` du projet.

## 7. Ingest : ranger les médias

L'ingest range dans un plan des fichiers venus d'ailleurs, avec le bon nom et le bon numéro de version. Les originaux ne sont jamais déplacés.

- **Ouvrir l'ingest.** « Outils > Ingest : ranger les plans… » (Ctrl+Maj+I), ou depuis l'espace « In/Out ».
- **Ajouter des fichiers.** « + Ajouter des fichiers… », ou glissez-les dans le tableau. Le plan est deviné d'après le nom ; corrigez-le ligne par ligne.
- **Remplir plusieurs lignes.** « Plan de la sélection » change le plan des lignes choisies. « Note commune » vaut pour tout l'ingest.
- **Créer un plan.** « + Nouveau plan… » crée un plan qui manque, avec un nom vérifié.
- **Origine et logiciel.** Ces colonnes notent d'où vient le média. L'information reste dans la fiche de la version.
- **Contrôle qualité.** La colonne « QC » dit ok, à voir ou bloquant. re-play prévient mais ne refuse pas : vous décidez.
- **Lien ou copie.** Sur le même disque, re-play fait un lien : le fichier ne prend pas de place en plus. Attention, c'est alors le même fichier aux deux
  endroits. « Copier au lieu de lier » force une copie.
- **Déclarer.** « Déclarer » montre un récapitulatif, source puis destination. Rien n'est écrit avant votre confirmation.
- **Corriger une déclaration.** « Déclarations… » liste ce qui a été déclaré : corriger, annuler ou restaurer.
- **Ingérer un morceau.** Posez In et Out, puis « Outils > Ajouter le morceau In → Out à l'ingest ». Les morceaux se préparent dans l'espace
  « In/Out » ; « Détecter les coupes » découpe une longue vidéo.

## 8. Montage et conformation

Conformer, c'est relier un montage reçu aux médias du projet pour voir chaque plan à sa place dans le film.

### Ouvrir un montage

- **Importer un montage.** « Fichier > Importer > Un montage (EDL, OTIO, AAF, XML)… ». Il s'ouvre dans l'espace « Montage ».
- **Importer depuis Hiero.** « Un projet Hiero (.hrox)… » liste les séquences et n'ouvre que celle choisie. Avec Hiero Indie, utilisez le script
  « Envoyer à re-play » du plugin.
- **Partir d'une vidéo.** Sans EDL, « Sans EDL : partir de la vidéo du monteur… » découpe la vidéo aux coupes trouvées.
- **Montage en lecture.** Un montage à plusieurs pistes peut s'ouvrir en lecture seule. « Conformer ce montage » donne tous les outils.
- **Cadence et taille.** « Fichier > Vérifier la cadence et la taille du montage… » montre les valeurs trouvées et leur origine. Une EDL ne dit pas sa
  cadence : confirmez-la.
- **Tags d'un montage.** « Les tags d'un montage… » transforme les repères du monteur en tags sur les plans, avec un aperçu avant de poser.

### Le panneau « Préparer »

Il est à gauche de l'image et suit quatre étapes. Une coche verte dit qu'une étape est faite. « Replier » le réduit à une languette.

- **1. Montage.** Cadence, poignées et mesure du calage entre le montage et la vidéo du monteur.
- **2. Médias.** « + Dossier » ajoute un endroit où chercher, « Relier automatiquement » associe les médias. Vous pouvez aussi relier un plan à la main, au
  clic droit : « Relier à un fichier… ».
- **3. Plans VFX.** Marquez les plans à travailler, puis numérotez-les avec un modèle de nom. Vous pouvez numéroter les VFX, la sélection ou tout.
- **4. Dispatcher.** Range les plans dans le projet (voir le chapitre 9).
- **Autres actions.** Le bouton « ⋯ » : mettre à jour le montage, exporter l'EDL corrigée, actualiser les versions.
- **Retrouver les prises par l'image.** Pour une conformation faite depuis une vidéo, re-play cherche dans les rushs les mêmes images que dans la vidéo du
  monteur. Les cases sans résultat sûr restent vides.

### La timeline

- **Outils.** « Sélection », « Rogner », « Glisser », « Couper », « Vitesse » et « Aimant ». Le nom et la touche sont dans l'infobulle. Un outil grisé dit
  pourquoi.
- **Coupes.** « Couper à la tête », « Retirer la coupe », « Coupe précédente » et « Coupe suivante ».
- **Isoler un clip.** « Solo » ne montre que les clips choisis. « Éteindre » cache un clip sans le retirer.
- **Repères.** « Poser un repère » en place un à la tête de lecture.
- **Se déplacer.** Molette : zoom. Maj+molette : défilement. Ctrl+0 montre tout.
- **Déposer un média sur un plan.** Une étiquette dit ce qui va se passer. Maj le compare au plan visé ; Ctrl le pose dans un nouveau layer.
- **Liste des plans.** L'onglet « Liste » montre les plans en tableau. Entrée, sortie, décalage et vitesse s'y modifient ; il s'exporte en `.xlsx` ou `.csv`.
- **Export de la liste vers l'outil de suivi.** « Envoyer les plans au suivi… » crée les plans qui manquent, après confirmation. Un plan existant n'est
  jamais modifié.

### Les layers et les versions

- **Layers d'étape.** Chaque étape du projet (Plate, 3D, Comp…) a sa piste. L'œil l'allume ou l'éteint ; la plus haute piste allumée est celle qu'on voit.
- **Choisir ce qu'on voit.** Dans le bandeau du film : « Montage reçu », « Dernières versions » ou « Versions validées ».
- **Pastilles A et B.** A est la piste à l'image, B celle de comparaison. Un clic ou un glisser les déplace.
- **Référence du monteur.** W ou l'œil de la piste REF compare le montage à la vidéo du monteur.
- **Actualiser.** « Pipeline > Actualiser les versions » relit les dossiers et fait remonter ce qui est arrivé depuis l'ouverture.
- **Avancement du film.** Le bandeau compte les plans par état. Un clic sur un état choisit ces plans.

### Enregistrer et mettre à jour

- **Enregistrer la conformation.** Ctrl+Alt+S, ou « Fichier > Enregistrer la conformation ». Chaque fois, un nouveau fichier numéroté ; le montage reçu
  n'est pas touché.
- **Mettre à jour le montage.** Quand le monteur renvoie une version : « Fichier > Importer > Une nouvelle version du montage ouvert… ». L'aperçu montre
  les plans déplacés, raccourcis, nouveaux ou retirés. Noms, briefs, layers et validations suivent. Rien ne change avant « Appliquer ».
- **Plans incertains.** Les plans « à décider » attendent votre choix. « Défaire la décision » revient en arrière.
- **Changements du montage.** Après la mise à jour, la liste des changements reste visible jusqu'à « C'est vu ».
- **Rendre au monteur.** « Outils > Exporter la timeline > Exporter l'EDL corrigée » reprend les noms de plans et les glissements.

### Le clic droit et la colonne d'un plan

- **Menu d'un plan.** Clic droit sur un plan : brief, versions, statut, nom, poignées, vitesse, solo, dossier. Les plus courants sont aussi dans le menu
  « Plan ».
- **Colonne du plan.** À droite de l'image : « À FAIRE », « FICHIERS REÇUS », la proposition reçue et « Réglages du clip ». « Tous les plans » montre le suivi du
  travail.
- **Plan master.** Un plan réussi peut servir de modèle : clic droit, « Plan master ». Sur un autre plan, « Décliner du plan master » joint son nom et son
  image au brief.

## 9. Distribuer et suivre le travail

- **Écrire le brief.** « Plan > Écrire le brief », ou la section « À FAIRE » de la colonne du plan. Le texte dit ce qu'il y a à faire.
- **Enrichir le brief.** Vous pouvez y joindre des références, une image signalée ou un dessin fait sur l'image.
- **Dispatcher les plans.** Ouvrez l'étape « Dispatcher » ou « Plan > Dispatcher ce plan… ». re-play crée les plans manquants, y range la partie utile du
  média avec ses poignées, et montre d'abord ce qui va être créé.
- **Où ranger.** « Structure du projet », « Modèle d'export » (un chemin à jetons) ou « Dossier à plat » (un fichier par plan, pour un prestataire).
- **Format.** « Selon la source » garde une vidéo en ProRes HQ et des images en EXR. D'autres formats se choisissent dans la liste.
- **Tâches des plans.** Une recette propose des tâches ; vous en ajoutez ou en retirez.
- **V000.** Une case crée le plan sans effet, au format de livraison. Il sert de base de comparaison et reste en lecture seule.
- **Réglages du film.** « Définir le film… » fixe la taille et la cadence de travail, puis les sorties à livrer. re-play prévient si une sortie agrandit
  l'image.
- **Suivi du travail.** « Pipeline > Suivi du travail… » : un plan par ligne, où il en est et le geste suivant. Le suivi marche avec ou sans IA.
- **Exporter les briefs.** « Pipeline > Exporter les briefs… » crée un dossier avec une page lisible, un tableau et une consigne par plan, images
  comprises. Rien n'est envoyé.
- **Timeline des plans VFX.** « Pipeline > Timeline des plans VFX sur le montage » montre la dernière version de chaque plan à sa place dans le film.

## 10. Revue : dessin, note, statut

### Statuer vite

- **Statut d'une touche.** F6 validé, F7 à reprendre, F8 vu, F9 CBB, F10 livré. La revue du jour se crée seule. Rien n'est envoyé.
- **Limite.** F9 et F10 dépendent des statuts du projet : si le statut n'existe pas, re-play le dit.
- **Statut d'un plan.** Clic droit sur un plan, « Statut du plan ». Ce statut est noté dans le projet ; il ne part pas à l'outil de suivi.

### Une revue complète

- **Ouvrir le panneau.** Maj+R. Il suit quatre étapes : « 1 Versions », « 2 Notes », « 3 Verdict », « 4 Envoi ».
- **Créer une revue.** « Créer la revue » prend les médias chargés. Elle se range dans le dossier du plan ; pour des médias hors projet, dans les
  données de re-play.
- **Rouvrir une revue.** « Ouvrir une revue… », ou l'onglet « Revues » qui liste celles du plan affiché.
- **Question de la revue.** Un champ en tête rappelle ce qu'il faut décider.
- **Noter.** Écrivez dans le champ de note, puis « Ajouter la note ». La note garde l'image et le dessin. Si In et Out sont posés, elle vaut pour la
  plage.
- **Verdict.** « Valider », « À reprendre » ou « Vu ». Avec un outil de suivi relié, les boutons prennent ses mots (« Done » et « Retake » avec Kitsu). « Retenir cette version » marque la meilleure parmi plusieurs ; ce n'est pas un statut de l'outil de
  suivi.
- **Corriger une note.** Clic droit sur la note dans le fil : « Modifier la note… », « Changer le verdict » ou « Supprimer la note… ». Un verdict déjà
  publié ne se modifie plus : donnez-en un nouveau.
- **De note en note.** Ctrl+Page↑ et Ctrl+Page↓. Ctrl+Maj+L lit en boucle la plage de la note.
- **Statut manuel.** Dans « AVANCÉ », pour les cas particuliers : bloqué, abandonné, livré.

### Dessiner

- **Dessiner sur l'image.** Touche D : main levée, flèche, cadre ou texte. Maj fait un trait droit, Ctrl+Maj des angles de 15°.
- **Couleur et trait.** La couleur se choisit dans la barre. Ctrl + glisser sur l'image change la taille (← →) et l'opacité (↑ ↓).
- **Retoucher.** Un dessin choisi se supprime avec Suppr. Ctrl+Z annule le dernier trait, « Effacer » retire tout.
- **Contour d'un objet.** Cliquez sur l'objet, ajustez, puis « Poser ». Cet outil demande le plug-in « Masque intelligent » (chapitre 17).

### Terminer et partager

- **Terminer.** « Terminer la revue » montre un récapitulatif, puis propose de publier ou de terminer sans publier. « Rouvrir la revue » la reprend.
- **Annuler.** « Pipeline > Revue > Annuler la revue… » : garder une trace, ou supprimer. Impossible si des verdicts sont déjà publiés.
- **Exporter en PDF.** « Exporter la revue en PDF » : une page par note, avec image, dessin, timecode, verdict et texte.
- **Copier le résumé.** Verdicts et notes en texte dans le presse-papiers, avec les images.
- **Envoyer par mail.** Un brouillon s'ouvre dans votre logiciel de mail. Joignez le PDF vous-même.
- **Résumer dans un salon.** Le bouton « Salon » publie le résumé dans Discord, Slack, Teams, Mattermost, Telegram ou Google Chat, après confirmation. À
  régler dans « Préférences > Messagerie ».
- **Dailies.** Quand de nouvelles versions arrivent, la file de revue les réunit. Un picto ouvre, pour chaque plan, la version précédente puis la nouvelle.

## 11. Publier vers l'outil de suivi

Il faut une connexion à Kitsu, ShotGrid, ftrack ou AYON, passée en « lecture + écriture » (chapitre 19). Au départ, une connexion ne fait que lire. Pour
votre première publication, utilisez un projet d'essai.

- **Publier.** « Publier… » ouvre une fenêtre de confirmation. Elle dit où cela part : outil, adresse, projet et compte.
- **Choisir ce qui part.** Une ligne par plan : décochez ce qui ne doit pas partir. Un double-clic sur la note permet de la corriger.
- **Ce qui est envoyé.** Pour chaque ligne cochée : la version, la capture dessinée, la note et le statut.
- **Pour qui.** Une colonne montre à qui revient la reprise. Si personne n'a le plan, vous pouvez choisir quelqu'un.
- **Avertissements.** Projet absent, plan introuvable, statut qui recule, version non retrouvée : la fenêtre le dit ligne par ligne. En cas de doute sur
  un plan, rien ne part pour lui.
- **Résumer aussi dans le salon.** Une case envoie en même temps le résumé à votre messagerie.
- **Publier au fur et à mesure.** « Préférences > Revue » : le bouton « Publier… » reste disponible pendant la revue, avec la même confirmation.
- **Limiter les projets.** Le champ « Projets où écrire » d'une connexion n'autorise que les projets cités. Vide, il les autorise tous.

## 12. Playlists et supervision

- **Playlist pipeline.** « Pipeline > Playlist pipeline… (plans, versions, dates) » (Ctrl+L) rassemble des versions de plusieurs plans. Choisissez le
  projet, les dates, les plans, les identifiants, la règle de version et l'ordre.
- **Charger la playlist.** « Remplacer la playlist », « Ajouter à la playlist » ou « Enregistrer en bout-à-bout (.repl)… ».
- **Playlist chez l'outil de suivi.** « Pipeline > Créer la playlist chez l'outil de suivi… » fonctionne avec ShotGrid, Kitsu, ftrack et AYON. Il faut une
  revue ouverte et une connexion qui permet d'écrire.
- **Playlist existante.** Si le nom existe déjà, re-play ajoute seulement les versions qui manquent. Il ne retire rien.
- **Supervision d'une séquence.** « Pipeline > Supervision d'une séquence… » montre tous les plans de COSMOS à leur place, chacun dans la tâche et la
  version voulues. Un projet entier est possible, mais long à charger.
- **Changer toute la séquence.** Les pastilles au-dessus des clips changent la tâche de tous les plans. **D** montre la dernière version, **✓** la version
  validée. **A|B** compare à une autre tâche.
- **Changer un seul plan.** Molette sur le clip : version. Clic droit : tâche et version. Un plan sans la tâche voulue montre une étape d'avant, et le
  signale.
- **Préréglages.** L'étoile ★ garde un choix de tâches et de versions pour y revenir.

## 13. Boîte de réception

- **À quoi elle sert.** Ce qui vient de l'extérieur (lien, script, autre lancement, rendu, IA) n'interrompt jamais votre travail : tout attend dans la
  boîte de réception.
- **L'ouvrir.** « Pipeline > Boîte de réception… », ou la pastille « Réception » en haut de la fenêtre.
- **Décider.** « Ouvrir » (dans un nouvel onglet), « Ajouter » (à la suite), « Comparer » (à la version d'avant) ou « Retirer ». Retirer n'efface
  aucun fichier.
- **Trier.** Par plan, utilisateur, date ou version ; un projet à la fois, ou « Tous ».
- **Revue rapide.** Avec « Revue rapide ↑ ↓ », les flèches passent d'une arrivée à l'autre, chacune comparée à la version d'avant.
- **File « À regarder ».** Un bouton charge toutes les versions en attente du projet, la plus ancienne d'abord. Vous statuez avec F6 à F10, puis « Résumé »
  et « Publier… ».
- **Vider la liste.** « Tout marquer comme vu » garde les lignes, « Tout retirer » les enlève.

## 14. Transcoder et exporter

re-play écrit toujours un nouveau fichier. Si le nom est pris, il ajoute `_v02`, `_v03`…

### Transcoder un clip

- **Panneau de transcodage.** « Outils > Transcoder le clip (In → Out)… ». Une ligne en bas résume ce qui va sortir.
- **Codec et qualité.** Vidéos (H.264, ProRes…) ou images EXR, PNG, JPEG, DPX. Un codec absent de votre ffmpeg est grisé, avec la raison.
- **Format et taille.** Comme la source, un ratio (16:9, 2,39:1, 9:16…) ou une taille libre. Si le ratio diffère : bandes noires, recadrage ou étirement.
- **Plage, son et cadence.** Clip entier ou In → Out, avec ou sans son, à une autre cadence si besoin. La durée ne change pas.
- **Graver dans l'image.** Burn-in, infos, filigrane, look de revue, carton d'ouverture et effets du clip : chacun a sa case.
- **Préréglages.** « Enregistrer comme préréglage » garde vos réglages sous un nom.
- **Durées et images pour une IA.** Des options donnent des secondes pleines, ou seulement la première et la dernière image en PNG.
- **Limite.** Un ralenti ou un accéléré à vitesse constante est suivi. Si l'export ne peut pas suivre la vitesse d'un clip, re-play le refuse et dit
  pourquoi.

### Plusieurs exports

- **File d'export.** « Outils > File d'export… » enchaîne les transcodages en arrière-plan. Vous choisissez le dossier de sortie, l'ordre et le nombre de
  travaux à la fois ; la file se met en pause et reprend.
- **Nommer les sorties.** Dans « Avancé », un modèle de nom accepte `{projet}`, `{plan}`, `{tache}`, `{version}`, `{date}`, `{codec}`, `{taille}`,
  `{source}` et `{n}`.
- **Mode expert.** La ligne ffmpeg peut se modifier. Une ligne fausse peut échouer ; re-play empêche d'écraser un fichier.
- **Régions entre marqueurs.** « Outils > Exporter la timeline > Régions entre marqueurs… » : un fichier par région, d'un marqueur au suivant.
- **Images des marqueurs.** « Images des marqueurs (PNG)… » : une image par marqueur.
- **Tags vers un logiciel de montage.** Vos tags deviennent des repères pour Resolve (EDL), Hiero / Nuke Studio (OTIO, si le montage ouvert est un OTIO) ou
  Première (XML ou EDL).

## 15. Envois au client

re-play prépare un dossier prêt à envoyer. Il n'envoie pas les fichiers : vous les déposez vous-même, par FTP ou autrement.

- **Préparer un envoi.** « Outils > Préparer un envoi : ce qui est affiché… » (Ctrl+Maj+E). Cochez les fichiers, choisissez le destinataire, puis
  « Préparer et ouvrir le dossier ».
- **Envoyer les plans validés.** Dans un montage : « Plan > Préparer un envoi : versions validées… ». Si plusieurs versions peuvent partir, re-play demande
  laquelle.
- **Numéro client.** La colonne « Envoyé sous » propose le numéro vu par le client (c001, c002…). Vous pouvez le changer ; un numéro déjà utilisé est
  refusé.
- **Tel quel ou transcodé.** « Tel quel » ne réencode pas. Infos, carton, burn-in et filigrane ne se gravent qu'en transcodant.
- **Note d'accompagnement.** « Note pour le LISEZMOI (optionnel) » est écrite dans le dossier d'envoi.
- **Statut après l'envoi.** re-play propose ensuite de changer le statut dans le suivi. Vous pouvez refuser.
- **Retrouver un envoi.** « Outils > Envois au client… » : ce qui est parti, sous quel numéro et où. « Corriger le numéro… » n'affecte pas le fichier déjà
  parti ; « Rouvrir dans un onglet » rouvre les fichiers.
- **Contrôler la livraison.** « Outils > Contrôler la livraison… » compare les fichiers à ce qui est attendu : résolution, cadence, codec, couleur, niveaux,
  images noires, numérotation, grain. Résultat vert, orange, rouge ou non vérifié. Rien n'est bloqué.
- **Garder les attendus.** « Enregistrer les attendus » les range dans les réglages du projet. Le rapport se copie ou s'enregistre.
- **Document de suivi du client.** « Pipeline > Document de suivi du client… » lit le tableau de votre client : Excel, CSV, lien CSV publié ou outil relié.
  Vous associez les colonnes. re-play n'y écrit jamais.

## 16. Voir et revoir de la 3D

- **Ouvrir un modèle.** Glissez un fichier `obj`, `glTF` ou `GLB` : la vue 3D s'ouvre. Les formats `fbx`, `abc` et `usd`, ainsi que les glTF animés,
  demandent Blender sur le poste.
- **Tourner autour.** Glisser : orbite. Molette : zoom. Ctrl+glisser : déplacer. Maj+glisser : la lumière. Double-clic : cadrer.
- **Modes d'affichage.** Studio, matcap, ombré, normales, damier UV, couleurs par matériau, fil de fer. En plus : contour, boîte, sol et fond.
- **Tournette.** Le modèle ou la caméra tourne en direct ; vitesse, sens et plage au clic droit. « Enregistrer la tournette » en fait une vidéo, sans Blender.
- **Géométrie sur la plate.** Si le fichier contient une caméra, re-play pose la géométrie sur l'image filmée, en fil de fer ou en translucide. Utile pour
  vérifier un tracking.
- **Revue d'asset.** Éclairages de contrôle, textures une par une, silhouette de 1,8 m, notes épinglées sur la surface, contrôles et liste de validation.
  Le verdict rejoint la revue et le PDF.
- **Gros fichiers.** Au-delà d'un seuil réglable, re-play demande avant de lire.
- **Limite.** La vue montre la couleur de base des matériaux. Les textures ne se voient que dans la revue d'asset.

## 17. IA (facultative) et serveur MCP

re-play fonctionne entièrement sans IA. Une IA peut lire et proposer ; elle ne valide pas, ne publie pas et ne supprime rien.

### Tout couper ou tout permettre

- **Interrupteur général.** « Préférences > IA · MCP », case « Fonctions IA permises sur ce poste ». Décochée, les boutons liés à l'IA disparaissent.
- **Voyant IA.** En haut de la fenêtre, s'il y a lieu : gris en lecture seule, vert quand l'IA peut proposer, orange quand elle travaille.

### Les plug-ins IA

Ils s'installent et se coupent un par un dans « Préférences > IA · MCP ». Les deux tournent sur votre poste.

- **Masque intelligent.** Maj+X : un clic sur un objet donne son masque. Vous corrigez avec d'autres clics, puis enregistrez l'image ou la séquence, en PNG
  ou en EXR. Il faut installer son moteur.
- **Notes vocales.** Maj+V pendant une revue : chaque phrase dite devient une note. Le son reste sur le poste et il est effacé après la transcription.
  Coupé au départ ; il faut installer son moteur.
- **Résumer une revue.** « Résumer la revue (IA) » demande un résumé des notes à l'IA réglée dans « Préférences > Connecteurs » : locale (Ollama, LM Studio) ou
  en ligne. Avec une IA en ligne, les notes partent chez son fournisseur.

### Confier un travail à une IA

- **Demande à l'IA.** Dans une revue, « Demande IA » transforme la note, le dessin et la plage en demande. Rien ne part : une IA branchée la lira.
- **Lancer depuis le suivi.** « Pipeline > Suivi du travail… » ouvre l'IA choisie sur un plan, avec sa consigne complète. Chaque ouverture demande un clic.
- **Suivre et répondre.** Le suivi montre les étapes et les images d'avancement. « Écrire à l'IA… » lui laisse un message.
- **Donner un accord.** Quand l'IA demande une dépense ou un envoi en ligne, répondez avec « Donner l'accord » ou « Refuser ».
- **Juger une proposition.** Elle arrive dans la boîte de réception, à comparer à la version de départ : « Valider », « Demander une modification » ou refuser.
- **Démarrage automatique.** Coupé au départ, Windows seulement. Un veilleur lance l'IA choisie quand une reprise l'attend. Seul Claude Code est lancé avec des
  outils limités à re-play ; lisez l'avertissement avant de choisir une autre IA.

### Le serveur MCP

MCP est un moyen standard de relier une IA à un logiciel.

- **Brancher une IA.** « Préférences > IA · MCP » donne la commande à copier pour Claude Code et le texte JSON pour un autre logiciel.
- **Autoriser l'écriture.** « MCP activé » est décochée au départ : l'IA ne peut que lire. Cochée, elle peut envoyer et proposer, toujours dans la boîte de
  réception. « Lecture seule » coupe à nouveau l'écriture.
- **Limites de l'accès.** Une IA branchée peut lire les projets connus de re-play, même avec « MCP activé » décochée. Pour tout couper, retirez re-play des
  serveurs MCP dans les réglages de l'IA.
- **Montrer les images.** « L'IA voit les images » est décochée au départ. Une IA en ligne enverrait l'image chez son fournisseur.
- **Plafonds de crédits.** Par demande et par jour. Au-delà, l'IA doit demander un accord.
- **Contexte pour l'IA.** « Préparer le contexte » vous aide à écrire vos règles dans un fichier lisible. « Que sait l'IA de moi ? » montre ce qu'elle lira.
- **Journal.** Chaque appel de l'IA y est noté.

## 18. Réglages

« Édition > Préférences… » (Ctrl+,). Les changements s'enregistrent tout de suite. « Chercher un réglage » retrouve une ligne par son nom.

- **Mode admin et mode graphiste.** Le mode graphiste verrouille les réglages qui touchent tout le poste (projets, couleur, connecteurs…). Il évite les
  erreurs ; ce n'est pas une protection par mot de passe.
- **Raccourcis.** Chaque touche se change. Préréglages re-play, RV, Nuke, Resolve et Hiero ; un jeu s'exporte et s'importe.
- **Lecture et performances.** Part de la mémoire, lectures en parallèle, affichage des images manquantes. « Optimiser pour cette machine » mesure le poste et
  propose des réglages.
- **Apparence.** Langue (français, anglais), taille, fond, couleur d'accent, coins, traits, animations. Visible au prochain lancement.
- **Studio.** Nom du studio, votre nom, et les personnes qui partagent ce poste : chacune signe sous son nom.
- **Partager les réglages.** « Exporter les réglages de ce poste… » et « Importer des réglages… » équipent plusieurs postes. Les mots de passe ne partent pas ;
  l'import demande le mode admin.
- **Projets.** Profil de studio, dossiers de projets et lecture d'un projet (chapitre 1).
- **Couleur (OCIO).** Configuration, affichage, vue et cadence hors projet ; OCIO oui ou non dans un projet.
- **Statuts et tags.** Couleur, picto et motif des clips. La première règle qui correspond l'emporte ; glissez une ligne pour changer l'ordre.
- **Correspondance.** Relie les statuts, tags et drapeaux de re-play à ceux de vos outils. Le sens de chaque lien se choisit ; ∅ veut dire que la note part sans
  changer le statut.
- **Burn-in et filigrane.** Choisissez ce qui s'inscrit sur l'image, où, avec quelle taille. Plusieurs configurations sont possibles ; Maj+H passe à la suivante.
  « À l'écran » et « Gravé » sont deux cases séparées.
- **Son.** Sortie audio habituelle, et celle à prendre avec une sortie vidéo.
- **Messagerie.** Discord, Slack, Teams, Mattermost, Telegram, Google Chat et e-mail. « Tester » envoie un message d'essai, après confirmation.
- **Connecteurs et plugins.** Voir le chapitre 19.
- **Stockage.** Dossier et taille du cache, copies locales, médias retrouvés, correspondance entre les chemins Windows et Mac.
- **Actions.** Un tag peut lancer un script Nuke, un script Python ou une commande. Des exemples sont prêts à charger ; « Essayer » lance l'action sur le clip
  affiché. Une action partagée par un projet demande votre autorisation la première fois.
- **Revue.** Publication au fur et à mesure, journal de revue, statuts favoris du panneau.
- **Avancé.** « Réinitialiser re-play… » efface ce que re-play a mémorisé, après une sauvegarde. Les projets et les médias ne sont pas touchés.

## 19. Connecteurs, plugins et ferme de rendu

### Les connexions

- **Ajouter une connexion.** « Préférences > Connecteurs ». Outils de suivi : Kitsu, ShotGrid / Flow Production Tracking, ftrack, AYON.
- **Autres connexions.** Prism, IA, fermes Deadline, Flamenco et OpenCue, et « Fichiers (sans serveur) », toujours disponible.
- **Bibliothèques à installer.** Certaines connexions demandent une bibliothèque ; un bouton l'installe.
- **Tester.** « Tester » vérifie la connexion. « Vérifier » explique ce qui bloque et permet de copier un diagnostic.
- **Lecture seule au départ.** Pour publier, passez la connexion en « lecture + écriture ».
- **Relier les projets.** « Régler… » associe vos projets à ceux de l'outil. re-play signale ce qui manque d'un côté ou de l'autre.
- **Mots de passe.** Ils vont dans le trousseau du système, jamais dans un fichier de re-play.

### Ouvrir re-play depuis un autre outil

- **Plugins.** « Préférences > Plugins » installe un menu « re-play » dans Nuke, Hiero, After Effects ou Blender. « Retirer » l'enlève. Le logiciel doit
  avoir été lancé au moins une fois.
- **Liens replay://.** Un lien dans une page web ou un mail ouvre les médias dans re-play. À activer dans la même page. Si une session est ouverte, le
  lien va dans la boîte de réception.
- **Depuis Kitsu.** Un bouton « Ouvrir dans re-play » envoie les versions choisies dans la boîte de réception. Coupé au départ : activez-le, puis collez
  l'adresse d'action dans Kitsu. Elle contient un jeton : ne la partagez pas.
- **Ouvrir avec.** La même page propose re-play dans le menu « Ouvrir avec » du système. Le lecteur habituel n'est pas remplacé.

### Ferme de rendu

- **Suivre les rendus.** Avec une connexion de ferme, un picto en haut de la fenêtre montre les rendus, leur avancement et leurs erreurs. « Ouvrir les
  images » montre ce qui est déjà calculé.
- **Envoyer un travail.** « Nouveau job… » : transcodage, décodage R3D ou contrôle qualité. Il faut une connexion en écriture et la case « Autoriser l'envoi de
  jobs ». Un résumé est à confirmer avant l'envoi.
- **Annuler un travail.** « Annuler le job » ne concerne que ceux envoyés par re-play.

## 20. Ligne de commande

La commande `replay` ouvre des plans depuis un terminal. Avec les sources, ajoutez le dossier `bin/` à votre PATH ; il faut Python.

```
replay <action> <projet> [séquence] [plan] [tâche] [version] [options]
```

Un mot absent veut dire « tout ». `last` est la dernière version, `client` la dernière envoyée au client, `*` remplace n'importe quoi.

- **Ouvrir.** `replay open DEMO COSMOS` (ou `o`). Options : `--status`, `--since`, `--append`.
- **Comparer.** `replay compare DEMO SH010 comp v002 v003` (ou `cmp`). Options : `--wipe`, `--side`, `--diff`, `--stack`.
- **Créer une revue.** `replay review DEMO COSMOS` (ou `rv`). `--resume` rouvre la dernière revue non terminée.
- **Préparer une livraison.** `replay deliver DEMO` (ou `dl`) ouvre la fenêtre d'envoi. `--dry` affiche seulement ce qui partirait ; `--to` choisit le
  destinataire. Rien n'est envoyé.
- **Lister.** `replay list DEMO` (ou `ls`). `--client` montre les numéros client.
- **Compléter avec Tab.** `replay completion powershell`, `bash` ou `zsh` donne le script à ajouter à votre terminal.
- **Autorisation.** Ces commandes demandent la case « MCP activé » (« Préférences > IA · MCP »), décochée au départ. `list` et `deliver --dry` marchent
  toujours.
- **Session ouverte.** La demande va dans la boîte de réception. Si re-play est fermé, il démarre avec elle.
- **Codes de sortie.** 0 : fait. 1 : rien trouvé ou demande refusée. 2 : commande mal écrite. 3 : « MCP activé » est coupé.

**Lancer re-play avec des options.** Le programme accepte aussi directement des fichiers :

| Option | Effet |
|---|---|
| `<fichiers>` | ouvre ces médias, montages ou timelines |
| `--ajouter` | les ajoute à la suite |
| `--comparer MODE` | compare les deux premiers : `volet_h`, `volet_v`, `cote`, `difference`, `empiler` |
| `--conformer` | ouvre le montage donné en conformation |
| `--revue FICHIER` | ouvre une revue |
| `--playlist-pipe [PROJET]` | ouvre la playlist pipeline |
| `--livrer DESTINATAIRE` | ouvre la fenêtre d'envoi |
| `--fps N` | cadence de lecture |
| `--colorspace NOM` | espace couleur de la source |
| `--nouvelle-fenetre` | ouvre une autre fenêtre |
| `--version` | affiche la version |
| `--diagnostic` | affiche le diagnostic du poste |
| `--mcp` | démarre le serveur MCP, pour une IA |

## 21. Mac et Linux

- **Touches sur Mac.** Cmd remplace Ctrl partout. Les menus sont dans la barre du système.
- **Installation sur Mac.** Il faut une puce Apple et macOS 14 ou plus récent. Ouvrez le `.dmg` et glissez re-play dans Applications. L'application n'est pas signée par Apple : au premier lancement, autorisez-la dans
  « Réglages Système > Confidentialité et sécurité ».
- **Liens et fichiers sur Mac.** Les liens `replay://` et « Ouvrir avec » viennent de l'application installée, pas d'un lancement depuis les sources.
- **Installation sur Linux.** Rendez le fichier `.AppImage` exécutable, puis ouvrez-le. La carte graphique doit gérer OpenGL 3.3.
- **Mots de passe sur Linux.** Il faut un trousseau (GNOME Keyring ou KWallet). Sans lui, ils sont oubliés à la fermeture.
- **Chemins partagés.** Un même serveur n'a pas la même adresse sur Windows, Mac et Linux. « Préférences > Stockage » fait la correspondance.
- **Ce qui n'existe que sur Windows.** Le démarrage automatique de l'IA.

## 22. Aide et dépannage

- **Guide.** F1 : un résumé dans re-play.
- **Rechercher une action.** Ctrl+K : tapez quelques lettres, puis Entrée. Une action indisponible apparaît grisée, avec la raison.
- **Actions autour du curseur.** Ctrl+Espace ouvre neuf boutons : lecture, clips, version, dessin, volet, panneau revue.
- **Visite guidée.** « Aide > Visite guidée » montre les principaux boutons.
- **Nouveautés.** « Aide > Nouveautés… » liste les changements de chaque version.
- **Version installée.** « Aide > À propos de re-play… ». Une version de test expire 60 jours après sa fabrication ; la date y figure, et un message prévient
  dans les deux dernières semaines.
- **Envoyer un retour.** « Aide > Envoyer un retour… » prépare un texte ou un `.zip`. Chemins, noms et adresses y sont masqués. Relisez, puis envoyez-le
  vous-même.
- **Copier le diagnostic.** « Aide > Copier le diagnostic » : l'état du poste, sans chemins privés.
- **Nettoyer.** « Outils > Mémoire > Nettoyer les fichiers temporaires… » libère de la place. Projets, V000, revues et préférences ne sont jamais touchés.

---

## Annexe A : tous les raccourcis

Jeu re-play, réglé au départ. Tout se change dans « Préférences > Raccourcis ».

### Lecture

| Touche | Action |
|---|---|
| Espace | Lecture / pause |
| K | Pause |
| L | Lecture avant |
| J | Lecture arrière |
| Entrée (clavier ou pavé numérique) | Stop (retour au in) |
| ← | Image précédente |
| → | Image suivante |
| Maj+← ou Début | Aller au in |
| Maj+→ ou Fin | Aller au out |
| I | Poser le in |
| O | Poser le out |
| Maj+I | Effacer le in |
| Maj+O | Effacer le out |
| Ctrl+Maj+M | Couper / rétablir le son de référence |

### Clips

| Touche | Action |
|---|---|
| Ctrl+Tab | Onglet de session suivant |
| Ctrl+Maj+Tab | Onglet de session précédent |
| ↑ | Clip précédent |
| ↓ | Clip suivant |
| Page↑ | Saut au clip précédent |
| Page↓ | Saut au clip suivant |
| Ctrl+← | Clip précédent, in / out sur ses bords |
| Ctrl+→ | Clip suivant, in / out sur ses bords |
| Ctrl+Alt+C | Copier la couleur du clip affiché |
| Ctrl+Alt+V | Coller la couleur sur les clips choisis (ou le clip affiché) |
| Ctrl+↑ | Version suivante |
| Ctrl+↓ | Version précédente |
| V | Versions disponibles du clip |
| Alt+↑ | Tâche suivante |
| Alt+↓ | Tâche précédente |
| Alt+← | Décaler B d'une image (−) |
| Alt+→ | Décaler B d'une image (+) |
| Maj+C | Couper le clip à la tête de lecture |
| Q | Raccourcir le début du clip jusqu'à la tête |
| Maj+Q | Raccourcir la fin du clip jusqu'à la tête |
| Maj+Suppr ou Maj+Retour arrière | Supprimer l'intervalle in → out |
| Ctrl+V | Ouvrir le chemin ou le lien du presse-papiers |
| Suppr ou Retour arrière | Retirer les clips choisis |
| Échap | Sortir (grille, plein écran, choix) |

### Vue

| Touche | Action |
|---|---|
| F5 | Mode présentation (plein écran, interface masquée) |
| F | Ajuster à la fenêtre |
| 1 ou & | Échelle 1:1 |
| M | Miroir horizontal |
| Maj+M | Retourner (vertical) |
| H | Infos sur l'image |
| Maj+H | Burn-in : configuration suivante |
| X | Pipette de pixel |
| Maj+X | Masque intelligent (plug-in IA) |
| Maj+P | Pixel du clip : carré, anamorphique… (menu rapide) |
| C | Guides de cadrage |
| T | Fausses couleurs (exposition en bandes) |
| Maj+T | Cadres de la fenêtre EXR (affichage / données) |
| U | Vue 360° (images panoramiques) |
| Maj+B | Loupe de timeline (images voisines et son sous l'image) |
| Maj+F | Effets du clip (panneau : flip, flop, transformation, recadrage, opacité, flou, titre) |
| Z | Forme du volet A/B |
| + ou = | Exposition + 0,5 |
| − | Exposition − 0,5 |
| [ | Couche précédente |
| ] | Couche suivante |
| Ctrl+Espace | Actions (neuf boutons autour du curseur) |

### Revue

| Touche | Action |
|---|---|
| Maj+R | Panneau revue (ouvrir / fermer) |
| D | Dessiner sur l'image |
| Maj+V | Noter à la voix (plug-in IA) : marche / arrêt |
| F6 | Statut : validé |
| F7 | Statut : à reprendre |
| F8 | Statut : vu |
| F9 | Statut : touche libre 1 (CBB) |
| F10 | Statut : touche libre 2 (livré) |
| Ctrl+Page↑ | Note précédente (notes, statuts, dessins de la timeline) |
| Ctrl+Page↓ | Note suivante (notes, statuts, dessins de la timeline) |
| Ctrl+Maj+L | Boucle sur la plage de la note |
| W | Volet A/B |
| Maj+W | Même image avec / sans look |
| Ctrl+Z | Annuler le dernier trait |

### Canaux

| Touche | Action |
|---|---|
| R | Canal rouge |
| G | Canal vert (tenu + glisser : gamma) |
| Alt+G | Canal vert (variante) |
| B | Canal bleu |
| A | Canal alpha |
| Maj+L | Luminance |

### Gestes

| Touche | Action |
|---|---|
| E | Exposition (tenu + glisser) |
| S | Saturation (tenu + glisser) |
| N | Niveaux (tenu + glisser) |
| Maj+E | Exposition à zéro |
| Maj+G | Gamma à 1 |
| Maj+S | Saturation à 1 |
| Maj+N | Niveaux à zéro |

### Menus

| Touche | Action |
|---|---|
| Ctrl+K | Rechercher une action… |

### Timeline

| Touche | Action |
|---|---|
| Ctrl+Alt+F | Outil Sélection |
| Ctrl+Alt+T | Outil Rogner (début ou fin du clip) |
| Ctrl+Alt+G | Outil Glisser (le contenu glisse dans le clip) |
| Ctrl+Alt+D | Outil Couper |
| Ctrl+Alt+R | Outil Vitesse |
| Ctrl+Alt+N | Aimant (allumer / éteindre) |
| Ctrl+Alt+X | Couper à la tête de lecture (timeline) |
| Ctrl+Alt+W | Retirer la coupe la plus proche de la tête (timeline) |
| Ctrl+Alt+M | Marquer VFX les clips choisis (timeline) |
| Ctrl+Alt+O | Solo sur les clips choisis (timeline) |
| Ctrl+Alt+E | Éteindre les clips choisis (timeline) |
| Ctrl+Alt+B | Poser un repère à la tête de lecture (timeline) |
| Ctrl++ ou Ctrl+= | Zoom avant (timeline) |
| Ctrl+− | Zoom arrière (timeline) |
| Ctrl+0 | Tout montrer (timeline) |
| Ctrl+Alt+↓ | Case suivante (timeline) |
| Ctrl+Alt+↑ | Case précédente (timeline) |
| Ctrl+Alt+S | Enregistrer la conformation (timeline) |

### Touches des menus

| Touche | Action |
|---|---|
| Ctrl+O | Ouvrir |
| Ctrl+N | Nouvelle timeline |
| Ctrl+T | Nouvel onglet de timeline |
| Ctrl+W | Fermer l'onglet de timeline |
| Ctrl+S | Enregistrer dans le projet |
| Ctrl+Maj+S | Enregistrer la timeline sous |
| Ctrl+Maj+N | Nouveau projet |
| Ctrl+Z | Annuler |
| Ctrl+Y ou Ctrl+Maj+Z | Rétablir |
| Ctrl+Maj+C | Capturer l'image |
| Ctrl+, | Préférences |
| Ctrl+B | Bibliothèque |
| P | Inspecteur |
| Ctrl+I | Infos du média |
| Ctrl+F | Plein écran |
| Ctrl+Maj+F | Démarrer ou arrêter la sortie vidéo |
| Ctrl+L | Playlist pipeline |
| Ctrl+Maj+I | Ingest |
| Ctrl+Maj+E | Préparer un envoi |
| F1 | Guide |
| F2 | Espace Regarder |
| Maj+F2 | Espace Montage |
| F3 | Espace Revues |
| F4 | Espace In/Out |

### Ce que changent les autres préréglages

| Préréglage | Principales différences |
|---|---|
| RV | [ et ] posent In et Out ; ↑ lit en avant, ↓ en arrière ; Maj+↑ et Maj+↓ changent de clip ; Ctrl+[ et Ctrl+] changent de couche ; Ctrl+D dessine |
| Nuke | Alt+← et Alt+→ changent de clip ; Alt+Maj+← et Alt+Maj+→ décalent B ; Alt+1 affiche à 100 % ; Y montre la luminance ; Ctrl+D dessine |
| Resolve | Alt+I et Alt+O effacent In et Out ; Maj+Z ajuste à la fenêtre ; Maj+Y montre la luminance ; Ctrl+D dessine |
| Hiero | ↑ et ↓ vont de case en case ; Maj+↑ et Maj+↓ changent de clip ; N active l'aimant ; Ctrl+Alt+N règle les niveaux ; Ctrl+D dessine |

## Annexe B : tous les menus

Une ligne grisée dit pourquoi dans son infobulle.

### Fichier

| Entrée | Ce qu'elle fait |
|---|---|
| Ouvrir… | Ouvre médias, séquences, timelines, montages, revues ou tags. |
| Importer > Un média… | Ajoute des médias à la suite. |
| Importer > Un montage (EDL, OTIO, AAF, XML)… | Ouvre un montage dans l'espace Montage. |
| Importer > Une nouvelle version du montage ouvert… | Compare la nouvelle version au montage ouvert et reporte le travail. |
| Importer > Un projet Hiero (.hrox)… | Ouvre une séquence choisie dans un projet Hiero. |
| Importer > Les tags d'un montage… | Transforme des repères en tags sur les plans. |
| Nouvelle timeline (vide) | Repart d'une timeline vide. |
| Nouvel onglet de timeline | Ouvre une timeline à côté. |
| Fermer l'onglet de timeline | Enregistre l'onglet, puis le ferme. |
| Enregistrer dans le projet | Range la timeline dans le dossier du jour du projet. |
| Enregistrer la conformation | Écrit la conformation dans un nouveau fichier numéroté. |
| Vérifier la cadence et la taille du montage… | Montre et corrige les valeurs du montage. |
| Enregistrer la timeline sous… | Enregistre à l'endroit choisi. |
| Enregistrer comme bout-à-bout | Garde les médias à la suite dans une timeline. |
| Projet > Nouveau projet… | Crée un projet. |
| Projet > Ouvrir un projet… | Montre un dossier de projet dans la bibliothèque. |
| Projet > Réglages du projet… | Ouvre la fiche et les réglages du projet. |
| Quitter | Ferme re-play. |

### Édition

| Entrée | Ce qu'elle fait |
|---|---|
| Annuler | Défait le dernier geste. |
| Rétablir | Refait le geste annulé. |
| Historique | Liste les derniers gestes. |
| Remplacer le média du clip… | Met un autre fichier à la même place. |
| Re-lier les médias introuvables… | Cherche dans un dossier les médias perdus. |
| Capturer l'image | Enregistre et copie l'image affichée. |
| Captures : image seule, sans infos | Retire des captures ce qui est affiché par-dessus. |
| Couper à la tête | Coupe le clip en deux. |
| Raccourcir le début | Retire ce qui est avant la tête de lecture. |
| Raccourcir la fin | Retire ce qui est après la tête de lecture. |
| Supprimer l'intervalle | Retire ce qui est entre In et Out. |
| Préférences… | Ouvre les réglages. |

### Affichage

| Entrée | Ce qu'elle fait |
|---|---|
| Panneaux > Bibliothèque | Ouvre ou ferme la bibliothèque. |
| Panneaux > Inspecteur | Ouvre ou ferme les réglages d'image. |
| Panneaux > Panneau revue | Ouvre ou ferme la revue. |
| Panneaux > Infos du média | Montre le chemin et les métadonnées. |
| Panneaux > Loupe de timeline | Montre les images voisines et l'onde. |
| Panneaux > Effets du clip | Ouvre le panneau des effets d'affichage. |
| Panneaux > Effets actifs (avec / sans) | Allume ou éteint les effets. |
| Panneaux > À gauche, À droite | Déplace un panneau. |
| Panneaux > Disposition d'origine | Remet les panneaux à leur place. |
| Sur l'image > Infos sur l'image | Affiche nom, image, taille, cadence. |
| Sur l'image > Bandeau d'image | Affiche plan, image et timecode en bas. |
| Sur l'image > Burn-in | Affiche les textes de production. |
| Sur l'image > Filigrane | Affiche le filigrane. |
| Sur l'image > Guides de cadrage | Affiche masques, zones de sécurité et croix. |
| Contrôler > Pipette de pixel | Lit les valeurs d'un pixel. |
| Contrôler > Fausses couleurs | Montre l'exposition en bandes de couleur. |
| Contrôler > Cadres de la fenêtre EXR | Dessine les fenêtres d'affichage et de données. |
| Contrôler > Pixel | Choisit le pixel du clip : carré, anamorphique, projet. |
| Contrôler > Vue 360° | Active la vue panoramique. |
| Contrôler > Format 360° | Choisit le type d'image panoramique. |
| Contrôler > Recentrer la vue | Remet la vue 360° de face. |
| Plein écran | Agrandit re-play à tout l'écran. |
| Mode présentation | Montre l'image seule. |
| Présenter sur un écran | Choisit l'écran et ce qui reste visible. |
| Son de référence (piste sous les plans) | Choisit et règle le son de référence. |
| Démarrer la sortie vidéo | Envoie l'image sur un autre écran, ou l'arrête. |
| Sortie vidéo (autre écran) | Choisit l'écran, ou la fenêtre à partager. |

### Couleur

| Entrée | Ce qu'elle fait |
|---|---|
| Couleur du clip… | Règle toute la couleur du clip affiché. |
| Couleur OCIO du contexte | Active ou coupe la gestion couleur. |
| Source : médias prêts pour l'écran tels quels | Montre ces médias sans transformation. |
| Préférences couleur… | Ouvre les réglages de couleur. |
| Look du plan (tous les clips) | Applique le look trouvé dans chaque plan. |
| Comparer avec / sans look | Montre l'image avec et sans look. |
| Look de revue | Charge, règle, compare ou retire un LUT ou un CDL. |
| Filtres d'image | Règle, coupe ou remet à zéro filtres et courbes ; exporte les courbes. |
| Contexte : … | Dit d'où viennent les réglages. C'est une information, pas une action. |
| Règles couleur du studio… | Montre les règles du profil. Visible seulement si le profil en a. |

### Plan

Ce menu sert dans une conformation.

| Entrée | Ce qu'elle fait |
|---|---|
| Écrire le brief | Ouvre le texte du travail à faire. |
| Statut du plan | Pose un statut (F6 à F10). |
| Marquer VFX / Retirer la marque VFX | Dit si le plan est à travailler. |
| Solo sur ce clip / Quitter le solo | Ne montre que ce clip. |
| Éteindre ce clip / Rallumer ce clip | Cache ou remontre le clip. |
| Dispatcher ce plan… | Range le plan dans le projet. |
| Préparer un envoi : versions validées… | Prépare l'envoi des plans validés. |

### Pipeline

| Entrée | Ce qu'elle fait |
|---|---|
| Revue > Créer la revue | Crée une revue avec les médias chargés. |
| Revue > Ouvrir une revue… | Rouvre une revue. |
| Revue > Terminer la revue | Montre le récapitulatif, puis publie ou non. |
| Revue > Annuler la revue… | Abandonne la revue sans publier. |
| Revue > Exporter la revue en PDF | Écrit un PDF, une page par note. |
| Revue > Enregistrer la revue sous… | Renomme ou duplique la revue. |
| Revue > Copier le résumé | Copie verdicts, notes et images. |
| Revue > Envoyer par mail… | Prépare un brouillon de mail. |
| Playlist pipeline… (plans, versions, dates) | Rassemble des versions de plusieurs plans. |
| Créer la playlist chez l'outil de suivi… | Crée ou complète une playlist, après confirmation. |
| Supervision d'une séquence… | Montre une séquence entière, tâche et version au choix. |
| Suivi du travail… | Montre où en est chaque plan. |
| Exporter les briefs… | Crée un dossier avec les consignes. |
| Timeline des plans VFX sur le montage | Montre les plans VFX à leur place. |
| Actualiser les versions | Relit les dossiers du projet. |
| Boîte de réception… | Montre ce qui est arrivé de l'extérieur. |
| Document de suivi du client… | Lit le tableau de suivi du client. |
| Source de l'image affichée | Rouvre ou compare l'origine de l'image. |
| Connecteurs… | Ouvre les réglages des connexions. |

### Outils

| Entrée | Ce qu'elle fait |
|---|---|
| Transcoder le clip (In → Out)… | Convertit le clip dans un nouveau fichier. |
| File d'export… | Enchaîne plusieurs transcodages. |
| Exporter la timeline > Régions entre marqueurs… | Écrit un fichier par région. |
| Exporter la timeline > Images des marqueurs (PNG)… | Écrit une image par marqueur. |
| Exporter la timeline > Tags du montage pour Resolve (EDL)… | Donne les tags en repères pour Resolve. |
| Exporter la timeline > Tags du montage pour Hiero / Nuke Studio (OTIO)… | Donne les tags en repères, si le montage est un OTIO. |
| Exporter la timeline > Tags du montage pour Première (XML)… | Donne la séquence et ses repères. |
| Exporter la timeline > Tags du montage pour Première (EDL)… | Donne une EDL avec un repère par plan tagué. |
| Exporter la timeline > Exporter l'EDL corrigée | Écrit une EDL avec les noms de plans et les glissements. |
| Ingest : ranger les plans… | Range des fichiers dans les plans. |
| Ajouter le morceau In → Out à l'ingest | Prépare un morceau du clip. |
| Préparer un envoi : ce qui est affiché… | Prépare un dossier d'envoi. |
| Envois au client… | Montre ce qui est parti. |
| Contrôler la livraison… | Compare des fichiers aux attendus. |
| Envoyer l'image affichée vers | Ouvre l'image dans un autre logiciel. |
| Mémoire > Mettre tout le clip affiché en cache | Charge le clip en mémoire. |
| Mémoire > Vider le cache RAM | Libère la mémoire. |
| Mémoire > Nettoyer les fichiers temporaires… | Libère de la place sur le disque. |

### Aide

| Entrée | Ce qu'elle fait |
|---|---|
| Guide de re-play | Ouvre le résumé intégré. |
| Rechercher une action… | Trouve et lance une action par son nom. |
| Visite guidée | Montre les principaux boutons. |
| Assistant de configuration… | Rouvre l'assistant du premier lancement. |
| Ouvrir le journal | Ouvre le journal de re-play. |
| Ouvrir le fichier des préférences | Ouvre `preferences.json`, pour un usage avancé. |
| Copier le diagnostic | Copie l'état du poste. |
| Envoyer un retour… | Prépare un message ou un `.zip`, sans rien envoyer. |
| Nouveautés… | Montre les changements par version. |
| À propos de re-play… | Donne la version et la date. |
