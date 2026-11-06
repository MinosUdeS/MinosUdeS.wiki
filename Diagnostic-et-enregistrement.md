# Diagnostic, logs et enregistrement rosbag

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Lire le graphe avant de changer la configuration

```bash
ros2 node list
ros2 topic list -t
ros2 service list -t
ros2 action list -t
ros2 node info /ekf_filter_node
ros2 topic info /scan --verbose
ros2 topic info /cmd_vel --verbose
```

Un topic listé peut n’avoir qu’un subscriber; sa présence ne prouve pas qu’un publisher produit des données. Le type, les endpoints et les QoS de `--verbose` permettent de comprendre une absence de communication. Une souscription reliable ne reçoit pas un publisher offrant seulement best effort.

## Diagnostic par couche

| Couche | Observation | Conclusion permise |
|---|---|---|
| Réseau | Ping répond | IP accessible, pas validation du service |
| TCP PLC | Deux sockets établies | Connexions présentes, pas validation des unités |
| Retours moteurs | Frames estampillées récentes | Données reçues; vérifier leur sens physique |
| EKF | `/odometry/filtered` actif | Le filtre publie; vérifier les mesures fusionnées |
| TF | `map → base_footprint` disponible | Chaîne de repères connectée |
| Carte | Scan superposé pendant le mouvement | Indice d’une localisation cohérente |
| Nav2 | Lifecycle active + action reçue | Serveurs prêts; le déplacement reste à observer |
| Commande | Topic à chaque étape | Localiser un blocage ou un routage concurrent |

## Enregistrer un problème

```bash
mkdir -p "$HOME/Minos/diagnostics"
ros2 bag record -o "$HOME/Minos/diagnostics/essai_01" \
  /tf /tf_static /odom /icp_odom /odometry/filtered /imu/data /scan \
  /cmd_vel_nav /cmd_vel_smoothed /cmd_vel_nav_safe /cmd_vel /cmd_vel_state_mach \
  /robot_state /plc_state /motor_left_state /motor_right_state \
  /minos/state_info
```

Le circuit de cette version utilise `/cmd_vel_nav` pour le brut et `/cmd_vel_nav_safe` pour le surveillé; `/cmd_vel_nav_raw` n’est pas utilisé. Certains topics ne seront pas publiés dans tous les modes, ce qui est normal. Pour une anomalie de synchronisation RGB-D, enregistrer aussi les images et CameraInfo correspondant au mode; prévoir nettement plus d’espace disque.

```bash
ros2 bag info "$HOME/Minos/diagnostics/essai_01"
ros2 param dump /ekf_filter_node > "$HOME/Minos/diagnostics/ekf_essai_01.yaml"
ros2 param dump /controller_server > "$HOME/Minos/diagnostics/controller_essai_01.yaml"
ros2 run tf2_tools view_frames
```

Les fichiers de configuration source et les paramètres effectifs ne sont pas toujours identiques : un launch peut surcharger des valeurs. Conserver les deux si l’objectif est de reproduire un problème.

## Rejouer sans piloter le robot

Effectuer le replay dans un domaine ROS d’analyse séparé du robot et des nœuds de commande actifs. Le bag ci-dessus contient des topics de vitesse. Dans un terminal où aucun vrai bringup n’a été lancé :

```bash
export ROS_DOMAIN_ID=43
ros2 daemon stop
ros2 bag play "$HOME/Minos/diagnostics/essai_01" --clock \
  --topics /tf /tf_static /odom /icp_odom /odometry/filtered /imu/data /scan
```

Le domaine 43 est un exemple. Les outils d’analyse utilisant le temps ROS devront avoir `use_sim_time=true`. Ne pas relancer l’EKF par-dessus un replay publiant déjà `/odometry/filtered`, sauf en remappant explicitement les topics de comparaison.

## Logs et versions

Les logs ROS se trouvent normalement sous `~/.ros/log`; les logs de build dans `~/Minos/log`. Le filtre de logs RTAB-Map réel est `warn`. Sauvegarder le premier message d’erreur complet avec le launch et ses arguments.

```bash
dpkg-query -W 'ros-jazzy-*' > "$HOME/Minos/diagnostics/versions_ros.txt"
python3 --version
colcon list
```

Sur un vrai checkout Git, joindre branche et commit. Dans une archive sans `.git`, conserver son SHA256 comme la référence donnée dans [Périmètre](Perimetre-et-validation).

## Enregistrer un problème ICP ou de synchronisation

Conserver `/icp_odom` avec les roues, l’IMU, le scan et la sortie EKF. Relever `publish_tf`, `guess_frame_id`, `odom_frame_id` et les paramètres des deux nœuds ICP/SLAM séparément. Leurs dictionnaires `Icp/*` ne se propagent pas l’un à l’autre.

```bash
ros2 param dump /icp_odometry > "$HOME/Minos/diagnostics/icp_essai_01.yaml"
ros2 param dump /rtabmap > "$HOME/Minos/diagnostics/rtabmap_essai_01.yaml"
```

Le bag de diagnostic de base ne contient pas les images. Pour reproduire une synchronisation RGB-D, ajouter les trois topics du profil caméra et vérifier l’espace disponible avant l’essai.
