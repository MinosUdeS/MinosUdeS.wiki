# Dépannage par symptôme

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Cette page aide à localiser les causes les plus fréquentes avant de modifier la configuration. Commencer par vérifier les données et les états, puis suivre la chaîne concernée étape par étape. Les commandes de diagnostic ci-dessous sont à exécuter dans un terminal où ROS 2 Jazzy et le workspace Minos sont sourcés.

> **Sécurité — robot réel :** lors des premiers essais, garder les roues hors du sol, rester près de l’arrêt d’urgence matériel et tester à vitesse réduite. Ne contournez jamais la machine d’états, le PLC, les verrous du `twist_mux` ou une protection logicielle pour « faire bouger » le robot. En cas de comportement inattendu, arrêter l’essai et diagnostiquer avant de reprendre.

## Avant de commencer : triage rapide

Vérifier que le terminal utilise le bon environnement :

```bash
source /opt/ros/jazzy/setup.bash
source "$HOME/Minos/install/setup.bash"
ros2 node list
ros2 topic list -t
```

Un topic qui apparaît dans `ros2 topic list` n’a pas nécessairement un producteur actif. Pour vérifier les extrémités d’un topic et leur QoS :

```bash
ros2 topic info /cmd_vel --verbose
ros2 node info /ekf_filter_node
ros2 run tf2_tools view_frames
```

Procéder dans cet ordre :

1. **Le nœud existe-t-il ?** Vérifier `ros2 node list` et les journaux du terminal qui l’a lancé.
2. **Le topic reçoit-il des messages ?** Utiliser `ros2 topic hz /nom_du_topic` ou `ros2 topic echo /nom_du_topic --once`.
3. **La chaîne de données est-elle complète ?** Vérifier les topics en entrée, puis en sortie du nœud concerné.
4. **Les états autorisent-ils l’action ?** Sur le robot réel, vérifier `/robot_state` et `/plc_state`; en navigation, vérifier aussi les nœuds Nav2.
5. **Les horloges et repères sont-ils cohérents ?** En simulation, vérifier `/clock` et `use_sim_time`; pour TF, vérifier le parent et le frame demandé.

Pour un problème intermittent, enregistrer les topics et les versions avant de redémarrer : [Diagnostic, logs et enregistrement rosbag](Diagnostic-et-enregistrement).

## Installation et compilation

### `ros2: command not found`

**Cause probable :** l’environnement ROS 2 n’est pas chargé dans ce terminal.

```bash
source /opt/ros/jazzy/setup.bash
ros2 --help
```

Si le fichier n’existe pas, vérifier que ROS 2 Jazzy est installé. La commande `source` ne s’applique qu’au terminal courant; la refaire dans chaque nouveau terminal.

### `Package not found` ou package Minos introuvable

**Causes probables :** le workspace n’a pas été compilé, ou son environnement n’est pas chargé.

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 pkg list | grep '^minos_'
```

Si `install/setup.bash` n’existe pas ou si le package reste introuvable, compiler depuis le workspace :

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
```

Consulter la première erreur de compilation plutôt que la dernière ligne du résumé. Pour reprendre l’installation complète, voir [Installer les dépendances et compiler Minos](Installation-Minos).

### `tm_imu` est introuvable alors que le dossier `imu` existe

Le nom du package ROS et celui du dossier source ne sont pas forcément identiques. Utiliser le nom du package :

```bash
ros2 pkg list | grep tm_imu
ros2 launch tm_imu imu.launch.py
```

Si le package n’apparaît pas, vérifier que le workspace a été compilé et sourcé. Ne pas remplacer `tm_imu` par `imu` dans la commande de lancement.

### `rosdep` bloque sur `ur_rtde_publisher` ou `libqt5-widgets`

Ces clés peuvent être absentes des sources système ou associées à des dépendances fournies dans le workspace. Vérifier d’abord la présence du dépôt RTDE, puis utiliser les clés ignorées prévues par la procédure d’installation :

```bash
cd "$HOME/Minos"
ls src/RTDE_ROS2_Publisher/package.xml
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src --rosdistro jazzy -y \
  --skip-keys "ament_python libqt5-widgets"
```

Si `src/RTDE_ROS2_Publisher/package.xml` est absent, cloner le dépôt requis comme indiqué dans [Installation Minos](Installation-Minos). Ne pas ignorer d’autres clés sans avoir vérifié à quelle dépendance elles correspondent.

### Les cartes sont créées au mauvais endroit ou ne sont pas retrouvées

Les chemins par défaut du projet supposent le workspace `"$HOME/Minos"`. Vérifier le chemin réel et celui configuré pour RTAB-Map :

```bash
pwd
ros2 param get /rtabmap database_path
```

Cloner le workspace dans `~/Minos`, ou définir explicitement `database_path` vers le dossier de cartes voulu. Vérifier que le compte qui lance ROS peut écrire dans ce dossier. Ne pas supprimer une base `.db` avant d’en avoir fait une copie.

## Simulation

Pour éviter les résultats ambigus, fermer les anciennes simulations avant d’en relancer une. Dans un terminal préparé :

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch minos_bringup sim.launch.py
```

### Le robot ne bouge pas avec Nav2 ou la manette

La machine d’états simulée démarre en `Start`, un état où les moteurs sont bloqués. Choisir `Autonome` pour Nav2 ou `Manuel` pour la manette dans le panneau Minos de RViz.

Vérifier l’état et le début de la chaîne de commande :

```bash
ros2 topic echo /robot_state --once
ros2 topic info /cmd_vel_nav_safe --verbose
ros2 topic info /cmd_vel --verbose
ros2 node info /twist_mux
```

Pour un test en simulation seulement, un changement d’état peut aussi être demandé ainsi :

```bash
ros2 topic pub --once /minos/state_request std_msgs/msg/String "{data: Autonome}"
```

Si la manette est utilisée, vérifier que son nœud publie sur `/cmd_vel_joy` et que ses boutons sont configurés comme attendu dans [Téléopération](Teleoperation). Examiner ensuite les verrous et priorités du `twist_mux` dans [Commande et états](Commande-et-etats).

### Le clavier fait bouger le robot, mais Nav2 semble bloqué

En simulation, `key_controller` publie directement sur `/cmd_vel`, sans passer par le `twist_mux`. Tant que ce nœud fonctionne, ses commandes peuvent interférer avec Nav2.

Arrêter le contrôleur clavier avec `Ctrl+C`, puis vérifier que Nav2 publie et que sa commande traverse les étapes suivantes :

```bash
ros2 topic hz /cmd_vel_nav
ros2 topic hz /cmd_vel_smoothed
ros2 topic hz /cmd_vel_nav_safe
ros2 topic hz /cmd_vel
```

Les topics peuvent être absents si le nœud correspondant n’est pas lancé. La chaîne attendue est `controller_server` → `/cmd_vel_nav` → smoother → `/cmd_vel_smoothed` → collision monitor → `/cmd_vel_nav_safe` → `twist_mux` → `/cmd_vel`.

### L’odométrie ne progresse pas ou `/clock` est absent

Vérifier que Gazebo n’est pas en pause et que le pont d’horloge publie :

```bash
ros2 topic echo /clock --once
ros2 topic hz /odom
ros2 topic hz /odometry/filtered
ros2 param get /ekf_filter_node use_sim_time
```

Le paramètre `use_sim_time` doit être cohérent avec l’exécution simulée. Si `/clock` ne publie rien, vérifier le processus Gazebo et le pont ROS–Gazebo; reprendre le lancement de simulation après avoir arrêté proprement les instances précédentes. Ne pas conclure à une panne de l’EKF tant que l’horloge simulée est absente.

### Pas d’image, de scan ou d’affichage Gazebo

Vérifier d’abord si les topics sont publiés :

```bash
ros2 topic hz /scan
ros2 topic hz /depth_camera/image_raw
```

Si les nœuds fonctionnent mais que la fenêtre est noire ou que les capteurs simulés restent muets, le rendu graphique de la machine ou de la VM peut être en cause. Arrêter la simulation, puis essayer le rendu logiciel à des fins de diagnostic :

```bash
LIBGL_ALWAYS_SOFTWARE=1 ros2 launch minos_bringup sim.launch.py
```

Le rendu logiciel sollicite davantage le processeur et peut ralentir la simulation. Pour limiter les ressources pendant le diagnostic, désactiver les composants non nécessaires, par exemple `navigation:=false rtabmap:=false main_rviz:=false`. Voir [Modèle et mondes Gazebo](Mondes-et-modele).

## PLC et robot réel

Avant tout essai de mouvement, consulter [Robot réel — démarrage et validation](Robot-reel), [Préparer le réseau et le matériel réel](Reseau-et-materiel) et [Commande et états](Commande-et-etats). Ne pas envoyer de commandes de vitesse directement au PLC pour contourner les vérifications ci-dessous.

### `Cannot assign requested address`

`plc_com` ne peut pas ouvrir son socket sur `192.168.0.2`, généralement parce que cette adresse n’est pas configurée sur l’IPC.

```bash
ip -br addr
```

Vérifier l’interface Ethernet reliée au réseau du robot et sa configuration IP. L’adresse `192.168.0.2` doit appartenir à l’IPC avant de lancer `plc_com`. Ne pas attribuer une adresse au hasard : elle doit être compatible avec le plan d’adressage du robot.

### `Address already in use`

Un autre processus écoute déjà sur le port TCP `2000` ou `2005`. Identifier le processus avant d’agir :

```bash
sudo ss -ltnp '( sport = :2000 or sport = :2005 )'
ros2 node list
```

Arrêter proprement le bringup Minos déjà actif dans son terminal (`Ctrl+C`) et vérifier que ses sockets sont libérées avant de le relancer. Ne pas tuer un processus inconnu sans avoir confirmé qu’il s’agit d’une ancienne instance Minos.

### Les sockets écoutent, mais le PLC n’est pas connecté

L’IPC est serveur et le PLC se connecte à ses deux ports : `2005` pour les états et retours moteurs, `2000` pour les consignes. Vérifier les connexions établies :

```bash
ss -ltnp '( sport = :2000 or sport = :2005 )'
ss -tnp  '( sport = :2000 or sport = :2005 )'
```

Une écoute locale confirme seulement que `plc_com` est lancé; elle ne prouve pas que le PLC s’est connecté. Vérifier le câble et le sous-réseau, l’adresse de l’IPC, l’état du PLC et les journaux de `plc_com`. Le ping valide l’accessibilité IP, pas l’établissement des connexions TCP.

### `/cmd_vel` reçoit des commandes, mais le robot ne bouge pas

Suivre le chemin de commande sans le court-circuiter :

```bash
ros2 topic echo /robot_state --once
ros2 topic echo /plc_state --once --qos-durability transient_local
ros2 topic hz /cmd_vel
ros2 topic hz /cmd_vel_state_mach
ros2 topic echo /minos/state_info --qos-durability transient_local
```

Le robot réel ne relaie la commande vers `/cmd_vel_state_mach` qu’en état `Manuel` ou `Autonome` et lorsque le PLC est en `Start`. Si le topic d’entrée reçoit des messages, mais pas `/cmd_vel_state_mach`, vérifier le mode demandé, le retour du PLC et les messages de refus dans `/minos/state_info`. Si le PLC est en `Stop` ou en arrêt d’urgence, résoudre la cause côté matériel/PLC et suivre la procédure de remise en service; ne pas forcer une transition logicielle.

### La demande de mode reste « en attente »

Sur le robot réel, une demande `Manuel` ou `Autonome` peut rester en attente jusqu’à 10 secondes lorsque le PLC est dans un état tel que `Idle`. Elle ne sera acceptée que si le PLC atteint `Start`; elle est refusée si son état est inconnu, `Stop` ou `Arret_Urgence`.

```bash
ros2 topic echo /plc_state --once --qos-durability transient_local
ros2 topic echo /minos/state_info --qos-durability transient_local
```

Attendre le retour du PLC ou annuler la demande, puis utiliser la procédure opérateur pour le faire passer à l’état attendu. Après expiration, vérifier les états et soumettre une nouvelle demande uniquement lorsque le PLC est prêt.

### Le robot passe de façon inattendue en arrêt d’urgence

Lire le message détaillé plutôt que de relancer immédiatement :

```bash
ros2 topic echo /minos/state_info --qos-durability transient_local
ros2 topic echo /robot_state --once
ros2 topic echo /motor_left_state --once
ros2 topic echo /motor_right_state --once
ros2 topic hz /scan
ros2 topic hz /camera/camera/color/image_raw
```

Les causes surveillées comprennent notamment un moteur avec `can_id=0`, un scan lidar invalide ou absent pendant 5 secondes, une caméra vide ou sans image pendant 15 secondes, ou une urgence signalée par le PLC. Un capteur n’est surveillé qu’après son premier message. Corriger la cause matérielle, réseau ou capteur puis suivre la procédure officielle de fin d’urgence. La fin d’urgence ramène le robot à `Start`; il faut ensuite demander explicitement `Manuel` ou `Autonome`.

### `Motor feedback timeout, assuming zero velocity`

`plc_com`/`motor_to_odom` n’a pas reçu de retour moteur depuis 0,2 seconde et traite alors la vitesse comme nulle. Cela peut survenir après un arrêt, une urgence ou une perte de connexion.

Vérifier si les messages moteurs arrivent encore et si les sockets TCP restent établies :

```bash
ros2 topic hz /motor_left_state
ros2 topic hz /motor_right_state
ss -tnp '( sport = :2000 or sport = :2005 )'
```

Si les retours ne reprennent pas, vérifier l’état du PLC, le réseau IPC–PLC et les connexions des moteurs. Ne pas interpréter une odométrie à vitesse nulle comme la preuve que les roues sont immobiles physiquement.

### La limite de vitesse affichée ne change pas

Le clavier et le panneau RViz publient une demande; l’affichage est mis à jour après validation par la machine d’états et confirmation de `plc_com`.

```bash
ros2 topic echo /minos/linear_speed_limit/request
ros2 topic echo /minos/linear_speed_limit
ros2 topic echo /minos/state_info --qos-durability transient_local
```

La limite est bornée entre `0,05` et `0,5 m/s`; une augmentation est refusée pendant une urgence. Vérifier le message de refus, puis attendre la confirmation effective avant de reprendre l’essai. Ne pas supposer qu’une valeur demandée est déjà appliquée.

## Estimation et TF

### `Invalid frame ID '/odom'`

Un nom de topic a probablement été utilisé comme identifiant de frame. Les frames TF n’ont pas de barre oblique initiale : utiliser `odom`, pas `/odom`.

```bash
ros2 run tf2_ros tf2_echo odom base_footprint
```

Vérifier aussi les frames réellement publiées avec `ros2 run tf2_tools view_frames`; les noms de topics et les noms de frames sont distincts.

### La carte tourne ou dérive lorsque le robot pivote

Éviter de modifier plusieurs paramètres à la fois. Vérifier dans cet ordre :

1. **Signes des roues et de l’odométrie :**
   ```bash
   ros2 topic echo /odom --once
   ros2 run tf2_ros tf2_echo odom base_footprint
   ```
   Lors d’une rotation antihoraire, le yaw doit évoluer dans le sens positif attendu. Sur robot réel, vérifier aussi les signes et les retours moteur.
2. **Orientation de l’IMU :**
   ```bash
   ros2 topic echo /imu/data --once
   ```
   Vérifier que l’orientation et la vitesse angulaire changent de façon cohérente. L’IMU du modèle actuel est configurée avec un `roll` de `π` car elle est montée à l’envers; confirmer que le montage réel correspond à cette configuration.
3. **Pose du lidar :** comparer la pose de `lidar_link` à la géométrie réelle et vérifier que le scan est cohérent.
4. **Producteurs TF :** chaque transformation doit avoir un seul producteur. `/odom → base_footprint` est publié par l’EKF; RTAB-Map publie `map → odom`. Éliminer les doublons avant de modifier le filtre.

Références : [Repères TF, odométrie et EKF](TF-et-odometrie) et [Configuration de l’IMU](Configuration-IMU).

### `/odometry/filtered` est absent ou ne progresse pas

Vérifier que le filtre et ses entrées sont actifs :

```bash
ros2 node list | grep ekf
ros2 topic hz /odom
ros2 topic hz /imu/data
ros2 topic hz /odometry/filtered
ros2 node info /ekf_filter_node
```

Sur robot réel, `/odom` vient des retours moteurs; en simulation, il vient du modèle Gazebo. Si une entrée est absente, diagnostiquer d’abord son producteur. Vérifier ensuite les paramètres de l’EKF et les avertissements dans ses logs. Une entrée `odom1` configurée sur `/icp_odom` n’a pas de producteur dans la configuration actuelle; elle peut être retirée conformément à [l’état du code](Etat-du-code), mais ne pas la remplacer par une source non vérifiée.

### L’IMU est silencieuse ou l’EKF rejette son orientation

Vérifier que le pilote publie, que le port série existe et que l’utilisateur a accès au périphérique :

```bash
ls -l /dev/serial/by-id/ /dev/ttyACM*
groups
ros2 topic hz /imu/data
ros2 topic echo /imu/data --once
```

Si le port est accessible mais que l’orientation n’est pas publiée ou reste invalide, lire les avertissements du pilote et vérifier la configuration enregistrée dans l’IMU avec l’outil du fabricant. Vérifier aussi que le logiciel fabricant est fermé lorsque le pilote ROS utilise le capteur. Ne pas corriger l’orientation dans l’EKF avant d’avoir confirmé le montage et les données brutes. Voir [Configuration de l’IMU](Configuration-IMU).

## RTAB-Map

### La carte n’apparaît pas alors que les capteurs publient

Vérifier les entrées de RTAB-Map, sa synchronisation, son odométrie et la publication de la carte :

```bash
ros2 node info /rtabmap
ros2 topic hz /odometry/filtered
ros2 topic hz /scan
ros2 topic hz /map
ros2 run tf2_ros tf2_echo map odom
```

Les noms d’images diffèrent entre simulation (`/depth_camera/*`) et robot réel (`/camera/camera/*`). Confirmer dans `ros2 node info /rtabmap` que les topics attendus ont des abonnés et des publishers compatibles. Vérifier également que les messages d’image et d’odométrie ont des horodatages cohérents. Si `camera:=false` est utilisé alors que la configuration RTAB-Map attend des images, les abonnements d’image ne recevront rien; désactiver cette option ou utiliser une configuration prévue pour ces entrées.

L’absence de `map → odom` est normale lorsque RTAB-Map n’est pas lancé ou n’a pas encore produit de carte. Consulter les logs RTAB-Map avant de changer ses paramètres.

### Aucune statistique RTAB-Map dans le terminal

Sur le robot réel, le niveau de journalisation par défaut est `warn`; les statistiques détaillées ne s’affichent donc pas à chaque mise à jour. Pour diagnostiquer, relancer avec :

```bash
ros2 launch minos_bringup robot.launch.py rtabmap_log_level:=info
```

Le paramètre peut varier selon le launch utilisé. Consulter `--show-args` ou la référence des launchs si l’argument n’est pas accepté.

### Une ancienne carte est rechargée ou la nouvelle cartographie continue l’ancienne

En mode cartographie (`localization:=false`), RTAB-Map peut compléter une base existante. Vérifier le chemin utilisé :

```bash
ros2 param get /rtabmap database_path
```

Pour une nouvelle carte, choisir un nouveau `database_path` avant de lancer RTAB-Map. Une autre option est de renommer ou supprimer l’ancienne base après en avoir fait une sauvegarde et après avoir arrêté proprement RTAB-Map. Ne pas supprimer un fichier `.db` pendant qu’il est ouvert.

La base par défaut est généralement `~/Minos/src/minos_navigation/maps/minos_real.db` sur le robot et `minos_sim_<world>.db` en simulation. Vérifier la configuration effective plutôt que de supposer le chemin.

### La localisation par AprilTag ne fonctionne pas

Vérifier les points suivants :

- la carte a bien été construite avec le tag visible et correctement détecté;
- le tag a un identifiant valide (l’identifiant `0` n’est pas utilisable dans cette configuration);
- la taille déclarée dans la configuration correspond à la taille réelle et à `Marker/Length`;
- la caméra publie des images et ses frames TF sont disponibles.

Comparer la configuration de la caméra et des tags à la page [Caméra, AprilTags et fusion EKF](Camera-et-ICP). Une erreur de taille ou de frame peut produire une pose incohérente même si la détection visuelle fonctionne.

## Navigation et panneau

### Le but est accepté, mais le robot ne bouge pas

Un but accepté confirme seulement que l’action Nav2 est disponible; il ne garantit pas que la commande arrive aux roues. Vérifier les prérequis, puis suivre le flux :

```bash
ros2 lifecycle get /controller_server
ros2 lifecycle get /bt_navigator
ros2 topic hz /cmd_vel_nav
ros2 topic hz /cmd_vel_smoothed
ros2 topic hz /cmd_vel_nav_safe
ros2 topic hz /cmd_vel
```

Tous les nœuds Nav2 nécessaires doivent être `active`. Le robot doit être localisé, la carte et les TF doivent être disponibles et, sur le robot réel, `/robot_state` doit être `Autonome` et `/plc_state` doit être `Start`. Vérifier ensuite chaque sortie dans l’ordre : contrôleur, smoother, collision monitor, `twist_mux`, machine d’états et PLC. La première étape où le topic cesse de recevoir des messages localise généralement le blocage.

Un verrou du `twist_mux`, par exemple `Start`, `Stop` ou `Arret_Urgence`, peut bloquer la commande même lorsque Nav2 calcule une trajectoire. Ne pas publier directement sur `/cmd_vel_state_mach`.

### Un nœud Nav2 reste `unconfigured` ou `inactive`

Le `lifecycle_manager_navigation` configure et active les serveurs. Lire le premier échec signalé par le gestionnaire et les logs du nœud concerné :

```bash
ros2 lifecycle get /controller_server
ros2 lifecycle get /planner_server
ros2 lifecycle get /bt_navigator
ros2 node list
```

Vérifier que les fichiers de paramètres sont trouvés, que les frames (`map`, `odom`, `base_footprint`) existent et que les prérequis du serveur sont disponibles. Corriger la première erreur puis redémarrer le bringup concerné; ne pas tenter d’activer manuellement tous les nœuds sans comprendre l’échec initial.

### Le robot oscille ou corrige sans cesse près du but

Commencer par valider l’estimation avant de régler Nav2 :

1. vérifier le yaw de `/odom`, l’IMU et la chaîne TF;
2. vérifier que le robot est bien localisé dans `map` et que la carte n’est pas déformée;
3. seulement ensuite examiner les tolérances de but et la rotation du contrôleur Regulated Pure Pursuit.

Les tolérances configurées sont de `0,05 m` et `0,07 rad`. Modifier un seul groupe de paramètres à la fois, puis refaire le même essai et noter le résultat. Des tolérances plus larges peuvent masquer un problème d’estimation; ne pas les augmenter comme premier correctif.

### Le panneau Minos affiche « En attente… »

Le panneau dépend de la machine d’états et de ses topics d’état. Vérifier que le nœud de machine d’états est lancé et que le panneau et le robot utilisent le même domaine ROS :

```bash
ros2 node list
ros2 topic echo /robot_state --once
ros2 topic echo /minos/state_info --qos-durability transient_local
echo "$ROS_DOMAIN_ID"
```

En simulation, vérifier que `sim_state_machine` est lancé. Sur le robot réel, vérifier que le bringup démarre le hardware et la machine d’états (`hardware:=true`, valeur attendue par défaut sur le bringup réel). Si le panneau est exécuté sur un autre ordinateur, vérifier le même `ROS_DOMAIN_ID`, une installation compilée compatible et la connectivité DDS; voir [Réseau et matériel](Reseau-et-materiel).

### Tout s’arrête quand RViz est fermé

Si RViz a été démarré par `rviz.launch.py`, la fermeture du processus peut arrêter le launch associé selon la façon dont il a été démarré. Le bringup principal et RViz peuvent être lancés séparément pour que fermer RViz n’arrête pas les autres nœuds :

```bash
ros2 launch minos_bringup robot.launch.py rviz:=false
```

Dans un autre terminal :

```bash
source /opt/ros/jazzy/setup.bash
source "$HOME/Minos/install/setup.bash"
ros2 launch minos_bringup rviz.launch.py
```

Adapter `robot.launch.py` à la simulation si nécessaire. Arrêter le système avec `Ctrl+C` dans le terminal du bringup, pas en fermant uniquement la fenêtre RViz.

[Home](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)