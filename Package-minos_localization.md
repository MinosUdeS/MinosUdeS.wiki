# Package — minos_localization

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Rôle

Package de configuration du filtre `ekf_node` de `robot_localization`. Son launch ne contient pas de filtre personnalisé : il lance le composant externe sous le nom `ekf_filter_node` avec `config/ekf.yaml` et surcharge explicitement `use_sim_time`.

```bash
ros2 launch minos_localization localization.launch.py use_sim_time:=false
```

En simulation, utiliser true. Le bringup lance déjà cet EKF : ne pas lancer une deuxième instance avec le même topic de sortie ou le même TF.

## Contrat de données

L’entrée odométrique est `/odom`, l’IMU `/imu/data`. La sortie est `/odometry/filtered` et, avec `publish_acceleration=true`, l’accélération filtrée. Le filtre publie `odom → base_footprint`, à une fréquence demandée de 30 Hz, en 2D et sans commande de contrôle.

La sélection roues utilise vx, vy et vyaw; celle de l’IMU utilise yaw, vyaw, ax et ay. Le frame global interne `world_frame=odom` conserve un repère local continu; RTAB-Map est responsable de la correction globale `map → odom`.

## Configuration à reprendre

Les deux clés `imu0_diffeential` et `imu_remove_gravitanional_acceleration` sont mal orthographiées. Les noms attendus sont `imu0_differential` et `imu0_remove_gravitational_acceleration`. Le fichier est du YAML valide, donc un parseur syntaxique ne détecte pas ce défaut sémantique.

Avant de compter sur les accélérations intégrées, confirmer pose IMU, signes et retrait de gravité, puis calibrer les covariances. L’ancien `estimation_module` contient un autre filtre en `base_link` et `/imu_data`; il ne constitue pas le fichier principal du bringup courant.

## Vérifier

```bash
ros2 param get /ekf_filter_node use_sim_time
ros2 param get /ekf_filter_node world_frame
ros2 param get /ekf_filter_node base_link_frame
ros2 topic hz /odometry/filtered
ros2 run tf2_ros tf2_echo odom base_footprint
```

Un bon diagnostic compare les entrées horodatées à la sortie. Une sortie filtrée présente ne prouve pas que toutes les mesures attendues sont fusionnées. Voir [TF et odométrie](TF-et-odometrie) pour le vecteur à 15 composantes, la géométrie et les tests physiques de signe.

## Dépendances déclarées dans le manifeste

Cette liste décrit `package.xml`; elle peut être incomplète pour le runtime. Les groupes à installer sont dans [Installation Minos](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `robot_localization` |
| `exec_depend` | `launch` |
| `exec_depend` | `launch_ros` |

## Exécutables installés ou déclarés

Aucun exécutable autonome propre à ce package; ressources de launch/configuration, interfaces ou plugin selon son rôle décrit plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `localization.launch.py` | `ros2 launch minos_localization localization.launch.py --show-args` |

Les valeurs déclarées et leurs lignes source sont recensées dans [Référence des launchs](Reference-launchs). Une commande d’inspection peut échouer si une dépendance ou ressource manque déjà au chargement du launch.

## Fichiers sources de référence

Chemins relatifs au workspace d’origine. Les fichiers volumineux de meshes et les bibliothèques tierces incluses ne sont pas recopiés dans le wiki.

| Chemin | Fonction du fichier |
|---|---|
| `src/minos_localization/config/ekf.yaml` | Paramètres/configuration |
| `src/minos_localization/launch/localization.launch.py` | Composition de nœuds et arguments |
| `src/minos_localization/package.xml` | Manifeste, nom ROS et dépendances |
| `src/minos_localization/setup.cfg` | Emplacement des scripts installés |
| `src/minos_localization/setup.py` | Installation Python, ressources et entry points |
