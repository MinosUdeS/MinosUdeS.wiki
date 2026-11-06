# Package — minos_interfaces

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Définit les deux interfaces ROS personnalisées partagées par les nœuds Python du hardware et le plugin C++ RViz. C’est un package `ament_cmake` utilisant `rosidl_generate_interfaces`; il n’installe aucun nœud ou launch.

```bash
ros2 interface show minos_interfaces/msg/MotorState
ros2 interface show minos_interfaces/msg/StateInfo
```

## `MotorState`

Décrit un retour d’un moteur avec timestamp ROS, ID CAN, positions, courant, ERPM, température et erreur. Les positions et vitesses sont des entiers 16 bits dans le schéma transmis. Le nom d’un champ ne prouve pas sa résolution physique : le courant ne reçoit pas de facteur dans le Python, et la vitesse reçue est multipliée par 10. [Contrat PLC](Protocole-PLC).

`pos_rad` est un `int16`; `plc_com` y stocke les radians après conversion et troncature. Une modification vers un flottant est une évolution d’interface à répercuter dans tous les consommateurs, pas un changement purement cosmétique.

## `StateInfo`

Événement informatif avec `stamp`, `kind`, état courant, état demandé et cause lisible. Les constantes sont `KIND_EMERGENCY=0` et `KIND_REFUSED=1`. Le panneau utilise la durabilité transient local pour pouvoir lire le dernier événement même s’il démarre ensuite.

Cet événement n’est ni une requête de mode ni une commande de vitesse. Les demandes passent par `/minos/state_request` en String; l’état accepté passe par `/robot_state`.

## Modifier les messages

Revoir simultanément les plages et unités, le producteur PLC/Python, la machine et le panneau. Recompiler les dépendants et redémarrer les processus sur toutes les machines concernées. Après compilation, comparer `ros2 interface show` à la version attendue sur l’IPC et le poste RViz. Un overlay ancien peut conserver une autre définition malgré un fichier source modifié.

Les définitions exactes de l’archive sont reproduites plus bas sur cette page. Elles documentent l’existant; les défauts de types ou de plages n’y sont pas corrigés implicitement.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `build_depend` | `rosidl_default_generators` |
| `build_depend` | `builtin_interfaces` |
| `build_depend` | `std_msgs` |
| `exec_depend` | `rosidl_default_runtime` |
| `exec_depend` | `builtin_interfaces` |
| `exec_depend` | `std_msgs` |

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

Aucun launch propre dans ce package.

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_interfaces/CMakeLists.txt` | Installation / compilation |
| `src/minos_interfaces/msg/MotorState.msg` | Définition d’interface ROS |
| `src/minos_interfaces/msg/StateInfo.msg` | Définition d’interface ROS |
| `src/minos_interfaces/package.xml` | Manifeste et dépendances déclarées |
