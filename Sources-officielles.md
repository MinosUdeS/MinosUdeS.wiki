# Sources officielles et documentation amont

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

Les comportements propres à Minos sont tirés du code de l’archive. Les références suivantes servent à l’installation et aux composants externes. Elles ont été consultées pour cette rédaction; les versions effectives de la machine doivent être conservées avec les essais. Certaines pages amont suivent leur branche courante et peuvent évoluer après la version utilisée par Minos.

| Sujet | Source primaire | Usage dans ce wiki |
|---|---|---|
| ROS 2 Jazzy sur Ubuntu | [Guide officiel Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) | Ubuntu cible, dépôt apt, installation et sourcing |
| Variante consultable de la documentation ROS | [Documentation ROS sur repo.test.ros2.org](https://repo.test.ros2.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) | Le site principal a renvoyé une protection d’accès lors de la lecture automatisée |
| Association ROS/Gazebo | [Installation Gazebo avec ROS](https://gazebosim.org/docs/latest/ros_installation/) | Jazzy + Harmonic, installation via ros-gz |
| Matrice et branches ros_gz | [README officiel ros_gz](https://github.com/gazebosim/ros_gz/blob/ros2/README.md) | Sélection des versions et vérification des API |
| Actions serveur Gazebo | [Exécutables ros_gz_sim](https://github.com/gazebosim/ros_gz/blob/ros2/ros_gz_sim/doc/executables.rst) | Rôle de GzServer; disponibilité à vérifier dans la version installée |
| Versions Nav2 Jazzy | [Dépôt officiel de release Nav2](https://github.com/ros2-gbp/navigation2-release) | Disponibilité récente de route/docking selon release |
| Nav2 velocity smoother | [Documentation Jazzy](https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/configuring_velocity_smoother/) | Fonction et configuration du lissage |
| Intégrer collision monitor | [Tutoriel officiel Jazzy](https://docs.nav2.org/jazzy/tutorials/general_tutorials/using_collision_monitor/using_collision_monitor/) | Ordre de traitement des commandes |
| Paramètres collision monitor | [Documentation Jazzy](https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/collision_monitor/configuring_collision_monitor_node/) | Sources, timeout, topics de commande |
| Contrôleur et Twist | [Controller Server Jazzy](https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/controller_server/) | Paramètre `enable_stamped_cmd_vel` |
| Docking | [Docking Server Jazzy](https://docs.nav2.org/jazzy/configuration_and_development/configuration_guide/core_servers/configuring_docking_server/) | Rôle du serveur, distinction avec une démo de navigation |
| RTAB-Map ROS | [Dépôt officiel introlab](https://github.com/introlab/rtabmap_ros/blob/ros2/README.md) | Wrapper et packages ROS 2 |
| RTAB-Map SLAM et services | [Document du nœud officiel](https://github.com/introlab/rtabmap_ros/blob/ros2/rtabmap_slam/doc/rtabmap.md) | Localisation, sessions, reset, pause/reprise; confirmer les services installés |
| EKF | [Documentation source officielle robot_localization](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/doc/state_estimation_nodes.rst) | Frames, vecteurs de sélection et noms des paramètres; confronter la branche à la version Jazzy installée |
| RealSense | [Wrapper officiel realsense-ros](https://github.com/realsenseai/realsense-ros) | Pilote externe, paramètres/compatibilité à confronter à la version installée |
| GitHub Wiki | [Ajouter/modifier les pages](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) | Dépôt wiki, noms des pages et publication |
| Navigation wiki | [Sidebar et footer](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki) | `_Sidebar.md` et `_Footer.md` |

Les recommandations de correction du routage et les constats de fichiers manquants sont issus de la lecture des launchs Minos; ils ne sont pas présentés comme des résultats d’essais. Les services RTAB-Map et fonctions des plugins peuvent avoir évolué : les commandes de découverte ROS du wiki permettent de vérifier les interfaces exposées sur la machine.
