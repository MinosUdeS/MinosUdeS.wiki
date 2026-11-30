# Architecture logicielle et circulation des données

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Les couches du système

| Couche | Packages | Responsabilité |
| --- | --- | --- |
| Assemblage | `minos_bringup` | Composer réel/simulation, sélectionner les composants |
| Modèle et simulation | `minos_description` | Xacro, TF fixes, Gazebo, bridge |
| Acquisition réelle | `realsense_d415`, `tm_imu`, `sllidar_ros2` | Images, orientation/accélérations, scan |
| Bas niveau | `minos_hardware`, `minos_interfaces`, `minos_teleop` | TCP PLC, modes, états moteurs, odométrie roues, téléopération, sélection de vitesse |
| Carte et correction globale | `minos_rtabmap` | Cartographie et localisation (SLAM), `/map`, `map → odom`, générer l'odometrie visuelle (`/icp_odom`) |
| Estimation locale | `minos_localization` | EKF, `odom → base_footprint` |
| Navigation | `minos_navigation` | Planifier, suivre, lisser et filtrer les commandes Nav2 |
| Interaction | `minos_rviz_panel` | interface d’état |
| Expérimentation | `minos_explorer`, `estimation_module`, `test_script` | Exploration et analyse, hors bringup principal |

## Architecture ROS

```mermaid
flowchart TD
  plc_com_out(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_hardware'>plc_com</a>"]) --> motor_msg("/motor_left_state /motor_right_state")
  motor_msg --> Wheels(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_hardware'>Motor_to_odom</a>"])
  Wheels --> Odom["/odom"]
  imu["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-tm_imu'>IMU</a>"] --> IMU_tp["/imu/data"]
  IMU_tp --> EKF(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_localization'>EKF local</a>"])
  Odom --> EKF
  lidar(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-sllidar_ros2'>Lidar</a>"]) --> Scan["/scan"]
  Scan --> ICP["icp_odometry /icp_odom"]
  ICP --> EKF
  EKF --> Filtered["/odometry/filtered"]
  Filtered --> SLAM(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_rtabmap'>RTAB-Map</a>"])
  Scan --> SLAM
  RGBD(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-realsense_d415'>RGB-D réel ou simulé</a>"]) --> SLAM
  SLAM --> Map["/map et correction map → odom"]
  Map --> Nav(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_navigation'>Nav2</a>"])
  Filtered --> Nav
  Nav --> Nav_cmd["/cmd_vel_nav_safe"]
  Nav_cmd --> mux(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Commande-et-etats'>twist_mux</a>"])
  mux --> cmd_vel["/cmd_vel"]
  cmd_vel --> sm(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_hardware'>robot_state_machine</a>"])
  sm --> sm_cmd["/cmd_vel_state_mach"]
  sm_cmd --> plc_com(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_hardware'>plc_com</a>"])
  key(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_hardware'>keyboard_controller</a>"]) --> key_cmd["/cmd_vel_teleop"]
  key_cmd --> mux
  joy(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_teleop'>joy</a>"]) --> joy_cmd["/cmd_vel_joy"]
  joy_cmd --> mux
  stu(["Code étudiant"]) --> stu_cmd["/cmd_vel_student"]
  stu_cmd --> mux
  cmd_vel --> gz(["<a href='https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_description'>Simulation Gazebo"])
```

L'architecture ROS ci-dessus permet de générer une commande de vitesse destinée aux moteurs ou à la simulation Gazebo. Plusieurs sources de commandes sont disponibles : téléopération, code étudiant et la navigation autonome. La navigation autonome se fait par le package `Nav2`. Afin de permettre la navigation autonome, `Nav2` a besoin de l'odométrie locale et globale, fournies par des EKF, et d'une costmap, fournie par RTAB-Map. Les EKF et RTAB-Map fonctionnent à partir des données des capteurs (Imu, encodeurs, caméra et lidar).

De plus, une machine à états permet de gérer le comportement du robot selon l'état du PLC.

[L'interface personnalisée Rviz](https://github.com/Boie0601/MinosUdeS/wiki/Package-minos_rviz_panel) permet de visualiser les informations importantes au robot dans Rviz ainsi de basculer entre les états du robot.

## Réel et simulation

Il existe quelques différences mineures entre l'architecture du robot réelle et celle en simulation. Principalement, la source des données n'est pas la même. Avec le vrai robot, les données proviennent des capteurs alors qu'en simulation, les données proviennent de Gazebo.

| Fonction | Simulation | Robot réel |
| --- | --- | --- |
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
