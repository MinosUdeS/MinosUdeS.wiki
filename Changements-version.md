# Changements entre les deux archives Minos

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Référence de cette mise à jour

Comparaison des octets de `src(1).zip` et `src(2).zip`, sans supposer une branche Git. Le nouveau ZIP contient **374 fichiers** : **358 inchangés, 16 modifiés, aucun ajouté et un supprimé**. Les 15 packages avec manifeste restent les mêmes.

Le fichier supprimé est `src/minos_navigation/maps/minos_sim_office.db`. Aucune base `.db` n’est fournie dans la nouvelle archive. Une cartographie crée une nouvelle base; une localisation nécessite une base construite ou restaurée auparavant.

## Changements fonctionnels

| Domaine | Ancienne archive | Nouvelle archive |
|---|---|---|
| Joystick | Recherche le share `teleop` | Recherche `minos_teleop` |
| Mux simulation | Dépend de la téléop | Inclus directement, argument `twist_mux=true` |
| Sortie collision monitor | `/cmd_vel_nav`, déjà utilisé en entrée du smoother | `/cmd_vel_nav_safe`, écouté par les deux YAML mux |
| Contrôleur Nav2 | Odométrie non fixée dans sa section | `odom_topic=/odometry/filtered` |
| SLAM réel | Variante sans caméra | `rtabmap_cam.launch.py` avec topics RealSense |
| ICP | Désactivé par les parents | Activé dans les deux bringups |
| Sortie ICP | Risque de partager le topic d’odométrie | `/icp_odom` séparé; pas de TF; frame `icp_odom` |
| EKF | Roues et IMU | Ajout des vitesses ICP en `odom1`; clés IMU corrigées |
| Clavier | 0,6 m/s et 0,8 rad/s | 0,25 m/s et 0,3 rad/s |
| Modes | Suiveur présent | Suiveur retiré de machine/PLC/clavier/panneau |
| IMU Combo | Ordre du quaternion et accélérations à reprendre | Ordre w/x/y/z corrigé, conversion g → m/s² |
| IMU covariance | Matrices remplies partout à 0,1 | Diagonales 0,1; hors diagonales zéro |
| IMU publication | Peut publier après une lecture sans mise à jour utile | Publication conditionnée à un paquet IMU et une norme quaternion acceptable |
| Panneau RViz | Manuel orange, Stop gris | Manuel violet, Stop orange; zones de texte agrandies |

## Fichiers modifiés

- `src/imu/src/tm_imu_node.cpp`
- `src/minos_bringup/config/twist_mux.yaml`
- `src/minos_bringup/launch/robot.launch.py`
- `src/minos_bringup/launch/sim.launch.py`
- `src/minos_bringup/launch/twist_mux.launch.py`
- `src/minos_hardware/minos_hardware/key_controller.py`
- `src/minos_hardware/minos_hardware/plc_com.py`
- `src/minos_hardware/minos_hardware/stateMach.py`
- `src/minos_localization/config/ekf.yaml`
- `src/minos_navigation/config/nav2_params.yaml`
- `src/minos_rtabmap/launch/rtabmap.launch.py`
- `src/minos_rtabmap/launch/rtabmap_cam.launch.py`
- `src/minos_rviz_panel/include/minos_rviz_panel/minos_panel.hpp`
- `src/minos_rviz_panel/src/minos_panel.cpp`
- `src/minos_teleop/config/twist_mux.yaml`
- `src/minos_teleop/launch/joystick.launch.py`

