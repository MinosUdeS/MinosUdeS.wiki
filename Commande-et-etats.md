# Chaîne des vitesses et machine d’états

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Routage actuel des commandes Nav2

Le nouveau YAML sépare la sortie du collision monitor de l’entrée du smoother. Les noms actuels sont :

| Producteur | Topic | Consommateur |
|---|---|---|
| Controller / behavior server | `/cmd_vel_nav` | Velocity smoother |
| Velocity smoother | `/cmd_vel_smoothed` | Collision monitor |
| Collision monitor | `/cmd_vel_nav_safe` | Twist mux |
| Twist mux | `/cmd_vel` | Machine d’états réelle ou bridge Gazebo |
| Machine d’états réelle | `/cmd_vel_state_mach` | `plc_com` |

**`/cmd_vel_nav_raw` était une proposition de l’ancienne documentation; il n’est pas utilisé par cette version.** Le nom `/cmd_vel_nav` est maintenant celui de la commande brute, et `/cmd_vel_nav_safe` celui de la sortie surveillée. Les deux branches du launch Nav2 conservent ce routage par l’intermédiaire du même YAML.

```mermaid
flowchart TD
  Ctrl["Contrôleur et comportements"] --> Smooth["/cmd_vel_nav vers smoother"]
  Smooth --> CM["/cmd_vel_smoothed vers collision monitor"]
  CM --> Mux["/cmd_vel_nav_safe vers twist_mux"]
  Manual["Manette /cmd_vel_joy"] --> Mux
  Keyboard["Clavier /cmd_vel_teleop"] --> Mux
  Student["Code /cmd_vel_student"] --> Mux
  Mux --> Cmd["/cmd_vel"]
  Cmd --> FSM["Réel : machine puis PLC"]
  Cmd --> Sim["Simulation : bridge Gazebo"]
```

Le monitor traite le circuit Nav2. Les entrées manuelles du mux ne traversent pas ce même filtre. Le clavier Minos en simulation choisit encore directement `/cmd_vel` selon la présence de `/clock`. Le docking est lancé sans remapping de sa commande; vérifier son endpoint avant de l’utiliser, car il peut produire sur `/cmd_vel` directement. Aucune procédure de docking n’est validée dans cette archive.

## Priorités et verrous du mux

| Source | Topic | Priorité | Expiration |
|---|---|---:|---:|
| Manette | `/cmd_vel_joy` | 100 | 0,2 s |
| Clavier | `/cmd_vel_teleop` | 90 | 0,5 s |
| Code étudiant | `/cmd_vel_student` | 20 | 0,5 s |
| Navigation | `/cmd_vel_nav_safe` | 10 | 0,5 s |

| Verrou | Topic | Priorité | Timeout |
|---|---|---:|---:|
| Urgence externe | `/emergency_stop` | 200 | 0,0 |
| Stop | `/block_stop` | 190 | 0,0 |
| Blocage autonome | `/block_autonome` | 85 | 0,0 |

Les sources de priorité inférieure au verrou actif sont bloquées. Le verrou autonome laisse donc passer clavier/manette et bloque navigation/code étudiant. Les deux YAML mux, dans bringup et teleop, ont les mêmes valeurs.

La machine émet toujours son urgence sur `/emergency_stop_2`, absent des verrous du mux. L’entrée externe `/emergency_stop` et la sortie de la machine remplissent des rôles différents. Bloquer un mux ne garantit pas l’émission d’un nouveau zéro vers le PLC; ce comportement est détaillé dans les conditions de transmission ci-dessous.

## États disponibles

Le mode **Suiveur a été retiré** du code de la machine, du mapping PLC, du clavier et du panneau. Les états actuels sont Start, Manuel, Autonome, Stop et Arret_Urgence.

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

Le code ROS envoie 3 pour Manuel/Autonome, tandis que le code de retour PLC 3 est nommé Idle. Cette observation ne suffit pas à modifier le handshake : les deux directions peuvent avoir des conventions distinctes. [Protocole](Protocole-PLC).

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
