# Référence des launchs et arguments

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Pour afficher les arguments déclarés par un launch sur la machine : `ros2 launch PACKAGE FICHIER --show-args`.

## minos_bringup

| Launch | Arguments (défaut) |
| --- | --- |
| `robot.launch.py` | `lidar` `camera` `imu` `hardware` `twist_mux` `rtabmap` (`true`); `teleop` `navigation` `rviz` `rtabmap_viz` `localization` `localization_tags_only` `grid_from_depth` (`false`); `database_path` (`~/Minos/src/minos_navigation/maps/minos_real.db`); `initial_pose` (`''`); `rtabmap_log_level` (`warn`) |
| `sim.launch.py` | `world` (`office`); `twist_mux` `state_machine` `navigation` `rtabmap` `main_rviz` (`true`); `teleop` `rtabmap_viz` `localization` `localization_tags_only` `grid_from_depth` (`false`); `database_path` (`.../maps/minos_sim_<world>.db`); `initial_pose` (`''`) |
| `rviz.launch.py` | `use_sim_time` (`false`), `rviz_cfg` (`minos.rviz`), `voxel_cloud` (`true`), `rgb_topic` (`/camera/camera/color/image_raw`), `depth_topic` (`/camera/camera/aligned_depth_to_color/image_raw`), `camera_info_topic` (`/camera/camera/color/camera_info`), `namespace` (`navigation`), `use_namespace` (`false`) |
| `twist_mux.launch.py` | `use_sim_time` (`false`), `config` (`config/twist_mux.yaml`) |

Description détaillée : [minos_bringup](Package-minos_bringup).

## minos_description

| Launch | Arguments (défaut) |
| --- | --- |
| `description.launch.py` | `use_sim_time` (`false`), `model` (Xacro installé) |
| `display.launch.py` | `use_sim_time` (`True`), `model`, `world` (`office`) |

## minos_hardware

| Launch | Arguments |
| --- | --- |
| `hardware.launch.py` | Aucun (lance `plc_com`, `state_machine`, `motor_to_odom`) |

## minos_localization

| Launch | Arguments (défaut) |
| --- | --- |
| `localization.launch.py` | `use_sim_time` (`false`) |

## minos_navigation

| Launch | Arguments (défaut) |
| --- | --- |
| `navigation.launch.py` | `use_sim_time` (`false`), `params_file` (`config/nav2_params.yaml`), `autostart` (`true`), `use_composition` (`False`), `container_name` (`nav2_container`), `use_respawn` (`False`), `log_level` (`info`), `namespace` (`''`), `camera_obstacles` (`true`), `depth_topic` (`/camera/camera/aligned_depth_to_color/image_raw`), `depth_camera_info_topic` (`/camera/camera/aligned_depth_to_color/camera_info`) |
| `minos_ur.launch.py` | `robot_ip` (`10.71.30.63`) |

## minos_rtabmap

| Launch | Arguments déclarés (défaut) |
| --- | --- |
| `rtabmap.launch.py` | **Mode et configuration :** `stereo` (`false`); `localization` (`false`); `localization_tags_only` (`false`); `tags_only_angular_variance` (`0.1`); `rtabmap_viz` (`false`); `use_sim_time` (`false`); `log_level` (`info`); `rtabmap_params` (`config/rtabmap.yaml`); `cfg` (`''`); `gui_cfg` (`~/.ros/rtabmap_gui.ini`); `frame_id` (`base_footprint`); `odom_frame_id` (`''`); `map_frame_id` (`map`); `map_topic` (`map`); `publish_tf_map` (`true`); `namespace` (`''`); `database_path` (`~/Minos/src/minos_navigation/maps/minos_real.db`); `initial_pose` (`''`); `output_goal_topic` (`/goal_pose`); `use_action_for_goal` (`false`); `ground_truth_frame_id` (`''`); `ground_truth_base_frame_id` (`''`); `launch_prefix` (`''`); `output` (`screen`).<br><br>**Synchronisation et QoS :** `topic_queue_size` (`10`); `queue_size` (`10`, compatibilité); `sync_queue_size` (valeur de `queue_size`); `wait_for_transform` (`3.0`); `approx_sync` (`true`); `approx_sync_max_interval` (`0.001`); `qos` (`2`); `qos_image` `qos_camera_info` `qos_scan` `qos_odom` `qos_user_data` `qos_imu` `qos_gps` (valeur de `qos`); `odom_log_level` (valeur de `log_level`).<br><br>**Entrées RGB-D et stéréo :** `depth` (`false`, ou `true` si `stereo:=true`); `subscribe_rgb` (valeur de `depth`); `rgb_topic` (`/camera/camera/color/image_raw`); `depth_topic` (`/camera/camera/aligned_depth_to_color/image_raw`); `camera_info_topic` (`/camera/camera/color/camera_info`); `stereo_namespace` (`/stereo_camera`); `left_image_topic` (`<stereo_namespace>/left/image_rect_color`); `right_image_topic` (`<stereo_namespace>/right/image_rect`); `left_camera_info_topic` (`<stereo_namespace>/left/camera_info`); `right_camera_info_topic` (`<stereo_namespace>/right/camera_info`); `rgbd_sync` (`false`); `approx_rgbd_sync` (`true`); `subscribe_rgbd` (valeur de `rgbd_sync`); `rgbd_topic` (`rgbd_image`); `depth_scale` (`1.0`); `compressed` (`false`); `rgb_image_transport` (`raw`); `depth_image_transport` (`raw`); `rgb_topic_relay` `depth_topic_relay` `left_image_topic_relay` `right_image_topic_relay` (topic correspondant, suffixé par `_relay` si `compressed:=true`); `rgbd_topic_relay` (`rgbd_topic` si `rgbd_sync:=true`, sinon `<rgbd_topic>_relay`).<br><br>**LiDAR et carte d’occupation :** `subscribe_scan` (`true`); `scan_topic` (`/scan`); `subscribe_scan_cloud` (`false`); `scan_cloud_topic` (`/scan_cloud`); `scan_normal_k` (`0`); `grid_from_depth` (`false`).<br><br>**Odométrie et IMU :** `visual_odometry` (`false`); `odom_topic` (`/odometry/filtered`); `vo_frame_id` (`vo_odom`); `publish_tf_odom` (`true`); `odom_tf_angular_variance` (`0.01`); `odom_tf_linear_variance` (`0.001`); `odom_args` (`''`); `odom_sensor_sync` (`false`); `odom_guess_frame_id` (`''`); `odom_guess_min_translation` (`0.0`); `odom_guess_min_rotation` (`0.0`); `imu_topic` (`/imu/data`); `wait_imu_to_init` (`false`); `always_check_imu_tf` (`true`).<br><br>**Arguments, données utilisateur et marqueurs :** `args` (valeur de `rtabmap_args`); `rtabmap_args` (`''`, compatibilité); `subscribe_user_data` (`false`); `user_data_topic` (`/user_data`); `user_data_async_topic` (`/user_data_async`); `gps_topic` (`/gps/fix`); `tag_topic` (`/detections`); `tag_linear_variance` (`0.0001`); `tag_angular_variance` (`9999.0`); `fiducial_topic` (`/fiducial_transforms`). |

Les arguments QoS acceptent `0` (système), `1` (fiable) ou `2` (best effort). Les arguments `*_relay` sont calculés par le launch et ne sont normalement pas à modifier directement. `args` permet de passer les options ou paramètres à RTAB-Map; `rtabmap_args` est conservé pour compatibilité. `tags_only_angular_variance` s’applique avec `localization_tags_only:=true`.

Description : [minos_rtabmap](Package-minos_rtabmap).

## minos_teleop

| Launch | Arguments (défaut) |
| --- | --- |
| `joystick.launch.py` | `use_sim_time` (`false`) |
| `teleop.launch.py` | Aucun (passe `use_sim_time:=true` au launch du joystick) |

## minos_demos

| Launch | Arguments (défaut) |
| --- | --- |
| `minos_ur.launch.py` | `robot_ip` (`10.71.30.63`) |

## Capteurs

| Launch | Arguments utilisés par Minos |
| --- | --- |
| `tm_imu/imu.launch.py` | Aucun (paramètres dans `config/params.yaml`) |
| `realsense_d415/rs_launch.py` | `enable_color` (`true`), `enable_depth` (`true`), `enable_sync` (`true`), `align_depth.enable` (`true`), `publish_tf` (`true`) |
| `sllidar_ros2/sllidar_a2m12_launch.py` | `channel_type` (`serial`), `serial_port` (`/dev/ttyUSB0`), `serial_baudrate` (`256000`), `frame_id` (`lidar_link`), `angle_compensate` (`true`), `inverted` (`false`), `scan_mode` (`Sensitivity`) |

**Note lidar :** `scan_mode` est déclaré par le launch A2M12, mais n’est pas transmis au nœud dans le code actuel; le modifier n’a donc pas d’effet apparent.

## Arguments non transmis automatiquement par les bringups

Les bringups ne transmettent pas automatiquement tous les arguments de leurs sous-launchs. Seuls les arguments déclarés par le bringup sont configurables depuis celui-ci; certains paramètres des sous-launchs sont définis directement dans le code du bringup.

Par exemple, `rtabmap_args:=-d` passé à `robot.launch.py` n’a aucun effet : cet argument n’est ni déclaré ni transmis par ce bringup. Pour supprimer la base au démarrage, lancer `minos_rtabmap` seul avec l’argument approprié ou changer `database_path`.

[Home](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

MINOS — Wiki du projet