# Validation progressive de Minos

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Valider chaque étape avant d’ajouter la suivante. Noter la date, l’ordinateur, le commit et le profil utilisé.

## 1. Installation

```bash
source /opt/ros/jazzy/setup.bash
source "$HOME/Minos/install/setup.bash"
ros2 pkg executables minos_hardware
ros2 interface show minos_interfaces/msg/MotorState
ros2 launch minos_bringup sim.launch.py --show-args
```

Les deux commandes `source` doivent se terminer sans erreur; elles n’affichent généralement rien. Ensuite, vérifier que :

- `ros2 pkg executables minos_hardware` affiche les exécutables installés du package, dont `key_controller` s’il est inclus dans cette version.
- `ros2 interface show minos_interfaces/msg/MotorState` affiche la définition du message : types et noms des champs utilisés pour l’état moteur.
- `ros2 launch minos_bringup sim.launch.py --show-args` affiche les arguments disponibles pour le lancement et leurs valeurs par défaut. La commande ne doit pas démarrer la simulation.

Si une commande échoue, vérifier que ROS 2 Jazzy et l’espace de travail Minos sont bien sourcés dans le terminal courant, puis confirmer que les packages ont été compilés et installés.

## 2. Infrastructure sans SLAM ni navigation

Lancer l’infrastructure sans SLAM ni navigation :

```bash
# Simulation
ros2 launch minos_bringup sim.launch.py navigation:=false rtabmap:=false main_rviz:=false

# Robot réel (dans un autre essai)
ros2 launch minos_bringup robot.launch.py rtabmap:=false
```

Dans les journaux de lancement et la liste des nœuds, vérifier que le modèle du robot, les capteurs, l’EKF, `twist_mux` et la machine d’états sont actifs. Les noms exacts des nœuds peuvent varier selon la configuration. Les topics des capteurs et les états ROS/PLC doivent être présents et publier; les détails des mesures sont vérifiés à la section 3.

Vérifier que `/odom` existe et reçoit des messages récents :

```bash
ros2 topic info /odom
ros2 topic hz /odom
ros2 topic echo /odom --once
```

Dans cette configuration, `/map` ne doit pas apparaître parmi les topics et aucune transformée `map → odom` ne doit être publiée. Vérifier la liste avec `ros2 topic list` et, si nécessaire, confirmer l’absence de cette transformée avec :

```bash
ros2 run tf2_ros tf2_echo map odom
```

L’absence de transformation `map → odom` est attendue ici; ne pas confondre ce résultat avec une erreur de l’EKF, qui doit publier `odom → base_footprint`.

## 3. Mesures et repères

| Vérification | Attendu | Si échec |
|---|---|---|
| `/odom` et retours moteurs | Messages récents, signes cohérents | TCP/PLC, conversions |
| `/imu/data` | Quaternion valide, ~9,81 m/s² en z au repos | Configuration IMU, montage |
| `/scan` | Frame `lidar_link`, murs cohérents dans RViz | Port série, pose du lidar |
| Images RGB / profondeur | Même résolution, horodatages proches | USB 3, profil |
| `odom → base_footprint` | Publiée par l’EKF seulement | Autre publisher de TF |

### Procédure de vérification

Commencer avec les nœuds de l’étape 2 lancés. Pour repérer les topics disponibles, utiliser `ros2 topic list`; remplacer les noms entre chevrons ci-dessous par ceux de l’installation. Pour chaque topic, vérifier qu’il a un publisher et que les messages se mettent à jour :

```bash
ros2 topic info /odom --verbose
ros2 topic hz /odom
ros2 topic echo /odom --once
```

- **Odométrie et moteurs** — Repérer le topic de retour moteur avec `ros2 topic list`, puis inspecter un message avec `ros2 topic echo <topic_retour_moteur> --once`. Comparer les signes et l’évolution des vitesses moteur avec `/odom`. Faire une avance puis une rotation antihoraire à vitesse faible, en respectant la procédure de contrôle manuel de la section 4. Les valeurs doivent évoluer dans le sens attendu et les messages doivent rester récents.
- **IMU** — Exécuter `ros2 topic echo /imu/data --once` au repos. Vérifier que le quaternion contient des valeurs finies et est normalisé (norme proche de 1), et que l’accélération selon z est proche de 9,81 m/s². Contrôler que les horodatages et `frame_id` sont renseignés.
- **Lidar** — Exécuter `ros2 topic echo /scan --once` et vérifier `header.frame_id` égal à `lidar_link`, ainsi que des valeurs de portée plausibles. Dans RViz, afficher le scan et vérifier que les murs droits apparaissent cohérents, sans décalage évident avec le robot.
- **Caméras RGB et profondeur** — Repérer les topics d’image et de `camera_info` avec `ros2 topic list`. Comparer les champs `height` et `width` des deux messages `camera_info` avec `ros2 topic echo <topic_camera_info> --once`; ils doivent être identiques. Vérifier que les topics d’image publient régulièrement avec `ros2 topic hz <topic_image>` et afficher les deux flux dans RViz. Si les horodatages sont exposés par l’outil d’affichage, comparer les `header.stamp` des images : ils doivent être proches.
- **TF odométrique** — Dans un terminal, exécuter `ros2 run tf2_ros tf2_echo odom base_footprint`. La transformation doit être disponible et évoluer avec le mouvement du robot. Pour vérifier le publisher de `/tf`, lancer `ros2 topic info /tf --verbose` : l’EKF doit être le seul publisher de `odom → base_footprint`.

Si une mesure manque ou semble incohérente, noter le topic, le `frame_id`, l’horodatage et le résultat observé; consulter les causes indiquées dans le tableau avant de poursuivre.

## 4. Modes et contrôle manuel (réel)

Faire les essais sur un sol plat et dégagé, sans personne ni objet dans la trajectoire. Une personne reste au poste de commande et une autre garde l’arrêt d’urgence physique accessible. Commencer à l’arrêt, avec une limite de vitesse basse confirmée. Ne jamais contourner la machine d’états ni publier directement sur `/cmd_vel_state_mach`. En cas de mouvement inattendu, appuyer sur l’arrêt d’urgence et interrompre les essais.

Dans des terminaux séparés, observer les états et les commandes :

```bash
ros2 topic echo /robot_state
ros2 topic echo /plc_state
ros2 topic echo /minos/state_info --qos-durability transient_local
ros2 topic echo /cmd_vel
ros2 topic echo /cmd_vel_state_mach
```

Vérifier la valeur des états, pas seulement la présence de messages. Pour les essais de commande, lancer le clavier dans un terminal interactif et le garder sélectionné :

```bash
ros2 run minos_hardware key_controller
```

1. **Démarrage et refus en `Stop`** — Sans envoyer de commande, confirmer que la machine ROS est en `Start` et qu’il n’y a aucun mouvement spontané. Demander `Stop` (`T`), puis essayer `Manuel` (`P`) ou `Autonome` (`O`) : l’état doit rester `Stop`, le refus doit apparaître dans `/minos/state_info` et aucune commande non nulle ne doit être relayée vers `/cmd_vel_state_mach`. Revenir à `Start` avec `R`.
2. **Transitions de mode** — Depuis `Start`, demander `Manuel` avec `P` (ou le bouton `B` de la manette). Si le PLC est en `Idle`, la demande peut attendre jusqu’à 10 s; si son état est inconnu, `Stop` ou `Arret_Urgence`, elle est refusée. À l’arrêt, passer ensuite en `Autonome` (`O` ou bouton `A`), puis revenir en `Manuel`, sans envoyer de but de navigation. Aucun déplacement ne doit se produire sans consigne.
3. **Clavier et sens du mouvement** — Avec la limite basse confirmée et la zone libre, essayer brièvement `W` (avance), `S` (recul), puis `A` et `D` (rotations opposées). Appuyer sur **Espace après chaque mouvement** : relâcher `W`, `S`, `A` ou `D` ne remet pas la consigne à zéro. En `Manuel`, vérifier que `/cmd_vel` passe vers `/cmd_vel_state_mach`. En `Stop` ou `Start`, les commandes peuvent apparaître sur `/cmd_vel`, mais ne doivent pas être relayées aux moteurs.
4. **Arrêt logiciel** — À l’arrêt et en `Manuel`, demander `Stop` (`T`), puis `Start` (`R`). Les moteurs doivent rester bloqués dans les deux états. Il faut redemander explicitement `Manuel` avant de conduire.
5. **Urgence** — À l’arrêt, activer l’urgence au clavier (`U`) et vérifier que l’état devient `Arret_Urgence`, que les commandes restent bloquées et qu’une simple demande `Manuel` ne réactive pas le mode. Vérifier séparément l’arrêt d’urgence physique du panneau, la touche `U` et le bouton `Logo` de la manette, si disponible; réinitialiser complètement l’urgence entre les essais. Après avoir réarmé le dispositif physique selon la procédure du PLC, demander la fin d’urgence avec `Y` (ou `Start` sur la manette) : le retour doit se faire à `Start`, pas à `Manuel` ou `Autonome`.

Pour chaque essai, noter l’état observé, le message de `/minos/state_info` et le résultat (réussi/échoué). En cas d’écart, rester en `Stop` ou en urgence et consulter [Commande et états](Commande-et-etats), [Téléopération](Teleoperation) et [Dépannage](Depannage); ne pas poursuivre avec les essais de navigation.

## 5. Cartographie puis localisation

### Cartographie

Lancer la simulation ou le robot réel avec RTAB-Map activé (`rtabmap:=true`, valeur par défaut). Pour la simulation, garder l’affichage RViz activé afin de suivre la carte pendant sa construction.

Vérifier que les capteurs et l’odométrie fournissent des données récentes :

```bash
ros2 topic echo /scan --once
ros2 topic echo /odom --once
ros2 topic info /map --verbose
```

Dans RViz, afficher la carte et le scan. Parcourir lentement la zone à cartographier et vérifier que les murs et obstacles s’ajoutent progressivement à `/map`, que le scan reste aligné avec la carte et que la pose du robot évolue sans saut majeur. Corriger la configuration des capteurs ou des repères si la carte dérive, se dédouble ou reste vide; ne pas passer à la localisation tant que la cartographie n’est pas cohérente.

Arrêter proprement le lancement avec `Ctrl+C` et attendre la fin des nœuds afin que la base soit fermée et écrite sur disque. Repérer le chemin effectif de la base `.db` dans la configuration ou les journaux de lancement, puis vérifier que le fichier existe et n’est pas vide. Conserver une copie de cette base pour les essais de localisation.

### Localisation sur la carte sauvegardée

Relancer le même environnement avec la base `.db` sauvegardée et `localization:=true`. Vérifier dans les journaux que RTAB-Map charge bien cette base. Sur le nœud RTAB-Map (généralement `/rtabmap`; adapter son nom si nécessaire), contrôler le paramètre :

```bash
ros2 param get /rtabmap Mem/IncrementalMemory
```

La valeur attendue est `false`. Dans RViz, vérifier que la carte est chargée, que le scan se superpose aux murs existants et que la pose du robot se stabilise sur la carte. Faire un déplacement lent dans une zone connue et confirmer que la localisation reste cohérente, sans reconstruire ni modifier la carte.

Si la carte ne se charge pas, vérifier le chemin de la `.db` et les journaux. Si le scan ne s’aligne pas ou si la pose dérive, vérifier les données capteurs, l’odométrie et les repères avant de poursuivre. [SLAM](SLAM-et-cartes), [Localisation](Localisation).

## 6. Chaîne de commande Nav2

```bash
ros2 topic info /cmd_vel_nav --verbose
ros2 topic info /cmd_vel_smoothed --verbose
ros2 topic info /cmd_vel_nav_safe --verbose
ros2 lifecycle get /bt_navigator
```

Mode `Autonome`, puis un objectif court dans une zone libre. Vérifier la pose finale, l’annulation, et l’effet d’une limite de vitesse.

## 7. Démo

Dans une zone dégagée, définir les points A et B avec `set_point`, puis lancer le pilote UR et la démo. Passer en `Autonome` et vérifier que le robot suit le trajet prévu. Pendant le trajet, quitter le mode `Autonome` : le but doit être annulé et le robot ne doit pas reprendre le déplacement sans nouvelle consigne. Noter le résultat. [Démo](Exploration-et-demo).

Conserver un rosbag et les paramètres effectifs : [Diagnostic](Diagnostic-et-enregistrement).