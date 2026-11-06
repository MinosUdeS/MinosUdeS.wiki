# Validation progressive de Minos

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Cette page donne les observations à recueillir sur une installation cible. Les résultats ne sont pas préremplis comme réussis. Noter la date, le PC, le code/ZIP, les versions et le profil utilisé.

## 1. Installation et ressources

```bash
source /opt/ros/jazzy/setup.bash
source "$HOME/Minos/install/setup.bash"
ros2 pkg prefix minos_bringup
ros2 pkg prefix tm_imu
ros2 interface show minos_interfaces/msg/MotorState
ros2 launch minos_bringup sim.launch.py --show-args
```

Attendu : overlay correct, interfaces compilées, argument `twist_mux=true` visible. Vérifier aussi les imports `GzServer`/`RosGzBridge` décrits dans [Installation](Installation-Minos).

## 2. Infrastructure sans SLAM ni navigation

Simulation : `sim.launch.py world:=office navigation:=false rtabmap:=false main_rviz:=false teleop:=false`.

Réel : `robot.launch.py navigation:=false rtabmap:=false rviz:=false teleop:=false`, après préparation matériel/PLC.

Attendu : modèle, capteurs, EKF, mux et producteur `/odom`. Pas de `/map`, de `map → odom` ni d’ICP créé par le launch RTAB désactivé. Contrôler le temps et chaque capteur avant d’ajouter les couches suivantes.

## 3. Mesures et repères

| Vérification | Attendu | Si échec |
|---|---|---|
| `/odom` et retours roue | Stamps récents, signes cohérents | TCP/PLC, conversion et timestamps |
| `/imu/data` | Quaternion valide, accélérations dans les unités ROS | Format Combo/RAW, montage, pilote |
| `/scan` | Frame `lidar_link`, murs cohérents | Série, bridge, TF |
| RGB / profondeur / CameraInfo | Même profil caméra, stamps compatibles | USB, remappings, QoS |
| `odom → base_footprint` | Une autorité EKF | RSP/bridge/anciens launchs concurrents |

Sur un banc ou selon la procédure du projet, vérifier une avance puis une rotation positive. Comparer les mesures à un mouvement mesuré, pas seulement à une commande envoyée.

## 4. Contrôle manuel et états réels

Observer `/robot_state`, `/plc_state`, `/minos/state_info` et les verrous. Vérifier les refus, Stop/Urgence et réarmement avec le programme PLC. Le mode accepté et la commande réellement transmise doivent correspondre.

Ne pas interpréter l’absence de nouveau `/cmd_vel_state_mach` comme un zéro : le source actuel laisse intervenir le watchdog et la rampe. Mesurer le délai d’arrêt de la chaîne prévue.

## 5. ICP et EKF complet

Arrêter le profil précédent et relancer avec RTAB-Map activé, navigation désactivée. Examiner `/icp_odom`, `/odometry/filtered`, les vitesses à l’arrêt puis en mouvement et la reprise après perte ICP.

```bash
ros2 param get /icp_odometry publish_tf
ros2 param get /icp_odometry guess_frame_id
ros2 param get /ekf_filter_node odom1
ros2 topic echo /icp_odom --once
ros2 run tf2_ros tf2_echo odom base_footprint
```

Attendu : `publish_tf=false`, guess `odom`, entrée EKF `/icp_odom`. Le SLAM reçoit l’odométrie filtrée. [Explications](Camera-et-ICP).

## 6. Cartographie puis localisation

Créer une base avec un nom de session, observer `/map` et la superposition du scan, fermer proprement le SLAM puis sauvegarder la `.db`. Redémarrer en `localization:=true` avec ce même fichier non vide.

Attendu : carte chargée, `Mem/IncrementalMemory=false`, pose cohérente dans la carte. La nouvelle archive ne fournit pas de base prête à recharger. [SLAM](SLAM-et-cartes), [Localisation](Localisation).

## 7. Chaîne de commande Nav2

```bash
ros2 topic info /cmd_vel_nav --verbose
ros2 topic info /cmd_vel_smoothed --verbose
ros2 topic info /cmd_vel_nav_safe --verbose
ros2 topic info /cmd_vel --verbose
ros2 lifecycle get /controller_server
ros2 lifecycle get /collision_monitor
ros2 lifecycle get /bt_navigator
```

Attendu : circuit brut → lissé → surveillé → mux, lifecycle actifs, aucun clavier direct concurrent. Vérifier le docking séparément. Envoyer d’abord un objectif court dans une zone libre connue, puis vérifier le statut final et la pose réelle. Annuler un objectif et vérifier l’arrêt de la mission.

## 8. Démo et conservation des preuves

La démo fournie écoute `/minos/state_request`; vérifier la correspondance entre la demande de mode et l’état confirmé dans le profil utilisé. Tester refus de mode, annulation pendant l’envoi d’un goal et perte d’un composant avant une séquence complète.

Conserver un bag, les paramètres effectifs, les versions et les résultats dans le journal du projet. [Diagnostic et enregistrement](Diagnostic-et-enregistrement). Une validation obtenue avec un profil ne valide pas automatiquement l’autre profil caméra ni un autre ordinateur.
