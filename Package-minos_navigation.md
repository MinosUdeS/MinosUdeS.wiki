# Package — minos_navigation

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Fournit le launch Nav2 adapté à Minos, son YAML, un lanceur RViz alternatif et deux outils : démo A/B et annulation clavier. La carte et le TF global sont attendus d’un composant extérieur, RTAB-Map dans le parcours principal.

```bash
ros2 launch minos_navigation navigation.launch.py use_sim_time:=true
```

Ce lancement seul suppose que capteurs, TF, carte et routage de commande sont déjà présents. Il ne crée pas le simulateur, les moteurs ou AMCL.

## Serveurs effectivement démarrés

Controller, smoother de chemin, planner, route, behavior, bt_navigator, waypoint_follower, velocity_smoother, collision_monitor, docking, puis lifecycle manager. `autostart=true` par défaut. Le mode non composé est le parcours par défaut. Le mode composé attend un container existant et doit être validé séparément.

Le manifeste ne déclare que `rclpy` et `action_msgs` comme dépendances d’exécution, alors que le package importe `nav2_common` et lance de nombreux packages Nav2. L’installation explicite de ces dépendances est indispensable sur une machine neuve.

## Navigation configurée

RPP suit un chemin Navfn; les détails sont sur [Navigation](Navigation). La costmap locale utilise une voxel layer alimentée par `/scan`, la globale combine carte statique, obstacle et inflation. Le fait d’utiliser une voxel layer n’implique pas que les images profondeur alimentent la costmap : ici la source active est un LaserScan.

AMCL, map_saver et loopback ont des sections YAML, mais ne sont pas tous lancés par ce fichier. Route et docking le sont, même sans station de recharge configurée. L’objet Gazebo `charge_dock` n’est pas une configuration du serveur docking.

## Outils et pièges

`megageniale_demo` crée `aller_retour`, paramétrable par `point_a` et `point_b`. Il écoute les requêtes du panneau et non l’état confirmé; son TODO de coordination UR n’est pas implémenté. Voir [Démo](Exploration-et-demo).

`nav2_cancel_space` annule les missions avec Espace; il s’exécute dans un terminal au focus, sans besoin de posséder le goal handle du client RViz. Il ne remplace pas l’arrêt matériel.

Le launch RViz de ce package expose `voxel_cloud` et coupe son groupe launch lorsque RViz ferme. Le bringup utilise principalement son propre `minos_bringup/rviz.launch.py`; les deux fichiers ne sont donc pas interchangeables argument par argument.

## Vérification avant usage

Le circuit principal est le suivant : brut `/cmd_vel_nav`, lissé `/cmd_vel_smoothed`, surveillé `/cmd_vel_nav_safe`, puis mux `/cmd_vel`. Le contrôleur déclare maintenant `/odometry/filtered` comme odométrie. Confirmer mux, lifecycle, action, chemins docking/clavier et sortie jusqu’au PLC/Gazebo. Les deux branches de composition utilisent le même YAML.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `test_depend` | `ament_copyright` |
| `test_depend` | `ament_flake8` |
| `test_depend` | `ament_pep257` |
| `test_depend` | `python3-pytest` |
| `exec_depend` | `rclpy` |
| `exec_depend` | `action_msgs` |

## Exécutables installés ou déclarés

| Commande | Module ciblé | Présence du module source |
|---|---|---|
| `ros2 run minos_navigation megageniale_demo` | `minos_navigation.megageniale_demo:main` | Présent; imports/exécution à vérifier |
| `ros2 run minos_navigation nav2_cancel_space` | `minos_navigation.nav2_cancel_space:main` | Présent; imports/exécution à vérifier |

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `navigation.launch.py` | `ros2 launch minos_navigation navigation.launch.py --show-args` |
| `rviz.launch.py` | `ros2 launch minos_navigation rviz.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

| Sens | Type dans le code | Nom dans le code | Source |
|---|---|---|---|
| Client action | `NavigateToPose` | `navigate_to_pose` | `src/minos_navigation/minos_navigation/megageniale_demo.py:17` |
| Souscription | `String` | `/minos/state_request` | `src/minos_navigation/minos_navigation/megageniale_demo.py:21` |
| Client service | `CancelGoal` | `f'{action}/_action/cancel_goal'` | `src/minos_navigation/minos_navigation/nav2_cancel_space.py:37` |

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_navigation/config/nav2_params.yaml` | Configuration |
| `src/minos_navigation/launch/navigation.launch.py` | Composition, arguments, remappings |
| `src/minos_navigation/launch/rviz.launch.py` | Composition, arguments, remappings |
| `src/minos_navigation/minos_navigation/__init__.py` | Implémentation ou ressource |
| `src/minos_navigation/minos_navigation/megageniale_demo.py` | Implémentation ou ressource |
| `src/minos_navigation/minos_navigation/nav2_cancel_space.py` | Implémentation ou ressource |
| `src/minos_navigation/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_navigation/setup.cfg` | Configuration |
| `src/minos_navigation/setup.py` | Installation / compilation |
