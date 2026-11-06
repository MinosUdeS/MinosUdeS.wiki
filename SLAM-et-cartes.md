# SLAM RTAB-Map, sauvegarde et nouvelles cartes

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Ce qui entre dans RTAB-Map

| Parcours | Entrées SLAM | Odométrie |
|---|---|---|
| Simulation par défaut | RGB, profondeur, CameraInfo, scan | EKF `/odometry/filtered`, fusion roues/ICP/IMU |
| Réel par défaut | RGB, profondeur alignée, CameraInfo RealSense, scan | Même circuit EKF avec `/icp_odom` |
| Réel LiDAR seul, launch séparé | Scan, sans abonnements caméra | Même sortie EKF; ICP optionnel |

Les deux bringups désactivent l’odométrie visuelle et activent l’odométrie ICP. Celle-ci publie `/icp_odom` pour l’EKF; le SLAM continue de lire `/odometry/filtered`. Cela ne désactive pas l’utilisation d’images pour la carte dans le parcours caméra. Le launch `rtabmap_cam`, maintenant choisi dans les deux bringups, demande `Reg/Strategy='2'` (visuel + ICP pour le recalage SLAM); la variante LiDAR seule ne fixe pas explicitement cette stratégie dans son dictionnaire SLAM actif. Inspecter les paramètres effectifs de la version installée avant un essai réel.

## Créer une carte de simulation identifiée

```bash
mkdir -p "$HOME/Minos/src/minos_navigation/maps"
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false teleop:=false \
  localization:=false \
  database_path:="$HOME/Minos/src/minos_navigation/maps/bureau_essai_01.db"
```

Lancer le clavier dans un autre terminal, explorer à vitesse modérée et revenir dans une zone déjà parcourue. `localization=false` autorise l’ajout de nœuds. Si le fichier existe, il peut être repris et étendu : cela ne signifie pas « carte vide ». Choisir un nouveau nom pour repartir sans écraser une base utile.

## Créer une carte réelle

```bash
ros2 launch minos_bringup robot.launch.py \
  navigation:=false rtabmap:=true teleop:=false rviz:=true \
  localization:=false \
  database_path:="$HOME/Minos/src/minos_navigation/maps/labo_reel_01.db"
```

Le parcours dépend de la validation préalable du hardware et des TF. Le profil réel par défaut utilise maintenant les images. `camera=false` ne change pas le launch SLAM choisi; suivre [le profil sans caméra](Camera-et-ICP) pour utiliser la variante LiDAR seule. Ce paramètre ne redéfinit pas non plus la politique de santé de la machine d’états.

## Vérifier que le SLAM traite réellement des données

```bash
ros2 node info /rtabmap
ros2 topic list -t
ros2 topic hz /map
ros2 run tf2_ros tf2_echo map odom
ros2 param get /rtabmap Mem/IncrementalMemory
ros2 param get /rtabmap Reg/Strategy
ros2 param get /rtabmap subscribe_depth
ros2 param get /rtabmap subscribe_scan
```

Le nom `/rtabmap` vient du nom et namespace vides des launchs locaux. Des publications annexes peuvent avoir des noms dépendant de la version RTAB-Map. Chercher `info`, `mapData` et les services dans le graphe au lieu de présumer que `/rtabmap/info` existe :

```bash
ros2 topic list -t | rg 'info|mapData|map_data|map'
ros2 service list -t | rg 'rtabmap|trigger_new_map|reset|pause|resume'
```

Le launch réel impose `log_level=warn`; l’absence de la ligne de statistiques INFO n’indique pas à elle seule que le SLAM s’est arrêté.

## Synchronisation caméra

Le launch déclare `approx_sync_max_interval=0.001` (1 ms), notamment pour des traitements RGB-D conditionnels, mais ne transmet pas explicitement ce champ au dictionnaire du nœud SLAM. La valeur déclarée ne garantit donc pas la fenêtre de synchronisation effective de `/rtabmap`. Lire les paramètres installés, les timestamps et les QoS avant de modifier un seuil; le reconstructeur de nuage du launch RViz possède encore sa propre limite de 1 ms. Le bringup ne propage pas explicitement tous les arguments RTAB-Map : un argument disponible dans le launch enfant n’est pas automatiquement une interface fiable du parent.

Avec `rtabmap_cam`, examiner également les thèmes réels des images :

```bash
ros2 topic hz /depth_camera/image_raw
ros2 topic hz /depth_camera/depth_image
ros2 topic info /depth_camera/camera_info --verbose
```

Pour le réel par défaut, utiliser `/camera/camera/color/image_raw`, `/camera/camera/aligned_depth_to_color/image_raw` et `/camera/camera/color/camera_info`. Vérifier également `/icp_odom` et la sortie EKF.

## Conserver la base 3D

Après arrêt propre de RTAB-Map, copier la base sous un nom de sauvegarde :

```bash
cp -a "$HOME/Minos/src/minos_navigation/maps/labo_reel_01.db" \
  "$HOME/Minos/src/minos_navigation/maps/labo_reel_01_sauvegarde.db"
```

Faire la copie lorsque le processus est fermé évite de copier une base SQLite en cours d’écriture. La base `.db` contient les données du graphe SLAM; ce n’est pas une simple image de carte.

## Exporter une carte 2D

Lorsque `/map` est publié :

```bash
mkdir -p "$HOME/Minos/maps_export"
ros2 run nav2_map_server map_saver_cli \
  -f "$HOME/Minos/maps_export/labo_reel_01" \
  --ros-args -r map:=/map
```

Attendu : fichier YAML et image de grille. Cela ne remplace pas la base RTAB-Map et ne rend pas le bringup actuel automatiquement AMCL-compatible. Le parcours principal recharge `.db` avec RTAB-Map, comme expliqué dans [Localisation](Localisation).

## Repartir, ouvrir une session ou reprendre

| Action | Effet | Méthode |
|---|---|---|
| Nouvelle base | Nouvelle carte indépendante | Nouveau `database_path` |
| Nouvelle session | Conserver les anciennes sessions dans la base | Service `trigger_new_map` s’il est exposé |
| Pause/reprise | Suspendre/reprendre le traitement | Services `pause` / `resume` |
| Reset | Effacer la carte selon la sémantique du service | Sauvegarder d’abord; inspecter le service |

La documentation amont récente place par exemple les services sous `/rtabmap/reset`. Leur emplacement et disponibilité doivent être confirmés avec `ros2 service list -t` sur la version installée. Exemples si ces noms et types apparaissent :

```bash
ros2 service call /rtabmap/trigger_new_map std_srvs/srv/Empty '{}'
ros2 service call /rtabmap/pause std_srvs/srv/Empty '{}'
ros2 service call /rtabmap/resume std_srvs/srv/Empty '{}'
```

L’option `args:='-d'` des launchs RTAB-Map signifie suppression de la base au démarrage; elle n’est pas utilisée dans les procédures courantes ci-dessus. Laisser une telle option dans un launch de production ferait perdre la carte attendue au redémarrage.

## Aucune base fournie dans le nouveau ZIP

La base `minos_sim_office.db` du premier ZIP a été retirée et aucune autre `.db` n’est incluse. Les noms ci-dessus sont des destinations de session, pas des fichiers préexistants. Pour localiser le robot, construire/restaurer d’abord une base avec le profil approprié, puis vérifier qu’elle est non vide avant `localization=true`.
