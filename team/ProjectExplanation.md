# Suivi de la Planification du Projet

## 1. Implémentation des Fonctionnalités

### Itération 1

- [x] **Histoire 1** : L'utilisateur peut naviguer parmi les morceaux présents sur son ordinateur (fichiers .mp3, .flac,
      etc.) enregistrés dans un dossier spécifique. Il peut sélectionner un morceau pour l'écouter. De plus, l'utilisateur
      peut consulter la durée totale du morceau ainsi que le temps écoulé depuis le début de la lecture.
- [x] **Histoire 3** : Lors de la lecture d'un morceau, un curseur affiche l'avancement de la lecture et permet de
      naviguer vers n'importe quel moment du morceau. Des boutons permettent d'interagir avec la lecture (pause, suivant,
      précédent, etc.), et un autre curseur permet de contrôler le volume.
- [x] **Histoire 4** : L'utilisateur peut modifier les métadonnées des morceaux, telles que les artistes, le titre du
      morceau et le nom de l'album.
- [x] **Histoire 6** : L'utilisateur peut ajouter des tags prédéfinis ainsi que ses propres tags aux morceaux. Ces tags
      sont visibles dans le menu principal.
- [x] **Histoire 7** : Dans le menu de navigation, l'utilisateur peut rechercher un morceau en écrivant son titre, le
      nom de l'artiste, le nom de l'album ou les tags associés.
- [x] **Histoire Bonus 1** : Filtre anti-grossièreté pour les tags créés par l'utilisateur.

### Itération 2

- [x] **Histoire 1** :
      L'utilisateur peut supprimer des sons qu'il avait ajoutés au préalable.

- [x] **Histoire 2** :
      Création d'une file d'attente que l'utilisateur peut remplir. Les prochains sons joués seront ceux présents dans la
      file d'attente jusqu'à ce que celle-ci soit vide.
      L'utilisateur peut supprimer un son ou tous les sons de la file d'attente.
- [x] **Histoire 4** :
      Changement de couleurs de la fenêtre de changement de méta-donnée et modification de celle-ci.

- [x] **Histoire 6** :
      Affiche un pop up d'erreur si un tag non autorisé est ajouté par l'utilisateur.
      Changement de la couleur de la fenêtre et modification de celle-ci.

- [x] **Histoire 8** :
      L'utilisateur peut créer des playlists et y ajouter des musiques. On peut changer l'ordre des musiques grâce à un drag
      and drop.
      On peut également supprimer une playlist.

- [x] **Histoire 13** :
      L'utilisateur peut importer les paroles d'une musique (en format .lrc) et les afficher dans l'application en appuyant
      sur le son couramment joué.
      il peut également supprimer les paroles.
- [x] **Histoire 19** :
      L'utilisateur peut importer une image à une musique. Celle-ci est affiché à côté de la musique et elle peut être
      affiché en grand lorsqu'on clique sur la pochette du son couramment joué.
      La pochette peut également être supprimée.

### Itération 3

- [x] **Histoire 14** :
      L'utilisateur peut importer les paroles synchronisées d'un morceau. Ensuite, lors de la
      lecture d'un morceau pour lequel des des paroles synchronisées ont été importées,
      l'utilisateur peut voir défiler les paroles en accord avec la musique.

- [x] **Histoire 21** :
      Une playlist particulière, appelée « Favoris », doit exister par défaut dans l'application.
      L'utilisateur peut y ajouter des morceaux facilement.
- [x] **Refactor** :
      Refactor du code général
- [x] **Histoire Bonus 2** :
  L'utilisateur peut trouver une musique de son répertoire en cherchant les paroles de celle-ci dans la barre de recherche(3 mots sont nécéssaire)

### Itération 4

- [x] **Histoire 18** : 
  Le multilinguisme,
  l’utilisateur peut choisir la langue de l’application dans un menu d’options. Les trois
  langues disponibles sont le français, le néerlandais et l’anglais. La langue de l'utilisateur est alors lié à son compte.
- [x] **Histoire 22** : Compte utilisateur,
  Plusieurs utilisateurs peuvent créer un compte (local) sur l’application. Chaque utilisateur a également
  accès à ses propres playlists.
  Un menu d’utilisateur permet de passer d’un utilisateur à un autre, et de créer des
  nouveaux utilisateurs.
- [x] **Histoire Bonus 3** :
 Les utilisateurs disposent d'un mot de passe pour se connecter. Il est possible de cocher une option afin de rester connecté  
 sans devoir redonner son mot de passe à chaque connexion.
- [x] **Histoire Bonus 4** :
 l'utilisateur peut changer la taille de la fenêtre de l'application.
- [x] **Refactor** :
  Refactor du code général

## 2. Gestion des Difficultés Techniques

### Itération 1

- **Problème 1** : Difficulté à implémenter un code qui lit les fichiers audio sur différents systèmes d'exploitation.
  - **Résolution** : Utilisation de chemins de fichiers relatifs.
- **Problème 2** : Quelques soucis de push et merge sur GitLab entraînant des pertes de code.
  - **Résolution** : Amélioration de la communication et utilisation des branches.
- **Problème 3** : Mise à jour des métadonnées dans la base de données uniquement lors du démarrage de l'application.
  - **Résolution** : Implémentation permettant de faire évoluer la base de données en temps réel pendant l'exécution
    de l'application.

### Itération 2

- **Problème 4** : Impossible de voir/jouer/modifier une musique venant d'être ajouté.
  - **Résolution** : Update logique et visuel de la librairie à chaque ajout de son. L'uploader ne renvoit plus void
    mais une instance du son.
- **Problème 5** : Les musiques de la barre de recherche n'étaient pas relié à la librairie, ce qui impliquait des
  problèmes lorsqu'on modifiait ceux-ci depuis la barre de recherche.
  - **Résolution** : Récupération d'une musique dans la librairie après l'avoir trouvé avec algorithme de recherche de
    la barre de recherche.
- **Problème 6** : Le menu d'options de musique n'étaient pas les mêmes dans la librairie et dans la barre de recherche,
  ce qui compliquait l'ajout d'options de modification de son.
  - **Résolution** : Fusion des menus editMetaData et tripleDot afin de créer un menu d'option de musique avec un
    design plus compact et facile.
- **Problème 7** : Des erreurs étaient affichées autre part que dans la vue.
  - **Résolution** : Faire remonter toutes les erreurs jusqu'à la vue.
- **Problème 8** : Les customs tag n'étaient pas affiché
  - **Résolution** : création de fichier vue et contrôleur pour les tags assurant un meilleur code
- **Problème 9** : Problème avec l'importation des covers
  - **Résolution** : Initialement gérée dans le contrôleur, l'importation mélangeait les responsabilités et
    compliquait la maintenance du code. Pour améliorer la structure, cette fonctionnalité a été déplacée vers des
    classes dédiées dans
    services et repositories, assurant une meilleure séparation des responsabilités.

### Itération 3

- **Problème 10** : Problème d'utilisation de modèles Song directement dans la vue SongList, créant un couplage fort.

  - **Résolution** : Création d'une classe SongBox pour encapsuler les données nécessaires à l'affichage, renforçant ainsi la séparation entre modèle et vue.

- **Problème 11** : Difficulté à intégrer plusieurs vues ensemble dans un même contrôleur principal.

  - **Résolution** : Implémentation d'une architecture où chaque contrôleur expose sa vue via un attribut Parent accessible par un getter. Cette approche permet au MainController de récupérer les différentes vues et de les assembler dans la vue principale, facilitant ainsi la composition de l'interface utilisateur.

- **Problème 12** : Complexité dans la coordination de l'initialisation des différentes vues lors du chargement de l'application.
  - **Résolution** : Mise en place d'une séquence d'initialisation hiérarchique où le MainController orchestre l'ordre d'appel des méthodes show() des contrôleurs secondaires, puis récupère et intègre leurs composants visuels dans la structure de la vue principale.

### Itération 4

- **Problème 13** :  Problème d'actualisation de la vue principale lors du changement de langue.
  - **Résolution** : Utilisation de listener. 
- **Problème 14** : Problème de traduction des erreurs selon la langue de l'utilisateur. Les erreurs générales de java étaient toutes en anglais.
  - **Résolution** : Ne plus utiliser .getMessage() sur les erreurs de java et afficher un message créé par nos soins (traduction facile)
- **Problème 15** : Pop-up d'erreur affiché en double. Deux pop-up étaient créés à chaque problème.
  - **Résolution** : Déplacer l'affichage du pop-up dans le try-catch, en créant une instance de PopupView directement à cet endroit.
- **Problème 16** :  Le MainController était trop grand et était le point de passage entre tous les contrôleurs. Le mainController avait beaucoup trop de responsabilités.
  - **Résolution** : Création de contrôleurs intermédiaires. Donner aux contrôleurs a qui ont besoin d'intéragir avec d'autres contrôleurs b, des intérfaces de ces contrôleurs b. 
# 3. Motivation des Choix de Conception

## Architecture MVC Améliorée

L'application repose sur le modèle MVC (Modèle-Vue-Contrôleur), une architecture qui permet de structurer le code de manière claire et efficace en séparant la gestion des données, l'affichage et les interactions utilisateur. Cependant, nous avons adopté une approche plus structurée et modulaire :

- **Clarté et maintenabilité :** En dissociant les responsabilités, le code est plus facile à comprendre et à modifier.
- **Modularité et évolutivité :** Chaque composant étant indépendant, il est plus simple d'ajouter de nouvelles fonctionnalités ou de modifier des parties spécifiques sans impacter le reste de l'application.
- **Réutilisation du code :** Les éléments peuvent être exploités dans plusieurs contextes sans duplication inutile.

Dans notre architecture :

- **Le Modèle** gère les données et la logique métier. Il définit les classes représentant les éléments de l'application (chansons, playlists, etc.) et est exclusivement manipulé par les contrôleurs via les services.
- **La Vue** est chargée de l'affichage et de la gestion des interactions utilisateur. Elle ne contient pas de logique métier et communique avec son contrôleur via des interfaces de type Listener.
- **Le Contrôleur** fait le lien entre la vue et le modèle. Il initialise et gère sa vue associée, analyse les actions de l'utilisateur transmises via l'interface Listener, et utilise les services pour mettre à jour le modèle.

Le fonctionnement général est le suivant :

1. Au lancement, le `MainController` est instancié et initialise les contrôleurs principaux de l'application.
2. Chaque contrôleur principal initialise sa propre vue et peut également initialiser des sous-contrôleurs spécifiques.
3. Les vues communiquent avec leurs contrôleurs respectifs uniquement via des interfaces Listener, garantissant une séparation claire des responsabilités.
4. Lorsqu'un utilisateur interagit avec l'application, l'action est captée par la vue qui la transmet au contrôleur via le Listener.
5. Le contrôleur utilise les services appropriés pour traiter l'action et mettre à jour le modèle.
6. La vue est ensuite mise à jour pour refléter les changements dans le modèle.

Cette approche hiérarchisée permet une meilleure organisation du code et facilite le développement collaboratif.

## Élimination des Singletons et Introduction des Services et Repositories

Nous avons éliminé l'utilisation de la plupart des Singletons pour adopter une architecture plus sécurisée, modulaire et testable :

- **Services :** Couche intermédiaire entre les contrôleurs et les modèles, les services encapsulent la logique métier et les opérations complexes. Ils permettent d'alléger les contrôleurs et de centraliser les règles de gestion des données.
- **Repositories :** Classes dédiées à la gestion des accès à la base de données et aux opérations de persistance. Elles isolent complètement la logique d'accès aux données du reste de l'application.

Il reste tout de même deux classes de type singleton dans le code: 
- SQLService: L'utilisation d’un singleton pour SQLService garantit qu’une seule instance de la connexion à la base de données est maintenue pendant toute la durée de vie de l’application. Cela évite les multiples ouvertures de connexions coûteuses en ressources et assure la cohérence des opérations de lecture/écriture sur la base.

- ImageCache:  
Permer de centraliser le chargement et la mise en cache des images dans l’application. Cela permet également de réutiliser les images déjà chargées, réduire la consommation mémoire et améliorer les performances d'affichage, tout en évitant des chargements redondants à chaque vue.

Les avantages de cette nouvelle approche sont nombreux :
- **Code sécurisé :** Les anciennes classes de types singletons ne sont plus à la portée de toutes les classes.
- **Testabilité améliorée :** Les composants peuvent être testés isolément grâce à l'utilisation d'interfaces et à l'injection des dépendances.
- **Maintien de l'état cohérent :** La transmission explicite des références évite les problèmes liés aux états globaux.
- **Flexibilité :** Il est plus facile de modifier ou remplacer des composants spécifiques sans impacter le reste du système.
- **Clarté du code :** Les responsabilités sont clairement définies et les dépendances sont explicites.

## Communication entre Composants via des Interfaces Listener

Pour assurer une séparation stricte entre les vues et les contrôleurs, nous utilisons des interfaces Listener :

- Chaque vue définit une interface Listener avec les méthodes nécessaires pour traiter les actions utilisateur.
- Le contrôleur implémente cette interface et s'enregistre auprès de la vue via une méthode `setListener()`.
- La vue peut ainsi notifier le contrôleur des actions utilisateur sans connaître son implémentation complète.

Cette approche par délégation présente plusieurs avantages :

- **Couplage faible :** La vue ne dépend que de l'interface, pas de l'implémentation du contrôleur.
- **Flexibilité :** Le contrôleur peut être modifié ou remplacé sans affecter la vue.
- **Testabilité :** Il est facile de simuler le comportement du contrôleur pour tester la vue isolément.

En combinant cette architecture MVC améliorée avec des services et repositories bien définis, et une communication par interfaces Listener, l'application bénéficie d'une structure robuste, modulaire et évolutive qui facilite la collaboration entre développeurs et l'ajout de nouvelles fonctionnalités.

![Diagramme-vues-controlleurs](MVC.jpg)

## Utilisation des DTO et Collections Immuables

Pour renforcer davantage la séparation entre les couches de notre application, nous avons mis en place deux mécanismes importants :

### DTO (Data Transfer Objects)

Nous avons implémenté des DTO pour transférer les données du modèle vers la vue. Ces objets simplifiés ne contiennent que les informations nécessaires à l'affichage et ne proposent que des méthodes getter :

- **Sécurisation des données :** La vue ne peut pas modifier directement les données du modèle puisqu'elle n'a accès qu'à des objets DTO en lecture seule.
- **Découplage renforcé :** Les DTO créent une barrière supplémentaire entre la vue et le modèle, éliminant toute dépendance directe.

### Collections Immuables

Dans certaines parties de l'application, nous utilisons des collections non modifiables pour partager des listes d'objets avec la vue (Exemple dans CollectionsView.java)

### Utilisation de triggers dans la Base de donnée.

Nous avons implémenté des triggers dans notre base de donnée afin d'alléger le code et de s'assurer que certaines actions soient obligatoires. Nous les avons utilisé afin que lors de la création d'un user, les playlist Library et Favorites se créent automatiquement. Nous l'utilisons aussi lors de l'ajout d'une nouvelle musique dans la base de donnée afin que celle-ci soit ajoutée automatiquement à la playlist Library. Cela nous a permis de retirer des classes inutiles et simplifier grandement le code.
### Gestion des erreurs.
Les différentes erreurs possibles dans notre code sont throws jusqu'au controller concerné. Celles-ci sont alors try/catch
et sont affichées à l'utilisateur sous forme de pop-up explicatifs. Chaque pop-up est une instance de PopupView.

### Utilisation de bundle pour les langues
Pour gérer l'internationalisation dans notre application Java, nous avons choisi d'utiliser le mécanisme standard fourni 
par java.util.ResourceBundle associé à des fichiers .properties. Cette approche permet de centraliser les traductions dans
des fichiers texte simples. Nous avons mis en place un service dédié, appelé 
LanguageService, qui permet de charger dynamiquement les ressources en fonction de la langue sélectionnée par 
l’utilisateur. Ce service est ensuite utilisé dans une classe utilitaire I18n située dans le package utils, afin de faciliter
l'accès aux traductions depuis l'ensemble de l'application. Ce choix favorise la lisibilité, la maintenabilité et 
l’extensibilité du code : il est simple d’ajouter une nouvelle langue en créant un fichier .properties supplémentaire.
