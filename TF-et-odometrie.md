# Repères TF, odométrie et EKF

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Responsabilité de chaque transformation

| Transformation | Propriétaire dans le parcours principal | Utilité |
|---|---|---|
| `map → odom` | RTAB-Map | Corriger la dérive avec la carte globale |
| `odom → base_footprint` | EKF `robot_localization` | Estimation locale continue |
| `base_footprint → base_link` | robot_state_publisher | Hauteur du corps par rapport au sol |
| `base_link → chassis_link` | robot_state_publisher | Orientation du modèle mécanique |
| Corps → capteurs | robot_state_publisher, et sous-arbre interne RealSense | Extrinsèques mesurées et frames optiques |
| Châssis → roues | robot_state_publisher via `/joint_states` | Position des articulations continues |

```mermaid
flowchart TD
  Map["map"] --> Odom["odom"]
  Odom --> Foot["base_footprint"]
  Foot --> Base["base_link"]
  Base --> Chassis["chassis_link"]
  Base --> Lidar["lidar_link"]
  Base --> Camera["camera_link"]
  Base --> IMU["imu_link"]
  Camera --> Optical["camera_optical_frame"]
  Chassis --> Left["roue_2"]
  Chassis --> Right["roue"]
```

Chaque enfant TF doit avoir un seul parent cohérent, et chaque arête une autorité unique. `motor_to_odom` ne diffuse volontairement pas `odom → base_footprint`; le bridge actuel ne ponte pas non plus les TF Gazebo. Ne pas réactiver ces diffusions si l’EKF garde cette responsabilité.

Le pilote IMU a son `sendTransform` commenté et le launch remappe aussi `/tf` vers `/tf_unused`. L’ancien `estimation_module/tf_publisher.launch.py` ajoute une autre pose IMU (`z=0.62`) : il ne doit pas être lancé avec le Xacro actuel qui définit déjà ce lien.

## Géométrie réellement configurée

| Paramètre | Xacro/simulation | Constantes du hardware réel |
|---|---|---|
| Rayon roue | 0,05 m | 0,04931 m |
| Distance entre roues | 0,40005 m | 0,334 m |
| Largeur du corps | 0,465 m | À mesurer |
| Longueur du corps | 0,634175 m | À mesurer |
| `base_link` au-dessus du sol | 0,237564 m | Repris du même modèle |

Ces valeurs ne sont pas identiques. Elles peuvent représenter une calibration volontaire ou une divergence : ne pas les harmoniser aveuglément. Mesurer l’entraxe effectif, le diamètre chargé et le déplacement pour un tour de roue. Les empreintes Nav2 ont aussi deux tailles différentes : [Navigation](Navigation).

## Conversion des vitesses et intégration

Sur le robot réel, après correction du signe et du facteur de transmission du retour PLC :

$$
\omega_{roue}=\frac{ERPM}{14\times6}\frac{2\pi}{60},\quad
v_{roue}=r\omega_{roue}
$$

$$
v=\frac{v_D+v_G}{2},\qquad \dot\psi=\frac{v_D-v_G}{L}
$$

`motor_to_odom` intègre d’abord le yaw, puis x et y avec ce yaw, à un timer de 100 Hz. Il publie `/odom` et `/joint_states`, joints gauche `roue_2_joint`, droit `roue_1_joint`. La pose initiale est zéro au démarrage du nœud. Le contrôle de fraîcheur des retours est présent comme fonction mais son utilisation est commentée : une ancienne vitesse peut donc continuer à être intégrée.

## Ce que fusionne l’EKF actuel

Le vecteur de sélection suit l’ordre : `x, y, z, roll, pitch, yaw, vx, vy, vz, vroll, vpitch, vyaw, ax, ay, az`.

| Entrée | Composantes activées |
|---|---|
| `odom0=/odom` | vx, vy, vyaw |
| `odom1=/icp_odom` | vx, vy, vyaw |
| `imu0=/imu/data` | yaw, vyaw, ax, ay |

Le filtre est en 2D, à 30 Hz, `world_frame=odom`, `base_link_frame=base_footprint`. Il publie les accélérations filtrées. Les covariances des roues sont des valeurs codées, décrites comme provisoires dans le source; les covariances IMU ont maintenant une diagonale à 0,1 et des termes hors diagonale nuls. Elles demandent une calibration, pas une copie d’un autre robot.

Les noms `imu0_differential=false` et `imu0_remove_gravitational_acceleration=true` sont corrigés dans cette version. Le retrait de gravité doit être validé avec le montage et les mesures réels. Dans la branche Combo du pilote IMU, le quaternion est maintenant assigné en w/x/y/z et les accélérations sont converties de g en m/s². Les autres formats de paquets doivent être vérifiés s’ils sont utilisés.

## Vérifier et interpréter

```bash
ros2 run tf2_tools view_frames
ros2 run tf2_ros tf2_echo map odom
ros2 run tf2_ros tf2_echo odom base_footprint
ros2 run tf2_ros tf2_echo base_footprint lidar_link
ros2 param get /ekf_filter_node use_sim_time
ros2 topic echo /odometry/filtered --once
```

Sans SLAM, l’absence de `map → odom` est normale. Si le robot tourne réellement mais que la carte semble tourner avec lui, vérifier d’abord le yaw de `/odom`, puis celui de l’IMU, l’EKF et les extrinsèques du LiDAR. Une compensation de position avec un TF statique arbitraire masque le problème au lieu de corriger l’estimation.

Sources : `src/minos_localization/config/ekf.yaml`, `src/minos_hardware/minos_hardware/motor_to_odom.py`, Xacro et `sensors_sim.yaml`. [Paramètres officiels robot_localization](Sources-officielles).

## Nouvelle odométrie ICP

L’ICP est inclus dans le launch RTAB actif des deux bringups. Il publie `/icp_odom` avec le frame d’en-tête `icp_odom`, `publish_tf=false` et `guess_frame_id=odom`. L’EKF fusionne seulement ses vitesses; sa pose n’est pas ajoutée directement au graphe TF.

Le TF EKF sert de prédiction à l’alignement ICP. RTAB-Map lit ensuite l’odométrie filtrée. `rtabmap=false` coupe cet ICP inclus, sans supprimer le nœud EKF. L’absence d’un TF `icp_odom → base_footprint` est cohérente avec cette configuration. [Détails](Camera-et-ICP).
