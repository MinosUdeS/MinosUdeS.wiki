# Se localiser dans une carte enregistrée

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Deux estimations complémentaires

L’EKF `minos_localization` estime le mouvement dans `odom` et continue de fonctionner en mode cartographie comme en mode localisation. RTAB-Map situe cette estimation dans `map` à l’aide de la base enregistrée. `localization:=true` du bringup règle le second rôle.

Dans les launchs locaux, ce mode donne `Mem/IncrementalMemory='false'` et `Mem/InitWMWithAllNodes='true'`. L’objectif est de réutiliser la carte au lieu d’en ajouter continuellement de nouveaux nœuds.

## Simulation

```bash
test -s "$HOME/Minos/src/minos_navigation/maps/bureau_essai_01.db"
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false localization:=true \
  database_path:="$HOME/Minos/src/minos_navigation/maps/bureau_essai_01.db"
```

Employer le monde et les extrinsèques qui ont servi à la cartographie. Une carte de simulation ne représente pas automatiquement le lieu réel.

## Robot réel

```bash
test -s "$HOME/Minos/src/minos_navigation/maps/labo_reel_01.db"
ros2 launch minos_bringup robot.launch.py \
  navigation:=false rtabmap:=true rviz:=true localization:=true \
  database_path:="$HOME/Minos/src/minos_navigation/maps/labo_reel_01.db"
```

Attendre la localisation et vérifier le scan sur la carte avant d’activer la navigation. Une carte visible ne suffit pas : elle peut être chargée alors que la pose actuelle est erronée.

## Fournir une pose initiale

Le bringup accepte une chaîne `x y z roll pitch yaw`. Exemple si la pose de départ **mesurée dans cette carte** est (1 m, −0,5 m, yaw 0) :

```bash
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false localization:=true \
  database_path:="$HOME/Minos/src/minos_navigation/maps/bureau_essai_01.db" \
  initial_pose:='1.0 -0.5 0.0 0.0 0.0 0.0'
```

La pose est exprimée dans `map`, pas nécessairement dans les coordonnées brutes du monde Gazebo. La valeur ci-dessus est un exemple, même si le spawn Gazebo a aussi x=1 et y=−0,5. Le frame map dépend de la session de cartographie. Les angles sont en radians.

## Vérifications

```bash
ros2 param get /rtabmap database_path
ros2 param get /rtabmap Mem/IncrementalMemory
ros2 run tf2_ros tf2_echo map base_footprint
ros2 topic hz /map
```

Dans RViz, mettre `Fixed Frame=map`. Vérifier que les murs du scan se superposent à la carte et restent fixes quand le robot bouge. Les corrections `map → odom` sont normales lorsqu’elles corrigent une dérive; des sauts répétés importants appellent un diagnostic.

## AMCL et map_server

Le YAML Nav2 contient une section `amcl`, mais le launch principal ne lance pas AMCL. Les anciens launchs AMCL du dossier `minos_simulation_nav2` ne sont pas installables en l’état. Si l’équipe veut un parcours AMCL, il faut assembler un map_server, AMCL, leurs lifecycle managers et le fichier YAML de carte, puis **désactiver le publisher `map → odom` de RTAB-Map**. Ce parcours est une évolution distincte, pas une option déjà opérationnelle du bringup fourni.

## Préparer la base dans cette livraison

`src(2).zip` ne contient aucune base `.db`. Avant les commandes de cette page, vérifier le fichier choisi, par exemple :

```bash
test -s "$HOME/Minos/src/minos_navigation/maps/bureau_essai_01.db"
```

Cette vérification doit réussir; sinon créer une carte ou restaurer sa sauvegarde. Un fichier créé vide par SQLite n’est pas une carte exploitable. Le profil de caméra et les topics doivent correspondre au parcours retenu; les deux bringups utilisent maintenant RGB-D et ICP par défaut. [Modes caméra](Camera-et-ICP).
