# Package — minos_localization

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Configurer et lancer l'EKF de [robot_localization](https://docs.ros.org/en/melodic/api/robot_localization/html/index.html) sous le nom `ekf_filter_node`. Le package contient le fichier de configuration de l'EKF `src/minos_localization/config/ekf.yaml` ainsi que le fichier de lancement de l'EKF `src/minos_localization/launch/localization.launch.py`. 


L'EKF peut être lancé avec la commande ci-dessous. Cependant, le fichier `src/minos_bringup/launch/robot.launch.py` ou le fichier `src/minos_bringup/launch/sim.launch.py` lance déjà l'EKF. Donc, ne pas utiliser la commande ci-dessous si un des deux fichiers de lancement est déjà en fonction. 
De plus, la commande bash est pour le vrai robot. En simulation, remplacer l'argument de `use_sim_time` de `false` à `true`.

```bash
ros2 launch minos_localization localization.launch.py use_sim_time:=false
```

## Entrées, sorties et sélection

| Entrée | Nom source | Composantes fusionnées |
|---|---|---|
| Roues | `odom0=/odom` | vx, vy, vyaw |
| ICP LiDAR | `odom1=/icp_odom` | vx, vy, vyaw |
| IMU | `imu0=/imu/data` | yaw, vyaw, ax, ay |

Le filtre demande 30 Hz, fonctionne en 2D et publie `/odometry/filtered`, l’accélération filtrée et `odom → base_footprint`. `world_frame=odom`; RTAB-Map garde la correction globale `map → odom`. Les poses roues/ICP ne sont pas fusionnées dans cette configuration.

## Dépendance au profil lancé

`odom1` ne crée pas l’ICP. Ce producteur est dans les launchs de `minos_rtabmap`, eux-mêmes coupés par `rtabmap=false` dans les parents. Le filtre peut recevoir les autres sources disponibles, mais sa sortie seule ne prouve pas que toutes les entrées sont fusionnées.

L’ICP utilise le TF `odom` comme prédiction de mouvement et ne publie pas de TF propre. Examiner covariances, fréquence et pertes/reprises de suivi. [Caméra et ICP](Camera-et-ICP).

## Vérifier

```bash
ros2 param get /ekf_filter_node use_sim_time
ros2 param get /ekf_filter_node odom1
ros2 param get /ekf_filter_node imu0_remove_gravitational_acceleration
ros2 topic hz /icp_odom
ros2 topic hz /odometry/filtered
ros2 run tf2_ros tf2_echo odom base_footprint
```
