# Package — tm_imu

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Rôle et nom du package

Le dossier source est **`src/imu`**, mais le manifeste et CMake définissent **`tm_imu`**. Le pilote C++ `transducer_m_imu` lit le TransducerM AHRS avec les bibliothèques EasyProfile et serialib incluses. Il n’utilise pas le même pilote que l’IMU éventuellement intégrée à une caméra RealSense.

```bash
ros2 launch tm_imu imu.launch.py
```

La configuration du launch nomme le nœud `/tm_imu`. Un `ros2 run tm_imu transducer_m_imu` sans les paramètres du fichier utilise les valeurs constructeur, dont un autre port et un autre délai de lecture.

## Paramètres du fichier livré

| Paramètre | Valeur launch |
|---|---|
| `imu_baudrate` | 115200 |
| `imu_port` | `/dev/ttyACM0` |
| `imu_frame_id` | `imu_link` |
| `parent_frame_id` | `base_link` |
| `timer_period` | 5 ms |
| `transform` | Six zéros |

Le timer appelle le traitement série; les paquets disponibles fixent la fréquence de mesures réellement nouvelles. Vérifier les statistiques du pilote et `/imu/data` au lieu de déduire 200 Hz du seul `timer_period`.

## Topics et transformations

Le pilote publie `imu_data` en `sensor_msgs/Imu`, plus `imu_data_mag` et `imu_data_rpy` en `sensor_msgs/MagneticField`. Ce dernier réemploie les champs magnétiques pour roll/pitch/yaw : c’est une convention locale du driver, pas une mesure de champ magnétique.

`imu.launch.py` remappe `/imu_data → /imu/data` et `/tf → /tf_unused`. L’appel `sendTransform` est déjà commenté dans le C++, ce qui laisse le Xacro gérer la pose IMU. Le code construit encore un TransformStamped avec parent `world`, mais ne le diffuse pas dans cette version.

## Covariances et orientation

Le driver remplit les neuf éléments de chaque matrice de covariance à 0,1, y compris les termes hors diagonale. Il s’agit d’une configuration source à mesurer et revoir, pas d’un certificat d’incertitude calibrée. L’EKF utilise l’orientation yaw et des accélérations : confirmer unités, gravité, montage retourné et cohérence du frame avant d’interpréter sa sortie.

Le README constructeur mentionne des valeurs par défaut différentes de `params.yaml`; les valeurs effectivement chargées ci-dessus priment. Changer le fichier ne modifie pas un nœud déjà en cours : relancer après installation/recompilation selon la disposition des fichiers.

## Vérifier

```bash
ros2 topic echo /imu/data --once
ros2 topic hz /imu/data
ros2 run tf2_ros tf2_echo base_footprint imu_link
```

Inspecter aussi les droits série et le port stable dans `/dev/serial/by-id`. Ne pas lancer ce pilote avec un autre programme occupant le même port.

## Dépendances déclarées dans le manifeste

Cette liste décrit `package.xml`; elle peut être incomplète pour le runtime. Les groupes à installer sont dans [Installation Minos](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `test_depend` | `ament_lint_auto` |
| `test_depend` | `ament_lint_common` |
| `depend` | `rclcpp` |
| `depend` | `std_msgs` |
| `depend` | `sensor_msgs` |
| `depend` | `geometry_msgs` |
| `depend` | `tf2` |
| `depend` | `tf2_ros` |
| `buildtool_depend` | `rosidl_default_generators` |
| `exec_depend` | `rosidl_default_runtime` |

## Exécutables installés ou déclarés

- `ros2 run tm_imu transducer_m_imu` — cible CMake.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `imu.launch.py` | `ros2 launch tm_imu imu.launch.py --show-args` |

Les valeurs déclarées et leurs lignes source sont recensées dans [Référence des launchs](Reference-launchs). Une commande d’inspection peut échouer si une dépendance ou ressource manque déjà au chargement du launch.

## Fichiers sources de référence

Chemins relatifs au workspace d’origine. Les fichiers volumineux de meshes et les bibliothèques tierces incluses ne sont pas recopiés dans le wiki.

| Chemin | Fonction du fichier |
|---|---|
| `src/imu/CMakeLists.txt` | Cibles et installation CMake |
| `src/imu/config/params.yaml` | Paramètres/configuration |
| `src/imu/include/tm_imu/tm_imu_node.hpp` | Déclarations C++ |
| `src/imu/launch/imu.launch.py` | Composition de nœuds et arguments |
| `src/imu/package.xml` | Manifeste, nom ROS et dépendances |
| `src/imu/src/tm_imu_node.cpp` | Implémentation ou ressource du package |
