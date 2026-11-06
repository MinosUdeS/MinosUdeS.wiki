# Simulation Gazebo — procédure pas à pas

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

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

Attendu : serveur Gazebo, client graphique, modèle `minos`, robot_state_publisher, bridge et EKF. Dans ce mode, `/map` et `map → odom` ne sont pas attendus. **`main_rviz`** est le véritable argument du bringup simulation; `rviz:=false` ne remplace pas cet interrupteur.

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

Ce programme choisit `/cmd_vel` lorsqu’il détecte un publisher sur `/clock`, ce qui permet de piloter Gazebo sans mux. `W/S` changent la vitesse linéaire; `A/D` la rotation; **Espace arrête les deux axes**. Les consignes restent mémorisées quand on relâche la touche. Les limites codées sont 0,6 m/s et 0,8 rad/s. Garder le terminal sélectionné.

Ne pas démarrer en même temps une autre source publiant sur `/cmd_vel`. En environnement partagé avec un vrai robot, utiliser des domaines ROS distincts : le choix automatique par présence de `/clock` peut sinon viser la mauvaise chaîne de commande.

## 5. Lancer le SLAM et RViz

Après validation, arrêter le bringup précédent avec `Ctrl+C`, puis :

```bash
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false rtabmap:=true main_rviz:=true teleop:=false
```

Lancer le clavier séparément. Se déplacer lentement, vérifier la superposition du scan et de la carte, puis visiter des zones déjà vues pour tester les fermetures de boucle. Voir [SLAM](SLAM-et-cartes) et [RViz](Visualisation).

Pour afficher aussi l’interface RTAB-Map, ajouter `rtabmap_viz:=true`. Le bringup désactive le RViz propre à RTAB-Map pour éviter une deuxième fenêtre RViz.

## 6. Activer Nav2 après correction du routage

Le lancement complet déclaré par le code est :

```bash
ros2 launch minos_bringup sim.launch.py world:=office
```

Cependant, **avec `teleop=false`, aucun mux ne relie la sortie `/cmd_vel_nav` de Nav2 au `/cmd_vel` du bridge**. Et `teleop=true` rencontre le package `teleop` absent. Effectuer [C01 à C04](Etat-du-code), puis démarrer une seule instance du mux en simulation :

```bash
ros2 launch minos_bringup twist_mux.launch.py use_sim_time:=true
```

Conserver `teleop:=false` si ce mux séparé est utilisé. Arrêter le clavier pendant la navigation : en simulation, il écrit directement sur `/cmd_vel` et contourne le mux. La page [Navigation](Navigation) donne les vérifications avant le premier objectif.

## 7. Changer de monde

Valeurs présentes : `office`, `my_world`, `box_medium`, `box_large`, `world`. Pour `world`, le fichier `world.sdf` contient un monde nommé `my_world`, alors que le spawn reçoit `world`; cette combinaison nécessite une correction du nom interne ou du launch. Utiliser les quatre autres noms cohérents pour commencer.

`world:=office` est un nom sans extension, ni chemin absolu. La résolution actuelle construit `<share>/world/<world>.sdf`. [Détails et ajout d’un monde](Mondes-et-modele).

## Arrêter et conserver le travail

Arrêter la commande manuelle, puis les clients de navigation, puis les launchs avec `Ctrl+C`. Laisser RTAB-Map fermer sa base avant de la copier. Ne pas supprimer le dossier `maps` lors d’un nettoyage de build. [Sauvegardes](SLAM-et-cartes).
