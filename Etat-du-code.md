# État du code et corrections à prévoir

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

Cette page rassemble les incohérences observées dans l’archive. **Aucune correction ci-dessous n’a été appliquée au `src` fourni.** Le wiki est une documentation et un guide de reprise; une correction proposée doit être compilée et vérifiée sur la machine cible.

## Priorités

| ID | Sujet | Conséquence | Priorité de validation |
|---|---|---|---|
| C01 | `get_package_share_directory('teleop')` | Manette impossible à lancer sans package externe de ce nom | Avant téléop manette |
| C02 | Téléop force le temps simulé et crée un second mux | Mauvaise horloge en réel, publishers concurrents | Avant téléop complète |
| C03 | `/cmd_vel_nav` réutilisé avant/après collision monitor | Conflit de routage, contournement et réinjection possibles | Avant navigation |
| C04 | Pas de mux en simulation avec téléop désactivée | Sortie Nav2 non reliée au `/cmd_vel` Gazebo | Avant navigation simulée |
| C05 | Urgence machine sur `_2`, mux sans ce verrou | L’urgence ROS n’active pas le verrou attendu du mux | Avant déplacement réel |
| C06 | Deux noms EKF mal orthographiés | Paramètres voulus sans effet attendu | Avant validation estimation |
| C07 | Freshness moteurs désactivée | Odométrie poursuivie à partir de mesures anciennes | Avant déplacement réel |
| C08 | Handshake PLC Start/Idle et arrêt différé | Autorisation à confronter au vrai PLC | Avant déplacement réel |
| C09 | YAML RealSense résolu via `__file__` | Erreur de fichier selon installation/symlinks | Si pilote ne démarre pas |
| C10 | Entry point clavier `minos_description` invalide | ImportError au `ros2 run` | Utiliser le clavier hardware |
| C11 | Faux PLC attend 9 octets au lieu de 12 | Décodage désynchronisé | Avant essai faux PLC |
| C12 | Empreintes locale/globale différentes | Planification et collision sur des enveloppes différentes | Avant navigation réelle |
| C13 | Prototype covariance et archives incomplets | Erreurs d’import/runtime, launchs inutilisables | Avant réutilisation de ces outils |
| C14 | Manifeste et dépendances effectives divergent | rosdep insuffisant sur machine neuve | Installation |
| C15 | Démo réagit aux requêtes au lieu de l’état confirmé | Mission lancée malgré un refus de mode | Avant démo réelle |
| C16 | Services/configurations selon versions amont | Mauvais diagnostic ou API absente sur ancien Jazzy | Installation et dépannage |

## C01 — Nom du package joystick

Dans `src/minos_teleop/launch/joystick.launch.py`, remplacer la référence au share `teleop` par `minos_teleop`. Le dossier installé de configuration appartient à ce dernier. Recompiler `minos_teleop`, sourcer et vérifier `ros2 launch minos_teleop joystick.launch.py --show-args`, puis `/joy` et `/cmd_vel_joy`.

## C02 — Téléop, horloge et unicité du mux

`teleop.launch.py` ne déclare pas `use_sim_time`; il transmet `'true'` au joystick et `True` au mux. Faire de l’horloge un argument explicite et le transmettre aux deux. Choisir aussi un propriétaire unique du mux : de préférence un mux d’infrastructure dans `minos_bringup`, lancé indépendamment de la présence d’une manette. Supprimer alors le mux du launch téléop, ou désactiver celui du bringup avec `twist_mux:=false` en réel si l’autre est volontairement conservé.

Validation : un seul nœud mux et un seul publisher mux sur `/cmd_vel`; `use_sim_time=false` en réel. Ne pas confondre cette correction avec C03, qui concerne les topics internes de Nav2.

## C03 — Routage Nav2 unidirectionnel

Proposition de contrat de topics, pour le mode non composé par défaut :

| Source/nœud | Modification à faire dans le launch/YAML |
|---|---|
| `controller_server` | Remapping `cmd_vel → cmd_vel_nav_raw` |
| `behavior_server` | Même remapping vers `cmd_vel_nav_raw` |
| `velocity_smoother` | Entrée `cmd_vel → cmd_vel_nav_raw`; conserver la sortie `cmd_vel_smoothed` |
| `collision_monitor` | Entrée `cmd_vel_smoothed`, sortie `cmd_vel_nav` |
| Mux | Garder la source navigation `/cmd_vel_nav` et la sortie `/cmd_vel` |

Ne pas remapper la sortie du smoother directement vers `/cmd_vel` : elle doit passer par le collision monitor. La branche composée nécessite ses propres modifications équivalentes. Le nœud docking doit soit être retiré du parcours non utilisé, y compris de la liste lifecycle, soit être intégré intentionnellement à cette sélection de commandes avant utilisation.

Validation : examiner les publishers/subscribers de **chaque** topic. Controller et behavior sont des producteurs alternatifs de commandes brutes; le collision monitor est l’unique producteur attendu du topic final navigation. Vérifier qu’une réduction/arrêt du monitor atteint bien le mux et le mouvement observé.

## C04 — Mux en simulation

`sim.launch.py` n’inclut pas le mux du bringup. La téléop le crée uniquement si `teleop=true`, avec les problèmes C01/C02. Pour valider sans modifier le parent, lancer séparément `minos_bringup twist_mux.launch.py use_sim_time:=true` et conserver `teleop=false`. Pour la maintenance, intégrer explicitement ce mux dans le bringup simulation.

Le clavier hardware détecte `/clock` et publie directement `/cmd_vel`; il n’est donc pas un test du routage Nav2 via mux. L’arrêter lors du test de navigation.

## C05 — Verrou d’urgence

La machine publie `/emergency_stop_2` pour éviter de se confondre avec son entrée `/emergency_stop`, mais le mux ne surveille que cette dernière. Définir deux canaux explicites : entrée d’urgence externe et verrou issu de la machine. Par exemple, conserver `/emergency_stop` comme entrée externe, puis **ajouter au mux** un verrou d’urgence distinct sur `/emergency_stop_2` de priorité supérieure aux sources.

Prévoir l’initialisation, la publication périodique ou une politique de QoS/expiration adaptée pour qu’un mux redémarré reçoive l’état courant. Un Bool volatile publié une seule fois lors d’une transition peut être manqué. Le choix final doit rester cohérent avec le PLC et l’arrêt matériel. Vérifier tous les chemins d’urgence et de réarmement avant un déplacement.

## C06 — Paramètres EKF

Dans `src/minos_localization/config/ekf.yaml` :

| Nom présent | Nom attendu |
|---|---|
| `imu0_diffeential` | `imu0_differential` |
| `imu_remove_gravitanional_acceleration` | `imu0_remove_gravitational_acceleration` |

La première valeur voulue est false; la seconde true. Après correction, vérifier les paramètres effectifs, la pose du capteur et les accélérations au repos. L’ancien EKF de `estimation_module` utilise une autre base et `/imu_data`; ne pas le substituer implicitement au filtre principal.

## C07/C08 — Retours moteurs et PLC

Réactiver/adapter le contrôle de fraîcheur de `motor_to_odom`; décider explicitement du traitement d’un retour absent, figé ou erroné. Ne pas publier une vitesse ancienne sous un timestamp neuf en donnant l’impression d’une donnée fraîche. Définir aussi le timeout côté PLC et la réaction à une perte d’IPC.

Confronter la condition `plc_state_str == 'Start'` et les codes envoyés aux transitions du vrai programme PLC. Le blocage d’une commande dans la machine n’émet pas immédiatement de zéro; définir un comportement d’arrêt conforme au matériel au lieu de s’appuyer uniquement sur le watchdog 0,5 s et sa rampe.

Les tests de santé caméra/LiDAR ne se déclenchent sur absence qu’après une première réception; un périphérique jamais présent peut passer sous ces conditions. Ajouter une politique de présence obligatoire par mode si c’est le besoin de la plateforme. Ne pas simplement supprimer les surveillances pour faire avancer le robot.

## C09 à C16 — Autres corrections ciblées

- **RealSense** : résoudre `global_settings.yaml` depuis le share du package, en ajoutant l’import `ament_index_python` et sa dépendance si nécessaire. Vérifier existence du fichier et version du wrapper.
- **Entry point description** : `minos_description.controller.key_controller` n’existe pas dans le package Python installé. Le fichier est dans le dossier frère `controller`. Revoir sa structure/package ou retirer cet alias; le guide utilise l’exécutable fonctionnellement défini dans `minos_hardware`.
- **Fake PLC** : synchroniser `>iii`, longueur 12 et avance du buffer de 12 dans le décodeur des commandes.
- **Empreintes** : mesurer l’enveloppe et choisir volontairement la même géométrie cohérente pour les costmaps concernées.
- **Covariance** : `sensors_msgs` au lieu de `sensor_msgs`, `IMU` au lieu de `Imu`, `Odomtery` non défini et méthodes de publication sans `self`. Plusieurs corrections sont nécessaires avant un essai, pas seulement une dépendance manquante.
- **Archives** : `first_controller.py` contient une erreur de syntaxe ligne 387; `minos_simulation_nav2` ne possède pas le packaging requis. Des launchs SLAM historiques référencent des YAML absents.
- **Manifeste** : ajouter les dépendances réellement importées/lancées (notamment Nav2, description et outils d’analyse), corriger les clés rosdep et vérifier sur environnement propre.
- **Démo/exploration** : réagir à l’état accepté, lire une pose disponible dans le parcours RTAB et contrôler les statuts d’action. Les prototypes ne vérifient pas tous les statuts finaux.
- **Versions** : ne pas conclure qu’un package est absent de Jazzy à partir de sa disponibilité historique; utiliser les versions installées et les publications officielles. Conserver les API de `ros_gz` et la configuration Nav2 cohérentes.

## Ordre de reprise conseillé

Installation et résolution des dépendances → capteurs seuls → TF et EKF → sockets et unités PLC → machine/verrous → contrôle manuel → SLAM/localisation → routage Nav2 → premier goal → démonstration. Chaque étape doit être vérifiable indépendamment avant d’ajouter la suivante.
