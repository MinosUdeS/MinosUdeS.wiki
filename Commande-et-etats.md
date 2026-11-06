# Chaîne des vitesses et machine d’états

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Le routage observé

En mode non composé, le launch Nav2 remappe les sorties du contrôleur et des comportements vers `/cmd_vel_nav`. Le velocity smoother prend aussi ce topic en entrée. Il produit normalement `/cmd_vel_smoothed`. Le collision monitor prend ce dernier et écrit **à nouveau sur `/cmd_vel_nav`**, selon le YAML.

Conséquences à vérifier sur la machine : plusieurs publishers sur `/cmd_vel_nav`, accès direct du mux à la commande brute et retour de la sortie surveillée vers l’entrée du smoother. Cette configuration ne garantit pas une chaîne de traitement unidirectionnelle.

## Chaîne proposée après correction

```mermaid
flowchart TD
  Ctrl["Contrôleur et comportements Nav2"] --> Raw["/cmd_vel_nav_raw"]
  Raw --> Smooth["Velocity smoother"]
  Smooth --> CM["Collision monitor"]
  CM --> Nav["/cmd_vel_nav"]
  Nav --> Mux["twist_mux"]
  Manual["Manette, clavier, code étudiant"] --> Mux
  Mux --> Cmd["/cmd_vel"]
  Cmd --> FSM["Machine d’états sur le réel"]
  FSM --> PLC["/cmd_vel_state_mach puis PLC"]
```

En simulation, `/cmd_vel` va directement au bridge Gazebo et la machine d’états n’est pas lancée. Les modifications exactes de routage sont dans [C03](Etat-du-code). Le docking constitue une autre source à intégrer : son nœud n’est pas remappé dans ce launch et peut utiliser `/cmd_vel` directement. Il n’y a pas de station configurée ni de parcours docking validé dans l’archive.

## Priorités et verrous du mux

| Source | Topic | Priorité | Expiration |
|---|---|---:|---:|
| Manette | `/cmd_vel_joy` | 100 | 0,2 s |
| Clavier | `/cmd_vel_teleop` | 90 | 0,5 s |
| Code étudiant | `/cmd_vel_student` | 20 | 0,5 s |
| Navigation | `/cmd_vel_nav` | 10 | 0,5 s |

| Verrou | Topic | Priorité | Comportement configuré |
|---|---|---:|---|
| Urgence | `/emergency_stop` | 200 | `timeout=0.0` |
| Stop | `/block_stop` | 190 | `timeout=0.0` |
| Blocage autonome | `/block_autonome` | 85 | `timeout=0.0` |

Les sources dont la priorité est inférieure au verrou actif sont bloquées. Le verrou autonome laisse donc passer clavier et manette mais bloque navigation **et** code étudiant. Le mode `Suiveur` utilise le même verrou que `Manuel`; aucun contrôleur suiveur complet n’est fourni dans la chaîne principale.

La machine d’états publie son urgence sur **`/emergency_stop_2`**, alors que le mux écoute `/emergency_stop`. Cette divergence est réelle. Elle est distincte de la souscription de la machine à l’urgence du PLC. Ne pas relier sans réflexion sa sortie à sa propre entrée, ce qui créerait une réinjection. Voir C05.

## États et transitions autorisées

| Demande / méthode | Origine autorisée | Destination |
|---|---|---|
| `Auto()` | Start, Manuel, Suiveur | Autonome |
| `Joy()` | Start, Autonome, Suiveur | Manuel |
| `Follower()` | Start, Autonome, Manuel | Suiveur |
| `Fin()` | Autonome, Manuel, Suiveur, Stop | Start |
| `Start()` | Stop | Start |
| `Stop()` | Tout état sauf Arret_Urgence | Stop |
| `Urgence()` | Tout état | Arret_Urgence |
| `Fin_Urgence()` | Arret_Urgence | Start |

Une demande du même mode actif ne provoque pas nécessairement de nouvelle transition. Le panneau demandant `Start` appelle `Fin_Urgence()` si nécessaire, sinon `Fin()`. Une transition refusée publie un `StateInfo` avec sa cause.

La machine émet `/robot_state` à 1 Hz et immédiatement lors d’une transition. En Start/Stop elle active `/block_stop`; en Manuel/Suiveur elle active `/block_autonome`; en Autonome elle désactive ce dernier.

## Conditions de transmission au PLC

`twist_callback` ne relaie `/cmd_vel` que si l’état n’est ni Start, ni Stop, ni Arret_Urgence, **et si le retour `/plc_state` vaut exactement `Start`**. Quand une commande est bloquée, le callback ne publie pas immédiatement un Twist nul. Le watchdog `plc_com` met la cible à zéro après 0,5 s sans commande et applique sa rampe; ce n’est pas une garantie d’arrêt matériel instantané.

Le retour PLC 3 est décodé `Idle`. Les modes actifs ROS sont pourtant envoyés au PLC avec le code 3. Il faut confronter ce handshake au programme PLC réel pour déterminer les états d’autorisation attendus. Le code PLC n’étant pas fourni, aucune séquence « réparée » n’est inventée dans ce wiki.

## Surveillance réellement présente

Après 3 s, vérification toutes les 0,1 s. Une caméra vide/invalide ou un scan invalide déclenche une urgence. Après réception d’au moins un message valide, leur absence pendant 0,5 s provoque aussi une urgence. Un ID moteur nul reçu déclenche une urgence.

Limites : un capteur jamais reçu n’est pas refusé par ces tests conditionnels; les retours moteur n’ont pas ici de timeout; les champs d’erreur moteur ne sont pas utilisés comme interverrouillage dans ce code. Les souscriptions caméra et scan utilisent une QoS fiable par défaut : vérifier leur compatibilité avec les pilotes avant de conclure à une panne physique.

## Observer une demande sans la confondre avec une acceptation

```bash
ros2 topic echo /robot_state
ros2 topic echo /minos/state_info --qos-durability transient_local
ros2 topic info /cmd_vel_nav --verbose
ros2 node info /twist_mux
ros2 node info /state_machine
```

Le nom de la machine est `/state_machine` lorsqu’il est imposé par `hardware.launch.py`, et `/robot_state_machine` lors d’un `ros2 run` direct. Toujours confirmer les noms avec `ros2 node list`.
