# Référence complète des launchs et arguments

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

Cette référence recense les déclarations actives des fichiers launch présents dans les 15 packages. Elle est extraite du code Python sans exécuter les launchs. Les valeurs sont des **expressions Python source**, parfois résolues plus haut dans le fichier; elles ne sont pas toutes des chaînes directement copiables en CLI.

Un défaut déclaré par un enfant peut être surchargé par le parent. Certains arguments sont déclarés mais inutilisés (`scan_mode` A2M12, par exemple). Les expressions utilisant `LaunchConfiguration` renvoient à une autre configuration du contexte. Les guides décrivent les valeurs effectives pertinentes.

Les arguments déclarés dans un OpaqueFunction RTAB-Map sont inclus. Ceux de RealSense sont développés depuis son tableau `configurable_parameters`. Les signatures construites par d’autres fonctions sont indiquées telles que présentes dans le code.

## estimation_module

[Fiche package](Package-estimation_module)

### ekf.launch.py

Source : `src/estimation_module/launch/ekf.launch.py`.

Aucun `DeclareLaunchArgument` explicite détecté. Le fichier peut néanmoins charger des paramètres codés ou forcer des valeurs dans un include.

### tf_publisher.launch.py

Source : `src/estimation_module/launch/tf_publisher.launch.py`.

Aucun `DeclareLaunchArgument` explicite détecté. Le fichier peut néanmoins charger des paramètres codés ou forcer des valeurs dans un include.

## tm_imu

[Fiche package](Package-tm_imu)

### imu.launch.py

Source : `src/imu/launch/imu.launch.py`.

Aucun `DeclareLaunchArgument` explicite détecté. Le fichier peut néanmoins charger des paramètres codés ou forcer des valeurs dans un include.

## minos_bringup

[Fiche package](Package-minos_bringup)

### robot.launch.py

Source : `src/minos_bringup/launch/robot.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `navigation` | `'false'` | Start Nav2 only after sensor/TF validation — L43 |
| `teleop` | `'false'` | L44 |
| `rtabmap` | `'true'` | L45 |
| `lidar` | `'true'` | L46 |
| `camera` | `'true'` | L47 |
| `imu` | `'true'` | L48 |
| `rviz` | `'false'` | L49 |
| `twist_mux` | `'true'` | L50 |
| `hardware` | `'true'` | Start PLC communication and wheel odometry — L51 |
| `localization` | `'false'` | true = load the saved map and localize in it; false = mapping (adds to the database). — L61 |
| `database_path` | `os.path.join(MAPS_DIR, 'minos_real.db')` | RTAB-Map database for the real robot (kept separate from the simulation databases). — L67 |
| `initial_pose` | `''` | Localization mode only: "x y z roll pitch yaw" of the robot in the map frame at startup. Empty = RTAB-Map default. — L73 |

### rviz.launch.py

Source : `src/minos_bringup/launch/rviz.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `rviz_cfg` | `default_cfg` | Path to the .rviz config file — L22 |
| `use_sim_time` | `'false'` | L27 |
| `approx_sync` | `'true'` | If timestamps of the input topics should be synchronized using approximate or exact time policy. — L33 |
| `approx_sync_max_interval` | `'0.001'` | (sec) 0 means infinite interval duration (used with approx_sync=true) — L34 |
| `qos` | `'2'` | General QoS used for sensor input data: 0=system default, 1=Reliable, 2=Best Effort. — L35 |
| `qos_image` | `LaunchConfiguration('qos')` | Specific QoS used for image input data: 0=system default, 1=Reliable, 2=Best Effort. — L36 |
| `qos_camera_info` | `LaunchConfiguration('qos')` | Specific QoS used for camera info input data: 0=system default, 1=Reliable, 2=Best Effort. — L37 |
| `rgb_topic` | `'/camera/camera/color/image_raw'` | L40 |
| `depth_topic` | `'/camera/camera/aligned_depth_to_color/image_raw'` | L41 |
| `camera_info_topic` | `'/camera/camera/color/camera_info'` | L42 |
| `rgbd_topic` | `'rgbd_image_relay'` | L43 |
| `stereo_namespace` | `'/stereo_camera'` | L46 |
| `left_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/image_rect_color']` | L47 |
| `right_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/image_rect']` | Use grayscale image for efficiency — L48 |
| `left_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/camera_info']` | L49 |
| `right_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/camera_info']` | L50 |

### sim.launch.py

Source : `src/minos_bringup/launch/sim.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `world` | `'office'` | L52 |
| `navigation` | `'true'` | L57 |
| `rtabmap` | `'true'` | L62 |
| `main_rviz` | `'true'` | L67 |
| `teleop` | `'false'` | L72 |
| `rtabmap_viz` | `'false'` | L77 |
| `localization` | `'false'` | true = load the saved map and localize in it; false = mapping (adds to the database). — L88 |
| `database_path` | `[os.path.join(MAPS_DIR, 'minos_sim_'), world, '.db']` | RTAB-Map database for this simulated world (kept separate from the real-robot database). — L95 |
| `initial_pose` | `''` | Localization mode only: "x y z roll pitch yaw" of the robot in the map frame at startup. Empty = RTAB-Map default. — L103 |

### tf_tree.launch.py

Source : `src/minos_bringup/launch/tf_tree.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'false'` | Use the simulation clock — L42 |
| `use_joint_state_publisher` | `'true'` | Launch joint_state_publisher. Set to false if another node already publishes the /joint_states topic. — L48 |

### twist_mux.launch.py

Source : `src/minos_bringup/launch/twist_mux.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'false'` | L19 |
| `config` | `default_config` | L20 |

## minos_description

[Fiche package](Package-minos_description)

### description.launch.py

Source : `src/minos_description/launch/description.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'false'` | L15 |
| `model` | `os.path.join(pkg, 'description', 'minos_urdf', 'robot.urdf.xacro')` | L16 |

### display.launch.py

Source : `src/minos_description/launch/display.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'True'` | Flag to enable use_sim_time — L170 |
| `model` | `default_model_path` | Absolute path to robot model file — L175 |
| `rvizconfig` | `default_rviz_config_path` | Absolute path to rviz config file — L180 |
| `world` | `'office'` | Name of the world (without .sdf) — L185 |

### robot_display.launch.py

Source : `src/minos_description/launch/robot_display.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `gui` | `'True'` | Flag to enable joint_state_publisher_gui — L50 |
| `model` | `default_model_path` | Absolute path to robot model file — L55 |
| `rvizconfig` | `default_rviz_config_path` | Absolute path to rviz config file — L60 |

### slam.launch.py

Source : `src/minos_description/launch/slam.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'True'` | Enable simulation clock — L199 |
| `model` | `model_path` | Absolute path to robot model file — L204 |
| `rvizconfig` | `rviz_config` | Absolute path to RViz config — L209 |
| `gui` | `'True'` | Start Gazebo GUI client (gz sim -g). Disable in VM for stability. — L214 |
| `rviz` | `'True'` | Start RViz (disable in VM if shaders crash). — L219 |
| `bringup_delay` | `'5.0'` | Seconds to delay SLAM + Nav2 bringup so TF/clock can stabilize. — L224 |

## minos_hardware

[Fiche package](Package-minos_hardware)

### hardware.launch.py

Source : `src/minos_hardware/launch/hardware.launch.py`.

Aucun `DeclareLaunchArgument` explicite détecté. Le fichier peut néanmoins charger des paramètres codés ou forcer des valeurs dans un include.

## minos_localization

[Fiche package](Package-minos_localization)

### localization.launch.py

Source : `src/minos_localization/launch/localization.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'false'` | L12 |

## minos_navigation

[Fiche package](Package-minos_navigation)

### navigation.launch.py

Source : `src/minos_navigation/launch/navigation.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `namespace` | `''` | Top-level namespace — L82 |
| `use_sim_time` | `'false'` | Use simulation (Gazebo) clock if true — L86 |
| `params_file` | `PathJoinSubstitution([FindPackageShare('minos_navigation'), 'config', 'nav2_params.yaml'])` | Full path to the ROS2 parameters file to use for all launched nodes — L93 |
| `autostart` | `'true'` | Automatically startup the nav2 stack — L104 |
| `use_composition` | `'False'` | Use composed bringup if True — L110 |
| `container_name` | `'nav2_container'` | the name of conatiner that nodes will load in if use composition — L116 |
| `use_respawn` | `'False'` | Whether to respawn if a node crashes. Applied when composition is disabled. — L122 |
| `log_level` | `'info'` | log level — L128 |

### rviz.launch.py

Source : `src/minos_navigation/launch/rviz.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `namespace` | `'navigation'` | Top-level namespace. The value will be used to replace the <robot_namespace> keyword on the rviz config file. — L51 |
| `use_namespace` | `'false'` | Whether to apply a namespace to the navigation stack — L60 |
| `rviz_cfg` | `os.path.join(bringup_dir, 'rviz', 'minos.rviz')` | Full path to the RViz config file to use — L67 |
| `use_sim_time` | `'false'` | Use simulation (Gazebo) clock if true — L73 |
| `voxel_cloud` | `'true'` | Build the camera point cloud (topic: /voxel_cloud) — L79 |
| `rgb_topic` | `'/camera/camera/color/image_raw'` | L86 |
| `depth_topic` | `'/camera/camera/aligned_depth_to_color/image_raw'` | L91 |
| `camera_info_topic` | `'/camera/camera/color/camera_info'` | L96 |

## minos_rtabmap

[Fiche package](Package-minos_rtabmap)

### rtabmap.launch.py

Source : `src/minos_rtabmap/launch/rtabmap.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `args` | `LaunchConfiguration('rtabmap_args')` | Can be used to pass RTAB-Map's parameters or other flags like --udebug and --delete_db_on_start/-d — L56 |
| `sync_queue_size` | `LaunchConfiguration('queue_size')` | Queue size of topic synchronizers. — L57 |
| `qos_scan` | `LaunchConfiguration('qos')` | Specific QoS used for scan input data: 0=system default, 1=Reliable, 2=Best Effort. — L60 |
| `qos_odom` | `LaunchConfiguration('qos')` | Specific QoS used for odometry input data: 0=system default, 1=Reliable, 2=Best Effort. — L61 |
| `qos_user_data` | `LaunchConfiguration('qos')` | Specific QoS used for user input data: 0=system default, 1=Reliable, 2=Best Effort. — L62 |
| `qos_imu` | `LaunchConfiguration('qos')` | Specific QoS used for imu input data: 0=system default, 1=Reliable, 2=Best Effort. — L63 |
| `qos_gps` | `LaunchConfiguration('qos')` | Specific QoS used for gps input data: 0=system default, 1=Reliable, 2=Best Effort. — L64 |
| `odom_log_level` | `LaunchConfiguration('log_level')` | Specific ROS logger level for odometry node. — L66 |
| `localization` | `'false'` | Launch in localization mode. — L435 |
| `rtabmap_viz` | `'true'` | Launch RTAB-Map UI (optional). — L436 |
| `rviz` | `'false'` | Launch RVIZ (optional). — L437 |
| `use_sim_time` | `'false'` | Use simulation (Gazebo) clock if true — L439 |
| `log_level` | `'info'` | ROS logging level (debug, info, warn, error). For RTAB-Map's logger level, use "args" argument. — L441 |
| `cfg` | `''` | To change RTAB-Map's parameters, set the path of config file (*.ini) generated by the standalone app. — L444 |
| `gui_cfg` | `'~/.ros/rtabmap_gui.ini'` | Configuration path of rtabmap_viz. — L445 |
| `rviz_cfg` | `config_rviz` | Configuration path of rviz2. — L446 |
| `frame_id` | `'base_footprint'` | Fixed frame id of the robot (base frame), you may set "base_link" or "base_footprint" if they are published. For camera-only config, this could be "camera_link". — L448 |
| `odom_frame_id` | `''` | If set, TF is used to get odometry instead of the topic. — L449 |
| `map_frame_id` | `'map'` | Output map frame id (TF). — L450 |
| `map_topic` | `'map'` | Map topic name. — L451 |
| `publish_tf_map` | `'true'` | Publish TF between map and odomerty. — L452 |
| `namespace` | `''` | L453 |
| `database_path` | `'~/.ros/rtabmap.db'` | Where is the map saved/loaded. — L454 |
| `topic_queue_size` | `'10'` | Queue size of individual topic subscribers. — L455 |
| `queue_size` | `'10'` | Backward compatibility, use "sync_queue_size" instead. — L456 |
| `qos` | `'2'` | General QoS used for sensor input data: 0=system default, 1=Reliable, 2=Best Effort. — L457 |
| `wait_for_transform` | `'3.0'` | L458 |
| `rtabmap_args` | `''` | Backward compatibility, use "args" instead. — L459 |
| `launch_prefix` | `''` | For debugging purpose, it fills prefix tag of the nodes, e.g., "xterm -e gdb -ex run --args" — L460 |
| `output` | `'screen'` | Control node output (screen or log). — L461 |
| `initial_pose` | `''` | Set an initial pose (only in localization mode). Format: "x y z roll pitch yaw" or "x y z qx qy qz qw". Default: see "RGBD/StartAtOrigin" doc — L462 |
| `output_goal_topic` | `'/goal_pose'` | Output goal topic (can be connected to nav2). — L464 |
| `use_action_for_goal` | `'false'` | Connect to nav2's navigate_to_pose action server instead of publishing the output goal topic. — L465 |
| `ground_truth_frame_id` | `''` | e.g., "world" — L467 |
| `ground_truth_base_frame_id` | `''` | e.g., "tracker", a fake frame matching the frame "frame_id" (but on different TF tree) — L468 |
| `approx_sync` | `'true'` | If timestamps of the input topics should be synchronized using approximate or exact time policy. — L470 |
| `approx_sync_max_interval` | `'0.001'` | (sec) 0 means infinite interval duration (used with approx_sync=true) — L471 |
| `subscribe_scan` | `'true'` | L506 |
| `scan_topic` | `'/scan'` | L507 |
| `subscribe_scan_cloud` | `'false'` | L508 |
| `scan_cloud_topic` | `'/scan_cloud'` | L509 |
| `scan_normal_k` | `'0'` | L510 |
| `icp_odometry` | `'false'` | Launch rtabmap icp odometry node. — L514 |
| `odom_topic` | `'/odometry/filtered'` | Odometry topic name. — L515 |
| `vo_frame_id` | `LaunchConfiguration('odom_topic')` | Visual/Icp odometry frame ID for TF. — L516 |
| `publish_tf_odom` | `'true'` | L517 |
| `odom_tf_angular_variance` | `'0.01'` | If TF is used to get odometry, this is the default angular variance — L518 |
| `odom_tf_linear_variance` | `'0.001'` | If TF is used to get odometry, this is the default linear variance — L519 |
| `odom_args` | `''` | More arguments for odometry (overwrite same parameters in rtabmap_args). — L520 |
| `odom_sensor_sync` | `'false'` | L521 |
| `odom_guess_frame_id` | `''` | L522 |
| `odom_guess_min_translation` | `'0.0'` | L523 |
| `odom_guess_min_rotation` | `'0.0'` | L524 |
| `imu_topic` | `'/imu/data'` | Used with VIO approaches and for SLAM graph optimization (gravity constraints). — L527 |
| `wait_imu_to_init` | `'false'` | L528 |
| `always_check_imu_tf` | `'true'` | The odometry node will always check if TF between IMU frame and base frame has changed. If false, it is checked till a valid transform is initialized. — L529 |
| `subscribe_user_data` | `'false'` | User data synchronized subscription. — L532 |
| `user_data_topic` | `'/user_data'` | L533 |
| `user_data_async_topic` | `'/user_data_async'` | User data async subscription (rate should be lower than map update rate). — L534 |
| `gps_topic` | `'/gps/fix'` | GPS async subscription. This is used for SLAM graph optimization and loop closure candidates selection. — L537 |
| `tag_topic` | `'/detections'` | AprilTag topic async subscription. This is used for SLAM graph optimization and loop closure detection. Landmark poses are also published accordingly to current optimized map. Required: Remove optional frame name parameters from apriltag's cfg file so that TF frame can be deducted from topic's family and id. — L540 |
| `tag_linear_variance` | `'0.0001'` | L541 |
| `tag_angular_variance` | `'9999.0'` | >=9999 means rotation is ignored in optimization, when rotation estimation of the tag is not reliable or not computed. — L542 |
| `fiducial_topic` | `'/fiducial_transforms'` | aruco_detect async subscription, use tag_linear_variance and tag_angular_variance to set covariance. — L543 |

### rtabmap_cam.launch.py

Source : `src/minos_rtabmap/launch/rtabmap_cam.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `depth` | `ConditionalText('false', 'true', IfCondition(PythonExpression(["'", LaunchConfiguration('stereo'), "' == 'true'"]))._predicate_func(context))` | L45 |
| `subscribe_rgb` | `LaunchConfiguration('depth')` | L46 |
| `args` | `LaunchConfiguration('rtabmap_args')` | Can be used to pass RTAB-Map's parameters or other flags like --udebug and --delete_db_on_start/-d — L47 |
| `sync_queue_size` | `LaunchConfiguration('queue_size')` | Queue size of topic synchronizers. — L48 |
| `qos_image` | `LaunchConfiguration('qos')` | Specific QoS used for image input data: 0=system default, 1=Reliable, 2=Best Effort. — L49 |
| `qos_camera_info` | `LaunchConfiguration('qos')` | Specific QoS used for camera info input data: 0=system default, 1=Reliable, 2=Best Effort. — L50 |
| `qos_scan` | `LaunchConfiguration('qos')` | Specific QoS used for scan input data: 0=system default, 1=Reliable, 2=Best Effort. — L51 |
| `qos_odom` | `LaunchConfiguration('qos')` | Specific QoS used for odometry input data: 0=system default, 1=Reliable, 2=Best Effort. — L52 |
| `qos_user_data` | `LaunchConfiguration('qos')` | Specific QoS used for user input data: 0=system default, 1=Reliable, 2=Best Effort. — L53 |
| `qos_imu` | `LaunchConfiguration('qos')` | Specific QoS used for imu input data: 0=system default, 1=Reliable, 2=Best Effort. — L54 |
| `qos_gps` | `LaunchConfiguration('qos')` | Specific QoS used for gps input data: 0=system default, 1=Reliable, 2=Best Effort. — L55 |
| `odom_log_level` | `LaunchConfiguration('log_level')` | Specific ROS logger level for odometry node. — L57 |
| `rgb_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('rgb_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('rgb_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! — L60 |
| `depth_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('depth_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('depth_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! — L61 |
| `left_image_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('left_image_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('left_image_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! — L62 |
| `right_image_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('right_image_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('right_image_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! — L63 |
| `rgbd_topic_relay` | `ConditionalText(''.join(LaunchConfiguration('rgbd_topic').perform(context)), ''.join([LaunchConfiguration('rgbd_topic').perform(context), '_relay']), LaunchConfiguration('rgbd_sync').perform(context))` | Should not be modified manually! — L64 |
| `stereo` | `'false'` | Use stereo input instead of RGB-D. — L433 |
| `localization` | `'false'` | Launch in localization mode. — L435 |
| `rtabmap_viz` | `'true'` | Launch RTAB-Map UI (optional). — L436 |
| `use_sim_time` | `'false'` | Use simulation (Gazebo) clock if true — L439 |
| `log_level` | `'info'` | ROS logging level (debug, info, warn, error). For RTAB-Map's logger level, use "args" argument. — L441 |
| `cfg` | `''` | To change RTAB-Map's parameters, set the path of config file (*.ini) generated by the standalone app. — L444 |
| `gui_cfg` | `'~/.ros/rtabmap_gui.ini'` | Configuration path of rtabmap_viz. — L445 |
| `frame_id` | `'base_footprint'` | Fixed frame id of the robot (base frame), you may set "base_link" or "base_footprint" if they are published. For camera-only config, this could be "camera_link". — L448 |
| `odom_frame_id` | `''` | If set, TF is used to get odometry instead of the topic. — L449 |
| `map_frame_id` | `'map'` | Output map frame id (TF). — L450 |
| `map_topic` | `'map'` | Map topic name (absolute so Nav2/RViz find it despite the namespace). — L451 |
| `publish_tf_map` | `'true'` | Publish TF between map and odomerty. — L452 |
| `namespace` | `''` | L453 |
| `database_path` | `'~/.ros/rtabmap.db'` | Where is the map saved/loaded. — L454 |
| `topic_queue_size` | `'10'` | Queue size of individual topic subscribers. — L455 |
| `queue_size` | `'10'` | Backward compatibility, use "sync_queue_size" instead. — L456 |
| `qos` | `'2'` | General QoS used for sensor input data: 0=system default, 1=Reliable, 2=Best Effort. — L457 |
| `wait_for_transform` | `'3.0'` | L458 |
| `rtabmap_args` | `''` | Backward compatibility, use "args" instead. — L460 |
| `launch_prefix` | `''` | For debugging purpose, it fills prefix tag of the nodes, e.g., "xterm -e gdb -ex run --args" — L461 |
| `output` | `'screen'` | Control node output (screen or log). — L462 |
| `initial_pose` | `''` | Set an initial pose (only in localization mode). Format: "x y z roll pitch yaw" or "x y z qx qy qz qw". Default: see "RGBD/StartAtOrigin" doc — L463 |
| `output_goal_topic` | `'/goal_pose'` | Output goal topic (can be connected to nav2). — L465 |
| `use_action_for_goal` | `'false'` | Connect to nav2's navigate_to_pose action server instead of publishing the output goal topic. — L466 |
| `ground_truth_frame_id` | `''` | e.g., "world" — L468 |
| `ground_truth_base_frame_id` | `''` | e.g., "tracker", a fake frame matching the frame "frame_id" (but on different TF tree) — L469 |
| `approx_sync` | `'true'` | If timestamps of the input topics should be synchronized using approximate or exact time policy. — L471 |
| `approx_sync_max_interval` | `'0.001'` | (sec) 0 means infinite interval duration (used with approx_sync=true) — L472 |
| `rgb_topic` | `'/camera/camera/color/image_raw'` | L475 |
| `depth_topic` | `'/camera/camera/aligned_depth_to_color/image_raw'` | L476 |
| `camera_info_topic` | `'/camera/camera/color/camera_info'` | L477 |
| `stereo_namespace` | `'/stereo_camera'` | L482 |
| `left_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/image_rect_color']` | L483 |
| `right_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/image_rect']` | Use grayscale image for efficiency — L484 |
| `left_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/camera_info']` | L485 |
| `right_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/camera_info']` | L486 |
| `rgbd_sync` | `'false'` | Pre-sync rgb_topic, depth_topic, camera_info_topic. — L489 |
| `approx_rgbd_sync` | `'true'` | false=exact synchronization. — L490 |
| `subscribe_rgbd` | `LaunchConfiguration('rgbd_sync')` | Already synchronized RGB-D related topic, e.g., with rtabmap_sync/rgbd_sync nodelet. — L491 |
| `rgbd_topic` | `'rgbd_image'` | L492 |
| `depth_scale` | `'1.0'` | L493 |
| `compressed` | `'false'` | If you want to subscribe to compressed image topics — L496 |
| `rgb_image_transport` | `'raw'` | Common types: compressed, theora (see "rosrun image_transport list_transports") — L497 |
| `depth_image_transport` | `'raw'` | Depth compatible types: compressedDepth (see "rosrun image_transport list_transports") — L498 |
| `subscribe_scan` | `'true'` | L501 |
| `scan_topic` | `'/scan'` | L502 |
| `subscribe_scan_cloud` | `'false'` | L503 |
| `scan_cloud_topic` | `'/scan_cloud'` | L504 |
| `scan_normal_k` | `'0'` | L505 |
| `visual_odometry` | `'false'` | Launch rtabmap visual odometry node. — L510 |
| `icp_odometry` | `'false'` | Launch rtabmap icp odometry node. — L511 |
| `odom_topic` | `'odom'` | Odometry topic name. — L512 |
| `vo_frame_id` | `LaunchConfiguration('odom_topic')` | Visual/Icp odometry frame ID for TF. — L513 |
| `publish_tf_odom` | `'true'` | L514 |
| `odom_tf_angular_variance` | `'0.01'` | If TF is used to get odometry, this is the default angular variance — L515 |
| `odom_tf_linear_variance` | `'0.001'` | If TF is used to get odometry, this is the default linear variance — L516 |
| `odom_args` | `''` | More arguments for odometry (overwrite same parameters in rtabmap_args). — L517 |
| `odom_sensor_sync` | `'false'` | L518 |
| `odom_guess_frame_id` | `''` | L519 |
| `odom_guess_min_translation` | `'0.0'` | L520 |
| `odom_guess_min_rotation` | `'0.0'` | L521 |
| `imu_topic` | `'/imu/data'` | Used with VIO approaches and for SLAM graph optimization (gravity constraints). — L524 |
| `wait_imu_to_init` | `'false'` | L525 |
| `always_check_imu_tf` | `'true'` | The odometry node will always check if TF between IMU frame and base frame has changed. If false, it is checked till a valid transform is initialized. — L526 |
| `subscribe_user_data` | `'false'` | User data synchronized subscription. — L529 |
| `user_data_topic` | `'/user_data'` | L530 |
| `user_data_async_topic` | `'/user_data_async'` | User data async subscription (rate should be lower than map update rate). — L531 |
| `gps_topic` | `'/gps/fix'` | GPS async subscription. This is used for SLAM graph optimization and loop closure candidates selection. — L534 |
| `tag_topic` | `'/detections'` | AprilTag topic async subscription. This is used for SLAM graph optimization and loop closure detection. Landmark poses are also published accordingly to current optimized map. Required: Remove optional frame name parameters from apriltag's cfg file so that TF frame can be deducted from topic's family and id. — L537 |
| `tag_linear_variance` | `'0.0001'` | L538 |
| `tag_angular_variance` | `'9999.0'` | >=9999 means rotation is ignored in optimization, when rotation estimation of the tag is not reliable or not computed. — L539 |
| `fiducial_topic` | `'/fiducial_transforms'` | aruco_detect async subscription, use tag_linear_variance and tag_angular_variance to set covariance. — L540 |

## minos_teleop

[Fiche package](Package-minos_teleop)

### joystick.launch.py

Source : `src/minos_teleop/launch/joystick.launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `use_sim_time` | `'false'` | Use sim time if true — L37 |

### teleop.launch.py

Source : `src/minos_teleop/launch/teleop.launch.py`.

Aucun `DeclareLaunchArgument` explicite détecté. Le fichier peut néanmoins charger des paramètres codés ou forcer des valeurs dans un include.

## realsense_d415

[Fiche package](Package-realsense_d415)

### rs_launch.py

Source : `src/realsense_d415/launch/rs_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `camera_name` | `'camera'` | camera unique name — L23 |
| `camera_namespace` | `'camera'` | namespace for camera — L23 |
| `serial_no` | `"''"` | choose device by serial number — L23 |
| `usb_port_id` | `"''"` | choose device by usb port id — L23 |
| `device_type` | `"''"` | choose device by type — L23 |
| `config_file` | `"''"` | yaml config file — L23 |
| `json_file_path` | `"''"` | allows advanced configuration — L23 |
| `initial_reset` | `'false'` | '' — L23 |
| `accelerate_gpu_with_glsl` | `'false'` | enable GPU acceleration with GLSL — L23 |
| `rosbag_filename` | `"''"` | A realsense bagfile to run from as a device — L23 |
| `rosbag_loop` | `'false'` | Enable loop playback when playing a bagfile — L23 |
| `log_level` | `'info'` | debug log level [DEBUG\|INFO\|WARN\|ERROR\|FATAL] — L23 |
| `output` | `'screen'` | pipe node output [screen\|log] — L23 |
| `enable_color` | `'true'` | enable color stream — L23 |
| `rgb_camera.color_profile` | `'640,480,15'` | color stream profile — L23 |
| `rgb_camera.color_format` | `'RGB8'` | color stream format — L23 |
| `rgb_camera.enable_auto_exposure` | `'true'` | enable/disable auto exposure for color image — L23 |
| `enable_depth` | `'true'` | enable depth stream — L23 |
| `enable_infra` | `'false'` | enable infra0 stream — L23 |
| `enable_infra1` | `'false'` | enable infra1 stream — L23 |
| `enable_infra2` | `'false'` | enable infra2 stream — L23 |
| `depth_module.depth_profile` | `'640,480,15'` | depth stream profile — L23 |
| `depth_module.depth_format` | `'Z16'` | depth stream format — L23 |
| `depth_module.infra_profile` | `'640,480,15'` | infra streams (0/1/2) profile — L23 |
| `depth_module.infra_format` | `'RGB8'` | infra0 stream format — L23 |
| `depth_module.infra1_format` | `'Y8'` | infra1 stream format — L23 |
| `depth_module.infra2_format` | `'Y8'` | infra2 stream format — L23 |
| `depth_module.color_profile` | `'640,480,15'` | Depth module color stream profile for d405 — L23 |
| `depth_module.color_format` | `'RGB8'` | color stream format for d405 — L23 |
| `depth_module.exposure` | `'8500'` | Depth module manual exposure value — L23 |
| `depth_module.gain` | `'16'` | Depth module manual gain value — L23 |
| `depth_module.hdr_enabled` | `'false'` | Depth module hdr enablement flag. Used for hdr_merge filter — L23 |
| `depth_module.enable_auto_exposure` | `'true'` | enable/disable auto exposure for depth image — L23 |
| `depth_module.exposure.1` | `'7500'` | Depth module first exposure value. Used for hdr_merge filter — L23 |
| `depth_module.gain.1` | `'16'` | Depth module first gain value. Used for hdr_merge filter — L23 |
| `depth_module.exposure.2` | `'1'` | Depth module second exposure value. Used for hdr_merge filter — L23 |
| `depth_module.gain.2` | `'16'` | Depth module second gain value. Used for hdr_merge filter — L23 |
| `enable_sync` | `'false'` | 'enable sync mode' — L23 |
| `depth_module.inter_cam_sync_mode` | `'0'` | [0-Default, 1-Master, 2-Slave] — L23 |
| `enable_rgbd` | `'false'` | 'enable rgbd topic' — L23 |
| `enable_gyro` | `'false'` | 'enable gyro stream' — L23 |
| `enable_accel` | `'false'` | 'enable accel stream' — L23 |
| `enable_motion` | `'false'` | 'enable motion stream (IMU) for DDS devices' — L23 |
| `gyro_fps` | `'0'` | '' — L23 |
| `accel_fps` | `'0'` | '' — L23 |
| `motion_fps` | `'0'` | 'motion stream samples per second' — L23 |
| `unite_imu_method` | `'0'` | [0-None, 1-copy, 2-linear_interpolation] — L23 |
| `clip_distance` | `'-2.'` | '' — L23 |
| `occupancy_max_range` | `'2.5'` | 'max reliable range for occupancy raycasting in meters; cells beyond this are unknown (-1)' — L23 |
| `angular_velocity_cov` | `'0.01'` | '' — L23 |
| `linear_accel_cov` | `'0.01'` | '' — L23 |
| `diagnostics_period` | `'0.0'` | Rate of publishing diagnostics. 0=Disabled — L23 |
| `publish_tf` | `'true'` | [bool] enable/disable publishing static & dynamic TF — L23 |
| `tf_publish_rate` | `'0.0'` | [double] rate in Hz for publishing dynamic TF — L23 |
| `pointcloud.enable` | `'false'` | L23 |
| `pointcloud.stream_filter` | `'2'` | texture stream for pointcloud — L23 |
| `pointcloud.stream_index_filter` | `'0'` | texture stream index for pointcloud — L23 |
| `pointcloud.ordered_pc` | `'false'` | L23 |
| `pointcloud.allow_no_texture_points` | `'false'` | '' — L23 |
| `align_depth.enable` | `'false'` | enable align depth filter — L23 |
| `colorizer.enable` | `'false'` | enable colorizer filter — L23 |
| `decimation_filter.enable` | `'false'` | enable_decimation_filter — L23 |
| `rotation_filter.enable` | `'false'` | enable rotation_filter — L23 |
| `rotation_filter.rotation` | `'0.0'` | rotation value: 0.0, 90.0, -90.0, 180.0 — L23 |
| `spatial_filter.enable` | `'false'` | enable_spatial_filter — L23 |
| `temporal_filter.enable` | `'false'` | enable_temporal_filter — L23 |
| `disparity_filter.enable` | `'false'` | enable_disparity_filter — L23 |
| `hole_filling_filter.enable` | `'false'` | enable_hole_filling_filter — L23 |
| `hdr_merge.enable` | `'false'` | hdr_merge filter enablement flag — L23 |
| `wait_for_device_timeout` | `'-1.'` | Timeout for waiting for device to connect (Seconds) — L23 |
| `reconnect_timeout` | `'6.'` | Timeout(seconds) between consequtive reconnection attempts — L23 |
| `base_frame_id` | `'link'` | Root frame of the sensors transform tree — L23 |
| `tf_prefix` | `''` | prefix to be prepended to all frame IDs — L23 |
| `decimation_filter.filter_magnitude` | `'2'` | decimation filter magnitude — L23 |
| `enable_safety` | `'false'` | 'enable safety stream' — L23 |
| `safety_camera.safety_mode` | `'0'` | [int] 0-Run, 1-Standby, 2-Service — L23 |
| `enable_labeled_point_cloud` | `'false'` | 'enable labeled point cloud stream' — L23 |
| `depth_mapping_camera.labeled_point_cloud_profile` | `'0,0,0'` | 'Label PointCloud stream profile' — L23 |
| `enable_occupancy` | `'false'` | 'enable occupancy stream' — L23 |
| `depth_mapping_camera.occupancy_profile` | `'0,0,0'` | 'Occupancy stream profile' — L23 |

## sllidar_ros2

[Fiche package](Package-sllidar_ros2)

### sllidar_a1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_a2m12_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a2m12_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_a2m7_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a2m7_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_a2m8_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a2m8_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_a3_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a3_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L54 |

### sllidar_c1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_c1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L23 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L28 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L48 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_s1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L22 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L27 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L32 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L37 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L42 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L47 |

### sllidar_s1_tcp_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s1_tcp_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L23 |
| `tcp_ip` | `tcp_ip` | Specifying tcp ip to connected lidar — L28 |
| `tcp_port` | `tcp_port` | Specifying tcp port to connected lidar — L33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L48 |

### sllidar_s2_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s2_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L23 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L28 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L48 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_s2e_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s2e_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L25 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar — L30 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar — L35 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L40 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L45 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L50 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L55 |

### sllidar_s3_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s3_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L23 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L28 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L48 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L53 |

### sllidar_t1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_t1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L24 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar — L29 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar — L34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L54 |

### view_sllidar_a1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L58 |

### view_sllidar_a2m12_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a2m12_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L58 |

### view_sllidar_a2m7_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a2m7_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L58 |

### view_sllidar_a2m8_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a2m8_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L58 |

### view_sllidar_a3_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a3_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L58 |

### view_sllidar_c1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_c1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L29 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L34 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L59 |

### view_sllidar_s1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L32 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L37 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L42 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L47 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L52 |

### view_sllidar_s1_tcp_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s1_tcp_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L28 |
| `tcp_ip` | `tcp_ip` | Specifying tcp ip to connected lidar — L33 |
| `tcp_port` | `tcp_port` | Specifying tcp port to connected lidar — L38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L53 |

### view_sllidar_s2_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s2_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L29 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L34 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L59 |

### view_sllidar_s2e_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s2e_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L30 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar — L35 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar — L40 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L45 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L50 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L55 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L60 |

### view_sllidar_s3_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s3_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L29 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar — L34 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar — L39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L59 |

### view_sllidar_t1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_t1_launch.py`.

| Argument | Défaut dans le code | Rôle déclaré / ligne |
|---|---|---|
| `channel_type` | `channel_type` | Specifying channel type of lidar — L29 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar — L34 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar — L39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar — L44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data — L49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data — L54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar — L59 |
