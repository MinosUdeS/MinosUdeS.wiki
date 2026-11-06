# Package — minos_localization

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Configure `robot_localization/ekf_node` sous le nom `ekf_filter_node`. Les deux bringups le lancent systématiquement avec l’horloge adaptée. Il ne faut pas créer une deuxième autorité `odom → base_footprint`.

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

Le nouveau fichier corrige `imu0_differential=false` et `imu0_remove_gravitational_acceleration=true`. Confirmer que le pilote ne retire pas déjà la gravité et que l’orientation/montage permettent cette opération.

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

L’ancien `estimation_module` garde un autre filtre en `base_link` et `/imu_data`; il ne remplace pas ce fichier principal. La géométrie, les unités et les covariances restent à valider sur le robot.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `robot_localization` |
| `exec_depend` | `launch` |
| `exec_depend` | `launch_ros` |

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `localization.launch.py` | `ros2 launch minos_localization localization.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_localization/config/ekf.yaml` | Configuration |
| `src/minos_localization/launch/localization.launch.py` | Composition, arguments, remappings |
| `src/minos_localization/minos_localization/__init__.py` | Implémentation ou ressource |
| `src/minos_localization/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_localization/setup.cfg` | Configuration |
| `src/minos_localization/setup.py` | Installation / compilation |
