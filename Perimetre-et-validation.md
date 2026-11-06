# Périmètre, provenance et validation de la documentation

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Référence du code

| Élément | Valeur |
|---|---|
| Archive source | `src(2).zip` |
| SHA256 | `a54c315e12340f698f2003f277454f94ae28fce69cc4dd4e8c6241364db146ba` |
| Fichiers dans le ZIP | 374 |
| Taille décompressée déclarée | 295655013 octets |
| Packages avec manifeste | 15 |
| Fichiers Python | 112 |
| Fichiers YAML | 15 |
| Bases `.db` livrées | 0 |
| Branche / commit | Non disponibles dans l’archive |
| Analyse du code | 5 novembre 2026, heure de Montréal |
| Révision de la structure du wiki | 6 novembre 2026, heure de Montréal |

Le ZIP source n’a pas été modifié. Ce livrable décrit la configuration logicielle de cette archive. Les meshes, SDK, bases et fichiers de clés ne sont pas recopiés dans le wiki.

## Comparaison et travail d’analyse

Comparaison exacte des fichiers des deux ZIP : 358 inchangés, 16 modifiés, aucun ajouté, une base supprimée. Les [changements fonctionnels](Changements-version) ont été répercutés dans les procédures, les 15 fiches package, les schémas et les références.

Lecture des manifestes/installateurs, launchs/configurations, interfaces et modules personnalisés. Les annexes de dépendances, entry points, interfaces Python, arguments de launch et valeurs YAML sont régénérées depuis le nouveau source. Les déclarations statiques ne prouvent pas qu’un composant est exécuté ou publie des données.

## Vérifications du livrable

Le rapport joint `VALIDATION-DOCUMENTATION.json` recense les contrôles effectivement réalisés : liens internes, couverture des packages/launchs/YAML, références de chemins et lignes source, syntaxe des blocs Bash, couverture de la navigation et syntaxe du JavaScript du visualiseur. Les écrans de contrôle et fichiers intermédiaires ne font pas partie du wiki.

Le lancement du navigateur automatisé a été bloqué par l’environnement de rédaction. Le contrôle du visualiseur repose donc sur la validation HTML/JSON/JavaScript, la correspondance des 52 pages incorporées, dont 49 logicielles et l’inspection des quatre schémas rendus. Les interactions bureau/mobile n’ont pas été réexécutées ici. La navigation a été adaptée à la structure Projet/Mécanique/Électrique/Logiciel; ses règles de classement sont vérifiées séparément, en plus de la syntaxe JavaScript.

Le visualiseur est autonome : pages et schémas incorporés, recherche locale, navigation par page, copie des commandes et thèmes clair/sombre. Il s’ouvre hors ligne. Le ZIP Markdown utilise les liens et fichiers `_Sidebar.md`/`_Footer.md` de GitHub Wiki.

## Essais à réaliser sur les machines Minos

- Compilation sur Ubuntu 24.04/Jazzy avec les dépendances et API installées.
- Mesure des fréquences, QoS et stamps des capteurs; calibration IMU et géométrie.
- Essai ICP à l’arrêt, en mouvement et après perte/reprise; cohérence de l’EKF et des TF.
- Cartographie, fermeture propre d’une base, sauvegarde puis localisation.
- Vérification des commandes jusqu’au PLC/Gazebo, modes, arrêts et pertes de communication.
- Confirmation du handshake et du comportement bas niveau avec le vrai programme PLC.
- Adaptation/validation de la démo réelle et des prototypes nécessaires.

Voir [Validation progressive](Validation-pas-a-pas). Aucun résultat de compilation ROS, de simulation, de réseau PLC ou d’essai physique n’est annoncé comme obtenu ici. Le programme PLC, l’intégration UR et le monde Nuketown ne sont pas fournis par cette archive.


## Réorganisation par discipline

Le nouvel accueil décrit le projet MINOS. L’ancien accueil et les pages techniques sont réunis sous Logiciel. Mécanique et Électrique sont des pages d’accueil à compléter. Les noms des pages techniques maintenues sont conservés pour préserver leurs URLs.
