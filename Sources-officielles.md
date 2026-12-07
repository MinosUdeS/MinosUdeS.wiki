# Sources officielles et documentation amont

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

| Sujet | Source | Usage |
| --- | --- | --- |
| ROS 2 Jazzy sur Ubuntu | [Guide officiel Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) | Installation et sourcing |
| ROS et Gazebo | [Installation Gazebo avec ROS](https://gazebosim.org/docs/harmonic/ros_installation/) | Jazzy + Harmonic via `ros-gz` |
| ros_gz | [README officiel](https://github.com/gazebosim/ros_gz/blob/ros2/README.md) | Pont et actions `GzServer` / `RosGzBridge` |
| xacro | [Documentation Jazzy](https://docs.ros.org/en/jazzy/p/xacro/) | Génération de la description du robot depuis les fichiers Xacro |
| robot_state_publisher | [Documentation Jazzy](https://docs.ros.org/en/jazzy/p/robot_state_publisher/) | Publication de la description et des TF du robot |
| Nav2 | [Documentation](https://docs.nav2.org/) | Configuration des serveurs |
| Regulated Pure Pursuit | [Configuration](https://docs.nav2.org/configuration/packages/configuring-regulated-pp.html) | Contrôleur utilisé |
| NavFn | [Configuration](https://docs.nav2.org/configuration/packages/configuring-navfn.html) | Planificateur utilisé |
| Velocity smoother | [Configuration](https://docs.nav2.org/configuration/packages/configuring-velocity-smoother.html) | Lissage des commandes |
| Collision monitor | [Configuration](https://docs.nav2.org/configuration/packages/collision_monitor/configuring-collision-monitor-node.html) | Filtrage des commandes |
| RTAB-Map ROS | [Dépôt IntRoLab](https://github.com/introlab/rtabmap_ros/blob/ros2/README.md) | Wrapper ROS 2 |
| Nœud RTAB-Map | [Documentation du nœud](https://github.com/introlab/rtabmap_ros/blob/ros2/rtabmap_slam/doc/rtabmap.md) | Localisation, services, paramètres |
| robot_localization | [Nœuds d’estimation — Jazzy](https://github.com/cra-ros-pkg/robot_localization/blob/jazzy-devel/doc/state_estimation_nodes.rst) | Paramètres de l’EKF |
| joy | [Documentation Jazzy](https://docs.ros.org/en/jazzy/p/joy/) | Lecture des entrées de la manette |
| teleop_twist_joy | [Dépôt officiel](https://github.com/ros-teleop/teleop_twist_joy) | Conversion des entrées de la manette en commandes de vitesse |
| twist_mux | [Dépôt officiel](https://github.com/ros-teleop/twist_mux) | Sources et verrous |
| RealSense | [realsense-ros](https://github.com/realsenseai/realsense-ros) | Pilote de la caméra |
| SLAMTEC | [sllidar_ros2](https://github.com/Slamtec/sllidar_ros2) | Pilote du lidar |
| IMU TransducerM | [Centre de téléchargement SYD Dynamics](https://www.syd-dynamics.com/download-center/) | Pilote et logiciel de configuration |
| Bras UR | [Universal Robots ROS 2 Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver) | Dashboard client; la démo utilise aussi `ur_rtde_publisher` pour lire les données RTDE |