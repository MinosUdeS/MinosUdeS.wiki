# Package — tm_imu

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle, nom et lancement

Le dossier `src/imu` installe le package **`tm_imu`** et l’exécutable C++ `transducer_m_imu` permettant d'interfacer l'imu avec ROS. Le package est celui du fabricant avec quelques modifications. Les bibliothèques EasyProfile et serialib sont incluses. Le launch nomme le nœud `/tm_imu`, remappe `/imu_data` vers `/imu/data` et `/tf` vers `/tf_unused`.

Le package original (section C/C++ Communication Example and Library Code) et le logiciel de configuration(section GUI Configuration Software IMU Assistant & User Guide) sont disponibles sur le [site web oficiel](https://www.syd-dynamics.com/download-center/).

```bash
ros2 launch tm_imu imu.launch.py
```

| Paramètre chargé par le launch | Valeur |
|---|---|
| `imu_baudrate` | 115200 |
| `imu_port` | `/dev/ttyACM0` |
| `imu_frame_id` | `imu_link` |
| `parent_frame_id` | `base_link` |
| `timer_period` | 5 ms |
| `transform` | Six zéros |

Ces paramètres sont modifiables dans le fichier `src/imu/config/params.yaml`.

## Traitement des mesures dans cette version

Dans la branche `EP_CMD_COMBO_`, les champs capteur q1/q2/q3/q4 sont interprétés w/x/y/z et affectés aux bons champs ROS. Les accélérations, d’abord décodées en g, sont multipliées par `GRAVITY=9.80665`; les vitesses angulaires sont décodées en rad/s.

`OnSerialRX()` retourne vrai seulement après une mise à jour de données IMU (RAW, QS1 ou Combo). Avant publication, le timer vérifie une norme quaternion finie et un écart à 1 inférieur ou égal à 0,1. Un quaternion invalide est signalé et la publication de ce cycle est abandonnée. La conversion g → m/s² ajoutée concerne Combo : vérifier les autres formats s’ils sont utilisés.




## Topics et TF

Le message principal est `sensor_msgs/msg/Imu`. `imu_data_mag` et `imu_data_rpy` utilisent `sensor_msgs/msg/MagneticField`; RPY réutilise localement les champs magnétiques et les angles décodés sont en degrés. Le magnétomètre reste à confronter aux unités attendues si exploité comme mesure physique.

`sendTransform` reste commenté. Le Xacro est propriétaire de la pose `imu_link`.

Les matrices de covariance ont désormais 0,01 en diagonale et zéro ailleurs.

## Vérifier

```bash
ros2 topic echo /imu/data --once
ros2 topic hz /imu/data
ros2 run tf2_ros tf2_echo base_footprint imu_link
```

Vérifier port stable, droits série, forme du quaternion, accélérations à l’arrêt et charge du capteur. Une orientation valide numériquement n’est pas une preuve de calibration ou de bonne convention de repère.

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `imu.launch.py` | `ros2 launch tm_imu imu.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Dépendances déclarées dans le manifeste
Cette liste reflète le `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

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
## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

