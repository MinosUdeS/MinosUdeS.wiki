# RViz, nuages de points et panneau Minos

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Lancer RViz

En réel :

```bash
ros2 launch minos_bringup rviz.launch.py use_sim_time:=false
```

Pour voir les images simulées avec un launch séparé :

```bash
ros2 launch minos_bringup rviz.launch.py use_sim_time:=true \
  rgb_topic:=/depth_camera/image_raw \
  depth_topic:=/depth_camera/depth_image \
  camera_info_topic:=/depth_camera/camera_info
```

Le bringup simulation fait déjà ces remappings quand `main_rviz=true`. Le bringup réel les fait quand `rviz=true`. Éviter les doubles instances inutiles.

## Choisir les displays

| Display | Réglage utile |
|---|---|
| Fixed Frame | `odom` pour hardware/EKF seul, `map` avec RTAB-Map |
| RobotModel | Topic `/robot_description` et meshes accessibles |
| TF | Examiner notamment `map`, `odom`, base et capteurs |
| LaserScan | `/scan`; adapter QoS au publisher |
| Map | `/map`; durabilité adaptée si la carte est latched |
| PointCloud2 | `/voxel_cloud` pour le nuage reconstruit depuis les images |
| Costmap | Topics des costmaps globale/locale Nav2 |
| Path | Chemins publiés par Nav2, à sélectionner depuis le graphe réel |

`point_cloud_xyzrgb` est lancé par le RViz du bringup avec `decimation=4`, `voxel_size=0.0` et une synchronisation approximative bornée à 1 ms. `/voxel_cloud` est un nuage issu des images courantes, pas nécessairement la carte 3D accumulée de RTAB-Map. Un RobotModel visible ne prouve pas que tous les capteurs ou la localisation sont valides.

## Panneau personnalisé

Dans RViz : **Panels → Add New Panel → `minos_rviz_panel/Minos interface`**. Si le panneau n’apparaît pas, vérifier la compilation du plugin et le sourcing de l’overlay dans le terminal ayant démarré RViz.

Le panneau :

- lit `/robot_state` pour afficher l’état réellement annoncé;
- publie des demandes String sur `/minos/state_request`;
- lit `/minos/state_info` avec QoS reliable/transient local pour les refus et causes d’urgence;
- signale un état périmé après 3 s et une requête sans confirmation après 3 s;
- laisse un refus visible environ 8 s.

Le panneau ne crée pas la machine d’états et ne pilote pas directement le PLC. En simulation, les boutons peuvent déclencher la démo qui écoute les requêtes, alors que le panneau ne reçoit pas de confirmation d’état, car la machine n’est pas dans le bringup simulation. C’est une limite de cette intégration.

## Modèle absent ou meshes manquants

Vérifier que `/robot_description` existe, que le Fixed Frame est connecté et que `ros2 pkg prefix --share minos_description` pointe vers la bonne installation. Le fichier installé vient du **sous-dossier Python** `minos_description/minos_description/description/...`; une autre copie existe à côté et peut être modifiée sans effet sur le modèle installé.

Ne pas démarrer `joint_state_publisher` ou sa GUI en parallèle des vrais `/joint_states` du hardware ou de Gazebo pour « réparer » des roues absentes. Identifier d’abord l’absence réelle de messages ou de noms de joints.

## Panneau et nouveaux topics

Le panneau actuel propose Start, Autonome, Manuel et Stop, avec une action d’urgence séparée. Suiveur a été retiré. Manuel est violet et Stop orange; les zones de transition et de cause sont plus hautes pour afficher les messages longs.

Pour l’estimation, comparer `/odom`, `/icp_odom` et `/odometry/filtered`; pour la commande, utiliser `/cmd_vel_nav_safe` comme sortie surveillée. Un frame ICP dans un message n’implique pas un TF ICP affichable. La carte 3D/nuage caméra et les mesures d’odométrie restent des objets différents.
