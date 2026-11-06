# Caméra, odométrie ICP et fusion EKF

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Trois fonctions différentes

| Fonction | Données | Nœud / réglage actuel |
|---|---|---|
| Images pour le SLAM | RGB + profondeur + CameraInfo | `rtabmap`, variante `rtabmap_cam.launch.py` |
| Odométrie visuelle | Comparaison d’images successives | `rgbd_odometry` / `stereo_odometry`, désactivés dans les bringups |
| Odométrie LiDAR ICP | Alignement de scans successifs | `icp_odometry`, activé dans les bringups |

On peut utiliser les images pour reconnaître un lieu et construire une carte tout en recevant l’odométrie de l’EKF. **Caméra active ne signifie donc pas odométrie visuelle active.**

## Circuit ICP de cette version

```mermaid
flowchart TD
  Scan["/scan"] --> ICP["ICP : aligner les scans"]
  Wheels["/odom roues"] --> EKF["EKF : vitesses roues + ICP + IMU"]
  IMU["/imu/data"] --> EKF
  ICP --> Measure["/icp_odom : mesure de vitesse"]
  Measure --> EKF
  EKF --> Filtered["/odometry/filtered et TF odom → base"]
  Filtered -.-> ICP
  Filtered --> SLAM["RTAB-Map : odométrie externe"]
  RGBD["RGB-D et scan"] --> SLAM
```

La flèche EKF vers ICP représente une **prédiction initiale de mouvement via le TF `odom`**, pas une deuxième souscription à `/odometry/filtered`. L’ICP calcule ensuite un alignement de scan. L’EKF utilise seulement vx, vy et vyaw du message ICP. Les sources sont liées par cette prédiction; ne pas supposer que leurs incertitudes sont indépendantes sans validation.

| Argument ICP local | Défaut | Effet |
|---|---|---|
| `icp_odometry` | true | Crée le nœud ICP |
| `icp_odom_topic` | `/icp_odom` | Sortie des mesures vers `odom1` de l’EKF |
| `icp_odom_frame_id` | `icp_odom` | Nom du repère dans le header |
| `icp_guess_frame_id` | `odom` | Prédiction issue du TF de l’EKF |
| `frame_id` | `base_footprint` | Repère de base |
| `odom_topic` | `/odometry/filtered` | Odométrie consommée par le SLAM |

Le paramètre du nœud ICP `publish_tf` est fixé à **false**, indépendamment de `publish_tf_odom`. Il ne doit pas concurrencer l’EKF. Le frame `icp_odom` dans un message n’implique pas qu’une transformation de ce nom soit diffusée. L’absence de `tf2_echo icp_odom base_footprint` n’est donc pas un défaut en soi.

## Réglages propres au nœud ICP

| Paramètre | Valeur locale |
|---|---|
| `Reg/Force3DoF` | true |
| `Icp/VoxelSize` | 0,05 m |
| `Icp/MaxCorrespondenceDistance` | 0,1 m |
| `Icp/Iterations` | 30 |
| `Icp/Epsilon` | 0,001 |
| `Odom/ScanKeyFrameThr` | 0,6 |
| `OdomF2M/ScanSubtractRadius` | 0,05 |
| `OdomF2M/ScanMaxSize` | 15000 |
| `Odom/ResetCountdown` | 1 |

Ces paramètres sont définis dans les deux launchs RTAB locaux. Les paramètres `Reg/*` et `Icp/*` du **nœud SLAM** sont un autre dictionnaire : modifier l’un ne modifie pas automatiquement l’autre. La remise à zéro ICP peut changer sa pose; l’EKF ne fusionne pas cette pose, mais il faut tout de même vérifier les vitesses et covariances autour d’une perte/reprise.

Dans les profils par défaut, `visual_odometry=false` et `subscribe_odom_info=false` pour le SLAM. L’ICP ne doit pas imposer une synchronisation de son odom_info avec une odométrie filtrée d’une autre fréquence.

## Profil réel par défaut : caméra et ICP

```bash
ros2 launch minos_bringup robot.launch.py \
  camera:=true rtabmap:=true navigation:=false teleop:=false rviz:=true
```

Le parent choisit `rtabmap_cam.launch.py`, les topics RealSense et `icp_odometry=true`. Il conserve `visual_odometry=false`. Le LiDAR doit être disponible : `subscribe_scan` est transmis true même si l’argument pilote `lidar` est désactivé.

## Profil réel sans caméra avec les fichiers actuels

`camera:=false` coupe le pilote mais laisse le choix RTAB caméra inchangé. Pour une session LiDAR seule sans modifier le parent, démarrer le matériel et l’EKF **sans le SLAM inclus** :

```bash
ros2 launch minos_bringup robot.launch.py \
  camera:=false rtabmap:=false navigation:=false rviz:=false teleop:=false
```

Dans un deuxième terminal sourcé, créer un dossier de base puis lancer la variante sans caméra :

```bash
mkdir -p "$HOME/Minos/src/minos_navigation/maps"
ros2 launch minos_rtabmap rtabmap.launch.py \
  use_sim_time:=false frame_id:=base_footprint \
  subscribe_scan:=true scan_topic:=/scan \
  icp_odometry:=true \
  odom_topic:=/odometry/filtered \
  database_path:="$HOME/Minos/src/minos_navigation/maps/minos_reel_lidar.db" \
  localization:=false rtabmap_viz:=false rviz:=false
```

Cette variante désactive les abonnements RGB-D dans son code; les nœuds d’odométrie visuelle y sont commentés. Le pilote caméra n’est pas nécessaire au SLAM LiDAR; les règles de surveillance matérielle restent décrites dans [Commande et états](Commande-et-etats).

Le dictionnaire du **nœud SLAM** sans caméra ne fixe pas explicitement `Reg/Strategy`. Avant de valider ce profil, lire sa valeur effective : un recalage exclusivement LiDAR utilise la stratégie ICP (`1`). Si nécessaire, ajouter `"Reg/Strategy": "1"` et `"Reg/Force3DoF": "true"` au dictionnaire du nœud `rtabmap` dans cette variante, puis recompiler et relancer. Les réglages du nœud `icp_odometry` ne remplacent pas ces réglages SLAM.

Ne pas démarrer simultanément le SLAM inclus et ce SLAM séparé. Pour visualiser sans attendre un nuage caméra, utiliser RViz seul et les displays Map/TF/LaserScan. Pour une interface unique `camera:=false`, une évolution du parent doit sélectionner explicitement les deux variantes.

## Couper l’ICP pour un essai comparatif

Les parents transmettent `icp_odometry=true` explicitement. Passer simplement cet argument supplémentaire au bringup n’est pas un contrat documenté permettant de le remplacer. Pour un essai, lancer le parent avec `rtabmap:=false`, puis le launch RTAB choisi séparément avec `icp_odometry:=false` et les topics adaptés.

L’EKF reste configuré pour `odom1=/icp_odom`; sans producteur, cette entrée ne fournit pas de mesure. Vérifier la qualité de l’estimation roues/IMU avant de conclure à une comparaison équivalente.

## Vérifications concrètes

```bash
ros2 node info /icp_odometry
ros2 param get /icp_odometry publish_tf
ros2 param get /icp_odometry odom_frame_id
ros2 param get /icp_odometry guess_frame_id
ros2 param get /ekf_filter_node odom1
ros2 topic echo /icp_odom --once
ros2 topic hz /icp_odom
ros2 topic hz /odometry/filtered
ros2 param get /rtabmap subscribe_odom_info
ros2 run tf2_ros tf2_echo odom base_footprint
```

Attendu : ICP sans TF, topic distinct, repères sans slash initial, vitesse proche de zéro à l’arrêt et signes cohérents avec les roues lors des essais. Contrôler les stamps, les covariances et les pertes de suivi. La fréquence filtrée demandée est 30 Hz; l’ICP suit les scans disponibles, pas ce timer EKF.

Sources locales : `src/minos_rtabmap/launch/rtabmap*.launch.py`, `src/minos_localization/config/ekf.yaml`. Références amont : [RTAB-Map ROS](https://github.com/introlab/rtabmap_ros), [OdometryROS](https://github.com/introlab/rtabmap_ros/blob/ros2/rtabmap_odom/src/OdometryROS.cpp).
