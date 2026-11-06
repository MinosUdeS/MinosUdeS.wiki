# Référence des paramètres et bridges

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

Valeurs extraites des YAML du parcours principal. Les commentaires ne sont pas transformés en paramètres, et les clés erronées sont **conservées comme constat**. Les launchs peuvent surcharger ces valeurs, notamment `use_sim_time`. Une section présente ne signifie pas que son nœud est démarré.

Pour connaître les valeurs du processus en cours : `ros2 param dump /NOM_DU_NOEUD`. Les profils RealSense et autres défauts codés dans les launchs sont dans [Référence des launchs](Reference-launchs). Les anciens YAML expérimentaux sont documentés dans leurs fiches et non présentés comme paramètres principaux.

## minos_localization/config/ekf.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `ekf_filter_node.ros__parameters.use_sim_time` | `false` |
| `ekf_filter_node.ros__parameters.frequency` | `30.0` |
| `ekf_filter_node.ros__parameters.sensor_timeout` | `0.1` |
| `ekf_filter_node.ros__parameters.two_d_mode` | `true` |
| `ekf_filter_node.ros__parameters.publish_tf` | `true` |
| `ekf_filter_node.ros__parameters.publish_acceleration` | `true` |
| `ekf_filter_node.ros__parameters.map_frame` | `map` |
| `ekf_filter_node.ros__parameters.odom_frame` | `odom` |
| `ekf_filter_node.ros__parameters.world_frame` | `odom` |
| `ekf_filter_node.ros__parameters.base_link_frame` | `base_footprint` |
| `ekf_filter_node.ros__parameters.base_link_output_frame` | `base_footprint` |
| `ekf_filter_node.ros__parameters.odom0` | `/odom` |
| `ekf_filter_node.ros__parameters.odom0_queue_size` | `10` |
| `ekf_filter_node.ros__parameters.odom0_config` | `[false, false, false, false, false, false, true, true, false, false, false, true, false, false, false]` |
| `ekf_filter_node.ros__parameters.odom0_differential` | `false` |
| `ekf_filter_node.ros__parameters.odom0_relative` | `false` |
| `ekf_filter_node.ros__parameters.imu0` | `/imu/data` |
| `ekf_filter_node.ros__parameters.imu0_config` | `[false, false, false, false, false, true, false, false, false, false, false, true, true, true, false]` |
| `ekf_filter_node.ros__parameters.imu0_relative` | `false` |
| `ekf_filter_node.ros__parameters.imu0_diffeential` | `false` |
| `ekf_filter_node.ros__parameters.imu0_queue_size` | `10` |
| `ekf_filter_node.ros__parameters.imu_remove_gravitanional_acceleration` | `true` |
| `ekf_filter_node.ros__parameters.use_control` | `false` |

## minos_bringup/config/twist_mux.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `twist_mux.ros__parameters.use_stamped` | `false` |
| `twist_mux.ros__parameters.topics.joystick.topic` | `/cmd_vel_joy` |
| `twist_mux.ros__parameters.topics.joystick.timeout` | `0.2` |
| `twist_mux.ros__parameters.topics.joystick.priority` | `100` |
| `twist_mux.ros__parameters.topics.keyboard.topic` | `/cmd_vel_teleop` |
| `twist_mux.ros__parameters.topics.keyboard.timeout` | `0.5` |
| `twist_mux.ros__parameters.topics.keyboard.priority` | `90` |
| `twist_mux.ros__parameters.topics.navigation.topic` | `/cmd_vel_nav` |
| `twist_mux.ros__parameters.topics.navigation.timeout` | `0.5` |
| `twist_mux.ros__parameters.topics.navigation.priority` | `10` |
| `twist_mux.ros__parameters.topics.student_code.topic` | `/cmd_vel_student` |
| `twist_mux.ros__parameters.topics.student_code.timeout` | `0.5` |
| `twist_mux.ros__parameters.topics.student_code.priority` | `20` |
| `twist_mux.ros__parameters.locks.emergency_stop.topic` | `/emergency_stop` |
| `twist_mux.ros__parameters.locks.emergency_stop.timeout` | `0.0` |
| `twist_mux.ros__parameters.locks.emergency_stop.priority` | `200` |
| `twist_mux.ros__parameters.locks.block_stop.topic` | `/block_stop` |
| `twist_mux.ros__parameters.locks.block_stop.timeout` | `0.0` |
| `twist_mux.ros__parameters.locks.block_stop.priority` | `190` |
| `twist_mux.ros__parameters.locks.block_autonome.topic` | `/block_autonome` |
| `twist_mux.ros__parameters.locks.block_autonome.timeout` | `0.0` |
| `twist_mux.ros__parameters.locks.block_autonome.priority` | `85` |

## minos_teleop/config/joystick.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `joy_node.ros__parameters.device_id` | `0` |
| `joy_node.ros__parameters.deadzone` | `0.05` |
| `joy_node.ros__parameters.autorepeat_rate` | `20.0` |
| `teleop_node.ros__parameters.axis_linear.x` | `1` |
| `teleop_node.ros__parameters.scale_linear.x` | `0.5` |
| `teleop_node.ros__parameters.scale_linear_turbo.x` | `1.0` |
| `teleop_node.ros__parameters.axis_angular.yaw` | `0` |
| `teleop_node.ros__parameters.scale_angular.yaw` | `-0.5` |
| `teleop_node.ros__parameters.scale_angular_turbo.yaw` | `-1.0` |
| `teleop_node.ros__parameters.enable_button` | `4` |
| `teleop_node.ros__parameters.enable_turbo_button` | `5` |
| `teleop_node.ros__parameters.require_enable_button` | `true` |
| `teleop_node.ros__parameters.inverted_reverse` | `true` |

## minos_description/config/sensors_sim.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `lidar.enabled` | `true` |
| `lidar.parent` | `base_link` |
| `lidar.x` | `-4.66978e-05` |
| `lidar.y` | `0.0` |
| `lidar.z` | `0.083175` |
| `lidar.roll` | `0.0` |
| `lidar.pitch` | `0.0` |
| `lidar.yaw` | `-3.14159` |
| `camera.enabled` | `true` |
| `camera.parent` | `base_link` |
| `camera.x` | `0.345087` |
| `camera.y` | `0.0` |
| `camera.z` | `0.041175` |
| `camera.roll` | `0.0` |
| `camera.pitch` | `0.0` |
| `camera.yaw` | `0.0` |
| `imu.enabled` | `true` |
| `imu.parent` | `base_link` |
| `imu.x` | `0.0` |
| `imu.y` | `0.0` |
| `imu.z` | `0.01` |
| `imu.roll` | `3.14159` |
| `imu.pitch` | `0.0` |
| `imu.yaw` | `0.0` |

## imu/config/params.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `tm_imu.ros__parameters.imu_baudrate` | `115200` |
| `tm_imu.ros__parameters.imu_port` | `/dev/ttyACM0` |
| `tm_imu.ros__parameters.imu_frame_id` | `imu_link` |
| `tm_imu.ros__parameters.parent_frame_id` | `base_link` |
| `tm_imu.ros__parameters.timer_period` | `5` |
| `tm_imu.ros__parameters.transform` | `[0.0, 0.0, 0.0, 0.0, 0.0, 0.0]` |

## realsense_d415/config/global_settings.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `use_lifecycle_node` | `false` |

## minos_navigation/config/nav2_params.yaml

| Chemin de paramètre / clé | Valeur dans le YAML |
|---|---|
| `amcl.ros__parameters.alpha1` | `0.4` |
| `amcl.ros__parameters.alpha2` | `0.2` |
| `amcl.ros__parameters.alpha3` | `0.2` |
| `amcl.ros__parameters.alpha4` | `0.2` |
| `amcl.ros__parameters.alpha5` | `0.2` |
| `amcl.ros__parameters.base_frame_id` | `base_footprint` |
| `amcl.ros__parameters.beam_skip_distance` | `0.5` |
| `amcl.ros__parameters.beam_skip_error_threshold` | `0.9` |
| `amcl.ros__parameters.beam_skip_threshold` | `0.3` |
| `amcl.ros__parameters.do_beamskip` | `false` |
| `amcl.ros__parameters.global_frame_id` | `map` |
| `amcl.ros__parameters.lambda_short` | `0.1` |
| `amcl.ros__parameters.laser_likelihood_max_dist` | `2.0` |
| `amcl.ros__parameters.laser_max_range` | `100.0` |
| `amcl.ros__parameters.laser_min_range` | `-1.0` |
| `amcl.ros__parameters.laser_model_type` | `likelihood_field` |
| `amcl.ros__parameters.max_beams` | `60` |
| `amcl.ros__parameters.max_particles` | `2000` |
| `amcl.ros__parameters.min_particles` | `500` |
| `amcl.ros__parameters.odom_frame_id` | `odom` |
| `amcl.ros__parameters.pf_err` | `0.05` |
| `amcl.ros__parameters.pf_z` | `0.99` |
| `amcl.ros__parameters.recovery_alpha_fast` | `0.0` |
| `amcl.ros__parameters.recovery_alpha_slow` | `0.0` |
| `amcl.ros__parameters.resample_interval` | `1` |
| `amcl.ros__parameters.robot_model_type` | `nav2_amcl::DifferentialMotionModel` |
| `amcl.ros__parameters.save_pose_rate` | `0.5` |
| `amcl.ros__parameters.sigma_hit` | `0.2` |
| `amcl.ros__parameters.tf_broadcast` | `true` |
| `amcl.ros__parameters.transform_tolerance` | `1.0` |
| `amcl.ros__parameters.update_min_a` | `0.2` |
| `amcl.ros__parameters.update_min_d` | `0.25` |
| `amcl.ros__parameters.z_hit` | `0.5` |
| `amcl.ros__parameters.z_max` | `0.05` |
| `amcl.ros__parameters.z_rand` | `0.5` |
| `amcl.ros__parameters.z_short` | `0.05` |
| `amcl.ros__parameters.scan_topic` | `scan` |
| `bt_navigator.ros__parameters.global_frame` | `map` |
| `bt_navigator.ros__parameters.robot_base_frame` | `base_footprint` |
| `bt_navigator.ros__parameters.odom_topic` | `/odometry/filtered` |
| `bt_navigator.ros__parameters.bt_loop_duration` | `10` |
| `bt_navigator.ros__parameters.default_server_timeout` | `500` |
| `bt_navigator.ros__parameters.wait_for_service_timeout` | `1000` |
| `bt_navigator.ros__parameters.action_server_result_timeout` | `900.0` |
| `bt_navigator.ros__parameters.navigators` | `["navigate_to_pose", "navigate_through_poses"]` |
| `bt_navigator.ros__parameters.navigate_to_pose.plugin` | `nav2_bt_navigator::NavigateToPoseNavigator` |
| `bt_navigator.ros__parameters.navigate_through_poses.plugin` | `nav2_bt_navigator::NavigateThroughPosesNavigator` |
| `bt_navigator.ros__parameters.error_code_names` | `["compute_path_error_code", "follow_path_error_code"]` |
| `controller_server.ros__parameters.controller_frequency` | `50.0` |
| `controller_server.ros__parameters.costmap_update_timeout` | `0.3` |
| `controller_server.ros__parameters.min_x_velocity_threshold` | `0.001` |
| `controller_server.ros__parameters.min_y_velocity_threshold` | `0.5` |
| `controller_server.ros__parameters.min_theta_velocity_threshold` | `0.001` |
| `controller_server.ros__parameters.failure_tolerance` | `0.3` |
| `controller_server.ros__parameters.progress_checker_plugins` | `["progress_checker"]` |
| `controller_server.ros__parameters.goal_checker_plugins` | `["general_goal_checker"]` |
| `controller_server.ros__parameters.controller_plugins` | `["FollowPath"]` |
| `controller_server.ros__parameters.use_realtime_priority` | `false` |
| `controller_server.ros__parameters.enable_stamped_cmd_vel` | `false` |
| `controller_server.ros__parameters.progress_checker.plugin` | `nav2_controller::SimpleProgressChecker` |
| `controller_server.ros__parameters.progress_checker.required_movement_radius` | `0.5` |
| `controller_server.ros__parameters.progress_checker.movement_time_allowance` | `10.0` |
| `controller_server.ros__parameters.general_goal_checker.stateful` | `true` |
| `controller_server.ros__parameters.general_goal_checker.plugin` | `nav2_controller::SimpleGoalChecker` |
| `controller_server.ros__parameters.general_goal_checker.xy_goal_tolerance` | `0.2` |
| `controller_server.ros__parameters.general_goal_checker.yaw_goal_tolerance` | `0.2` |
| `controller_server.ros__parameters.FollowPath.plugin` | `nav2_regulated_pure_pursuit_controller::RegulatedPurePursuitController` |
| `controller_server.ros__parameters.FollowPath.desired_linear_vel` | `0.5` |
| `controller_server.ros__parameters.FollowPath.lookahead_dist` | `0.6` |
| `controller_server.ros__parameters.FollowPath.use_velocity_scaled_lookahead_dist` | `false` |
| `controller_server.ros__parameters.FollowPath.rotate_to_heading_angular_vel` | `0.5` |
| `controller_server.ros__parameters.FollowPath.rotate_to_heading_min_angle` | `0.785` |
| `controller_server.ros__parameters.FollowPath.use_rotate_to_heading` | `true` |
| `controller_server.ros__parameters.FollowPath.transform_tolerance` | `0.2` |
| `controller_server.ros__parameters.FollowPath.min_approach_linear_velocity` | `0.05` |
| `controller_server.ros__parameters.FollowPath.approach_velocity_scaling_dist` | `0.6` |
| `controller_server.ros__parameters.FollowPath.use_collision_detection` | `true` |
| `controller_server.ros__parameters.FollowPath.max_allowed_time_to_collision_up_to_carrot` | `1.0` |
| `controller_server.ros__parameters.FollowPath.use_regulated_linear_velocity_scaling` | `true` |
| `controller_server.ros__parameters.FollowPath.regulated_linear_scaling_min_radius` | `0.9` |
| `controller_server.ros__parameters.FollowPath.regulated_linear_scaling_min_speed` | `0.1` |
| `controller_server.ros__parameters.FollowPath.use_cost_regulated_linear_velocity_scaling` | `false` |
| `controller_server.ros__parameters.FollowPath.allow_reversing` | `false` |
| `controller_server.ros__parameters.FollowPath.max_angular_accel` | `0.5` |
| `controller_server.ros__parameters.FollowPath.stateful` | `true` |
| `local_costmap.local_costmap.ros__parameters.update_frequency` | `5.0` |
| `local_costmap.local_costmap.ros__parameters.publish_frequency` | `2.0` |
| `local_costmap.local_costmap.ros__parameters.global_frame` | `odom` |
| `local_costmap.local_costmap.ros__parameters.robot_base_frame` | `base_footprint` |
| `local_costmap.local_costmap.ros__parameters.rolling_window` | `true` |
| `local_costmap.local_costmap.ros__parameters.width` | `3` |
| `local_costmap.local_costmap.ros__parameters.height` | `3` |
| `local_costmap.local_costmap.ros__parameters.resolution` | `0.05` |
| `local_costmap.local_costmap.ros__parameters.footprint` | `[[0.3, 0.25], [0.3, -0.25], [-0.3, -0.25], [-0.3, 0.25]]` |
| `local_costmap.local_costmap.ros__parameters.footprint_padding` | `0.02` |
| `local_costmap.local_costmap.ros__parameters.plugins` | `["voxel_layer", "inflation_layer"]` |
| `local_costmap.local_costmap.ros__parameters.inflation_layer.plugin` | `nav2_costmap_2d::InflationLayer` |
| `local_costmap.local_costmap.ros__parameters.inflation_layer.cost_scaling_factor` | `5.0` |
| `local_costmap.local_costmap.ros__parameters.inflation_layer.inflation_radius` | `0.75` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.plugin` | `nav2_costmap_2d::VoxelLayer` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.enabled` | `true` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.publish_voxel_map` | `true` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.origin_z` | `0.0` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.z_resolution` | `0.05` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.z_voxels` | `16` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.max_obstacle_height` | `2.0` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.mark_threshold` | `0` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.observation_sources` | `scan` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.topic` | `/scan` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.max_obstacle_height` | `2.0` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.clearing` | `true` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.marking` | `true` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.data_type` | `LaserScan` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.raytrace_max_range` | `3.0` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.raytrace_min_range` | `0.0` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.obstacle_max_range` | `2.5` |
| `local_costmap.local_costmap.ros__parameters.voxel_layer.scan.obstacle_min_range` | `0.0` |
| `local_costmap.local_costmap.ros__parameters.static_layer.plugin` | `nav2_costmap_2d::StaticLayer` |
| `local_costmap.local_costmap.ros__parameters.static_layer.map_subscribe_transient_local` | `true` |
| `local_costmap.local_costmap.ros__parameters.always_send_full_costmap` | `true` |
| `global_costmap.global_costmap.ros__parameters.update_frequency` | `1.0` |
| `global_costmap.global_costmap.ros__parameters.publish_frequency` | `1.0` |
| `global_costmap.global_costmap.ros__parameters.global_frame` | `map` |
| `global_costmap.global_costmap.ros__parameters.robot_base_frame` | `base_footprint` |
| `global_costmap.global_costmap.ros__parameters.footprint` | `[[0.35, 0.25], [0.35, -0.25], [-0.35, -0.25], [-0.35, 0.25]]` |
| `global_costmap.global_costmap.ros__parameters.footprint_padding` | `0.02` |
| `global_costmap.global_costmap.ros__parameters.resolution` | `0.05` |
| `global_costmap.global_costmap.ros__parameters.track_unknown_space` | `true` |
| `global_costmap.global_costmap.ros__parameters.plugins` | `["static_layer", "obstacle_layer", "inflation_layer"]` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.plugin` | `nav2_costmap_2d::ObstacleLayer` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.enabled` | `true` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.observation_sources` | `scan` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.topic` | `/scan` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.max_obstacle_height` | `2.0` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.clearing` | `true` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.marking` | `true` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.data_type` | `LaserScan` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.raytrace_max_range` | `3.0` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.raytrace_min_range` | `0.0` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.obstacle_max_range` | `2.5` |
| `global_costmap.global_costmap.ros__parameters.obstacle_layer.scan.obstacle_min_range` | `0.0` |
| `global_costmap.global_costmap.ros__parameters.static_layer.plugin` | `nav2_costmap_2d::StaticLayer` |
| `global_costmap.global_costmap.ros__parameters.static_layer.map_subscribe_transient_local` | `true` |
| `global_costmap.global_costmap.ros__parameters.inflation_layer.plugin` | `nav2_costmap_2d::InflationLayer` |
| `global_costmap.global_costmap.ros__parameters.inflation_layer.cost_scaling_factor` | `5.0` |
| `global_costmap.global_costmap.ros__parameters.inflation_layer.inflation_radius` | `0.75` |
| `global_costmap.global_costmap.ros__parameters.always_send_full_costmap` | `true` |
| `map_saver.ros__parameters.save_map_timeout` | `5.0` |
| `map_saver.ros__parameters.free_thresh_default` | `0.25` |
| `map_saver.ros__parameters.occupied_thresh_default` | `0.65` |
| `map_saver.ros__parameters.map_subscribe_transient_local` | `true` |
| `planner_server.ros__parameters.expected_planner_frequency` | `20.0` |
| `planner_server.ros__parameters.planner_plugins` | `["GridBased"]` |
| `planner_server.ros__parameters.costmap_update_timeout` | `1.0` |
| `planner_server.ros__parameters.GridBased.plugin` | `nav2_navfn_planner::NavfnPlanner` |
| `planner_server.ros__parameters.GridBased.tolerance` | `0.5` |
| `planner_server.ros__parameters.GridBased.use_astar` | `false` |
| `planner_server.ros__parameters.GridBased.allow_unknown` | `true` |
| `smoother_server.ros__parameters.smoother_plugins` | `["simple_smoother"]` |
| `smoother_server.ros__parameters.simple_smoother.plugin` | `nav2_smoother::SimpleSmoother` |
| `smoother_server.ros__parameters.simple_smoother.tolerance` | `1e-10` |
| `smoother_server.ros__parameters.simple_smoother.max_its` | `1000` |
| `smoother_server.ros__parameters.simple_smoother.do_refinement` | `true` |
| `behavior_server.ros__parameters.local_costmap_topic` | `local_costmap/costmap_raw` |
| `behavior_server.ros__parameters.global_costmap_topic` | `global_costmap/costmap_raw` |
| `behavior_server.ros__parameters.local_footprint_topic` | `local_costmap/published_footprint` |
| `behavior_server.ros__parameters.global_footprint_topic` | `global_costmap/published_footprint` |
| `behavior_server.ros__parameters.cycle_frequency` | `10.0` |
| `behavior_server.ros__parameters.enable_stamped_cmd_vel` | `false` |
| `behavior_server.ros__parameters.behavior_plugins` | `["spin", "backup", "drive_on_heading", "assisted_teleop", "wait"]` |
| `behavior_server.ros__parameters.spin.plugin` | `nav2_behaviors::Spin` |
| `behavior_server.ros__parameters.backup.plugin` | `nav2_behaviors::BackUp` |
| `behavior_server.ros__parameters.drive_on_heading.plugin` | `nav2_behaviors::DriveOnHeading` |
| `behavior_server.ros__parameters.wait.plugin` | `nav2_behaviors::Wait` |
| `behavior_server.ros__parameters.assisted_teleop.plugin` | `nav2_behaviors::AssistedTeleop` |
| `behavior_server.ros__parameters.local_frame` | `odom` |
| `behavior_server.ros__parameters.global_frame` | `map` |
| `behavior_server.ros__parameters.robot_base_frame` | `base_footprint` |
| `behavior_server.ros__parameters.transform_tolerance` | `0.1` |
| `behavior_server.ros__parameters.simulate_ahead_time` | `2.0` |
| `behavior_server.ros__parameters.max_rotational_vel` | `0.8` |
| `behavior_server.ros__parameters.min_rotational_vel` | `0.6` |
| `behavior_server.ros__parameters.rotational_acc_lim` | `1.0` |
| `waypoint_follower.ros__parameters.loop_rate` | `20` |
| `waypoint_follower.ros__parameters.stop_on_failure` | `false` |
| `waypoint_follower.ros__parameters.action_server_result_timeout` | `900.0` |
| `waypoint_follower.ros__parameters.waypoint_task_executor_plugin` | `wait_at_waypoint` |
| `waypoint_follower.ros__parameters.wait_at_waypoint.plugin` | `nav2_waypoint_follower::WaitAtWaypoint` |
| `waypoint_follower.ros__parameters.wait_at_waypoint.enabled` | `true` |
| `waypoint_follower.ros__parameters.wait_at_waypoint.waypoint_pause_duration` | `200` |
| `route_server.ros__parameters.boundary_radius_to_achieve_node` | `1.0` |
| `route_server.ros__parameters.radius_to_achieve_node` | `2.0` |
| `route_server.ros__parameters.smooth_corners` | `true` |
| `route_server.ros__parameters.operations` | `["AdjustSpeedLimit", "ReroutingService", "CollisionMonitor"]` |
| `route_server.ros__parameters.ReroutingService.plugin` | `nav2_route::ReroutingService` |
| `route_server.ros__parameters.AdjustSpeedLimit.plugin` | `nav2_route::AdjustSpeedLimit` |
| `route_server.ros__parameters.CollisionMonitor.plugin` | `nav2_route::CollisionMonitor` |
| `route_server.ros__parameters.CollisionMonitor.max_collision_dist` | `3.0` |
| `route_server.ros__parameters.edge_cost_functions` | `["DistanceScorer", "CostmapScorer"]` |
| `route_server.ros__parameters.DistanceScorer.plugin` | `nav2_route::DistanceScorer` |
| `route_server.ros__parameters.CostmapScorer.plugin` | `nav2_route::CostmapScorer` |
| `velocity_smoother.ros__parameters.smoothing_frequency` | `20.0` |
| `velocity_smoother.ros__parameters.scale_velocities` | `false` |
| `velocity_smoother.ros__parameters.feedback` | `OPEN_LOOP` |
| `velocity_smoother.ros__parameters.max_velocity` | `[0.5, 0.0, 1.0]` |
| `velocity_smoother.ros__parameters.min_velocity` | `[-0.5, 0.0, -1.0]` |
| `velocity_smoother.ros__parameters.max_accel` | `[0.5, 0.0, 1.0]` |
| `velocity_smoother.ros__parameters.max_decel` | `[-0.5, 0.0, -1.0]` |
| `velocity_smoother.ros__parameters.odom_topic` | `/odometry/filtered` |
| `velocity_smoother.ros__parameters.odom_duration` | `0.1` |
| `velocity_smoother.ros__parameters.deadband_velocity` | `[0.0, 0.0, 0.0]` |
| `velocity_smoother.ros__parameters.velocity_timeout` | `1.0` |
| `velocity_smoother.ros__parameters.enable_stamped_cmd_vel` | `false` |
| `collision_monitor.ros__parameters.base_frame_id` | `base_footprint` |
| `collision_monitor.ros__parameters.odom_frame_id` | `odom` |
| `collision_monitor.ros__parameters.cmd_vel_in_topic` | `cmd_vel_smoothed` |
| `collision_monitor.ros__parameters.cmd_vel_out_topic` | `cmd_vel_nav` |
| `collision_monitor.ros__parameters.state_topic` | `collision_monitor_state` |
| `collision_monitor.ros__parameters.transform_tolerance` | `0.2` |
| `collision_monitor.ros__parameters.source_timeout` | `1.0` |
| `collision_monitor.ros__parameters.base_shift_correction` | `true` |
| `collision_monitor.ros__parameters.stop_pub_timeout` | `2.0` |
| `collision_monitor.ros__parameters.enable_stamped_cmd_vel` | `false` |
| `collision_monitor.ros__parameters.polygons` | `["FootprintApproach"]` |
| `collision_monitor.ros__parameters.FootprintApproach.type` | `polygon` |
| `collision_monitor.ros__parameters.FootprintApproach.action_type` | `approach` |
| `collision_monitor.ros__parameters.FootprintApproach.footprint_topic` | `/local_costmap/published_footprint` |
| `collision_monitor.ros__parameters.FootprintApproach.time_before_collision` | `1.2` |
| `collision_monitor.ros__parameters.FootprintApproach.simulation_time_step` | `0.1` |
| `collision_monitor.ros__parameters.FootprintApproach.min_points` | `6` |
| `collision_monitor.ros__parameters.FootprintApproach.visualize` | `false` |
| `collision_monitor.ros__parameters.FootprintApproach.enabled` | `true` |
| `collision_monitor.ros__parameters.observation_sources` | `["scan"]` |
| `collision_monitor.ros__parameters.scan.type` | `scan` |
| `collision_monitor.ros__parameters.scan.topic` | `scan` |
| `collision_monitor.ros__parameters.scan.min_height` | `0.15` |
| `collision_monitor.ros__parameters.scan.max_height` | `2.0` |
| `collision_monitor.ros__parameters.scan.enabled` | `true` |
| `docking_server.ros__parameters.controller_frequency` | `50.0` |
| `docking_server.ros__parameters.initial_perception_timeout` | `5.0` |
| `docking_server.ros__parameters.wait_charge_timeout` | `5.0` |
| `docking_server.ros__parameters.dock_approach_timeout` | `30.0` |
| `docking_server.ros__parameters.undock_linear_tolerance` | `0.05` |
| `docking_server.ros__parameters.undock_angular_tolerance` | `0.1` |
| `docking_server.ros__parameters.max_retries` | `3` |
| `docking_server.ros__parameters.base_frame` | `base_footprint` |
| `docking_server.ros__parameters.fixed_frame` | `odom` |
| `docking_server.ros__parameters.dock_backwards` | `false` |
| `docking_server.ros__parameters.dock_prestaging_tolerance` | `0.5` |
| `docking_server.ros__parameters.enable_stamped_cmd_vel` | `false` |
| `docking_server.ros__parameters.dock_plugins` | `["simple_charging_dock"]` |
| `docking_server.ros__parameters.simple_charging_dock.plugin` | `opennav_docking::SimpleChargingDock` |
| `docking_server.ros__parameters.simple_charging_dock.docking_threshold` | `0.05` |
| `docking_server.ros__parameters.simple_charging_dock.staging_x_offset` | `-0.7` |
| `docking_server.ros__parameters.simple_charging_dock.use_external_detection_pose` | `true` |
| `docking_server.ros__parameters.simple_charging_dock.use_battery_status` | `false` |
| `docking_server.ros__parameters.simple_charging_dock.use_stall_detection` | `false` |
| `docking_server.ros__parameters.simple_charging_dock.external_detection_timeout` | `1.0` |
| `docking_server.ros__parameters.simple_charging_dock.external_detection_translation_x` | `-0.18` |
| `docking_server.ros__parameters.simple_charging_dock.external_detection_translation_y` | `0.0` |
| `docking_server.ros__parameters.simple_charging_dock.external_detection_rotation_roll` | `-1.57` |
| `docking_server.ros__parameters.simple_charging_dock.external_detection_rotation_pitch` | `-1.57` |
| `docking_server.ros__parameters.simple_charging_dock.external_detection_rotation_yaw` | `0.0` |
| `docking_server.ros__parameters.simple_charging_dock.filter_coef` | `0.1` |
| `docking_server.ros__parameters.controller.k_phi` | `3.0` |
| `docking_server.ros__parameters.controller.k_delta` | `2.0` |
| `docking_server.ros__parameters.controller.v_linear_min` | `0.15` |
| `docking_server.ros__parameters.controller.v_linear_max` | `0.15` |
| `docking_server.ros__parameters.controller.use_collision_detection` | `true` |
| `docking_server.ros__parameters.controller.costmap_topic` | `local_costmap/costmap_raw` |
| `docking_server.ros__parameters.controller.footprint_topic` | `local_costmap/published_footprint` |
| `docking_server.ros__parameters.controller.transform_tolerance` | `0.1` |
| `docking_server.ros__parameters.controller.projection_time` | `5.0` |
| `docking_server.ros__parameters.controller.simulation_step` | `0.1` |
| `docking_server.ros__parameters.controller.dock_collision_threshold` | `0.3` |
| `loopback_simulator.ros__parameters.base_frame_id` | `base_footprint` |
| `loopback_simulator.ros__parameters.odom_frame_id` | `odom` |
| `loopback_simulator.ros__parameters.map_frame_id` | `map` |
| `loopback_simulator.ros__parameters.scan_frame_id` | `base_scan` |
| `loopback_simulator.ros__parameters.update_duration` | `0.02` |
| `loopback_simulator.ros__parameters.scan_range_min` | `0.05` |
| `loopback_simulator.ros__parameters.scan_range_max` | `30.0` |
| `loopback_simulator.ros__parameters.scan_angle_min` | `-3.1415` |
| `loopback_simulator.ros__parameters.scan_angle_max` | `3.1415` |
| `loopback_simulator.ros__parameters.scan_angle_increment` | `0.02617` |
| `loopback_simulator.ros__parameters.scan_use_inf` | `true` |

## Ponts Gazebo

Source : `src/minos_description/config/bridge_config.yaml`. Les types ROS sont qualifiés avec `/msg/` dans le fichier.

| Topic ROS | Topic Gazebo | Type ROS | Sens |
|---|---|---|---|
| `/clock` | `/clock` | `rosgraph_msgs/msg/Clock` | `GZ_TO_ROS` |
| `/imu/data` | `/demo/imu` | `sensor_msgs/msg/Imu` | `GZ_TO_ROS` |
| `/odom` | `/odom` | `nav_msgs/msg/Odometry` | `GZ_TO_ROS` |
| `/joint_states` | `/joint_states` | `sensor_msgs/msg/JointState` | `GZ_TO_ROS` |
| `/cmd_vel` | `/cmd_vel` | `geometry_msgs/msg/Twist` | `ROS_TO_GZ` |
| `/scan` | `/scan` | `sensor_msgs/msg/LaserScan` | `GZ_TO_ROS` |
| `/scan/points` | `/scan/points` | `sensor_msgs/msg/PointCloud2` | `GZ_TO_ROS` |
| `/depth_camera/camera_info` | `/depth_camera/camera_info` | `sensor_msgs/msg/CameraInfo` | `GZ_TO_ROS` |
| `/depth_camera/points` | `/depth_camera/points` | `sensor_msgs/msg/PointCloud2` | `GZ_TO_ROS` |
| `/depth_camera/image_raw` | `/depth_camera/image` | `sensor_msgs/msg/Image` | `GZ_TO_ROS` |
| `/depth_camera/depth_image` | `/depth_camera/depth_image` | `sensor_msgs/msg/Image` | `GZ_TO_ROS` |
