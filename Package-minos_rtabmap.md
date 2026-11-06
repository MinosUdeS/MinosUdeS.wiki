# Package — minos_rtabmap

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Rôle et variantes

Ce package contient deux launchs locaux dérivés de la configuration RTAB-Map. Ils lancent des nœuds des packages `rtabmap_slam`, `rtabmap_odom`, `rtabmap_sync`, `rtabmap_util`, `rtabmap_viz`, etc.; il n’y a pas de nœud SLAM Python personnalisé.

| Fichier | Appelé par | Entrées actives |
|---|---|---|
| `rtabmap.launch.py` | Bringup réel | LiDAR et odométrie externe; caméra commentée |
| `rtabmap_cam.launch.py` | Bringup simulation | RGB-D, scan et odométrie externe |

Les valeurs par défaut d’un lancement direct ne sont pas toutes celles du bringup. Par exemple les launchs RTAB peuvent ouvrir leur GUI par défaut, alors que le bringup la désactive. Les arguments transmis par le parent sont donc à examiner avec les déclarations de l’enfant.

## Données et sorties

`rtabmap` est nommé sans namespace par défaut dans les fichiers locaux. Il reçoit `/odometry/filtered`, `/scan`, l’IMU et, pour la variante caméra, les images configurées. Il publie la carte demandée sur `map_topic` et le TF global quand `publish_tf_map=true`. Les topics d’information et services dépendent aussi de la version du wrapper : les découvrir via le graphe ROS.

`visual_odometry=false` et `icp_odometry=false` dans les bringups laissent l’odométrie à l’EKF. Pour tester une odométrie RTAB alternative, définir un topic et un frame propres sans slash et décider qui publie `odom → base`. Le défaut `vo_frame_id=odom_topic` ne convient pas si le topic comporte un slash initial; ce chemin optionnel doit être revu avant activation.

## Paramètres personnalisés du SLAM

| Paramètre | Variante réelle LiDAR | Variante caméra |
|---|---|---|
| `Reg/Force3DoF` | Non fixé explicitement localement | true |
| `Reg/Strategy` | Non fixé explicitement localement | 2 |
| `Rtabmap/LoopThr` | 0,08 | 0,15 |
| `RGBD/OptimizeMaxError` | 5,0 | 1,0 |
| Autres | ProximityPathFilteringRadius=1,5; Vis/MinInliersDistribution=0,05 | Vis/MinInliers=25; Vis/MaxDepth=4; Kp/MaxDepth=4 |
| ICP | Non fixé explicitement localement | CorrespondenceRatio=0,3; VoxelSize=0,05; MaxCorrespondenceDistance=0,1 |

Les valeurs sont passées comme chaînes aux paramètres RTAB-Map. Elles ne sont pas des seuils universels à copier; vérifier leur nom, leur type et leur effet dans la version installée. Le nom `RGBD` de certains paramètres n’implique pas automatiquement une souscription caméra active.

## Base, modes et synchronisation

`database_path` sélectionne la base persistante; `localization` inverse `Mem/IncrementalMemory` et charge les nœuds de la carte. La fenêtre approximative de synchronisation est de 1 ms par défaut. QoS par défaut 2 correspond à best effort dans ces launchs.

Les noms d’images passés au launch LiDAR réel ne changent pas ses constantes `subscribe_depth=False`, `subscribe_rgb=False`, etc. Pour passer au SLAM réel caméra, utiliser volontairement la variante caméra et transmettre les topics réels, en validant aussi odométrie, extrinsèques et charge de calcul. [Guide SLAM](SLAM-et-cartes).

## Dépendances déclarées dans le manifeste

Cette liste décrit `package.xml`; elle peut être incomplète pour le runtime. Les groupes à installer sont dans [Installation Minos](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `launch` |
| `exec_depend` | `launch_ros` |
| `exec_depend` | `rtabmap_launch` |

## Exécutables installés ou déclarés

Aucun exécutable autonome propre à ce package; ressources de launch/configuration, interfaces ou plugin selon son rôle décrit plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `rtabmap.launch.py` | `ros2 launch minos_rtabmap rtabmap.launch.py --show-args` |
| `rtabmap_cam.launch.py` | `ros2 launch minos_rtabmap rtabmap_cam.launch.py --show-args` |

Les valeurs déclarées et leurs lignes source sont recensées dans [Référence des launchs](Reference-launchs). Une commande d’inspection peut échouer si une dépendance ou ressource manque déjà au chargement du launch.

## Fichiers sources de référence

Chemins relatifs au workspace d’origine. Les fichiers volumineux de meshes et les bibliothèques tierces incluses ne sont pas recopiés dans le wiki.

| Chemin | Fonction du fichier |
|---|---|
| `src/minos_rtabmap/launch/rtabmap.launch.py` | Composition de nœuds et arguments |
| `src/minos_rtabmap/launch/rtabmap_cam.launch.py` | Composition de nœuds et arguments |
| `src/minos_rtabmap/package.xml` | Manifeste, nom ROS et dépendances |
| `src/minos_rtabmap/setup.cfg` | Emplacement des scripts installés |
| `src/minos_rtabmap/setup.py` | Installation Python, ressources et entry points |
