# Simulation Gazebo — procédure pas à pas

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## 1. Préparer le terminal

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
source install/setup.bash
```

Vérifier les [dépendances et API Gazebo](Installation-Minos). Fermer les anciennes instances de la même simulation pour éviter plusieurs `/clock`, modèles ou publishers sur les mêmes topics.

## 2. Lancer l’infrastructure seule

```bash
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false rtabmap:=false main_rviz:=false teleop:=false
```

Attendu : serveur Gazebo, client graphique, modèle `minos`, robot_state_publisher, bridge, EKF et une instance du mux (`twist_mux=true` par défaut). Dans ce mode, `/map` et `map → odom` ne sont pas attendus. **`main_rviz`** est le véritable argument du bringup simulation; `rviz:=false` ne remplace pas cet interrupteur.

Le modèle est inséré à `x=1.0`, `y=-0.5`, `z=0.65`, `yaw=0`. Ces positions sont codées dans `minos_description/display.launch.py`, pas exposées comme arguments du bringup. Laisser le robot retomber et s’assurer que la simulation est en lecture; une simulation en pause ne fait pas progresser les timers utilisant son horloge.

## 3. Vérifier les capteurs et TF

Dans un autre terminal sourcé :

```bash
ros2 topic echo /clock --once
ros2 topic hz /scan
ros2 topic hz /imu/data
ros2 topic hz /odom
ros2 topic hz /odometry/filtered
ros2 run tf2_ros tf2_echo odom base_footprint
```

Les fréquences nominales configurées sont 10 Hz pour le LiDAR, 100 Hz pour l’IMU et 30 Hz pour l’EKF. La caméra est à 5 Hz. Les fréquences mesurées dépendent de la vitesse réelle de simulation et de la charge de rendu. Utiliser `ros2 topic info TOPIC --verbose` pour examiner les types et QoS en cas de silence.

## 4. Déplacer le modèle au clavier

```bash
ros2 run minos_hardware key_controller
```

Ce programme choisit `/cmd_vel` lorsqu’il détecte un publisher sur `/clock`, ce qui permet de piloter Gazebo sans mux. `W/S` changent la vitesse linéaire; `A/D` la rotation; **Espace arrête les deux axes**. Les consignes restent mémorisées quand on relâche la touche. Les limites codées sont maintenant 0,25 m/s et 0,3 rad/s. Garder le terminal sélectionné.

Ne pas démarrer en même temps une autre source publiant sur `/cmd_vel`. En environnement partagé avec un vrai robot, utiliser des domaines ROS distincts : le choix automatique par présence de `/clock` peut sinon viser la mauvaise chaîne de commande.

## 5. Lancer le SLAM et RViz

Après validation, arrêter le bringup précédent avec `Ctrl+C`, puis :

```bash
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false rtabmap:=true main_rviz:=true teleop:=false
```

Lancer le clavier séparément. Se déplacer lentement, vérifier la superposition du scan et de la carte, puis visiter des zones déjà vues pour tester les fermetures de boucle. Voir [SLAM](SLAM-et-cartes) et [RViz](Visualisation).

Pour afficher aussi l’interface RTAB-Map, ajouter `rtabmap_viz:=true`. Le paramètre `main_rviz` contrôle le RViz principal; la variante caméra ne crée pas de second RViz dans son bloc actif.

## 6. Activer Nav2 après validation du circuit

Le mux est désormais lancé directement par le bringup; la sortie surveillée est `/cmd_vel_nav_safe`. Après validation du SLAM/ICP, le lancement complet est :

```bash
ros2 launch minos_bringup sim.launch.py world:=office teleop:=false
```

Ne pas lancer de mux séparé avec `twist_mux=true`. Garder `teleop=false` évite le deuxième mux encore créé par la téléop complète. Si une manette est nécessaire, lancer `joystick.launch.py use_sim_time:=true` séparément.

Arrêter le clavier Minos avant un essai Nav2, car il publie directement `/cmd_vel` en simulation. Vérifier `/cmd_vel_nav`, `/cmd_vel_smoothed`, `/cmd_vel_nav_safe`, puis `/cmd_vel`. [Navigation](Navigation).

## 7. Changer de monde

Valeurs présentes : `office`, `my_world`, `box_medium`, `box_large`, `world`. Pour `world`, le fichier `world.sdf` contient un monde nommé `my_world`, alors que le spawn reçoit `world`; cette combinaison nécessite une correction du nom interne ou du launch. Utiliser les quatre autres noms cohérents pour commencer.

`world:=office` est un nom sans extension, ni chemin absolu. La résolution actuelle construit `<share>/world/<world>.sdf`. [Détails et ajout d’un monde](Mondes-et-modele).

## Arrêter et conserver le travail

Arrêter la commande manuelle, puis les clients de navigation, puis les launchs avec `Ctrl+C`. Laisser RTAB-Map fermer sa base avant de la copier. Ne pas supprimer le dossier `maps` lors d’un nettoyage de build. [Sauvegardes](SLAM-et-cartes).

## ICP et bases cartographiques

Avec `rtabmap=true`, `rtabmap_cam.launch.py` démarre aussi `icp_odometry`; `/icp_odom` entre dans l’EKF. Sans RTAB inclus, cet ICP n’est pas créé. Les images alimentent le SLAM et l’odométrie visuelle reste désactivée. [Caméra et ICP](Camera-et-ICP).

Aucune `.db` n’est livrée. Le premier lancement de cartographie crée une base; `localization=true` nécessite une session sauvegardée. [Cartes](SLAM-et-cartes).
