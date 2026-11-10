# Package — minos_bringup

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle et points d’entrée

Le package `minos_bringup` contient les launch files haut niveau du projet. Ne contient pas la totalité des launch files du projet, certain des autres launch files sont contenu dans les autres packages du projet. 

| Launch | Fonction |
|---|---|
| `robot.launch.py` | Lance les nœuds nécessaires au fonctionnement du vrai robot |
| `sim.launch.py` | Lance les nœuds nécessaires pour faire fonctionner le pipeline en simulation Gazebo |
| `twist_mux.launch.py` | Lance `twist_mux` avec le fichier de configuration YAML (`src/Minos_bringup/config/twist_mux.yaml`)|
| `rviz.launch.py` | RViz et reconstruction RGB-D `/voxel_cloud` |
| `tf_tree.launch.py` | Inspection du modèle/TF, articulation de démonstration optionnelle |

## Options de lancement
Les fichiers `robot.launch.py` et `sim.launch.py` peuvent être lancés avec des paramètres différents. Les paramètres sont les suivant :
| Argument | Description | Valeur défaut - réel | Valeur défaut simulation |
|---|---|---|---|
| `navigation` | Lance le module de navigation autonome Nav2 | false | true |
| `rtabmap` | Lance le module de SLAM RTAB-Map | true | true |
| `teleop` | Lance le noeud de contrôle par manette de jeu | false | false |
| `twist_mux` | Lance le multiplexeur pour la sélection de la source de commande de vitesse | true | true |
| `rviz \| main_rviz`| Lance l'interface rviz avec la configuration du projet | false | true |
| `localization` | Utilise la carte préenregistrer pour se localiser | false | false |
| `database_path` | Chemin du fichier vers la base de données | `minos_real.db` | `minos_sim_<world>.db` |
| `lidar` | Condition de lancement pour le package du lidar | true | s/o |
| `camera` | Condition de lancement pour le package de la caméra | true | s/o |
| `imu` | Condition de lancement pour le package de l'imu | true | s/o |
| `hardware` | Condition de lancement pour le package de la machine à état et l'odométrie des encodeurs | true | s/o | 
| `initial_pose` | Indique la pose initiale dans le repère monde pour RTAB-Map en mode localisation | '' | '' | 
| `world` | Indique la carte à utiliser pour la simulation gazebo | s/o | 'office' |

## Caméra et odométrie

Les deux parents incluent `rtabmap_cam.launch.py` avec `visual_odometry=false`, `icp_odometry=true` et `odom_topic=/odometry/filtered`. Le nœud ICP publie `/icp_odom` pour l’EKF. Le réel transmet les topics RealSense; la simulation ceux du bridge.

`camera=false` désactive le pilote réel, mais ne sélectionne pas `rtabmap.launch.py`. `lidar=false` ne modifie pas non plus `subscribe_scan=true` transmis au SLAM. Pour un profil sans caméra, utiliser [les lancements séparés documentés](Camera-et-ICP) ou adapter explicitement le parent.

## Cartes et interfaces de launch

Les deux parents créent `~/Minos/src/minos_navigation/maps` au chargement. Aucune `.db` n’est livrée. Le dossier d’une base personnalisée doit exister et une localisation nécessite un fichier cartographié non vide.

```bash
ros2 launch minos_bringup robot.launch.py --show-args
ros2 launch minos_bringup sim.launch.py --show-args
```

Les paramètres optionnels des enfants ne sont pas tous transmis par le parent. Par exemple `icp_odometry=true` est explicitement imposé; un argument ajouté à la CLI du parent ne constitue pas un remplacement documenté de cette valeur.

## Limites actuelles

Le mux principal écoute `/cmd_vel_nav_safe`. Il est maintenant indépendant de la téléop en simulation. `teleop=true` peut pourtant créer un deuxième mux, car la téléop complète garde son nœud et impose le temps simulé. Utiliser `teleop=false` avec un launch joystick séparé pour conserver le mux du bringup.

Les anciens README ne reflètent pas tous ces défauts de paramètres. Les pilotes effectivement inclus ne sont pas tous déclarés dans le manifeste; suivre [Installation](Installation-Minos). Le launch TF d’inspection ne doit pas concurrencer les `/joint_states` de Gazebo ou du hardware.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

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

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `robot.launch.py` | `ros2 launch minos_bringup robot.launch.py --show-args` |
| `rviz.launch.py` | `ros2 launch minos_bringup rviz.launch.py --show-args` |
| `sim.launch.py` | `ros2 launch minos_bringup sim.launch.py --show-args` |
| `tf_tree.launch.py` | `ros2 launch minos_bringup tf_tree.launch.py --show-args` |
| `twist_mux.launch.py` | `ros2 launch minos_bringup twist_mux.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_bringup/config/twist_mux.yaml` | Configuration |
| `src/minos_bringup/launch/robot.launch.py` | Composition, arguments, remappings |
| `src/minos_bringup/launch/rviz.launch.py` | Composition, arguments, remappings |
| `src/minos_bringup/launch/sim.launch.py` | Composition, arguments, remappings |
| `src/minos_bringup/launch/tf_tree.launch.py` | Composition, arguments, remappings |
| `src/minos_bringup/launch/twist_mux.launch.py` | Composition, arguments, remappings |
| `src/minos_bringup/minos_bringup/__init__.py` | Implémentation ou ressource |
| `src/minos_bringup/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_bringup/rviz/minos.rviz` | Implémentation ou ressource |
| `src/minos_bringup/setup.cfg` | Configuration |
| `src/minos_bringup/setup.py` | Installation / compilation |
