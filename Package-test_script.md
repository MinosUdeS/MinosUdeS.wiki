# Package — test_script

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Outils de diagnostic de l’IMU et de comparaison de sorties EKF. Le package ne s’appelle pas « tests du robot » au sens de validation automatique : il installe deux exécutables manuels et plusieurs fonctions statistiques Python.

## Quaternion vers angles

L’exécutable conserve la faute d’orthographe du nom source :

```bash
ros2 run test_script quaternion_2_eueler
```

Il lit `/imu/data` et publie `/euler_angle` en `geometry_msgs/Point`, avec x=roll, y=pitch, z=yaw **en degrés**. Ce type n’a pas de header; il ne remplace pas un topic de pose pour la navigation.

## Comparaisons EKF

```bash
ros2 run test_script ekf_residue_tester --ros-args \
  -p read_topics:=true -p stats_var:=yaw
```

`read_topics` vaut false par défaut : le programme peut être lancé sans enregistrer de résidus tant que ce paramètre n’est pas activé. Il compare `/odometry/filtered`, `/accel/filtered`, `/imu/data` et `/odom` pour x/y/yaw, vitesses et accélérations. Il accepte un écart de stamps inférieur à **0,01 s (10 ms)**, malgré un commentaire disant 1 ms.

Après un nombre suffisant d’échantillons :

```bash
ros2 service call /get_stats std_srvs/srv/Empty '{}'
```

Le script calcule un test t à un échantillon et une comparaison de variances à partir de fenêtres Welford et d’un bruit de référence généré. NumPy et SciPy sont effectivement utilisés. Statsmodels est déclaré dans le manifeste mais ses imports sont commentés.

## Interprétation et limites

Les différences mesure/sortie ne sont pas les innovations internes prédites du filtre avec leur matrice d’innovation. L’orientation yaw est convertie en degrés tandis que les vitesses angulaires restent en rad/s. La différence de yaw ne déroule pas automatiquement le passage ±180°. Les souscriptions ne forment pas un synchroniseur dédié et les mêmes valeurs peuvent être réutilisées dans plusieurs callbacks.

Les objets de messages sont initialisés même avant la première mesure; le test `is not None` ne prouve pas qu’une entrée valide est arrivée. Les données sont gardées en listes sans borne et des statistiques peuvent être demandées avant qu’il y ait suffisamment d’échantillons. Utiliser un essai court, examiner les données et traiter ces sorties comme des indicateurs exploratoires.

`generate_noise.py`, `welford.py` et `ekf_valid.py` sont des bibliothèques internes, pas des exécutables ROS supplémentaires. Pour un diagnostic reproductible, conserver le bag, les paramètres et le scénario physique de l’essai.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `rclpy` |
| `test_depend` | `ament_copyright` |
| `test_depend` | `ament_flake8` |
| `test_depend` | `ament_pep257` |
| `test_depend` | `python3-pytest` |
| `exec_depend` | `sensor_msgs` |
| `exec_depend` | `geometry_msgs` |
| `exec_depend` | `tf_transformations` |
| `exec_depend` | `python3-statsmodels` |

## Exécutables installés ou déclarés

| Commande | Module ciblé | Présence du module source |
|---|---|---|
| `ros2 run test_script quaternion_2_eueler` | `test_script.quaternion_2_eueler:main` | Présent; imports/exécution à vérifier |
| `ros2 run test_script ekf_residue_tester` | `test_script.ekf_residue_tester:main` | Présent; imports/exécution à vérifier |

## Launchs présents

Aucun launch propre dans ce package.

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

| Sens | Type dans le code | Nom dans le code | Source |
|---|---|---|---|
| Souscription | `Odometry` | `/odometry/filtered` | `src/test_script/test_script/ekf_residue_tester.py:53` |
| Souscription | `AccelWithCovarianceStamped` | `/accel/filtered` | `src/test_script/test_script/ekf_residue_tester.py:54` |
| Souscription | `Imu` | `/imu/data` | `src/test_script/test_script/ekf_residue_tester.py:55` |
| Souscription | `Odometry` | `/odom` | `src/test_script/test_script/ekf_residue_tester.py:56` |
| Serveur service | `Empty` | `get_stats` | `src/test_script/test_script/ekf_residue_tester.py:58` |
| Publication | `Point` | `euler_angle` | `src/test_script/test_script/quaternion_2_eueler.py:35` |
| Souscription | `Imu` | `/imu/data` | `src/test_script/test_script/quaternion_2_eueler.py:37` |

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/test_script/package.xml` | Manifeste et dépendances déclarées |
| `src/test_script/setup.cfg` | Configuration |
| `src/test_script/setup.py` | Installation / compilation |
| `src/test_script/test_script/__init__.py` | Implémentation ou ressource |
| `src/test_script/test_script/ekf_residue_tester.py` | Implémentation ou ressource |
| `src/test_script/test_script/ekf_valid.py` | Implémentation ou ressource |
| `src/test_script/test_script/generate_noise.py` | Implémentation ou ressource |
| `src/test_script/test_script/quaternion_2_eueler.py` | Implémentation ou ressource |
| `src/test_script/test_script/welford.py` | Implémentation ou ressource |
