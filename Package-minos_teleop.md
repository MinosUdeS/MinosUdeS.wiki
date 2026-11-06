# Package — minos_teleop

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Package CMake de ressources launch/config. Il utilise `joy_node`, `teleop_twist_joy/teleop_node` et un mux optionnel par le choix du launch. Le clavier Minos est dans `minos_hardware`.

| Launch | Contenu |
|---|---|
| `joystick.launch.py` | Joy → Twist `/cmd_vel_joy`, argument `use_sim_time` |
| `teleop.launch.py` | Inclut joystick, démarre un mux et publie `/manuel_active=true` une fois |

## Configuration

Le share recherché par `joystick.launch.py` est `minos_teleop`. Le YAML joystick garde axes 1/0, enable index 4 et turbo index 5. La copie du mux écoute désormais `/cmd_vel_nav_safe`, comme celle du bringup.

La téléop complète n’a pas changé : elle force le temps simulé et peut doubler le mux déjà lancé par les deux bringups.

## Utilisation avec le mux d’infrastructure

Conserver `teleop=false` dans le bringup, puis lancer dans un autre terminal :

```bash
ros2 launch minos_teleop joystick.launch.py use_sim_time:=false
```

Utiliser true en simulation. Le joystick seul ne publie pas `/manuel_active`; sur le réel, sélectionner Manuel au panneau ou au bouton B. Le bouton enable de vitesse et le mode Manuel sont deux autorisations différentes.

Vérifier `/joy`, `/cmd_vel_joy`, les verrous, `/cmd_vel`, puis `/cmd_vel_state_mach` sur le réel. Les limites clavier modifiées ne changent pas les échelles manette. [Téléopération](Teleoperation).

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `exec_depend` | `joy` |
| `exec_depend` | `teleop_twist_joy` |
| `exec_depend` | `twist_mux` |
| `test_depend` | `ament_lint_auto` |
| `test_depend` | `ament_lint_common` |

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `joystick.launch.py` | `ros2 launch minos_teleop joystick.launch.py --show-args` |
| `teleop.launch.py` | `ros2 launch minos_teleop teleop.launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/minos_teleop/CMakeLists.txt` | Installation / compilation |
| `src/minos_teleop/config/joystick.yaml` | Configuration |
| `src/minos_teleop/config/twist_mux.yaml` | Configuration |
| `src/minos_teleop/launch/joystick.launch.py` | Composition, arguments, remappings |
| `src/minos_teleop/launch/teleop.launch.py` | Composition, arguments, remappings |
| `src/minos_teleop/package.xml` | Manifeste et dépendances déclarées |
