# Package — sllidar_ros2

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Pilote constructeur SLAMTEC avec son SDK C++ intégré. Il construit `sllidar_node` (acquisition) et `sllidar_client` (abonnement d’exemple au scan). Le projet Minos inclut le launch A2M12; les autres modèles disposent de launchs séparés.

```bash
ros2 launch sllidar_ros2 sllidar_a2m12_launch.py \
  serial_port:=/dev/ttyUSB0 serial_baudrate:=256000 frame_id:=lidar_link
```

Lancer cette commande sans deuxième instance du LiDAR dans le bringup. Les débits et modes sont propres aux modèles : ne pas choisir le launch d’un autre LiDAR pour résoudre une erreur USB.

## Interfaces

| Interface | Type | Usage |
|---|---|---|
| `scan` | LaserScan | Mesures 2D, frame configurable |
| `start_motor` | Empty | Demande de démarrage moteur du LiDAR |
| `stop_motor` | Empty | Demande d’arrêt moteur du LiDAR |

Le nœud crée son publisher avec une QoS de profondeur 10. Les consommateurs du graphe doivent offrir une combinaison compatible. Si le scan est absent, vérifier d’abord série/connexion et logs avant la configuration Nav2.

## Paramètres

Le C++ déclare `channel_type`, adresses/ports TCP et UDP, port et débit série, `frame_id`, `inverted`, `angle_compensate`, `scan_mode` et `scan_frequency`. Les défauts constructeur diffèrent des launchs spécifiques. Par exemple le C++ a un débit série par défaut de 1000000 et frame `laser_frame`, tandis que le launch A2M12 fournit 256000 et `lidar_link`.

Le launch A2M12 déclare `scan_mode=Sensitivity` mais ne l’inclut pas dans le dictionnaire des paramètres du Node. Pour sélectionner volontairement ce mode, corriger la transmission et vérifier la valeur effective, puis vérifier que le matériel le supporte.

## Launchs constructeur et maintenance

Les fichiers `view_sllidar_...` ouvrent également RViz; les variantes simples lancent le pilote. Les modèles A1, A2M7/M8/M12, A3, C1, S1/S1 TCP, S2/S2E, S3 et T1 sont représentés. Tous les fichiers présents sont répertoriés dans [Référence des launchs](Reference-launchs).

Conserver l’origine et la licence constructeur lors d’une mise à jour du dossier. Pour comparer avec l’amont, identifier d’abord la version livrée (`package.xml` annonce 1.0.1); l’archive ne fournit pas son commit upstream. Le SDK est déjà inclus, donc un téléchargement séparé ne fait pas partie du parcours de build décrit.

Pour une liaison série stable, préférer un chemin by-id ou des règles udev adaptées. Les scripts de règles du constructeur existent dans `scripts`, mais ne doivent pas être appliqués aveuglément à plusieurs adaptateurs partageant les mêmes IDs.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `depend` | `rclcpp` |
| `depend` | `std_srvs` |
| `depend` | `sensor_msgs` |

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `sllidar_a1_launch.py` | `ros2 launch sllidar_ros2 sllidar_a1_launch.py --show-args` |
| `sllidar_a2m12_launch.py` | `ros2 launch sllidar_ros2 sllidar_a2m12_launch.py --show-args` |
| `sllidar_a2m7_launch.py` | `ros2 launch sllidar_ros2 sllidar_a2m7_launch.py --show-args` |
| `sllidar_a2m8_launch.py` | `ros2 launch sllidar_ros2 sllidar_a2m8_launch.py --show-args` |
| `sllidar_a3_launch.py` | `ros2 launch sllidar_ros2 sllidar_a3_launch.py --show-args` |
| `sllidar_c1_launch.py` | `ros2 launch sllidar_ros2 sllidar_c1_launch.py --show-args` |
| `sllidar_s1_launch.py` | `ros2 launch sllidar_ros2 sllidar_s1_launch.py --show-args` |
| `sllidar_s1_tcp_launch.py` | `ros2 launch sllidar_ros2 sllidar_s1_tcp_launch.py --show-args` |
| `sllidar_s2_launch.py` | `ros2 launch sllidar_ros2 sllidar_s2_launch.py --show-args` |
| `sllidar_s2e_launch.py` | `ros2 launch sllidar_ros2 sllidar_s2e_launch.py --show-args` |
| `sllidar_s3_launch.py` | `ros2 launch sllidar_ros2 sllidar_s3_launch.py --show-args` |
| `sllidar_t1_launch.py` | `ros2 launch sllidar_ros2 sllidar_t1_launch.py --show-args` |
| `view_sllidar_a1_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_a1_launch.py --show-args` |
| `view_sllidar_a2m12_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_a2m12_launch.py --show-args` |
| `view_sllidar_a2m7_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_a2m7_launch.py --show-args` |
| `view_sllidar_a2m8_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_a2m8_launch.py --show-args` |
| `view_sllidar_a3_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_a3_launch.py --show-args` |
| `view_sllidar_c1_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_c1_launch.py --show-args` |
| `view_sllidar_s1_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_s1_launch.py --show-args` |
| `view_sllidar_s1_tcp_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_s1_tcp_launch.py --show-args` |
| `view_sllidar_s2_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_s2_launch.py --show-args` |
| `view_sllidar_s2e_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_s2e_launch.py --show-args` |
| `view_sllidar_s3_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_s3_launch.py --show-args` |
| `view_sllidar_t1_launch.py` | `ros2 launch sllidar_ros2 view_sllidar_t1_launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/sllidar_ros2/CMakeLists.txt` | Installation / compilation |
| `src/sllidar_ros2/launch/sllidar_a1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_a2m12_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_a2m7_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_a2m8_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_a3_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_c1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_s1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_s1_tcp_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_s2_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_s2e_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_s3_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/sllidar_t1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_a1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_a2m12_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_a2m7_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_a2m8_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_a3_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_c1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_s1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_s1_tcp_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_s2_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_s2e_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_s3_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/launch/view_sllidar_t1_launch.py` | Composition, arguments, remappings |
| `src/sllidar_ros2/package.xml` | Manifeste et dépendances déclarées |
| `src/sllidar_ros2/rviz/sllidar_ros2.rviz` | Implémentation ou ressource |
| `src/sllidar_ros2/src/sllidar_client.cpp` | Implémentation ou ressource |
| `src/sllidar_ros2/src/sllidar_node.cpp` | Implémentation ou ressource |
