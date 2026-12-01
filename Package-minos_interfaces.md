# Package — minos_interfaces

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Définit les deux interfaces ROS personnalisées du projet.

```bash
ros2 interface show minos_interfaces/msg/MotorState
ros2 interface show minos_interfaces/msg/StateInfo
```

## `MotorState`

Interface pour décrire l'état d'un moteur.

| Nom | Type | Description |
|---|---|---|
| `can_id` | `int16` | Identifiant du moteur |
| `pos_deg` | `int16` | Position de l'encodeur en degré | 
| `pos_rad` | `int16` | Position de l'encodeur en radian |
| `cur_a` | `int16` | Courant en ampère |
| `spd_erpm` | `int16` | Vitesse de l'encodeur en _erpm_ |
| `temp_c` | `int8` | Température en C° |
| `err` | `uint8` | Code d'erreur de l'encodeur |

`pos_rad` est un `int16`; `plc_com` y stocke les radians après conversion et troncature ([Contrat PLC](Protocole-PLC)). Une modification vers un flottant est une évolution d’interface à répercuter dans tous les consommateurs, pas un changement purement cosmétique.

## `StateInfo`
Message contenant l'information de l'état de la machine à état lors d'un changement d'état.


| Nom | Type | Description |
|---|---|---|
| `stamp` | `builtin_interfaces/Time` | Horodatage (**timestamp**) du message |
| `kind `| `uint8` | Type d'état de la requête de changement d'état (voir tableau ci-dessous) |
| `state` | `string` | État lors du changement d'état |
| `requested` | `string` | État demandé (voir tableau ci-dessous) |
| `reason` | `string` | Description lisible pour l'utilisateur |

### Valeurs pour l'entrée `kind`
| Nom | Valeur | Description |
|---|---|---|
| `KIND_EMERGENCY` | 0 | État d'urgence |
| `KIND_REFUSED` | 1 | Refus de changement d'état |
| `KIND_PENDING` | 2 | Requête d'état enregistrer, en attente du PLC |
| `KIND_CANCELLED` | 3 | Requête en attente annulé |

## Dépendances déclarées dans le manifeste

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `build_depend` | `rosidl_default_generators` |
| `build_depend` | `builtin_interfaces` |
| `build_depend` | `std_msgs` |
| `exec_depend` | `rosidl_default_runtime` |
| `exec_depend` | `builtin_interfaces` |
| `exec_depend` | `std_msgs` |