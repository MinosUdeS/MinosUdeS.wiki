# Dépannage par symptôme

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Installation et compilation

| Symptôme | Cause à examiner | Action |
|---|---|---|
| `ros2: command not found` | ROS non sourcé | `source /opt/ros/jazzy/setup.bash` |
| Package Minos introuvable | Overlay absent ou mauvais workspace | `source ~/Minos/install/setup.bash`, puis `ros2 pkg prefix NOM` |
| Package `teleop` introuvable | Ancienne copie installée ou mauvais overlay | Vérifier puis recompiler/sourcer la copie actuelle de `minos_teleop` |
| Package `tm_imu` inconnu mais dossier `imu` présent | Compilation/overlay | Utiliser le nom du manifeste `tm_imu` |
| rosdep bloque sur `numpy` ou `libqt5-widgets` | Clés du manifeste | Installer les équivalents et suivre [Installation](Installation-Minos) |
| Warning « already built in underlay » | Ancien overlay sourcé pendant le build | Compiler dans un shell ne chargeant que Jazzy, examiner les workspaces empilés |
| `GzServer`, `RosGzBridge` ou launch spawn absent | API `ros_gz` de la machine différente | Vérifier les imports et les versions avant de changer le code |
| `minos_description key_controller` ImportError | Entry point vers module absent | Utiliser `minos_hardware key_controller` |

## Gazebo

**Le monde s’ouvre, mais le robot n’apparaît pas.** Examiner le spawn, le nom interne `<world>`, `/robot_description` et les erreurs de résolution des meshes. `world:=world` est incohérent avec le nom interne `my_world` du fichier fourni. Ne pas passer un chemin `.sdf` au paramètre qui ajoute lui-même l’extension.

**Le robot est immobile en navigation.** Vérifier les goals et lifecycle, puis `/cmd_vel_nav`, `/cmd_vel_smoothed`, `/cmd_vel_nav_safe`, `/cmd_vel`. Le mux est maintenant inclus avec `twist_mux=true`; vérifier qu’il n’a pas été désactivé, doublé par la téléop ou concurrencé par le clavier direct.

**Les timers/odométries ne progressent pas.** Vérifier le bouton Play, `/clock` et `use_sim_time`. Une GUI ouverte n’implique pas que la simulation s’écoule. Une machine réelle avec téléop forcée en temps simulé peut présenter un autre problème d’horloge.

**Pas d’images ou pas de scan GPU.** Confirmer le rendu, les plugins capteurs du monde et les topics Gazebo avant de régler RTAB-Map. Le bridge ne crée pas une donnée que le simulateur ne publie pas. Le rendu logiciel peut aider au diagnostic mais dégrader fortement la vitesse de simulation.

## PLC et robot réel

**`Cannot assign requested address`.** `plc_com` tente un bind sur 192.168.0.2. Vérifier que cette adresse est locale avec `ip -br addr`. Changer l’IP distante dans le PLC ne corrige pas l’absence d’une IP locale.

**`Address already in use`.** Rechercher le processus avec `ss -ltnp`. Arrêter proprement l’instance en trop; ne pas multiplier les launchs en espérant réinitialiser le port.

**Sockets ouvertes mais pas de retours moteur.** Vérifier les connexions établies des deux ports, la taille de frame de 21 octets, le programme PLC et l’ordre des champs. Les messages de log ont des numéros de ports inversés.

**`/cmd_vel` reçoit une commande mais le robot ne bouge pas.** Examiner `/robot_state`, `/plc_state`, les verrous et `/cmd_vel_state_mach`. Si le mode est Start/Stop/Urgence ou si le PLC n’annonce pas Start, la machine bloque la transmission.

**Odométrie qui avance après déconnexion.** Les retours anciens continuent à être intégrés dans le code fourni. La fréquence de sortie seule ne mesure pas la fraîcheur des entrées; examiner leurs timestamps et la réception PLC.

## Estimation et TF

**`Invalid frame ID '/odom'`.** Un nom de topic a été utilisé comme frame. Corriger le frame en `odom`, et conserver `/odom` seulement pour le topic.

**La carte tourne alors que le robot pivote.** Mesurer successivement les signes de vitesse roue, le yaw de l’odométrie, le yaw IMU, la sortie EKF et la pose LiDAR. Vérifier qu’une seule autorité publie chaque TF. Les entraxes simulation/réel sont différents dans le source.

**Liens TF intermittents ou roues absentes.** Vérifier `/joint_states` et les noms `roue_1_joint` / `roue_2_joint`. Éviter un joint_state_publisher de démonstration lancé en parallèle du vrai hardware. Certains launchs historiques publient aussi des TF statiques qui contredisent le Xacro.

**EKF trop lent ou instable.** Examiner fréquence réelle des entrées, stamps, charge CPU et paramètres effectifs. Les noms EKF sont corrigés dans ce ZIP. Comparer maintenant roues, `/icp_odom`, IMU et sortie filtrée; vérifier les unités, la gravité et les covariances avant d’augmenter les files ou les timeouts.

## RTAB-Map

**Carte absente, mais capteurs visibles.** Vérifier les souscriptions actives du nœud, les remappings, la synchronisation, les QoS et l’odométrie. Les deux bringups consomment maintenant les images. `camera=false` ne sélectionne pas automatiquement la variante LiDAR; vérifier le profil réellement lancé. L’argument de fenêtre 1 ms n’est pas transmis à tous les nœuds : distinguer les paramètres effectifs du SLAM, les traitements RGB-D et le nuage RViz.

**`rtabmap/info` introuvable.** Inspecter les topics effectivement publiés et le namespace avec `ros2 node info /rtabmap`. Le nœud local est lancé sans namespace; un nom supposé dans une commande ne prouve pas l’emplacement réel du topic.

**Pas de lignes de statistiques dans le terminal.** Le launch réel filtre à `warn`. Vérifier `/map`, TF et les publishers avant de diagnostiquer une panne sur cette seule absence de log.

**`Not enough inliers` en odométrie RGB-D.** Le parcours principal désactive l’odométrie visuelle. Si l’erreur apparaît, identifier le `rgbd_odometry` supplémentaire et son launch. Vérifier images, texture, profondeur et TF; ne pas supprimer l’odométrie des roues pour contourner ce message.

**Ancienne carte rechargée au lieu d’une carte vide.** `localization=false` ne supprime pas une base existante. Choisir un nouveau `database_path`. Sauvegarder avant toute opération destructive de reset/suppression.

## Navigation et panneau

**`bt_navigator` reste unconfigured.** Lire le premier échec du lifecycle manager : contrôleur, route, docking, TF ou plugin. Vérifier les dépendances et les versions. Ne pas activer un nœud isolé sans comprendre les autres échecs.

**Le goal est accepté, mais aucune vitesse n’atteint le robot.** Vérifier une étape à la fois : contrôleur → smoother → collision monitor → mux → machine → PLC. La sortie surveillée doit être `/cmd_vel_nav_safe`; un ancien YAML installé ou un mux qui écoute encore `/cmd_vel_nav` réintroduit un mauvais circuit. Examiner aussi les chemins docking/clavier.

**Oscillations près du goal.** Valider d’abord estimation et adhérence, puis tolérances et rotation RPP. Les valeurs sont actuellement 0,2 m et 0,2 rad, pas celles d’anciens essais.

**Panneau « hors ligne » en simulation.** Le bringup simulation ne lance pas la machine d’états. La démo peut écouter les requêtes du panneau sans que celui-ci reçoive de confirmation d’état. Voir [Démo](Exploration-et-demo).

**Explorateur qui choisit des goals incohérents.** `/amcl_pose` n’est pas produit par le parcours RTAB principal. Adapter la pose et vérifier les statuts d’action; ces outils restent expérimentaux.

## Nouveaux symptômes ICP et IMU

**`/icp_odom` absent.** Vérifier si le launch RTAB est réellement actif, puis `/scan`, les TF et les QoS de `/icp_odometry`. `rtabmap=false` dans le parent coupe aussi l’ICP inclus. L’ICP publie sur `/icp_odom`, jamais volontairement sur la sortie EKF.

**TF `icp_odom` introuvable.** Le nœud ICP a `publish_tf=false`; son frame d’en-tête n’est pas une arête TF publiée. Vérifier le TF EKF `odom → base_footprint`, puis le contenu du message et les composantes fusionnées.

**IMU silencieuse au démarrage.** Le nouveau pilote refuse de publier une orientation non finie ou dont la norme s’écarte de 1 de plus de 0,1. Lire le warning et vérifier les paquets/quaternions plutôt que supprimer le contrôle. La branche Combo convertit aussi g → m/s² et l’ordre w/x/y/z.

**Localisation sans carte.** Aucune `.db` n’est livrée. Vérifier que le chemin vise une base sauvegardée non vide, pas seulement un fichier nouvellement créé.

**Bouton Suiveur absent.** Le mode a été retiré de cette version. Utiliser les modes disponibles; les anciens contrôleurs de murs restent des prototypes hors bringup.
