# Chaîne des vitesses et machine d’états

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Routage actuel des commandes de vitesse

Le diagramme ci-dessous décrit l'acheminement de la commande de vitesse des différentes sources jusqu'au PLC ou à la simulation Gazebo. 

```mermaid
flowchart TD
  nav2(["Nav2 <br>(Collision&nbspmonitor)"])
  nav_cmd["<span style='white-space: nowrap'>/cmd_vel_nav_safe</span>"]
  mux(["twist_mux"])
  joy(["Manette"])
  joy_cmd["<span style='white-space: nowrap'>/cmd_vel_joy</span>"]
  key(["Clavier"])
  key_cmd["<span style='white-space: nowrap'>/cmd_vel_teleop</span>"]
  student(["Code étudiant"])
  stu_cmd["<span style='white-space: nowrap'>/cmd_vel_student</span>"]
  Cmd["<span style='white-space: nowrap'>/cmd_vel</span>"]
  plc(["PLC"])
  gz(["Gazebo"])
  sm(["Machine à états"])
  sm_cmd["<span style='white-space: nowrap'>/cmd_vel_state_mach</span>"]

  nav2 --> nav_cmd;
  nav_cmd --> mux;
  joy --> joy_cmd;
  joy_cmd --> mux;
  key --> key_cmd;
  key_cmd --> mux
  student --> stu_cmd;
  stu_cmd --> mux;
  mux --> Cmd;
  Cmd --> sm;
  Cmd --> gz;
  sm --> sm_cmd;
  sm_cmd --> plc;
```

## Priorités et verrous du mux

Le `twist_mux` permet d'attribuer un ordre de priorité aux différentes sources de vitesse. Une priorité élevé a été attribué à la manette et au clavier afin de permettre à l'utilisateur de prendre le contrôle du robot dans toute circonstances. Le topic du code étudiant permettrait à un étudiant d'écrire du code pour fournir sa propre source de vitesse. Pour l'instant, aucun nœud publie sur ce topic. Donc, le topic n'a pas d'influence sur le fonctionnement du robot.

| Source | Topic | Priorité | Expiration |
|---|---|---:|---:|
| Manette | `/cmd_vel_joy` | 100 | 0,2 s |
| Clavier | `/cmd_vel_teleop` | 90 | 0,5 s |
| Code étudiant | `/cmd_vel_student` | 20 | 0,5 s |
| Navigation | `/cmd_vel_nav_safe` | 10 | 0,5 s |

Les verrous empêchent les entrées du `twist_mux`, ayant une plus petit priorité, d'être utilisé par le `twist_mux`.
| Verrou | Topic | Priorité | Timeout |
|---|---|---:|---:|
| Urgence externe | `/emergency_stop` | 200 | 0,0 |
| Stop | `/block_stop` | 190 | 0,0 |
| Blocage autonome | `/block_autonome` | 85 | 0,0 |


## États disponibles

| Demande / méthode | Origine autorisée | Destination |
|---|---|---|
| `Auto()` | Start, Manuel | Autonome |
| `Joy()` | Start, Autonome | Manuel |
| `Fin()` | Autonome, Manuel, Stop | Start |
| `Start()` | Stop | Start |
| `Stop()` | Tout état sauf Arret_Urgence | Stop |
| `Urgence()` | Tout état | Arret_Urgence |
| `Fin_Urgence()` | Arret_Urgence | Start |

Une demande du mode courant ne crée pas nécessairement une nouvelle transition. Le panneau demandant Start appelle `Fin_Urgence()` pendant une urgence, sinon `Fin()`. Un refus produit un `StateInfo`.

La machine émet `/robot_state` à 1 Hz et lors des transitions. Start/Stop activent `/block_stop`; Manuel active `/block_autonome`; Autonome le désactive. Seul le verrou Stop est republié dans le timer actuel, les autres dépendent de transitions. Les booléens volatiles peuvent donc être manqués par un mux redémarré.

## Autorisation et arrêt côté réel

`twist_callback()` relaie une commande uniquement hors Start/Stop/Arret_Urgence et lorsque `/plc_state` vaut exactement `Start`. Une commande refusée n’entraîne pas l’envoi immédiat d’un Twist nul dans le source actuel.

`plc_com` utilise un watchdog de commande de 0,5 s puis une rampe commune aux roues, limitée par `ACC_MAX=1.5` m/s². L’absence de nouveau message et une commande nulle ne sont donc pas le même événement. La procédure d’arrêt complète doit être confrontée au programme PLC réel.

## Surveillance réellement présente

Après une grâce initiale de 3 s, un timer vérifie la santé toutes les 0,1 s. Une image vide ou de taille nulle, un scan vide/invalide ou un ID moteur nul reçu provoquent une urgence. Après leur première réception valide, une absence caméra/LiDAR de plus de 0,5 s provoque aussi une urgence.

Les capteurs jamais reçus n’échouent pas à ces tests conditionnels; les moteurs n’ont pas de timeout ici. Aucun argument de capteur obligatoire n’est transmis du bringup à la machine. Vérifier aussi la compatibilité QoS : les abonnements image/scan demandent actuellement la fiabilité par défaut.

## Vérifier le circuit

```bash
ros2 topic info /cmd_vel_nav --verbose
ros2 topic info /cmd_vel_smoothed --verbose
ros2 topic info /cmd_vel_nav_safe --verbose
ros2 node info /twist_mux
ros2 topic echo /robot_state
ros2 topic echo /minos/state_info --qos-durability transient_local
```

Attendu : `/cmd_vel_nav_safe` provient du collision monitor et alimente le mux. Examiner séparément les producteurs de `/cmd_vel`, notamment clavier/docking. Le nom `/state_machine` est imposé par `hardware.launch.py`; un lancement direct utilise `/robot_state_machine`.
