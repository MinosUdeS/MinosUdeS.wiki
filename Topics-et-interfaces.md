# Référence des topics, services et actions

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Convention de lecture

Les noms ci-dessous correspondent au namespace racine du parcours principal. Les interfaces amont de RTAB-Map/Nav2 doivent être confirmées avec `ros2 node info` et les listes ROS de la version installée. « Producteur » désigne la source attendue, pas une preuve de données fraîches.

## Capteurs et estimation

| Topic | Type | Producteur | Consommateur / rôle |
|---|---|---|---|
| `/clock` | rosgraph_msgs/Clock | Bridge Gazebo | Temps simulation |
| `/robot_description` | std_msgs/String | robot_state_publisher | Spawn et visualisation |
| `/joint_states` | sensor_msgs/JointState | Gazebo bridge ou motor_to_odom | TF des roues |
| `/motor_left_state` | minos_interfaces/MotorState | plc_com | Odométrie et machine d’états |
| `/motor_right_state` | minos_interfaces/MotorState | plc_com | Odométrie et machine d’états |
| `/odom` | nav_msgs/Odometry | Bridge ou motor_to_odom | EKF |
| `/odometry/filtered` | nav_msgs/Odometry | EKF | RTAB-Map, Nav2, analyse |
| `/accel/filtered` | geometry_msgs/AccelWithCovarianceStamped | EKF si activé | Analyse estimation |
| `/imu/data` | sensor_msgs/Imu | Bridge ou pilote remappé | EKF, RTAB, diagnostic |
| `/imu_data_mag` | sensor_msgs/MagneticField | tm_imu | Diagnostic magnétique |
| `/imu_data_rpy` | sensor_msgs/MagneticField | tm_imu | RPY réutilisant ce type |
| `/scan` | sensor_msgs/LaserScan | Bridge ou sllidar | SLAM et obstacles |
| `/scan/points` | sensor_msgs/PointCloud2 | Bridge | Visualisation optionnelle |
| `/camera/camera/color/image_raw` | sensor_msgs/Image | RealSense | Surveillance et visualisation réelles |
| `/camera/camera/aligned_depth_to_color/image_raw` | sensor_msgs/Image | RealSense | Visualisation RGB-D réelle |
| `/camera/camera/color/camera_info` | sensor_msgs/CameraInfo | RealSense | Calibration image |
| `/depth_camera/image_raw` | sensor_msgs/Image | Bridge | SLAM simulation |
| `/depth_camera/depth_image` | sensor_msgs/Image | Bridge | SLAM simulation |
| `/depth_camera/camera_info` | sensor_msgs/CameraInfo | Bridge | SLAM simulation |
| `/depth_camera/points` | sensor_msgs/PointCloud2 | Bridge | Nuage caméra Gazebo |
| `/voxel_cloud` | sensor_msgs/PointCloud2 | point_cloud_xyzrgb du launch RViz | Visualisation courante |
| `/map` | nav_msgs/OccupancyGrid | RTAB-Map | Nav2, RViz, exploration |
| `/tf`, `/tf_static` | tf2_msgs/TFMessage | Autorités de repères | Transformations |

## Commandes et états

| Topic | Type | Sens / particularité |
|---|---|---|
| `/joy` | sensor_msgs/Joy | Manette vers téléop et machine |
| `/cmd_vel_joy` | geometry_msgs/Twist | Source manette vers mux |
| `/cmd_vel_teleop` | geometry_msgs/Twist | Source clavier vers mux |
| `/cmd_vel_student` | geometry_msgs/Twist | Source optionnelle de code étudiant |
| `/cmd_vel_nav` | geometry_msgs/Twist | Collision de producteurs dans la version actuelle; sortie surveillée proposée après C03 |
| `/cmd_vel_nav_raw` | geometry_msgs/Twist | **Proposé**, absent du routage source initial |
| `/cmd_vel_smoothed` | geometry_msgs/Twist | Smoother vers collision monitor |
| `/cmd_vel` | geometry_msgs/Twist | Mux vers machine réelle ou bridge Gazebo |
| `/cmd_vel_state_mach` | geometry_msgs/Twist | Machine vers plc_com |
| `/robot_state` | std_msgs/String | État accepté ROS, 1 Hz et transitions |
| `/plc_state` | std_msgs/String | État PLC sur changement, transient local |
| `/key_state` | std_msgs/String | Demandes du clavier |
| `/manuel_active` | std_msgs/Bool | Sélection manuelle annoncée par certains outils |
| `/minos/state_request` | std_msgs/String | Requêtes panneau/CLI, écoutées aussi par la démo |
| `/minos/state_info` | minos_interfaces/StateInfo | Refus et causes d’urgence |
| `/emergency_stop` | std_msgs/Bool | Entrée urgence machine et verrou mux |
| `/emergency_stop_2` | std_msgs/Bool | Sortie urgence machine, non écoutée par le mux livré |
| `/block_stop` | std_msgs/Bool | Verrou Start/Stop |
| `/block_autonome` | std_msgs/Bool | Verrou des sources de priorité <85 |

## Actions et services

| Interface | Type | Usage |
|---|---|---|
| `/navigate_to_pose` | nav2_msgs/action/NavigateToPose | Objectif de pose |
| `/navigate_through_poses` | nav2_msgs/action/NavigateThroughPoses | Parcours de poses |
| `/follow_waypoints` | nav2_msgs/action/FollowWaypoints | Mission de waypoints |
| `ACTION/_action/cancel_goal` | action_msgs/srv/CancelGoal | Annulation par l’outil Espace |
| `/start_motor`, `/stop_motor` | std_srvs/srv/Empty | Moteur du LiDAR |
| `/get_stats` | std_srvs/srv/Empty | Outil manuel test_script |
| RTAB `trigger_new_map`, `pause`, `resume`, `reset` | std_srvs/srv/Empty selon version | Découvrir le nom complet avant appel |

Les noms `ACTION/_action/cancel_goal` suivent chaque action et un éventuel namespace. Les trois actions Nav2 ne sont pas toutes nécessaires à chaque démo. Le programme d’annulation ne remplace pas le publisher d’état ou un arrêt matériel.

## QoS et nommage

Les messages d’état événementiels peuvent être latched : un subscriber transient local récupère alors le dernier événement. Les images/scans peuvent utiliser best effort. `ros2 topic info NOM --verbose` montre les endpoints et leur compatibilité. Un simple `topic hz` peut lui-même être influencé par la QoS et la charge de la machine.

Les noms de frames se lisent dans les headers; ils sont sans `/` initial. Les noms de topics de ce tableau incluent le `/` pour expliciter le namespace racine. Plusieurs sources utilisent des noms absolus : ajouter un namespace au launch ne suffit pas à isoler toutes les interfaces du projet.
