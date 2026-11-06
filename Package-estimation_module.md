# Package — estimation_module

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle et statut

Ancien package d’expérimentation de l’estimation, distinct de `minos_localization`. Il contient un autre YAML EKF, un TF IMU statique et deux scripts de génération/mesure. Il n’est pas appelé par le bringup principal.

## Fichiers et fonctions

| Élément | Fonction prévue | État dans l’archive |
|---|---|---|
| `ekf.launch.py` | Lancer robot_localization avec cet ancien YAML | Autre base et topic IMU |
| `tf_publisher.launch.py` | TF `base_link → imu_link`, z=0,62 m | Conflit si Xacro courant présent |
| `pass_through_ekf` | Générer des sorties filtrées synthétiques | Outil de test incomplet |
| `covariance` | Comparer des mesures à des références | Plusieurs erreurs d’exécution |

L’ancien EKF utilise `base_link` et `/imu_data`, alors que le parcours principal utilise `base_footprint` et `/imu/data`. Ne pas lancer les deux filtres avec la même sortie et autorité TF.

## Générateur synthétique

`pass_through_ekf` publie à 2 Hz `/odometry/filtered` et `/accel/filtered` à partir de paramètres x, y, yaw, vx, vy, d_yaw, ax, ay. Les valeurs par défaut sont majoritairement 5 et yaw=90. `quaternion_from_euler` attend des radians; cette valeur ne signifie donc pas automatiquement 90 degrés.

Le générateur ne remplit pas les headers/frame IDs et stamps comme une vraie source. Il affecte deux fois `linear.x` depuis ax et n’utilise pas ay pour `linear.y`. À corriger avant un usage de validation temporelle. L’exécuter dans un domaine d’essai ou remapper ses topics, car il produit des noms identiques à ceux du vrai EKF.

## Script de covariance

Le fichier comporte `from sensors_msgs.msg import IMU`, `Odomtery` non défini et des méthodes de publication sans `self`. Il échoue malgré une syntaxe Python valide. Ajouter un package avec un nom ressemblant à l’import ne corrige pas ces fautes.

Les sorties prévues `/covariance/pose`, `/covariance/twist`, `/covariance/accel` utilisent des types Pose/Twist/Accel, et non les matrices standard d’Odometry. Cette convention doit être expliquée si le script est remis en service.

## Réutilisation

Identifier la question de mesure, corriger les unités et timestamps, isoler les topics synthétiques puis comparer des références connues. Pour l’exploitation de Minos, utiliser le package principal [minos_localization](Package-minos_localization). L’archive historique reste utile pour retrouver des essais, pas comme deuxième chaîne d’estimation à démarrer en parallèle.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `test_depend` | `ament_copyright` |
| `test_depend` | `ament_flake8` |
| `test_depend` | `ament_pep257` |
| `test_depend` | `python3-pytest` |
| `exec_depend` | `robot_localization` |
| `depend` | `nav_msgs` |
| `depend` | `sensor_msgs` |

## Exécutables installés ou déclarés

| Commande | Module ciblé | Présence du module source |
|---|---|---|
| `ros2 run estimation_module covariance` | `estimation_module.covariance_matrix_test:main` | Présent; imports/exécution à vérifier |
| `ros2 run estimation_module pass_through_ekf` | `estimation_module.pass_through_ekf:main` | Présent; imports/exécution à vérifier |

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `ekf.launch.py` | `ros2 launch estimation_module ekf.launch.py --show-args` |
| `tf_publisher.launch.py` | `ros2 launch estimation_module tf_publisher.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

| Sens | Type dans le code | Nom dans le code | Source |
|---|---|---|---|
| Publication | `Pose` | `/covariance/pose` | `src/estimation_module/estimation_module/covariance_matrix_test.py:66` |
| Publication | `Twist` | `/covariance/twist` | `src/estimation_module/estimation_module/covariance_matrix_test.py:67` |
| Publication | `Accel` | `/covariance/accel` | `src/estimation_module/estimation_module/covariance_matrix_test.py:68` |
| Souscription | `Odometry` | `/odometry/filtered` | `src/estimation_module/estimation_module/covariance_matrix_test.py:70` |
| Souscription | `AccelWithCovarianceStamped` | `/accel/filtered` | `src/estimation_module/estimation_module/covariance_matrix_test.py:71` |
| Souscription | `IMU` | `/imu_data` | `src/estimation_module/estimation_module/covariance_matrix_test.py:72` |
| Souscription | `Odomtery` | `/odom` | `src/estimation_module/estimation_module/covariance_matrix_test.py:73` |
| Publication | `Odometry` | `/odometry/filtered` | `src/estimation_module/estimation_module/pass_through_ekf.py:23` |
| Publication | `AccelWithCovarianceStamped` | `/accel/filtered` | `src/estimation_module/estimation_module/pass_through_ekf.py:24` |

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/estimation_module/config/ekf.yaml` | Configuration |
| `src/estimation_module/estimation_module/__init__.py` | Implémentation ou ressource |
| `src/estimation_module/estimation_module/covariance_matrix_test.py` | Implémentation ou ressource |
| `src/estimation_module/estimation_module/pass_through_ekf.py` | Implémentation ou ressource |
| `src/estimation_module/launch/ekf.launch.py` | Composition, arguments, remappings |
| `src/estimation_module/launch/tf_publisher.launch.py` | Composition, arguments, remappings |
| `src/estimation_module/package.xml` | Manifeste et dépendances déclarées |
| `src/estimation_module/setup.cfg` | Configuration |
| `src/estimation_module/setup.py` | Installation / compilation |
