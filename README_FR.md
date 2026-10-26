# MK: CITY CHASE 3D — version Android

Ce dossier est un projet Android qui enveloppe le prototype 3D dans une application Android plein écran. Il est pensé pour être envoyé sur GitHub depuis un téléphone Android, puis compilé gratuitement par GitHub Actions.

## Fabriquer l'APK depuis un téléphone, sans ordinateur

1. Télécharge et décompresse `MK_City_Chase_Android.zip` avec le gestionnaire de fichiers de ton téléphone.
2. Ouvre https://github.com et crée un dépôt public nommé `mk-city-chase-android`.
3. Dans le dépôt, choisis **Add file → Upload files** et téléverse le contenu du dossier extrait, en gardant exactement la structure des dossiers. Il faut notamment téléverser le dossier caché `.github` contenant `workflows/build-apk.yml`. Si le site mobile masque les fichiers cachés, active l'affichage des fichiers cachés dans ton gestionnaire de fichiers, ou utilise l'application GitHub Codespaces/une autre interface Git compatible.
4. Valide avec **Commit changes**.
5. Dans le dépôt GitHub, ouvre **Actions**. Sélectionne **Build Android APK** puis **Run workflow** si le workflow n'a pas déjà démarré.
6. Quand le travail est terminé avec une coche verte, ouvre l'exécution, descends jusqu'à **Artifacts**, puis télécharge `MK-City-Chase-debug-apk`.
7. Décompresse l'artefact téléchargé : il contient `app-debug.apk`. Appuie dessus pour l'installer. Android peut demander l'autorisation d'installer des applications provenant de cette source.

## À savoir

- C'est un APK de test (`debug`), pas une version signée pour Google Play.
- Le jeu utilise Three.js et PeerJS depuis des CDN Internet. Il faut donc une connexion Internet pour charger les graphismes et les bibliothèques.
- Le multijoueur est un prototype : il ne fournit pas encore une partie synchronisée complète avec lobby fiable, synchronisation de positions et système de victoire. Le code PeerJS existant est expérimental et demande un service de signalisation/serveur stable pour fonctionner entre amis.
- Les graphismes sont une base 3D légère; ce n'est pas encore le niveau de réalisme d'un jeu console. Pour améliorer les performances sur téléphone, teste d'abord sur ton appareil.
- Les personnages sont des créations fictives inspirées de styles sportifs, musicaux et de cinéma. Il ne s'agit pas de personnages officiels de célébrités.
