# Package — minos_description

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Fournit le modèle mécanique Xacro/URDF, les meshes, les mondes SDF, les ponts Gazebo–ROS et les launchs de description. Il ne représente pas un driver de commande du robot physique. Son packaging effectif est `ament_python`, même si le manifeste mentionne aussi `ament_cmake` comme outil de build.

## Launchs

| Launch | Usage | État |
|---|---|---|
| `description.launch.py` | robot_state_publisher, modèle sélectionnable | Utilisé sur le réel |
| `display.launch.py` | Gazebo, bridge, spawn, modèle | Utilisé en simulation |
| `robot_display.launch.py` | Modèle dans RViz + positions d’articulations GUI | Visualisation isolée |
| `slam.launch.py` | Ancienne chaîne slam_toolbox/Nav2 | YAML manquants, à reprendre avant usage |

```bash
ros2 launch minos_description description.launch.py use_sim_time:=false
```

Lancer cette commande seule pour le diagnostic du modèle; le bringup complet la lance déjà. Elle n’invente pas d’odométrie et ne publie pas de positions de roues physiques.

## Modèle et installations

Le `setup.py` installe le modèle depuis le sous-package Python `minos_description/description/minos_urdf`. Une copie parallèle sous `description/minos_urdf` existe et est identique dans le ZIP. Les assets doivent être installés dans le share et accessibles au poste qui ouvre RViz.

Le robot a deux joints de roues continus et quatre roulettes fixes dans le Xacro. `base_link` est 0,237564 m au-dessus de `base_footprint`; `chassis_link` a un yaw de −π/2. Le DiffDrive utilise gauche=`roue_2_joint`, droite=`roue_1_joint`, rayon 0,05 m et entraxe 0,40005 m. Les poses des trois capteurs viennent de `sensors_sim.yaml`.

## Interfaces simulation

`bridge_config.yaml` ponte `/clock`, `/imu/data`, `/odom`, `/joint_states`, `/scan`, les images et nuages; il envoie `/cmd_vel` de type `Twist` vers Gazebo. Il ne ponte pas le TF odométrique Gazebo vers ROS, afin de laisser l’EKF propriétaire de cette arête.

Le spawn sélectionne le monde par nom et insère `minos` à (1,−0,5,0,65). Le serveur et le bridge sont composés dans un container Gazebo distinct. La GUI `gz sim -g` est démarrée sans interrupteur dans le launch principal. [Modèle et mondes](Mondes-et-modele).

## Défauts à connaître

L’entry point `key_controller` pointe vers `minos_description.controller.key_controller`, mais ce sous-module n’existe pas dans le package installé : le fichier `controller/key_controller.py` est dans un dossier frère exclu par la sélection de packages. Le clavier du guide est celui de `minos_hardware`.

Le launch historique `slam.launch.py` attend dans `config` les trois YAML `ekf.yaml`, `slam_toolbox_params.yaml`, `nav2_params.yaml`, absents ici. Ne pas le lancer en remplacement du bringup RTAB sans reconstruire explicitement ce parcours.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `rclpy` |
| `exec_depend` | `geometry_msgs` |
| `exec_depend` | `ros_gz_bridge` |
| `exec_depend` | `robot_localization` |

## Exécutables installés ou déclarés

| Commande | Module ciblé | Présence du module source |
|---|---|---|
| `ros2 run minos_description key_controller` | `minos_description.controller.key_controller:main` | **Module absent à ce chemin installé** |

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `description.launch.py` | `ros2 launch minos_description description.launch.py --show-args` |
| `display.launch.py` | `ros2 launch minos_description display.launch.py --show-args` |
| `robot_display.launch.py` | `ros2 launch minos_description robot_display.launch.py --show-args` |
| `slam.launch.py` | `ros2 launch minos_description slam.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

| Sens | Type dans le code | Nom dans le code | Source |
|---|---|---|---|
| Publication | `TwistStamped` | `/cmd_vel_teleop` | `src/minos_description/controller/key_controller.py:21` |

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_description/__init__.py` | Implémentation ou ressource |
| `src/minos_description/config/bridge_config.yaml` | Configuration |
| `src/minos_description/config/sensors_sim.yaml` | Configuration |
| `src/minos_description/controller/__init__.py` | Implémentation ou ressource |
| `src/minos_description/controller/key_controller.py` | Implémentation ou ressource |
| `src/minos_description/description/minos_urdf/robot.urdf.xacro` | Modèle et plugins |
| `src/minos_description/launch/description.launch.py` | Composition, arguments, remappings |
| `src/minos_description/launch/display.launch.py` | Composition, arguments, remappings |
| `src/minos_description/launch/robot_display.launch.py` | Composition, arguments, remappings |
| `src/minos_description/launch/slam.launch.py` | Composition, arguments, remappings |
| `src/minos_description/minos_description/__init__.py` | Implémentation ou ressource |
| `src/minos_description/minos_description/description/minos_urdf/robot.urdf.xacro` | Modèle et plugins |
| `src/minos_description/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_description/rviz/config.rviz` | Implémentation ou ressource |
| `src/minos_description/setup.cfg` | Configuration |
| `src/minos_description/setup.py` | Installation / compilation |
| `src/minos_description/world/box_large.sdf` | Monde Gazebo |
| `src/minos_description/world/box_medium.sdf` | Monde Gazebo |
| `src/minos_description/world/my_world.sdf` | Monde Gazebo |
| `src/minos_description/world/office.sdf` | Monde Gazebo |
| `src/minos_description/world/world.sdf` | Monde Gazebo |
