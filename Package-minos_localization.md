# Package — minos_localization

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Le package `minos_localization` lance le nœud `ekf_filter_node`, qui fusionne l’odométrie des roues et les mesures de l’IMU. Le nœud démarre automatiquement avec le bringup du robot réel ou de la simulation.

Pour tester le filtre séparément sur le robot réel, lancer la commande suivante dans un terminal où l’environnement ROS 2 de Minos est chargé.

```bash
ros2 launch minos_localization localization.launch.py use_sim_time:=false
```

## Entrées, sorties et sélection (`config/ekf.yaml`)

| Élément | Valeur |
|---|---|
| Fréquence / mode | 30 Hz, 2D (`two_d_mode: true`) |
| Repères | `world_frame: odom`, `base_link_frame: base_footprint` |
| `odom0: /odom` | vx, vy |
| `imu0: /imu/data` | yaw, vyaw (gravité retirée) |
| `odom1: /icp_odom` | vx, vy, vyaw — aucun producteur depuis le retrait de l’ICP ([État du code](Etat-du-code)) |
| Sorties | `/odometry/filtered`, `/accel/filtered`, TF `odom → base_footprint` |

Détails et covariances : [TF et odométrie](TF-et-odometrie).

## Vérifier le fonctionnement du filtre

Une fois le bringup lancé, ouvrir un deuxième terminal où l’environnement ROS 2 de Minos est chargé.

1. Vérifier que le nœud est actif. Dans la section `Subscribers`, repérer les topics `/odom` et `/imu/data`.

   ```bash
   ros2 node info /ekf_filter_node
   ```

2. Vérifier que l’odométrie filtrée est publiée. La fréquence affichée devrait être proche de 30 Hz. Appuyer sur `Ctrl+C` avant de passer à la commande suivante.

   ```bash
   ros2 topic hz /odometry/filtered
   ```

3. Vérifier que la transformation entre `odom` et `base_footprint` est disponible. La commande doit afficher une translation et une rotation.

   ```bash
   ros2 run tf2_ros tf2_echo odom base_footprint
   ```
<br>

---
<br>

← Page précédente - [minos_interfaces](Package-minos_interfaces) | Page suivante - [minos_navigation](Package-minos_navigation) →
