# Package — minos_rtabmap

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle et variantes

Contient deux launchs locaux dérivés de RTAB-Map. Ils lancent des composants externes (`rtabmap_slam`, `rtabmap_odom`, `rtabmap_sync`, `rtabmap_util`, `rtabmap_viz`); aucun SLAM Python maison n’est implémenté ici.

| Fichier | Utilisation actuelle | Entrées du SLAM |
|---|---|---|
| `rtabmap_cam.launch.py` | Deux bringups par défaut | RGB-D + scan + odométrie filtrée |
| `rtabmap.launch.py` | Alternative sans caméra, à lancer/sélectionner explicitement | Scan + odométrie filtrée; abonnements caméra désactivés |

Les deux variantes ont maintenant `icp_odometry=true`, `/icp_odom` distinct et `publish_tf=false` pour le nœud ICP. La variante caméra désactive l’odométrie visuelle par défaut. La GUI `rtabmap_viz` est false par défaut dans la variante caméra et reste true dans la variante sans caméra. Les bringups la désactivent par défaut; le profil LiDAR séparé ci-dessus la désactive explicitement.

## Circuit de données

ICP : scan et TF de base → alignement → `/icp_odom` → vitesses `odom1` EKF. Le TF `odom` sert de prédiction ICP. SLAM : images/scan selon variante + `/odometry/filtered` → carte et correction `map → odom`.

Le SLAM ne doit pas synchroniser l’odom_info ICP avec la sortie filtrée; `subscribe_odom_info` est false dans le parcours principal. La variante sans caméra le fixe false; la variante caméra le conditionne seulement à `visual_odometry`.

`icp_odom_frame_id=icp_odom` et `vo_frame_id=vo_odom` sont des IDs de frame sans slash, distincts des topics. `publish_tf_odom` ne réactive pas le TF ICP, fixé false localement. [Caméra et ICP](Camera-et-ICP).

## Paramètres personnalisés du SLAM

| Paramètre | Variante sans caméra | Variante caméra |
|---|---|---|
| `Reg/Force3DoF` | Non fixé explicitement sur le SLAM | true |
| `Reg/Strategy` | Non fixé explicitement sur le SLAM | 2 |
| `Rtabmap/LoopThr` | 0,08 | 0,15 |
| `RGBD/OptimizeMaxError` | 5,0 | 1,0 |
| Autres | ProximityPathFilteringRadius=1,5; Vis/MinInliersDistribution=0,05 | Vis/MinInliers=25; Vis/MaxDepth=4; Kp/MaxDepth=4 |
| ICP du SLAM | Non fixé explicitement localement | CorrespondenceRatio=0,3; VoxelSize=0,05; MaxCorrespondenceDistance=0,1 |

Les paramètres d’alignement du nœud ICP sont un dictionnaire séparé et identique dans les deux launchs. Ils figurent dans [Caméra et ICP](Camera-et-ICP). Les seuils locaux sont à valider; les commentaires comparant des défauts amont ne valent pas pour toutes les versions installées.

## Base, localisation et synchronisation

`database_path` choisit la base; `localization` règle `Mem/IncrementalMemory` et `Mem/InitWMWithAllNodes`. Le fichier existant est repris en cartographie; false ne signifie pas suppression. Aucune base n’est livrée dans le nouveau ZIP.

`approx_sync_max_interval=0.001` est déclaré dans les launchs, mais n’est pas explicitement transmis au dictionnaire du nœud SLAM dans ces copies locales. Il est utilisé par certains traitements RGB-D conditionnels; ne pas présenter 1 ms comme la fenêtre effective garantie du SLAM. Lire les paramètres du nœud installé, puis contrôler stamps et QoS. Le défaut QoS 2 correspond à best effort. Les noms des services et topics annexes doivent être découverts sur la version installée.

Les arguments stéréo restent déclarés dans la variante caméra même quand stéréo est false : des substitutions sont résolues au chargement. Éviter de commenter des déclarations uniquement parce qu’un nœud conditionnel n’est pas utilisé.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `launch` |
| `exec_depend` | `launch_ros` |
| `exec_depend` | `rtabmap_launch` |

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `rtabmap.launch.py` | `ros2 launch minos_rtabmap rtabmap.launch.py --show-args` |
| `rtabmap_cam.launch.py` | `ros2 launch minos_rtabmap rtabmap_cam.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_rtabmap/launch/rtabmap.launch.py` | Composition, arguments, remappings |
| `src/minos_rtabmap/launch/rtabmap_cam.launch.py` | Composition, arguments, remappings |
| `src/minos_rtabmap/minos_rtabmap/__init__.py` | Implémentation ou ressource |
| `src/minos_rtabmap/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_rtabmap/setup.cfg` | Configuration |
| `src/minos_rtabmap/setup.py` | Installation / compilation |
