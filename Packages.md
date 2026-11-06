# Index des packages

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Packages ROS présents

| Package | Dossier | Build | Rôle |
|---|---|---|---|
| [estimation_module](Package-estimation_module) | `src/estimation_module` | `ament_python` | Ancien banc estimation |
| [tm_imu](Package-tm_imu) | `src/imu` | `ament_cmake` | Pilote IMU TransducerM |
| [minos_bringup](Package-minos_bringup) | `src/minos_bringup` | `ament_python` | Composition réel/simulation |
| [minos_description](Package-minos_description) | `src/minos_description` | `ament_python` | Modèle, assets et Gazebo |
| [minos_explorer](Package-minos_explorer) | `src/minos_explorer` | `ament_python` | Prototypes exploration |
| [minos_hardware](Package-minos_hardware) | `src/minos_hardware` | `ament_python` | PLC, modes et odométrie roues |
| [minos_interfaces](Package-minos_interfaces) | `src/minos_interfaces` | `ament_cmake` | Messages personnalisés |
| [minos_localization](Package-minos_localization) | `src/minos_localization` | `ament_python` | EKF principal |
| [minos_navigation](Package-minos_navigation) | `src/minos_navigation` | `ament_python` | Nav2 et outils de mission |
| [minos_rtabmap](Package-minos_rtabmap) | `src/minos_rtabmap` | `ament_python` | SLAM et localisation RTAB-Map |
| [minos_rviz_panel](Package-minos_rviz_panel) | `src/minos_rviz_panel` | `ament_cmake` | Panneau RViz Qt |
| [minos_teleop](Package-minos_teleop) | `src/minos_teleop` | `ament_cmake` | Manette et ressources mux |
| [realsense_d415](Package-realsense_d415) | `src/realsense_d415` | `ament_python` | Launch RealSense |
| [sllidar_ros2](Package-sllidar_ros2) | `src/sllidar_ros2` | `ament_cmake` | Pilote SLAMTEC |
| [test_script](Package-test_script) | `src/test_script` | `ament_python` | Outils statistiques et IMU |

## Dossiers hors packages

`minos_simulation_nav2` est un dossier historique non packagé dans cette archive. `doc`, `AMR` et les notes de commandes ne sont pas des packages ROS supplémentaires. [Archives et prototypes](Archives-et-prototypes).

Pour comprendre les relations : [Architecture](Architecture). Pour les dépendances système : [Installation Minos](Installation-Minos). Pour les arguments : [Référence des launchs](Reference-launchs).
