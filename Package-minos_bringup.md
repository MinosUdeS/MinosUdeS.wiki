# Package — minos_bringup

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Rôle et utilisation

Point d’entrée du projet : assemble les packages sans implémenter lui-même l’odométrie, le SLAM ou la navigation. Choisir `robot.launch.py` pour le réel et `sim.launch.py` pour Gazebo. Les deux lancent le même EKF principal mais utilisent des capteurs et fichiers RTAB-Map différents.

| Launch | Fonction |
|---|---|
| `robot.launch.py` | Description, pilotes, hardware, EKF, SLAM, Nav2, téléop, mux et RViz selon arguments |
| `sim.launch.py` | Description/Gazebo, EKF, SLAM caméra, Nav2, téléop et RViz principal |
| `twist_mux.launch.py` | Une instance du mux avec fichier de configuration sélectionnable |
| `rviz.launch.py` | RViz + reconstruction du nuage RGB-D `/voxel_cloud` |
| `tf_tree.launch.py` | Modèle et joint_state_publisher optionnel pour inspection TF |

```bash
ros2 launch minos_bringup robot.launch.py --show-args
ros2 launch minos_bringup sim.launch.py --show-args
```

## Arguments à connaître

| Argument | Simulation | Réel |
|---|---|---|
| `navigation` | true | false |
| `rtabmap` | true | true |
| `teleop` | false | false |
| Interface principale | `main_rviz=true` | `rviz=false` |
| `localization` | false : cartographie | false : cartographie |
| `database_path` | Base par monde | Base `minos_real.db` |

Le réel expose aussi `lidar`, `camera`, `imu`, `hardware` et `twist_mux`, tous true. Il n’expose pas un bouton pour couper l’EKF. `localization` choisit le mode RTAB-Map et n’est pas le bouton du package d’estimation.

## Fichiers et comportements importants

Les deux bringups créent `~/Minos/src/minos_navigation/maps` lors de leur chargement. Ce chemin est codé indépendamment du workspace courant. `database_path` permet de choisir un autre fichier, mais son dossier parent doit exister. Le workspace `~/Minos` est donc la convention des procédures.

`robot.launch.py` passe des noms d’images au fichier RTAB LiDAR, alors que ses déclarations et souscriptions caméra sont commentées. Ces arguments ne réactivent pas la caméra dans le SLAM réel. L’image peut néanmoins servir au panneau/nuage et à la surveillance du hardware.

## Limites et vérification

La téléop complète peut créer un deuxième mux en réel et force le temps simulé. En simulation sans téléop, aucun mux n’est démarré par ce parent. Le launch `tf_tree` ne doit pas ajouter un joint_state_publisher aux messages déjà fournis par Gazebo ou le hardware. La fiche [État du code](Etat-du-code) et les guides [Simulation](Simulation)/[Robot réel](Robot-reel) précisent les parcours de validation.

Un ancien README dit que `rtabmap` est false au lancement réel et utilise `rviz` pour la simulation; les valeurs ci-dessus sont celles du source transmis. Le package déclare plusieurs dépendances locales mais pas tous les pilotes hardware qu’il inclut : [Installation](Installation-Minos).

## Dépendances déclarées dans le manifeste

Cette liste décrit `package.xml`; elle peut être incomplète pour le runtime. Les groupes à installer sont dans [Installation Minos](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | [minos_description](Package-minos_description) |
| `exec_depend` | [minos_localization](Package-minos_localization) |
| `exec_depend` | [minos_navigation](Package-minos_navigation) |
| `exec_depend` | [minos_teleop](Package-minos_teleop) |
| `exec_depend` | [minos_rtabmap](Package-minos_rtabmap) |
| `exec_depend` | `slam_toolbox` |
| `exec_depend` | `rviz2` |
| `exec_depend` | `launch` |
| `exec_depend` | `launch_ros` |

## Exécutables installés ou déclarés

Aucun exécutable autonome propre à ce package; ressources de launch/configuration, interfaces ou plugin selon son rôle décrit plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `robot.launch.py` | `ros2 launch minos_bringup robot.launch.py --show-args` |
| `rviz.launch.py` | `ros2 launch minos_bringup rviz.launch.py --show-args` |
| `sim.launch.py` | `ros2 launch minos_bringup sim.launch.py --show-args` |
| `tf_tree.launch.py` | `ros2 launch minos_bringup tf_tree.launch.py --show-args` |
| `twist_mux.launch.py` | `ros2 launch minos_bringup twist_mux.launch.py --show-args` |

Les valeurs déclarées et leurs lignes source sont recensées dans [Référence des launchs](Reference-launchs). Une commande d’inspection peut échouer si une dépendance ou ressource manque déjà au chargement du launch.

## Fichiers sources de référence

Chemins relatifs au workspace d’origine. Les fichiers volumineux de meshes et les bibliothèques tierces incluses ne sont pas recopiés dans le wiki.

| Chemin | Fonction du fichier |
|---|---|
| `src/minos_bringup/config/twist_mux.yaml` | Paramètres/configuration |
| `src/minos_bringup/launch/robot.launch.py` | Composition de nœuds et arguments |
| `src/minos_bringup/launch/rviz.launch.py` | Composition de nœuds et arguments |
| `src/minos_bringup/launch/sim.launch.py` | Composition de nœuds et arguments |
| `src/minos_bringup/launch/tf_tree.launch.py` | Composition de nœuds et arguments |
| `src/minos_bringup/launch/twist_mux.launch.py` | Composition de nœuds et arguments |
| `src/minos_bringup/package.xml` | Manifeste, nom ROS et dépendances |
| `src/minos_bringup/setup.cfg` | Emplacement des scripts installés |
| `src/minos_bringup/setup.py` | Installation Python, ressources et entry points |
