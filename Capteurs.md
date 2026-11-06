# Capteurs réels et simulés

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## LiDAR

Le robot réel lance `sllidar_a2m12_launch.py` : série `/dev/ttyUSB0`, 256000 bauds, frame `lidar_link`, compensation angulaire activée, inversion désactivée. Il publie `/scan`. Les services `start_motor` et `stop_motor` sont des `std_srvs/srv/Empty`.

```bash
ros2 launch sllidar_ros2 sllidar_a2m12_launch.py \
  serial_port:=/dev/ttyUSB0 serial_baudrate:=256000 frame_id:=lidar_link
```

Ce lancement autonome est une alternative pour le diagnostic : désactiver `lidar` dans le bringup s’il tourne déjà, afin de ne pas ouvrir deux fois le port. `scan_mode` est déclaré dans ce launch mais n’est pas transmis dans son dictionnaire `parameters`; le passer en CLI ne suffit pas à garantir son effet.

Dans Gazebo : LiDAR GPU à 10 Hz, 360 échantillons sur 0 à 2π, portée 0,12 à 3,5 m et bruit de distance gaussien d’écart type 0,01 m. Les points `/scan/points` peuvent être pontés, mais Nav2 consomme ici le LaserScan `/scan`.

## RealSense

Le package local s’appelle `realsense_d415` et lance le pilote `realsense2_camera`. Il ne contient pas le SDK RealSense. Son nom n’impose pas le modèle connecté : le Xacro représente une D455, tandis que le bringup commente une D415. Confirmer la caméra physique et sa calibration.

Configuration locale par défaut : couleur et profondeur 640×480 à 15 Hz. Le bringup réel demande en plus `enable_sync=true`, `align_depth.enable=true` et `publish_tf=true`. Les topics attendus sont sous `/camera/camera` car le namespace et le nom de caméra valent tous deux `camera`.

```bash
ros2 launch realsense_d415 rs_launch.py \
  enable_color:=true enable_depth:=true enable_sync:=true \
  align_depth.enable:=true \
  rgb_camera.color_profile:=640,480,15 \
  depth_module.depth_profile:=640,480,15
```

Pour tester ce pilote séparément, lancer le bringup avec `camera:=false`. Vérifier :

```bash
lsusb -t
ros2 topic hz /camera/camera/color/image_raw
ros2 topic hz /camera/camera/aligned_depth_to_color/image_raw
ros2 topic echo /camera/camera/color/camera_info --once
```

Un câble ou hub USB limité peut provoquer des frames timeout; comparer le bus détecté, le débit demandé et les logs du pilote. Ne pas changer en même temps résolution, fréquence, alimentation, TF et paramètres de SLAM : isoler le pilote d’abord.

`global_settings.yaml` contient seulement `use_lifecycle_node: false`. Le launch l’ouvre via un chemin relatif à `__file__`. Avec des launchs installés en symlink, ce chemin peut pointer vers un répertoire ne contenant pas ce YAML. Le fichier installé dans le share existe, mais cette résolution reste fragile; utiliser `get_package_share_directory('realsense_d415')` pour le chemin en cas d’erreur.

## IMU TransducerM / TM151

Le dossier `imu` installe le package **`tm_imu`** et l’exécutable `transducer_m_imu`. Configuration du launch : `/dev/ttyACM0`, 115200 bauds, frame `imu_link`, lecture toutes les 5 ms. Le timer de lecture n’est pas une garantie de 200 nouveaux échantillons par seconde : cela dépend du capteur et du protocole série.

```bash
ros2 launch tm_imu imu.launch.py
ros2 topic hz /imu/data
ros2 run test_script quaternion_2_eueler
```

Le dernier outil publie des angles **en degrés** dans `/euler_angle`, de type `geometry_msgs/Point`; ce n’est pas une pose standard. Le pilote publie aussi `/imu_data_mag` et `/imu_data_rpy`. La publication TF est désactivée pour laisser le modèle définir la pose du capteur.

Dans `sensors_sim.yaml`, l’IMU est retournée de π autour de x. Confirmer ce montage sur la plateforme et vérifier que l’orientation, les accélérations et le retrait de gravité produisent des résultats cohérents après transformation vers la base.

## Carte de correspondance

| Donnée | Réel | Simulation |
|---|---|---|
| Scan | `/scan`, frame `lidar_link` | `/scan`, frame `lidar_link` |
| IMU | `/imu/data`, frame `imu_link` | Idem, depuis `/demo/imu` GZ |
| RGB | `/camera/camera/color/image_raw` | `/depth_camera/image_raw` |
| Profondeur alignée | `/camera/camera/aligned_depth_to_color/image_raw` | `/depth_camera/depth_image` |
| CameraInfo | `/camera/camera/color/camera_info` | `/depth_camera/camera_info` |
| Nuage de visualisation | `/voxel_cloud` si launch RViz | `/voxel_cloud` si launch RViz |

Les noms de frames internes RealSense peuvent dépendre de la version du pilote. Inspecter le `header.frame_id` des images et l’arbre TF; ne pas déduire qu’un frame générique `camera_optical_frame` équivaut à tous les frames optiques du pilote.

## Corrections du pilote IMU dans cette version

Dans le paquet **Combo**, les accélérations sont multipliées par 9,80665 pour passer de g à m/s² et les champs quaternion sont assignés dans l’ordre w/x/y/z. Les covariances ont une diagonale à 0,1 et des termes hors diagonale nuls.

Le pilote ne publie que lorsqu’une lecture a mis à jour des données IMU et lorsque la norme quaternion est finie et à moins de 0,1 de 1. Ce contrôle ne remplace pas la calibration ni la cohérence temporelle de toutes les composantes. Si d’autres formats de paquets sont utilisés, notamment RAW, vérifier leurs conversions séparément : la multiplication par la gravité ajoutée se trouve dans la branche Combo.

Comparer à l’arrêt les accélérations avec le montage retourné de l’IMU et `imu0_remove_gravitational_acceleration=true`. [Fiche tm_imu](Package-tm_imu), [TF/EKF](TF-et-odometrie).
