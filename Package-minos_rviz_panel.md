# Package — minos_rviz_panel

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle et chargement

Plugin Qt5/C++ `minos_rviz_panel::MyPanel`, visible sous **`minos_rviz_panel/Minos interface`**. Il s’ajoute dans RViz via **Panels → Add New Panel**, après compilation et sourcing. `plugins.xml` l’exporte comme `rviz_common::Panel`.

## Contrat ROS et modes

| Sens | Topic | Type | Usage |
|---|---|---|---|
| Sortie | `/minos/state_request` | String | Demander un mode |
| Entrée | `/robot_state` | String | État effectivement annoncé |
| Entrée | `/minos/state_info` | StateInfo | Refus et causes d’urgence |

Le sélecteur contient Start, Autonome, Manuel et Stop; l’urgence est une action dédiée. Suiveur a été retiré. Manuel est maintenant violet et Stop orange. Les zones de transition et de cause ont des hauteurs minimales de 60 et 120 pixels pour accueillir les messages.

Les mises à jour ROS passent par des invocations Qt en file vers le thread graphique. L’état initial reste inconnu jusqu’au premier message.

## Délais et diagnostic

Vérification GUI toutes les 200 ms; hors ligne après 3 s sans état; demande non confirmée après 3 s; refus conservé environ 8 s. StateInfo utilise reliable/transient local.

Le panneau envoie une demande, que la machine peut refuser. En simulation, le bringup ne lance pas cette machine : le panneau peut donc rester hors ligne alors que la démo écoute les requêtes. [Démo](Exploration-et-demo).

Pour compiler avec ses dépendants nécessaires : `colcon build --packages-up-to minos_rviz_panel --symlink-install`. Vérifier les clés rosdep Qt. Un panneau absent implique de contrôler overlay/export pluginlib; un panneau présent sans état implique de contrôler topics, domaines et machine.

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `depend` | `rclcpp` |
| `depend` | `rviz_common` |
| `depend` | `pluginlib` |
| `depend` | `std_msgs` |
| `depend` | [minos_interfaces](Package-minos_interfaces) |
| `build_depend` | `qtbase5-dev` |
| `exec_depend` | `libqt5-widgets` |
| `test_depend` | `ament_lint_auto` |
| `test_depend` | `ament_lint_common` |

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
| `src/minos_rviz_panel/CMakeLists.txt` | Installation / compilation |
| `src/minos_rviz_panel/include/minos_rviz_panel/minos_panel.hpp` | Implémentation ou ressource |
| `src/minos_rviz_panel/package.xml` | Manifeste et dépendances déclarées |
| `src/minos_rviz_panel/plugins.xml` | Implémentation ou ressource |
| `src/minos_rviz_panel/src/minos_panel.cpp` | Implémentation ou ressource |
