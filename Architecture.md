# Architecture logicielle et circulation des données

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Les couches du système

| Couche | Packages | Responsabilité |
|---|---|---|
| Assemblage | `minos_bringup` | Choisir réel/simulation et composer les launchs |
| Description et simulation | `minos_description` | Modèle Xacro, TF fixes, Gazebo, bridge |
| Acquisition | `realsense_d415`, `tm_imu`, `sllidar_ros2` | Images, IMU et scans réels |
| Interface bas niveau | `minos_hardware`, `minos_interfaces` | TCP PLC, états moteurs, machine d’états, odométrie |
| Estimation | `minos_localization` | EKF, `/odometry/filtered`, TF `odom → base_footprint` |
| Carte et localisation globale | `minos_rtabmap` | RTAB-Map, `/map`, TF `map → odom` |
| Navigation | `minos_navigation` | Planification, contrôle, comportements, lissage, surveillance de collision |
| Interaction | `minos_teleop`, `minos_rviz_panel` | Manette, sélection des commandes, panneau d’états |
| Expérimentation | `minos_explorer`, `estimation_module`, `test_script` | Exploration et analyse de l’estimation |

## Perception et estimation

```mermaid
flowchart TD
  Wheels["Roues réelles ou DiffDrive Gazebo"] --> Odom["/odom"]
  IMU["IMU réelle ou simulée"] --> EKF["EKF minos_localization"]
  Odom --> EKF
  EKF --> Filtered["/odometry/filtered"]
  Filtered --> SLAM["RTAB-Map"]
  Lidar["/scan"] --> SLAM
  RGBD["Images RGB-D en simulation"] --> SLAM
  SLAM --> Map["/map et map → odom"]
  Filtered --> Nav["Nav2"]
  Map --> Nav
  Lidar --> Nav
```

La caméra réelle est démarrée par défaut, mais le fichier RTAB-Map choisi par `robot.launch.py` désactive les souscriptions RGB-D. Son existence sur le robot ne suffit donc pas à conclure qu’elle contribue au SLAM réel. Elle alimente également la surveillance de la machine d’états et, avec RViz, un nuage de points séparé.

## La commande sur le robot réel

La chaîne observée est : sources de vitesse → `twist_mux` → `/cmd_vel` → machine d’états → `/cmd_vel_state_mach` → `plc_com` → TCP → PLC. Les retours moteurs reviennent par une deuxième connexion TCP. Le code Python n’envoie pas directement les trames CAN aux moteurs.

Le routage actuel de Nav2 est incohérent : `/cmd_vel_nav` est à la fois utilisé en amont et en aval du lissage/surveillant. [La page dédiée](Commande-et-etats) distingue ce constat de la chaîne proposée après correction.

## Les différences réel/simulation

| Fonction | Simulation | Robot réel |
|---|---|---|
| Temps | `/clock`, `use_sim_time=true` | Temps système |
| Moteurs | Plugin Gazebo DiffDrive | PLC via `plc_com` |
| `/odom` | Bridge Gazebo | `motor_to_odom` |
| `/joint_states` | Plugin Gazebo puis bridge | `motor_to_odom` |
| Caméra | `/depth_camera/...` | `/camera/camera/...` |
| IMU | `/demo/imu` GZ → `/imu/data` ROS | `/imu_data` pilote → `/imu/data` par remapping |
| Machine d’états | Absente du bringup simulation | Lancée avec `hardware` |
| Mux | Seulement via `teleop=true` dans le launch actuel | Mux bringup actif par défaut |
| Nav2 par défaut | Actif | Inactif |
| RViz principal | Actif (`main_rviz`) | Inactif (`rviz`) |

## Ce que les launchs ne font pas

`navigation.launch.py` ne lance pas AMCL ni un map_server malgré leurs sections éventuelles dans le YAML. RTAB-Map fournit la carte et la localisation globale dans le parcours principal. Une section YAML configure un nœud uniquement si ce nœud existe et reçoit ce fichier; sa présence ne le démarre pas.

`localization:=true` dans le bringup désigne le mode **localisation RTAB-Map**. Cela ne coupe ni n’active le package EKF `minos_localization`, lancé systématiquement par les deux bringups.

Sources principales : `src/minos_bringup/launch/robot.launch.py`, `sim.launch.py`, `src/minos_navigation/launch/navigation.launch.py`, `src/minos_hardware/launch/hardware.launch.py`.
