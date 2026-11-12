# Architecture logicielle et circulation des données

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Les couches du système

| Couche | Packages | Responsabilité |
|---|---|---|
| Assemblage | `minos_bringup` | Composer réel/simulation, sélectionner les composants |
| Modèle et simulation | `minos_description` | Xacro, TF fixes, Gazebo, bridge |
| Acquisition réelle | `realsense_d415`, `tm_imu`, `sllidar_ros2` | Images, orientation/accélérations, scan |
| Bas niveau | `minos_hardware`, `minos_interfaces` | TCP PLC, modes, états moteurs, odométrie roues |
| Carte et correction globale | `minos_rtabmap` | Cartographie et localisation (SLAM), `/map`, `map → odom`, générer l'odometrie visuelle (`/icp_odom`) |
| Estimation locale | `minos_localization` | EKF, `odom → base_footprint` |
| Navigation | `minos_navigation` | Planifier, suivre, lisser et filtrer les commandes Nav2 |
| Interaction | `minos_teleop`, `minos_rviz_panel` | Manette, sélection de vitesse, interface d’état |
| Expérimentation | `minos_explorer`, `estimation_module`, `test_script` | Exploration et analyse, hors bringup principal |

## Architecture ROS

```mermaid
flowchart TD
  Wheels(["Roues ou DiffDrive Gazebo"]) --> Odom["/odom"]
  IMU["/imu/data"] --> EKF(["EKF local"])
  Odom --> EKF
  Scan["/scan"] --> ICP(["icp_odometry /icp_odom"])
  ICP --> EKF
  EKF --> Filtered["/odometry/filtered"]
  Filtered --> SLAM(["RTAB-Map"])
  Scan --> SLAM
  RGBD(["RGB-D réel ou simulé"]) --> SLAM
  SLAM --> Map["/map et correction map → odom"]
  Map --> Nav(["Nav2"])
  Filtered --> Nav
  Nav --> Nav_cmd["/cmd_vel_nav_safe"]
  Nav_cmd --> mux(["twist_mux"])
  mux --> cmd_vel["/cmd_vel"]
  cmd_vel --> sm(["robot_state_machine"])
  sm --> sm_cmd["/cmd_vel_state_mach"]
  sm_cmd --> plc(["plc_com"])
  key(["keyboard_controller"]) --> key_cmd["/cmd_vel_teleop"]
  key_cmd --> mux
  joy(["joy"]) --> joy_cmd["/cmd_vel_joy"]
  joy_cmd --> mux
  stu(["Code étudiant"]) --> stu_cmd["/cmd_vel_student"]
  stu_cmd --> mux
  mux --> gz(["Simulation Gazebo"])
```

Les deux bringups utilisent maintenant la variante caméra de RTAB-Map et activent l’ICP. L’odométrie visuelle reste désactivée : l’emploi des images dans le SLAM n’implique pas le lancement de `rgbd_odometry`.

`icp_odometry` publie ses mesures sur `/icp_odom`, avec `header.frame_id=icp_odom` et sans diffuser de TF. L’EKF fusionne ses vitesses avec celles des roues et l’IMU. RTAB-Map continue de recevoir la sortie filtrée, pas directement la pose ICP. Le frame `odom` de l’EKF sert aussi de prédiction de mouvement à l’ICP. [Détail et validation](Camera-et-ICP).

## Commande et retour moteur

La chaîne Nav2 configurée est `/cmd_vel_nav` → velocity smoother → `/cmd_vel_smoothed` → collision monitor → `/cmd_vel_nav_safe` → twist_mux → `/cmd_vel`.

Sur le réel, la machine d’états autorise ou bloque cette dernière commande, puis publie `/cmd_vel_state_mach`. `plc_com` convertit les consignes et les transmet au PLC par TCP. Les retours moteur reviennent sur une deuxième connexion. Le code ROS Python n’envoie pas directement les trames CAN des moteurs.

En simulation, `/cmd_vel` est ponté vers Gazebo; la machine d’états et le PLC sont absents. Le clavier Minos conserve une sortie directe `/cmd_vel` lorsqu’il détecte `/clock`, et le docking n’a pas de remapping explicite. Ces chemins doivent être pris en compte lors d’un diagnostic du mux. [Commande et états](Commande-et-etats).

## Réel et simulation

| Fonction | Simulation | Robot réel |
|---|---|---|
| Temps | `/clock`, `use_sim_time=true` | Temps système |
| Actionneurs | Plugin Gazebo DiffDrive | PLC via TCP |
| `/odom`, `/joint_states` | Gazebo puis bridge | `motor_to_odom` |
| RGB-D | `/depth_camera/...` | `/camera/camera/...` |
| IMU | `/demo/imu` GZ → `/imu/data` ROS | Pilote TM151 et remapping vers `/imu/data` |
| ICP | Actif avec `rtabmap=true` | Actif avec `rtabmap=true` |
| Machine d’états | Non lancée | Lancée avec `hardware=true` |
| Mux | `twist_mux=true` par défaut | `twist_mux=true` par défaut |
| Nav2 | Actif par défaut | Inactif par défaut |
| RViz principal | `main_rviz=true` | `rviz=false` |

## Mode de localisation et nœuds réellement lancés

`localization:=true` choisit le mode localisation de **RTAB-Map**. Il ne contrôle pas le lancement du package EKF `minos_localization`, toujours inclus par les bringups.

Le launch Nav2 principal ne lance pas AMCL ni un map_server. Une section YAML ne démarre aucun nœud à elle seule. RTAB-Map fournit ici la carte et la correction globale.

Couper `rtabmap` dans le parent coupe également l’ICP inclus dans son launch enfant. L’EKF reste présent et peut utiliser les autres entrées disponibles; sa déclaration `/icp_odom` ne crée pas ce producteur.

Sources : `src/minos_bringup/launch/robot.launch.py`, `sim.launch.py`, `src/minos_rtabmap/launch/rtabmap_cam.launch.py`, `src/minos_localization/config/ekf.yaml`, `src/minos_navigation/config/nav2_params.yaml`.
