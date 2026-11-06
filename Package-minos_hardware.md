# Package — minos_hardware

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Regroupe la communication réelle avec le PLC, la machine d’états, l’intégration odométrique et le clavier Minos. `hardware.launch.py` démarre trois nœuds : `plc_com`, `state_machine`, `motor_to_odom`. Le clavier est lancé séparément dans un terminal interactif.

```bash
ros2 launch minos_hardware hardware.launch.py
```

Cette commande ouvre réellement les sockets TCP. Dans le parcours complet, ne pas la doubler : `robot.launch.py` l’inclut déjà si `hardware=true`.

## Nœuds

| Exécutable | Entrées | Sorties / effet |
|---|---|---|
| `plc_com` | `/cmd_vel_state_mach`, `/robot_state`, TCP 2005 | TCP 2000, états moteurs, `/plc_state` |
| `state_machine` | Commande mux, modes, retours PLC/moteurs, image, scan | Commande autorisée, état ROS, verrous, causes/refus |
| `motor_to_odom` | Deux `MotorState` | `/odom`, `/joint_states` à 100 Hz nominal |
| `key_controller` | Clavier, `/robot_state`, présence `/clock` | Twist et demandes de modes; limites 0,25 m/s et 0,3 rad/s |

Les noms ROS sont imposés par le launch; en lancement direct ils peuvent prendre le nom constructeur du nœud. Vérifier `ros2 node list` avant `ros2 param` ou `ros2 node info`.

## Constantes et unités

Dans `config/constants.py` : entraxe 0,334 m, rayon 0,04931 m, rapport 6, 14 paires de pôles, signe gauche −1, droit +1, drive droit 1 et gauche 2. Les IDs complets annoncés sont `0x2901` et `0x2902`, mais le code de réception publie les IDs livrés par le PLC sans les réécrire. Le chemin actif de transport reste TCP, même si le fichier contient aussi des constantes CAN.

`motor_to_odom` déclare seulement `odom_frame` et `base_frame`, respectivement `odom` et `base_footprint`. La géométrie est importée des constantes et ne se règle pas avec `ros2 param set`. Il intègre les vitesses et publie des joints à partir de cette intégration, pas à partir des positions entières reçues.

## Modes et clavier de cette version

Suiveur a été retiré de la machine, du mapping PLC et de la touche I. Les modes restants sont Start, Manuel, Autonome, Stop et Arret_Urgence. Le clavier garde son choix automatique de topic par `/clock` et ses consignes mémorisées.

## Validation et limites

Consulter [Protocole PLC](Protocole-PLC) pour les octets, facteurs et ports. Consulter [Commande et états](Commande-et-etats) pour les conditions d’autorisation. Les points les plus sensibles sont la fraîcheur moteur désactivée, le handshake PLC Start/Idle, les délais d’arrêt, le verrou d’urgence `_2` et l’absence d’un timeout de réception moteur dans la machine.

Le publisher d’urgence de `plc_com` n’est pas alimenté dans le traitement actif des frames. Le faux PLC fourni n’a pas d’entry point et son décodeur de consignes est obsolète (9 contre 12 octets). Son usage demande une correction préalable et un environnement isolé du PLC réel.

Pour valider, commencer par les sockets et retours de mesures, puis les unités/signes sans déplacement de la plateforme, ensuite l’état autorisé et les topics de vitesse de bout en bout. Un `/odom` rapide peut contenir des valeurs issues d’un retour figé; examiner les stamps moteurs.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_python` |
| `exec_depend` | `rclpy` |
| `exec_depend` | `geometry_msgs` |
| `exec_depend` | `nav_msgs` |
| `exec_depend` | `sensor_msgs` |
| `exec_depend` | `std_msgs` |
| `exec_depend` | [minos_interfaces](Package-minos_interfaces) |

## Exécutables installés ou déclarés

| Commande | Module ciblé | Présence du module source |
|---|---|---|
| `ros2 run minos_hardware plc_com` | `minos_hardware.plc_com:main` | Présent; imports/exécution à vérifier |
| `ros2 run minos_hardware motor_to_odom` | `minos_hardware.motor_to_odom:main` | Présent; imports/exécution à vérifier |
| `ros2 run minos_hardware state_machine` | `minos_hardware.stateMach:main` | Présent; imports/exécution à vérifier |
| `ros2 run minos_hardware key_controller` | `minos_hardware.key_controller:main` | Présent; imports/exécution à vérifier |

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `hardware.launch.py` | `ros2 launch minos_hardware hardware.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

| Sens | Type dans le code | Nom dans le code | Source |
|---|---|---|---|
| Publication | `Twist` | `/cmd_vel_teleop` | `src/minos_hardware/minos_hardware/key_controller.py:62` |
| Publication | `Twist` | `/cmd_vel` | `src/minos_hardware/minos_hardware/key_controller.py:63` |
| Publication | `String` | `/key_state` | `src/minos_hardware/minos_hardware/key_controller.py:64` |
| Publication | `Bool` | `/manuel_active` | `src/minos_hardware/minos_hardware/key_controller.py:70` |
| Souscription | `String` | `robot_state` | `src/minos_hardware/minos_hardware/key_controller.py:74` |
| Souscription | `MotorState` | `/motor_left_state` | `src/minos_hardware/minos_hardware/motor_to_odom.py:66` |
| Souscription | `MotorState` | `/motor_right_state` | `src/minos_hardware/minos_hardware/motor_to_odom.py:70` |
| Publication | `Odometry` | `/odom` | `src/minos_hardware/minos_hardware/motor_to_odom.py:74` |
| Publication | `JointState` | `/joint_states` | `src/minos_hardware/minos_hardware/motor_to_odom.py:76` |
| Publication | `Bool` | `emergency_stop` | `src/minos_hardware/minos_hardware/plc_com.py:76` |
| Publication | `MotorState` | `motor_left_state` | `src/minos_hardware/minos_hardware/plc_com.py:77` |
| Publication | `MotorState` | `motor_right_state` | `src/minos_hardware/minos_hardware/plc_com.py:78` |
| Publication | `String` | `plc_state` | `src/minos_hardware/minos_hardware/plc_com.py:85` |
| Souscription | `String` | `robot_state` | `src/minos_hardware/minos_hardware/plc_com.py:104` |
| Souscription | `Twist` | `/cmd_vel_state_mach` | `src/minos_hardware/minos_hardware/plc_com.py:106` |
| Publication | `String` | `robot_state` | `src/minos_hardware/minos_hardware/stateMach.py:25` |
| Publication | `Twist` | `cmd_vel_state_mach` | `src/minos_hardware/minos_hardware/stateMach.py:26` |
| Publication | `Bool` | `/emergency_stop_2` | `src/minos_hardware/minos_hardware/stateMach.py:27` |
| Publication | `Bool` | `/block_stop` | `src/minos_hardware/minos_hardware/stateMach.py:28` |
| Publication | `Bool` | `/block_autonome` | `src/minos_hardware/minos_hardware/stateMach.py:29` |
| Publication | `StateInfo` | `/minos/state_info` | `src/minos_hardware/minos_hardware/stateMach.py:34` |
| Souscription | `Bool` | `emergency_stop` | `src/minos_hardware/minos_hardware/stateMach.py:68` |
| Souscription | `String` | `plc_state` | `src/minos_hardware/minos_hardware/stateMach.py:80` |
| Souscription | `MotorState` | `motor_left_state` | `src/minos_hardware/minos_hardware/stateMach.py:86` |
| Souscription | `MotorState` | `motor_right_state` | `src/minos_hardware/minos_hardware/stateMach.py:92` |
| Souscription | `Image` | `/camera/camera/color/image_raw` | `src/minos_hardware/minos_hardware/stateMach.py:98` |
| Souscription | `LaserScan` | `/scan` | `src/minos_hardware/minos_hardware/stateMach.py:104` |
| Souscription | `Twist` | `/cmd_vel` | `src/minos_hardware/minos_hardware/stateMach.py:111` |
| Souscription | `Joy` | `/joy` | `src/minos_hardware/minos_hardware/stateMach.py:117` |
| Souscription | `String` | `/key_state` | `src/minos_hardware/minos_hardware/stateMach.py:123` |
| Souscription | `String` | `/minos/state_request` | `src/minos_hardware/minos_hardware/stateMach.py:130` |
| Souscription | `Bool` | `/manuel_active` | `src/minos_hardware/minos_hardware/stateMach.py:139` |

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_hardware/launch/hardware.launch.py` | Composition, arguments, remappings |
| `src/minos_hardware/minos_hardware/__init__.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/config/__init__.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/config/constants.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/fake_plc.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/key_controller.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/motor_to_odom.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/plc_com.py` | Implémentation ou ressource |
| `src/minos_hardware/minos_hardware/stateMach.py` | Implémentation ou ressource |
| `src/minos_hardware/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_hardware/setup.cfg` | Configuration |
| `src/minos_hardware/setup.py` | Installation / compilation |
