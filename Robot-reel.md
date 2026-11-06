# Robot réel — démarrage et validation

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Conditions de départ

Avoir terminé [l’installation](Installation-Minos) et [la préparation réseau/matériel](Reseau-et-materiel). Pour les premières vérifications, maintenir les roues hors contact avec le sol ou utiliser la méthode de mise en service prévue pour la plateforme; identifier l’arrêt matériel. Cela permet de vérifier les signes des moteurs sans déplacer la plateforme.

Vérifier les verrous ROS, les retours moteurs et le comportement de la machine d’états avant les déplacements. Le programme PLC n’est pas inclus dans l’archive; sa validation fait partie de la mise en service de la plateforme.

## 1. Démarrer les capteurs et l’estimation

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch minos_bringup robot.launch.py \
  navigation:=false rtabmap:=false teleop:=false rviz:=false
```

Cette commande conserve les pilotes, le hardware, le modèle, l’EKF et le mux. Elle désactive explicitement le SLAM et l’ICP inclus dans son launch : contrairement à un ancien README, **`rtabmap` vaut `true` par défaut dans le launch actuel**.

Pour inspecter uniquement les pilotes sans ouvrir les sockets PLC, ajouter `hardware:=false`. L’EKF démarre tout de même, mais ne fournira pas nécessairement d’odométrie utile sans `/odom`. Ne pas interpréter ce mode comme un bringup complet de déplacement.

## 2. Examiner les données

```bash
ros2 topic list -t
ros2 topic hz /motor_left_state
ros2 topic hz /motor_right_state
ros2 topic echo /motor_left_state --once
ros2 topic echo /motor_right_state --once
ros2 topic hz /odom
ros2 topic hz /imu/data
ros2 topic hz /scan
ros2 topic hz /camera/camera/color/image_raw
ros2 topic echo /plc_state --once --qos-durability transient_local
```

Les frames moteur doivent être actualisées par le PLC. La publication `/odom` à 100 Hz n’est **pas** une preuve que les retours moteur sont frais : le rejet des états anciens est commenté. Examiner les stamps des deux retours et la réception TCP. Les conversions, signes et unités sont détaillés dans [le protocole](Protocole-PLC).

## 3. Valider les repères et signes

```bash
ros2 run tf2_ros tf2_echo odom base_footprint
ros2 run tf2_ros tf2_echo base_footprint lidar_link
ros2 run tf2_ros tf2_echo base_footprint imu_link
ros2 topic echo /joint_states --once
```

En tournant les roues selon la procédure de mise en service, vérifier que les deux vitesses positives correspondent à l’avance, puis qu’une rotation physique antihoraire produit un `angular.z` positif. Vérifier l’orientation réelle de l’IMU et la gravité. Les poses capteurs de `sensors_sim.yaml` sont actuellement aussi utilisées pour le réel; elles doivent correspondre au montage mesuré.

## 4. Tester le contrôle manuel

Après vérification du PLC et des verrous, dans un terminal séparé :

```bash
ros2 run minos_hardware key_controller
```

Le clavier publie `/manuel_active=true` avec durabilité transient local; la machine d’états peut alors passer de `Start` à `Manuel`. `P` demande aussi `Manuel`. Vérifier l’état **accepté**, et pas seulement la requête :

```bash
ros2 topic echo /robot_state
ros2 topic echo /minos/state_info --qos-durability transient_local
```

Le passage de vitesse exige un mode autorisé **et** `/plc_state == 'Start'`. La séquence de handshake PLC doit être validée : la machine ROS transmet le code 3 pour les modes actifs, tandis que le retour PLC 3 est traduit en `Idle`, qui n’autorise pas le passage des vitesses dans le callback actuel. [Détails](Commande-et-etats).

Le clavier conserve la consigne; Espace la remet à zéro. Ne pas laisser le robot avancer en supposant que relâcher `W` arrête la commande. Pour des essais à petite vitesse, l’outil standard peut être utilisé avec remapping et paramètres explicites, après validation de la sélection manuelle :

```bash
ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args \
  -r cmd_vel:=/cmd_vel_teleop -p speed:=0.1 -p turn:=0.2
```

Cet outil n’envoie pas les requêtes de mode propres à Minos; le panneau ou la machine d’états doit déjà autoriser le mode manuel.

## 5. Visualiser depuis un autre terminal ou ordinateur

```bash
ros2 launch minos_bringup rviz.launch.py use_sim_time:=false
```

Sans RTAB-Map, choisir `odom` comme Fixed Frame. Avec le SLAM, choisir `map`. Le launch RViz construit aussi `/voxel_cloud`; il ne l’ajoute pas à la base SLAM réelle à lui seul.

## 6. Passer au SLAM puis à Nav2

Arrêter le premier bringup proprement, puis relancer avec `rtabmap:=true` et `navigation:=false` pour construire la carte. Avec le nouveau profil, vérifier également `/icp_odom` et sa fusion EKF. Après validation des TF, de la carte, du circuit de vitesse et des arrêts, ajouter `navigation:=true`. Ne pas démarrer une deuxième instance entière de `robot.launch.py` par-dessus la première.

Consulter [SLAM](SLAM-et-cartes), [Localisation](Localisation) et [Navigation](Navigation) pour les commandes complètes.

## Profil caméra, ICP et vitesses de cette version

`robot.launch.py` inclut maintenant `rtabmap_cam.launch.py` : images RealSense + scan, `visual_odometry=false`, `icp_odometry=true`. Le SLAM lit `/odometry/filtered`, tandis que l’ICP publie `/icp_odom` pour l’EKF sans TF propre.

`camera=false` coupe seulement le pilote; cela ne sélectionne pas la variante SLAM sans caméra. Suivre [le profil LiDAR seul](Camera-et-ICP) si c’est le mode souhaité. Les autres règles de surveillance matérielle restent à valider.

Le clavier est maintenant limité à ±0,25 m/s et ±0,3 rad/s; il conserve la dernière consigne. Les modes actuels sont Start, Manuel, Autonome, Stop, Arret_Urgence. Suiveur a été retiré. Aucune base réelle n’est fournie par le ZIP.
