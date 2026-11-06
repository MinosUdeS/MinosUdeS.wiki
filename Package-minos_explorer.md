# Package — minos_explorer

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Package de prototypes d’exploration utilisant la grille `/map` et l’action `NavigateToPose`. Son nom ROS est `minos_explorer`, mais ses modules Python sont sous **`custom_explorer`**, ce qui est voulu par ses entry points et `find_packages()`.

Il ne possède ni launch ni fichier de paramètres installé. Les trois exécutables sont démarrés manuellement et ne sont pas liés à la machine d’états par le bringup.

## Algorithmes

`explorer` cherche des cellules libres bordant des inconnues, écarte les voisins occupés et choisit une frontière par distance en cellules. Sa `robot_position=(0,0)` n’est jamais alimentée par la localisation. Les frontières sont enregistrées comme visitées avant de connaître une réussite; leur index grille peut aussi changer si l’origine de carte évolue.

`explorer_zigzag` génère des extrémités de rangées de cellules libres, espacées de 1 m. Il souscrit `/amcl_pose`, qui n’est pas fourni par le parcours RTAB principal. Les rangées sont marquées visitées dès génération, pas après validation du balayage.

`explorer_coverage` ajoute une grille de points libres avec pas 0,8 m, minimum de distance 0,3 m et blacklist après deux échecs. Son callback de résultat ajoute un point comme visité sans vérifier le code de statut d’action. Un résultat retourné n’est pas nécessairement un succès.

## Contrat et limites

Les trois demandent `navigate_to_pose`; ils ne calculent pas les commandes des roues. Les conversions grille/monde supposent une carte alignée et ne gèrent pas toute la pose de l’origine. La QoS de carte est une souscription simple; vérifier la réception d’une carte latched.

Ils peuvent bloquer en attente du serveur d’action. Ils ne conservent pas tous un mécanisme d’annulation propre à leur boucle. Valider un seul outil à la fois, d’abord en simulation, avec une pose réelle dans `map`, des statuts contrôlés et des goals vérifiés pour l’empreinte complète du robot.

```bash
ros2 run minos_explorer explorer --ros-args -p use_sim_time:=true
```

Cette commande illustre l’entry point, pas une certification que le prototype est prêt pour le réel. Voir [Exploration et démo](Exploration-et-demo) pour le fonctionnement et les conditions d’utilisation.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `depend` | `rclpy` |
| `depend` | `nav_msgs` |
| `depend` | `geometry_msgs` |
| `depend` | `nav2_msgs` |
| `depend` | `numpy` |
| `test_depend` | `ament_copyright` |
| `test_depend` | `ament_flake8` |
| `test_depend` | `ament_pep257` |
| `test_depend` | `python3-pytest` |

## Exécutables installés ou déclarés

| Commande | Module ciblé | Présence du module source |
|---|---|---|
| `ros2 run minos_explorer explorer` | `custom_explorer.explorer:main` | Présent; imports/exécution à vérifier |
| `ros2 run minos_explorer explorer_zigzag` | `custom_explorer.explorer_zigzag:main` | Présent; imports/exécution à vérifier |
| `ros2 run minos_explorer explorer_coverage` | `custom_explorer.explorer_coverage:main` | Présent; imports/exécution à vérifier |

## Launchs présents

Aucun launch propre dans ce package.

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

| Sens | Type dans le code | Nom dans le code | Source |
|---|---|---|---|
| Souscription | `OccupancyGrid` | `/map` | `src/minos_explorer/custom_explorer/explorer.py:19` |
| Client action | `NavigateToPose` | `navigate_to_pose` | `src/minos_explorer/custom_explorer/explorer.py:23` |
| Souscription | `OccupancyGrid` | `/map` | `src/minos_explorer/custom_explorer/explorer_coverage.py:19` |
| Souscription | `PoseWithCovarianceStamped` | `/amcl_pose` | `src/minos_explorer/custom_explorer/explorer_coverage.py:21` |
| Client action | `NavigateToPose` | `navigate_to_pose` | `src/minos_explorer/custom_explorer/explorer_coverage.py:24` |
| Souscription | `OccupancyGrid` | `/map` | `src/minos_explorer/custom_explorer/explorer_zigzag.py:19` |
| Souscription | `PoseWithCovarianceStamped` | `/amcl_pose` | `src/minos_explorer/custom_explorer/explorer_zigzag.py:22` |
| Client action | `NavigateToPose` | `navigate_to_pose` | `src/minos_explorer/custom_explorer/explorer_zigzag.py:25` |

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_explorer/custom_explorer/__init__.py` | Implémentation ou ressource |
| `src/minos_explorer/custom_explorer/explorer.py` | Implémentation ou ressource |
| `src/minos_explorer/custom_explorer/explorer_coverage.py` | Implémentation ou ressource |
| `src/minos_explorer/custom_explorer/explorer_zigzag.py` | Implémentation ou ressource |
| `src/minos_explorer/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_explorer/setup.cfg` | Configuration |
| `src/minos_explorer/setup.py` | Installation / compilation |
