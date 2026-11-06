# Référence complète des launchs et arguments

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Déclarations extraites des fichiers de `src(2).zip`, sans exécuter ROS. Les défauts d’un enfant peuvent être remplacés par le parent. Les descriptions sont celles du code; un argument déclaré mais non transmis à un nœud peut rester sans effet.

Les expressions dépendant du contexte sont montrées telles qu’écrites. Les launchs historiques non packagés sont recensés dans [Archives](Archives-et-prototypes). Les deux variantes RTAB et les launchs constructeur sont inclus ci-dessous.

## estimation_module

### ekf.launch.py

Source : `src/estimation_module/launch/ekf.launch.py`.

`ros2 launch estimation_module ekf.launch.py --show-args`

Aucun argument déclaré directement. Le fichier peut inclure d’autres launchs ou construire des nœuds avec des valeurs fixes.

### tf_publisher.launch.py

Source : `src/estimation_module/launch/tf_publisher.launch.py`.

`ros2 launch estimation_module tf_publisher.launch.py --show-args`

Aucun argument déclaré directement. Le fichier peut inclure d’autres launchs ou construire des nœuds avec des valeurs fixes.

## tm_imu

### imu.launch.py

Source : `src/imu/launch/imu.launch.py`.

`ros2 launch tm_imu imu.launch.py --show-args`

Aucun argument déclaré directement. Le fichier peut inclure d’autres launchs ou construire des nœuds avec des valeurs fixes.

## minos_bringup

### robot.launch.py

Source : `src/minos_bringup/launch/robot.launch.py`.

`ros2 launch minos_bringup robot.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `navigation` | `false` | Start Nav2 only after sensor/TF validation | 43 |
| `teleop` | `false` | — | 44 |
| `rtabmap` | `true` | — | 45 |
| `lidar` | `true` | — | 46 |
| `camera` | `true` | — | 47 |
| `imu` | `true` | — | 48 |
| `rviz` | `false` | — | 49 |
| `twist_mux` | `true` | — | 50 |
| `hardware` | `true` | Start PLC communication and wheel odometry | 51 |
| `localization` | `false` | true = load the saved map and localize in it; false = mapping (adds to the database). | 61 |
| `database_path` | `os.path.join(MAPS_DIR, 'minos_real.db')` | RTAB-Map database for the real robot (kept separate from the simulation databases). | 67 |
| `initial_pose` | `(vide)` | Localization mode only: "x y z roll pitch yaw" of the robot in the map frame at startup. Empty = RTAB-Map default. | 73 |

### rviz.launch.py

Source : `src/minos_bringup/launch/rviz.launch.py`.

`ros2 launch minos_bringup rviz.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `rviz_cfg` | `default_cfg` | Path to the .rviz config file | 22 |
| `use_sim_time` | `false` | — | 27 |
| `approx_sync` | `true` | If timestamps of the input topics should be synchronized using approximate or exact time policy. | 33 |
| `approx_sync_max_interval` | `0.001` | (sec) 0 means infinite interval duration (used with approx_sync=true) | 34 |
| `qos` | `2` | General QoS used for sensor input data: 0=system default, 1=Reliable, 2=Best Effort. | 35 |
| `qos_image` | `LaunchConfiguration('qos')` | Specific QoS used for image input data: 0=system default, 1=Reliable, 2=Best Effort. | 36 |
| `qos_camera_info` | `LaunchConfiguration('qos')` | Specific QoS used for camera info input data: 0=system default, 1=Reliable, 2=Best Effort. | 37 |
| `rgb_topic` | `/camera/camera/color/image_raw` | (vide) | 40 |
| `depth_topic` | `/camera/camera/aligned_depth_to_color/image_raw` | (vide) | 41 |
| `camera_info_topic` | `/camera/camera/color/camera_info` | (vide) | 42 |
| `rgbd_topic` | `rgbd_image_relay` | (vide) | 43 |
| `stereo_namespace` | `/stereo_camera` | (vide) | 46 |
| `left_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/image_rect_color']` | (vide) | 47 |
| `right_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/image_rect']` | Use grayscale image for efficiency | 48 |
| `left_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/camera_info']` | (vide) | 49 |
| `right_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/camera_info']` | (vide) | 50 |

### sim.launch.py

Source : `src/minos_bringup/launch/sim.launch.py`.

`ros2 launch minos_bringup sim.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `twist_mux` | `true` | — | 54 |
| `world` | `office` | — | 56 |
| `navigation` | `true` | — | 61 |
| `rtabmap` | `true` | — | 66 |
| `main_rviz` | `true` | — | 71 |
| `teleop` | `false` | — | 76 |
| `rtabmap_viz` | `false` | — | 81 |
| `localization` | `false` | true = load the saved map and localize in it; false = mapping (adds to the database). | 92 |
| `database_path` | `[os.path.join(MAPS_DIR, 'minos_sim_'), world, '.db']` | RTAB-Map database for this simulated world (kept separate from the real-robot database). | 99 |
| `initial_pose` | `(vide)` | Localization mode only: "x y z roll pitch yaw" of the robot in the map frame at startup. Empty = RTAB-Map default. | 107 |

### tf_tree.launch.py

Source : `src/minos_bringup/launch/tf_tree.launch.py`.

`ros2 launch minos_bringup tf_tree.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `false` | Use the simulation clock | 42 |
| `use_joint_state_publisher` | `true` | Launch joint_state_publisher. Set to false if another node already publishes the /joint_states topic. | 48 |

### twist_mux.launch.py

Source : `src/minos_bringup/launch/twist_mux.launch.py`.

`ros2 launch minos_bringup twist_mux.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `false` | — | 19 |
| `config` | `default_config` | — | 20 |

## minos_description

### description.launch.py

Source : `src/minos_description/launch/description.launch.py`.

`ros2 launch minos_description description.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `false` | — | 15 |
| `model` | `os.path.join(pkg, 'description', 'minos_urdf', 'robot.urdf.xacro')` | — | 16 |

### display.launch.py

Source : `src/minos_description/launch/display.launch.py`.

`ros2 launch minos_description display.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `True` | Flag to enable use_sim_time | 170 |
| `model` | `default_model_path` | Absolute path to robot model file | 175 |
| `rvizconfig` | `default_rviz_config_path` | Absolute path to rviz config file | 180 |
| `world` | `office` | Name of the world (without .sdf) | 185 |

### robot_display.launch.py

Source : `src/minos_description/launch/robot_display.launch.py`.

`ros2 launch minos_description robot_display.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `gui` | `True` | Flag to enable joint_state_publisher_gui | 50 |
| `model` | `default_model_path` | Absolute path to robot model file | 55 |
| `rvizconfig` | `default_rviz_config_path` | Absolute path to rviz config file | 60 |

### slam.launch.py

Source : `src/minos_description/launch/slam.launch.py`.

`ros2 launch minos_description slam.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `True` | Enable simulation clock | 199 |
| `model` | `model_path` | Absolute path to robot model file | 204 |
| `rvizconfig` | `rviz_config` | Absolute path to RViz config | 209 |
| `gui` | `True` | Start Gazebo GUI client (gz sim -g). Disable in VM for stability. | 214 |
| `rviz` | `True` | Start RViz (disable in VM if shaders crash). | 219 |
| `bringup_delay` | `5.0` | Seconds to delay SLAM + Nav2 bringup so TF/clock can stabilize. | 224 |

## minos_hardware

### hardware.launch.py

Source : `src/minos_hardware/launch/hardware.launch.py`.

`ros2 launch minos_hardware hardware.launch.py --show-args`

Aucun argument déclaré directement. Le fichier peut inclure d’autres launchs ou construire des nœuds avec des valeurs fixes.

## minos_localization

### localization.launch.py

Source : `src/minos_localization/launch/localization.launch.py`.

`ros2 launch minos_localization localization.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `false` | — | 12 |

## minos_navigation

### navigation.launch.py

Source : `src/minos_navigation/launch/navigation.launch.py`.

`ros2 launch minos_navigation navigation.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `namespace` | `(vide)` | Top-level namespace | 82 |
| `use_sim_time` | `false` | Use simulation (Gazebo) clock if true | 86 |
| `params_file` | `PathJoinSubstitution([FindPackageShare('minos_navigation'), 'config', 'nav2_params.yaml'])` | Full path to the ROS2 parameters file to use for all launched nodes | 93 |
| `autostart` | `true` | Automatically startup the nav2 stack | 104 |
| `use_composition` | `False` | Use composed bringup if True | 110 |
| `container_name` | `nav2_container` | the name of conatiner that nodes will load in if use composition | 116 |
| `use_respawn` | `False` | Whether to respawn if a node crashes. Applied when composition is disabled. | 122 |
| `log_level` | `info` | log level | 128 |

### rviz.launch.py

Source : `src/minos_navigation/launch/rviz.launch.py`.

`ros2 launch minos_navigation rviz.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `namespace` | `navigation` | Top-level namespace. The value will be used to replace the <robot_namespace> keyword on the rviz config file. | 51 |
| `use_namespace` | `false` | Whether to apply a namespace to the navigation stack | 60 |
| `rviz_cfg` | `os.path.join(bringup_dir, 'rviz', 'minos.rviz')` | Full path to the RViz config file to use | 67 |
| `use_sim_time` | `false` | Use simulation (Gazebo) clock if true | 73 |
| `voxel_cloud` | `true` | Build the camera point cloud (topic: /voxel_cloud) | 79 |
| `rgb_topic` | `/camera/camera/color/image_raw` | — | 86 |
| `depth_topic` | `/camera/camera/aligned_depth_to_color/image_raw` | — | 91 |
| `camera_info_topic` | `/camera/camera/color/camera_info` | — | 96 |

## minos_rtabmap

### rtabmap.launch.py

Source : `src/minos_rtabmap/launch/rtabmap.launch.py`.

`ros2 launch minos_rtabmap rtabmap.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `args` | `LaunchConfiguration('rtabmap_args')` | Can be used to pass RTAB-Map's parameters or other flags like --udebug and --delete_db_on_start/-d | 56 |
| `sync_queue_size` | `LaunchConfiguration('queue_size')` | Queue size of topic synchronizers. | 57 |
| `qos_scan` | `LaunchConfiguration('qos')` | Specific QoS used for scan input data: 0=system default, 1=Reliable, 2=Best Effort. | 60 |
| `qos_odom` | `LaunchConfiguration('qos')` | Specific QoS used for odometry input data: 0=system default, 1=Reliable, 2=Best Effort. | 61 |
| `qos_user_data` | `LaunchConfiguration('qos')` | Specific QoS used for user input data: 0=system default, 1=Reliable, 2=Best Effort. | 62 |
| `qos_imu` | `LaunchConfiguration('qos')` | Specific QoS used for imu input data: 0=system default, 1=Reliable, 2=Best Effort. | 63 |
| `qos_gps` | `LaunchConfiguration('qos')` | Specific QoS used for gps input data: 0=system default, 1=Reliable, 2=Best Effort. | 64 |
| `odom_log_level` | `LaunchConfiguration('log_level')` | Specific ROS logger level for odometry node. | 66 |
| `localization` | `false` | Launch in localization mode. | 450 |
| `rtabmap_viz` | `true` | Launch RTAB-Map UI (optional). | 451 |
| `rviz` | `false` | Launch RVIZ (optional). | 452 |
| `use_sim_time` | `false` | Use simulation (Gazebo) clock if true | 454 |
| `log_level` | `info` | ROS logging level (debug, info, warn, error). For RTAB-Map's logger level, use "args" argument. | 456 |
| `cfg` | `(vide)` | To change RTAB-Map's parameters, set the path of config file (*.ini) generated by the standalone app. | 459 |
| `gui_cfg` | `~/.ros/rtabmap_gui.ini` | Configuration path of rtabmap_viz. | 460 |
| `rviz_cfg` | `config_rviz` | Configuration path of rviz2. | 461 |
| `frame_id` | `base_footprint` | Fixed frame id of the robot (base frame), you may set "base_link" or "base_footprint" if they are published. For camera-only config, this could be "camera_link". | 463 |
| `odom_frame_id` | `(vide)` | If set, TF is used to get odometry instead of the topic. | 464 |
| `map_frame_id` | `map` | Output map frame id (TF). | 465 |
| `map_topic` | `map` | Map topic name. | 466 |
| `publish_tf_map` | `true` | Publish TF between map and odomerty. | 467 |
| `namespace` | `(vide)` | (vide) | 468 |
| `database_path` | `~/.ros/rtabmap.db` | Where is the map saved/loaded. | 469 |
| `topic_queue_size` | `10` | Queue size of individual topic subscribers. | 470 |
| `queue_size` | `10` | Backward compatibility, use "sync_queue_size" instead. | 471 |
| `qos` | `2` | General QoS used for sensor input data: 0=system default, 1=Reliable, 2=Best Effort. | 472 |
| `wait_for_transform` | `3.0` | (vide) | 473 |
| `rtabmap_args` | `(vide)` | Backward compatibility, use "args" instead. | 474 |
| `launch_prefix` | `(vide)` | For debugging purpose, it fills prefix tag of the nodes, e.g., "xterm -e gdb -ex run --args" | 475 |
| `output` | `screen` | Control node output (screen or log). | 476 |
| `initial_pose` | `(vide)` | Set an initial pose (only in localization mode). Format: "x y z roll pitch yaw" or "x y z qx qy qz qw". Default: see "RGBD/StartAtOrigin" doc | 477 |
| `output_goal_topic` | `/goal_pose` | Output goal topic (can be connected to nav2). | 479 |
| `use_action_for_goal` | `false` | Connect to nav2's navigate_to_pose action server instead of publishing the output goal topic. | 480 |
| `ground_truth_frame_id` | `(vide)` | e.g., "world" | 482 |
| `ground_truth_base_frame_id` | `(vide)` | e.g., "tracker", a fake frame matching the frame "frame_id" (but on different TF tree) | 483 |
| `approx_sync` | `true` | If timestamps of the input topics should be synchronized using approximate or exact time policy. | 485 |
| `approx_sync_max_interval` | `0.001` | (sec) 0 means infinite interval duration (used with approx_sync=true) | 486 |
| `subscribe_scan` | `true` | (vide) | 521 |
| `scan_topic` | `/scan` | (vide) | 522 |
| `subscribe_scan_cloud` | `false` | (vide) | 523 |
| `scan_cloud_topic` | `/scan_cloud` | (vide) | 524 |
| `scan_normal_k` | `0` | (vide) | 525 |
| `icp_odometry` | `true` | Launch rtabmap icp (lidar) odometry node, fused by the EKF. | 529 |
| `icp_odom_topic` | `/icp_odom` | ICP odometry output topic (EKF input odom1). | 530 |
| `icp_odom_frame_id` | `icp_odom` | ICP odometry frame ID (header of icp_odom_topic, no TF published). | 531 |
| `icp_guess_frame_id` | `odom` | Frame used as motion guess for ICP (EKF odom frame). | 532 |
| `odom_topic` | `/odometry/filtered` | Odometry topic name. | 533 |
| `vo_frame_id` | `vo_odom` | Visual odometry frame ID for TF. | 534 |
| `publish_tf_odom` | `true` | (vide) | 535 |
| `odom_tf_angular_variance` | `0.01` | If TF is used to get odometry, this is the default angular variance | 536 |
| `odom_tf_linear_variance` | `0.001` | If TF is used to get odometry, this is the default linear variance | 537 |
| `odom_args` | `(vide)` | More arguments for odometry (overwrite same parameters in rtabmap_args). | 538 |
| `odom_sensor_sync` | `false` | (vide) | 539 |
| `odom_guess_frame_id` | `(vide)` | (vide) | 540 |
| `odom_guess_min_translation` | `0.0` | (vide) | 541 |
| `odom_guess_min_rotation` | `0.0` | (vide) | 542 |
| `imu_topic` | `/imu/data` | Used with VIO approaches and for SLAM graph optimization (gravity constraints). | 545 |
| `wait_imu_to_init` | `false` | (vide) | 546 |
| `always_check_imu_tf` | `true` | The odometry node will always check if TF between IMU frame and base frame has changed. If false, it is checked till a valid transform is initialized. | 547 |
| `subscribe_user_data` | `false` | User data synchronized subscription. | 550 |
| `user_data_topic` | `/user_data` | (vide) | 551 |
| `user_data_async_topic` | `/user_data_async` | User data async subscription (rate should be lower than map update rate). | 552 |
| `gps_topic` | `/gps/fix` | GPS async subscription. This is used for SLAM graph optimization and loop closure candidates selection. | 555 |
| `tag_topic` | `/detections` | AprilTag topic async subscription. This is used for SLAM graph optimization and loop closure detection. Landmark poses are also published accordingly to current optimized map. Required: Remove optional frame name parameters from apriltag's cfg file so that TF frame can be deducted from topic's family and id. | 558 |
| `tag_linear_variance` | `0.0001` | (vide) | 559 |
| `tag_angular_variance` | `9999.0` | >=9999 means rotation is ignored in optimization, when rotation estimation of the tag is not reliable or not computed. | 560 |
| `fiducial_topic` | `/fiducial_transforms` | aruco_detect async subscription, use tag_linear_variance and tag_angular_variance to set covariance. | 561 |

### rtabmap_cam.launch.py

Source : `src/minos_rtabmap/launch/rtabmap_cam.launch.py`.

`ros2 launch minos_rtabmap rtabmap_cam.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `depth` | `ConditionalText('false', 'true', IfCondition(PythonExpression(["'", LaunchConfiguration('stereo'), "' == 'true'"]))._predicate_func(context))` | (vide) | 45 |
| `subscribe_rgb` | `LaunchConfiguration('depth')` | (vide) | 46 |
| `args` | `LaunchConfiguration('rtabmap_args')` | Can be used to pass RTAB-Map's parameters or other flags like --udebug and --delete_db_on_start/-d | 47 |
| `sync_queue_size` | `LaunchConfiguration('queue_size')` | Queue size of topic synchronizers. | 48 |
| `qos_image` | `LaunchConfiguration('qos')` | Specific QoS used for image input data: 0=system default, 1=Reliable, 2=Best Effort. | 49 |
| `qos_camera_info` | `LaunchConfiguration('qos')` | Specific QoS used for camera info input data: 0=system default, 1=Reliable, 2=Best Effort. | 50 |
| `qos_scan` | `LaunchConfiguration('qos')` | Specific QoS used for scan input data: 0=system default, 1=Reliable, 2=Best Effort. | 51 |
| `qos_odom` | `LaunchConfiguration('qos')` | Specific QoS used for odometry input data: 0=system default, 1=Reliable, 2=Best Effort. | 52 |
| `qos_user_data` | `LaunchConfiguration('qos')` | Specific QoS used for user input data: 0=system default, 1=Reliable, 2=Best Effort. | 53 |
| `qos_imu` | `LaunchConfiguration('qos')` | Specific QoS used for imu input data: 0=system default, 1=Reliable, 2=Best Effort. | 54 |
| `qos_gps` | `LaunchConfiguration('qos')` | Specific QoS used for gps input data: 0=system default, 1=Reliable, 2=Best Effort. | 55 |
| `odom_log_level` | `LaunchConfiguration('log_level')` | Specific ROS logger level for odometry node. | 57 |
| `rgb_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('rgb_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('rgb_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! | 60 |
| `depth_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('depth_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('depth_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! | 61 |
| `left_image_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('left_image_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('left_image_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! | 62 |
| `right_image_topic_relay` | `ConditionalText(''.join([LaunchConfiguration('right_image_topic').perform(context), '_relay']), ''.join(LaunchConfiguration('right_image_topic').perform(context)), LaunchConfiguration('compressed').perform(context))` | Should not be modified manually! | 63 |
| `rgbd_topic_relay` | `ConditionalText(''.join(LaunchConfiguration('rgbd_topic').perform(context)), ''.join([LaunchConfiguration('rgbd_topic').perform(context), '_relay']), LaunchConfiguration('rgbd_sync').perform(context))` | Should not be modified manually! | 64 |
| `stereo` | `false` | Use stereo input instead of RGB-D. | 450 |
| `localization` | `false` | Launch in localization mode. | 452 |
| `rtabmap_viz` | `false` | Launch RTAB-Map UI (optional). | 453 |
| `use_sim_time` | `false` | Use simulation (Gazebo) clock if true | 456 |
| `log_level` | `info` | ROS logging level (debug, info, warn, error). For RTAB-Map's logger level, use "args" argument. | 458 |
| `cfg` | `(vide)` | To change RTAB-Map's parameters, set the path of config file (*.ini) generated by the standalone app. | 461 |
| `gui_cfg` | `~/.ros/rtabmap_gui.ini` | Configuration path of rtabmap_viz. | 462 |
| `frame_id` | `base_footprint` | Fixed frame id of the robot (base frame), you may set "base_link" or "base_footprint" if they are published. For camera-only config, this could be "camera_link". | 465 |
| `odom_frame_id` | `(vide)` | If set, TF is used to get odometry instead of the topic. | 466 |
| `map_frame_id` | `map` | Output map frame id (TF). | 467 |
| `map_topic` | `map` | Map topic name (absolute so Nav2/RViz find it despite the namespace). | 468 |
| `publish_tf_map` | `true` | Publish TF between map and odomerty. | 469 |
| `namespace` | `(vide)` | (vide) | 470 |
| `database_path` | `~/.ros/rtabmap.db` | Where is the map saved/loaded. | 471 |
| `topic_queue_size` | `10` | Queue size of individual topic subscribers. | 472 |
| `queue_size` | `10` | Backward compatibility, use "sync_queue_size" instead. | 473 |
| `qos` | `2` | General QoS used for sensor input data: 0=system default, 1=Reliable, 2=Best Effort. | 474 |
| `wait_for_transform` | `3.0` | (vide) | 475 |
| `rtabmap_args` | `(vide)` | Backward compatibility, use "args" instead. | 477 |
| `launch_prefix` | `(vide)` | For debugging purpose, it fills prefix tag of the nodes, e.g., "xterm -e gdb -ex run --args" | 478 |
| `output` | `screen` | Control node output (screen or log). | 479 |
| `initial_pose` | `(vide)` | Set an initial pose (only in localization mode). Format: "x y z roll pitch yaw" or "x y z qx qy qz qw". Default: see "RGBD/StartAtOrigin" doc | 480 |
| `output_goal_topic` | `/goal_pose` | Output goal topic (can be connected to nav2). | 482 |
| `use_action_for_goal` | `false` | Connect to nav2's navigate_to_pose action server instead of publishing the output goal topic. | 483 |
| `ground_truth_frame_id` | `(vide)` | e.g., "world" | 485 |
| `ground_truth_base_frame_id` | `(vide)` | e.g., "tracker", a fake frame matching the frame "frame_id" (but on different TF tree) | 486 |
| `approx_sync` | `true` | If timestamps of the input topics should be synchronized using approximate or exact time policy. | 488 |
| `approx_sync_max_interval` | `0.001` | (sec) 0 means infinite interval duration (used with approx_sync=true) | 489 |
| `rgb_topic` | `/camera/camera/color/image_raw` | (vide) | 492 |
| `depth_topic` | `/camera/camera/aligned_depth_to_color/image_raw` | (vide) | 493 |
| `camera_info_topic` | `/camera/camera/color/camera_info` | (vide) | 494 |
| `stereo_namespace` | `/stereo_camera` | (vide) | 499 |
| `left_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/image_rect_color']` | (vide) | 500 |
| `right_image_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/image_rect']` | Use grayscale image for efficiency | 501 |
| `left_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/left/camera_info']` | (vide) | 502 |
| `right_camera_info_topic` | `[LaunchConfiguration('stereo_namespace'), '/right/camera_info']` | (vide) | 503 |
| `rgbd_sync` | `false` | Pre-sync rgb_topic, depth_topic, camera_info_topic. | 506 |
| `approx_rgbd_sync` | `true` | false=exact synchronization. | 507 |
| `subscribe_rgbd` | `LaunchConfiguration('rgbd_sync')` | Already synchronized RGB-D related topic, e.g., with rtabmap_sync/rgbd_sync nodelet. | 508 |
| `rgbd_topic` | `rgbd_image` | (vide) | 509 |
| `depth_scale` | `1.0` | (vide) | 510 |
| `compressed` | `false` | If you want to subscribe to compressed image topics | 513 |
| `rgb_image_transport` | `raw` | Common types: compressed, theora (see "rosrun image_transport list_transports") | 514 |
| `depth_image_transport` | `raw` | Depth compatible types: compressedDepth (see "rosrun image_transport list_transports") | 515 |
| `subscribe_scan` | `true` | (vide) | 518 |
| `scan_topic` | `/scan` | (vide) | 519 |
| `subscribe_scan_cloud` | `false` | (vide) | 520 |
| `scan_cloud_topic` | `/scan_cloud` | (vide) | 521 |
| `scan_normal_k` | `0` | (vide) | 522 |
| `visual_odometry` | `false` | Launch rtabmap visual odometry node. | 527 |
| `icp_odometry` | `true` | Launch rtabmap icp (lidar) odometry node, fused by the EKF. | 528 |
| `icp_odom_topic` | `/icp_odom` | ICP odometry output topic (EKF input odom1). | 529 |
| `icp_odom_frame_id` | `icp_odom` | ICP odometry frame ID (header of icp_odom_topic, no TF published). | 530 |
| `icp_guess_frame_id` | `odom` | Frame used as motion guess for ICP (EKF odom frame). | 531 |
| `odom_topic` | `/odometry/filtered` | Odometry topic name. | 532 |
| `vo_frame_id` | `vo_odom` | Visual odometry frame ID for TF. | 533 |
| `publish_tf_odom` | `true` | (vide) | 534 |
| `odom_tf_angular_variance` | `0.01` | If TF is used to get odometry, this is the default angular variance | 535 |
| `odom_tf_linear_variance` | `0.001` | If TF is used to get odometry, this is the default linear variance | 536 |
| `odom_args` | `(vide)` | More arguments for odometry (overwrite same parameters in rtabmap_args). | 537 |
| `odom_sensor_sync` | `false` | (vide) | 538 |
| `odom_guess_frame_id` | `(vide)` | (vide) | 539 |
| `odom_guess_min_translation` | `0.0` | (vide) | 540 |
| `odom_guess_min_rotation` | `0.0` | (vide) | 541 |
| `imu_topic` | `/imu/data` | Used with VIO approaches and for SLAM graph optimization (gravity constraints). | 544 |
| `wait_imu_to_init` | `false` | (vide) | 545 |
| `always_check_imu_tf` | `true` | The odometry node will always check if TF between IMU frame and base frame has changed. If false, it is checked till a valid transform is initialized. | 546 |
| `subscribe_user_data` | `false` | User data synchronized subscription. | 549 |
| `user_data_topic` | `/user_data` | (vide) | 550 |
| `user_data_async_topic` | `/user_data_async` | User data async subscription (rate should be lower than map update rate). | 551 |
| `gps_topic` | `/gps/fix` | GPS async subscription. This is used for SLAM graph optimization and loop closure candidates selection. | 554 |
| `tag_topic` | `/detections` | AprilTag topic async subscription. This is used for SLAM graph optimization and loop closure detection. Landmark poses are also published accordingly to current optimized map. Required: Remove optional frame name parameters from apriltag's cfg file so that TF frame can be deducted from topic's family and id. | 557 |
| `tag_linear_variance` | `0.0001` | (vide) | 558 |
| `tag_angular_variance` | `9999.0` | >=9999 means rotation is ignored in optimization, when rotation estimation of the tag is not reliable or not computed. | 559 |
| `fiducial_topic` | `/fiducial_transforms` | aruco_detect async subscription, use tag_linear_variance and tag_angular_variance to set covariance. | 560 |

## minos_teleop

### joystick.launch.py

Source : `src/minos_teleop/launch/joystick.launch.py`.

`ros2 launch minos_teleop joystick.launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `use_sim_time` | `false` | Use sim time if true | 37 |

### teleop.launch.py

Source : `src/minos_teleop/launch/teleop.launch.py`.

`ros2 launch minos_teleop teleop.launch.py --show-args`

Aucun argument déclaré directement. Le fichier peut inclure d’autres launchs ou construire des nœuds avec des valeurs fixes.

## realsense_d415

### rs_launch.py

Source : `src/realsense_d415/launch/rs_launch.py`.

`ros2 launch realsense_d415 rs_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `param['name']` | `param['default']` | param['description'] | 106 |
| `camera_name` | `camera` | camera unique name | 23 |
| `camera_namespace` | `camera` | namespace for camera | 24 |
| `serial_no` | `''` | choose device by serial number | 25 |
| `usb_port_id` | `''` | choose device by usb port id | 26 |
| `device_type` | `''` | choose device by type | 27 |
| `config_file` | `''` | yaml config file | 28 |
| `json_file_path` | `''` | allows advanced configuration | 29 |
| `initial_reset` | `false` | '' | 30 |
| `accelerate_gpu_with_glsl` | `false` | enable GPU acceleration with GLSL | 31 |
| `rosbag_filename` | `''` | A realsense bagfile to run from as a device | 32 |
| `rosbag_loop` | `false` | Enable loop playback when playing a bagfile | 33 |
| `log_level` | `info` | debug log level [DEBUG / INFO / WARN / ERROR / FATAL] | 34 |
| `output` | `screen` | pipe node output [screen / log] | 35 |
| `enable_color` | `true` | enable color stream | 36 |
| `rgb_camera.color_profile` | `640,480,15` | color stream profile | 37 |
| `rgb_camera.color_format` | `RGB8` | color stream format | 38 |
| `rgb_camera.enable_auto_exposure` | `true` | enable/disable auto exposure for color image | 39 |
| `enable_depth` | `true` | enable depth stream | 40 |
| `enable_infra` | `false` | enable infra0 stream | 41 |
| `enable_infra1` | `false` | enable infra1 stream | 42 |
| `enable_infra2` | `false` | enable infra2 stream | 43 |
| `depth_module.depth_profile` | `640,480,15` | depth stream profile | 44 |
| `depth_module.depth_format` | `Z16` | depth stream format | 45 |
| `depth_module.infra_profile` | `640,480,15` | infra streams (0/1/2) profile | 46 |
| `depth_module.infra_format` | `RGB8` | infra0 stream format | 47 |
| `depth_module.infra1_format` | `Y8` | infra1 stream format | 48 |
| `depth_module.infra2_format` | `Y8` | infra2 stream format | 49 |
| `depth_module.color_profile` | `640,480,15` | Depth module color stream profile for d405 | 50 |
| `depth_module.color_format` | `RGB8` | color stream format for d405 | 51 |
| `depth_module.exposure` | `8500` | Depth module manual exposure value | 52 |
| `depth_module.gain` | `16` | Depth module manual gain value | 53 |
| `depth_module.hdr_enabled` | `false` | Depth module hdr enablement flag. Used for hdr_merge filter | 54 |
| `depth_module.enable_auto_exposure` | `true` | enable/disable auto exposure for depth image | 55 |
| `depth_module.exposure.1` | `7500` | Depth module first exposure value. Used for hdr_merge filter | 56 |
| `depth_module.gain.1` | `16` | Depth module first gain value. Used for hdr_merge filter | 57 |
| `depth_module.exposure.2` | `1` | Depth module second exposure value. Used for hdr_merge filter | 58 |
| `depth_module.gain.2` | `16` | Depth module second gain value. Used for hdr_merge filter | 59 |
| `enable_sync` | `false` | 'enable sync mode' | 60 |
| `depth_module.inter_cam_sync_mode` | `0` | [0-Default, 1-Master, 2-Slave] | 61 |
| `enable_rgbd` | `false` | 'enable rgbd topic' | 62 |
| `enable_gyro` | `false` | 'enable gyro stream' | 63 |
| `enable_accel` | `false` | 'enable accel stream' | 64 |
| `enable_motion` | `false` | 'enable motion stream (IMU) for DDS devices' | 65 |
| `gyro_fps` | `0` | '' | 66 |
| `accel_fps` | `0` | '' | 67 |
| `motion_fps` | `0` | 'motion stream samples per second' | 68 |
| `unite_imu_method` | `0` | [0-None, 1-copy, 2-linear_interpolation] | 69 |
| `clip_distance` | `-2.` | '' | 70 |
| `occupancy_max_range` | `2.5` | 'max reliable range for occupancy raycasting in meters; cells beyond this are unknown (-1)' | 71 |
| `angular_velocity_cov` | `0.01` | '' | 72 |
| `linear_accel_cov` | `0.01` | '' | 73 |
| `diagnostics_period` | `0.0` | Rate of publishing diagnostics. 0=Disabled | 74 |
| `publish_tf` | `true` | [bool] enable/disable publishing static & dynamic TF | 75 |
| `tf_publish_rate` | `0.0` | [double] rate in Hz for publishing dynamic TF | 76 |
| `pointcloud.enable` | `false` |  | 77 |
| `pointcloud.stream_filter` | `2` | texture stream for pointcloud | 78 |
| `pointcloud.stream_index_filter` | `0` | texture stream index for pointcloud | 79 |
| `pointcloud.ordered_pc` | `false` |  | 80 |
| `pointcloud.allow_no_texture_points` | `false` | '' | 81 |
| `align_depth.enable` | `false` | enable align depth filter | 82 |
| `colorizer.enable` | `false` | enable colorizer filter | 83 |
| `decimation_filter.enable` | `false` | enable_decimation_filter | 84 |
| `rotation_filter.enable` | `false` | enable rotation_filter | 85 |
| `rotation_filter.rotation` | `0.0` | rotation value: 0.0, 90.0, -90.0, 180.0 | 86 |
| `spatial_filter.enable` | `false` | enable_spatial_filter | 87 |
| `temporal_filter.enable` | `false` | enable_temporal_filter | 88 |
| `disparity_filter.enable` | `false` | enable_disparity_filter | 89 |
| `hole_filling_filter.enable` | `false` | enable_hole_filling_filter | 90 |
| `hdr_merge.enable` | `false` | hdr_merge filter enablement flag | 91 |
| `wait_for_device_timeout` | `-1.` | Timeout for waiting for device to connect (Seconds) | 92 |
| `reconnect_timeout` | `6.` | Timeout(seconds) between consequtive reconnection attempts | 93 |
| `base_frame_id` | `link` | Root frame of the sensors transform tree | 94 |
| `tf_prefix` | `` | prefix to be prepended to all frame IDs | 95 |
| `decimation_filter.filter_magnitude` | `2` | decimation filter magnitude | 96 |
| `enable_safety` | `false` | 'enable safety stream' | 97 |
| `safety_camera.safety_mode` | `0` | [int] 0-Run, 1-Standby, 2-Service | 98 |
| `enable_labeled_point_cloud` | `false` | 'enable labeled point cloud stream' | 99 |
| `depth_mapping_camera.labeled_point_cloud_profile` | `0,0,0` | 'Label PointCloud stream profile' | 100 |
| `enable_occupancy` | `false` | 'enable occupancy stream' | 101 |
| `depth_mapping_camera.occupancy_profile` | `0,0,0` | 'Occupancy stream profile' | 102 |

## sllidar_ros2

### sllidar_a1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a1_launch.py`.

`ros2 launch sllidar_ros2 sllidar_a1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_a2m12_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a2m12_launch.py`.

`ros2 launch sllidar_ros2 sllidar_a2m12_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_a2m7_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a2m7_launch.py`.

`ros2 launch sllidar_ros2 sllidar_a2m7_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_a2m8_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a2m8_launch.py`.

`ros2 launch sllidar_ros2 sllidar_a2m8_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_a3_launch.py

Source : `src/sllidar_ros2/launch/sllidar_a3_launch.py`.

`ros2 launch sllidar_ros2 sllidar_a3_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 24 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 29 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 54 |

### sllidar_c1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_c1_launch.py`.

`ros2 launch sllidar_ros2 sllidar_c1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 23 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 28 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 48 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_s1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s1_launch.py`.

`ros2 launch sllidar_ros2 sllidar_s1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 22 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 27 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 32 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 37 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 42 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 47 |

### sllidar_s1_tcp_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s1_tcp_launch.py`.

`ros2 launch sllidar_ros2 sllidar_s1_tcp_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 23 |
| `tcp_ip` | `tcp_ip` | Specifying tcp ip to connected lidar | 28 |
| `tcp_port` | `tcp_port` | Specifying tcp port to connected lidar | 33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 48 |

### sllidar_s2_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s2_launch.py`.

`ros2 launch sllidar_ros2 sllidar_s2_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 23 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 28 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 48 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_s2e_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s2e_launch.py`.

`ros2 launch sllidar_ros2 sllidar_s2e_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 25 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar | 30 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar | 35 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 40 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 45 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 50 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 55 |

### sllidar_s3_launch.py

Source : `src/sllidar_ros2/launch/sllidar_s3_launch.py`.

`ros2 launch sllidar_ros2 sllidar_s3_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 23 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 28 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 33 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 38 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 43 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 48 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 53 |

### sllidar_t1_launch.py

Source : `src/sllidar_ros2/launch/sllidar_t1_launch.py`.

`ros2 launch sllidar_ros2 sllidar_t1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 24 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar | 29 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar | 34 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 39 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 44 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 49 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 54 |

### view_sllidar_a1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a1_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_a1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 58 |

### view_sllidar_a2m12_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a2m12_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_a2m12_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 58 |

### view_sllidar_a2m7_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a2m7_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_a2m7_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 58 |

### view_sllidar_a2m8_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a2m8_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_a2m8_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 58 |

### view_sllidar_a3_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_a3_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_a3_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 33 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 53 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 58 |

### view_sllidar_c1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_c1_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_c1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 29 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 34 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 59 |

### view_sllidar_s1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s1_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_s1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 32 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 37 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 42 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 47 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 52 |

### view_sllidar_s1_tcp_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s1_tcp_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_s1_tcp_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 28 |
| `tcp_ip` | `tcp_ip` | Specifying tcp ip to connected lidar | 33 |
| `tcp_port` | `tcp_port` | Specifying tcp port to connected lidar | 38 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 43 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 48 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 53 |

### view_sllidar_s2_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s2_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_s2_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 29 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 34 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 59 |

### view_sllidar_s2e_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s2e_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_s2e_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 30 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar | 35 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar | 40 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 45 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 50 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 55 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 60 |

### view_sllidar_s3_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_s3_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_s3_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 29 |
| `serial_port` | `serial_port` | Specifying usb port to connected lidar | 34 |
| `serial_baudrate` | `serial_baudrate` | Specifying usb port baudrate to connected lidar | 39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 59 |

### view_sllidar_t1_launch.py

Source : `src/sllidar_ros2/launch/view_sllidar_t1_launch.py`.

`ros2 launch sllidar_ros2 view_sllidar_t1_launch.py --show-args`

| Argument | Défaut déclaré | Description source | Ligne |
|---|---|---|---:|
| `channel_type` | `channel_type` | Specifying channel type of lidar | 29 |
| `udp_ip` | `udp_ip` | Specifying udp ip to connected lidar | 34 |
| `udp_port` | `udp_port` | Specifying udp port to connected lidar | 39 |
| `frame_id` | `frame_id` | Specifying frame_id of lidar | 44 |
| `inverted` | `inverted` | Specifying whether or not to invert scan data | 49 |
| `angle_compensate` | `angle_compensate` | Specifying whether or not to enable angle_compensate of scan data | 54 |
| `scan_mode` | `scan_mode` | Specifying scan mode of lidar | 59 |

## Arguments supplémentaires et limites du parent

`robot.launch.py` et `sim.launch.py` imposent notamment `icp_odometry=true` à leur enfant. Le réel ne possède pas d’argument sélectionnant automatiquement le fichier RTAB sans caméra. Lancer un enfant séparément ou adapter explicitement le parent pour changer ces profils. `camera` et `lidar` contrôlent les pilotes, pas toutes les souscriptions aval. [Caméra et ICP](Camera-et-ICP).
