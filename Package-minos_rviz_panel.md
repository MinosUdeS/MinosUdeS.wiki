# Package — minos_rviz_panel

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Rôle

Plugin Qt5/C++ pour RViz, classe `minos_rviz_panel::MyPanel`, nom visible **`minos_rviz_panel/Minos interface`**. Il est chargé dans RViz, pas lancé avec un `ros2 run` autonome. Le `plugins.xml` l’enregistre via pluginlib comme `rviz_common::Panel`.

Après compilation et sourcing, démarrer RViz puis **Panels → Add New Panel** et choisir le panneau. Sauvegarder la configuration RViz si l’équipe veut le retrouver aux prochains démarrages.

## Contrat ROS

| Sens | Topic | Type | Usage |
|---|---|---|---|
| Sortie | `/minos/state_request` | String | Demander un mode |
| Entrée | `/robot_state` | String | Afficher l’état accepté |
| Entrée | `/minos/state_info` | StateInfo | Causes d’urgence et refus |

Le callback ROS utilise des invocations Qt en file pour mettre à jour les widgets du thread graphique. Le panneau distingue visuellement Start, Autonome, Manuel, Suiveur, Stop et Arret_Urgence. L’état initial est inconnu tant qu’il n’a rien reçu.

## Délais et retour d’information

Le timer GUI vérifie toutes les 200 ms. Après 3 s sans état, le badge indique « hors ligne »; après 3 s sans confirmation, la demande est indiquée comme non confirmée. Un refus reste visible environ 8 s. Les événements StateInfo sont souscrits en reliable/transient local.

Les demandes sont des requêtes, pas des confirmations. La machine peut les refuser et publier une cause. En simulation, la machine d’états n’est pas démarrée par le bringup; une démo qui réagit au topic de requête peut bouger sans que le panneau confirme un état. [Démo](Exploration-et-demo).

## Compilation et diagnostic

Le package dépend notamment de `minos_interfaces`, `rviz_common`, pluginlib et Qt Widgets. Vérifier les clés rosdep Qt du manifeste, puis construire les dépendances avec `colcon build --packages-up-to minos_rviz_panel --symlink-install`.

Si le panneau est absent, vérifier le sourcing du terminal RViz et l’export pluginlib. S’il est visible mais reste en attente, examiner `/robot_state` et les domaines ROS. S’il affiche un refus, lire la cause au lieu de répéter la demande ou de commander directement les moteurs.

## Dépendances déclarées dans le manifeste

Cette liste décrit `package.xml`; elle peut être incomplète pour le runtime. Les groupes à installer sont dans [Installation Minos](Installation-Minos).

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

Aucun exécutable autonome propre à ce package; ressources de launch/configuration, interfaces ou plugin selon son rôle décrit plus haut.

## Fichiers sources de référence

Chemins relatifs au workspace d’origine. Les fichiers volumineux de meshes et les bibliothèques tierces incluses ne sont pas recopiés dans le wiki.

| Chemin | Fonction du fichier |
|---|---|
| `src/minos_rviz_panel/CMakeLists.txt` | Cibles et installation CMake |
| `src/minos_rviz_panel/include/minos_rviz_panel/minos_panel.hpp` | Déclarations C++ |
| `src/minos_rviz_panel/package.xml` | Manifeste, nom ROS et dépendances |
| `src/minos_rviz_panel/plugins.xml` | Export pluginlib RViz |
| `src/minos_rviz_panel/src/minos_panel.cpp` | Implémentation ou ressource du package |
