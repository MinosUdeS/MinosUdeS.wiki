# Archives, prototypes et éléments hors packages

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## `minos_simulation_nav2`

Ce dossier contient des launchs AMCL, SLAM, exploration et simulation, ainsi que des essais de contrôleur et de détection de murs. **Il ne contient pas de `package.xml`, `setup.py` ni `CMakeLists.txt` dans l’archive.** Il n’est donc pas découvert comme package ROS autonome par colcon et une commande `ros2 launch minos_simulation_nav2 ...` ne fonctionnera pas sur cette seule base.

Plusieurs chemins attendus, tels qu’une carte, un `navigation.yaml` ou un `ekf.yaml`, ne sont pas livrés dans cette arborescence. `controller/first_controller.py` contient une erreur de syntaxe ligne 387. Ces fichiers sont des éléments de récupération ou de recherche, pas le parcours recommandé pour démarrer Minos.

`detection/walls_detection.py` traite `/scan`, fait du filtrage et de la segmentation puis publie des `MarkerArray` sur `/cluster_walls`, `/cluster` et `/wall_lines`. Il utilise NumPy/SciPy. Son existence ne signifie pas qu’un suivi de murs est intégré aux modes de la machine d’états.

## Launch SLAM historique de `minos_description`

`slam.launch.py` compose une autre chaîne avec slam_toolbox, un EKF, des publishers d’articulations et Nav2. Il fait référence à des fichiers de configuration qui ne sont pas tous présents dans le package. Il peut également doubler des fonctions si lancé en parallèle du bringup principal. Le guide actuel utilise `minos_bringup` et RTAB-Map.

`robot_display.launch.py` sert à visualiser le modèle avec des positions d’articulations de démonstration. Il ne fournit ni communication PLC, ni odométrie physique, ni navigation autonome.

## `estimation_module` et `test_script`

Ces deux dossiers sont de vrais packages, détaillés dans leurs fiches. Le premier est un ancien environnement d’estimation avec des défauts de code. Le second propose des conversions et comparaisons statistiques. Les résidus calculés à partir de sorties filtrées moins mesures ne sont pas les innovations internes complètes du filtre avec covariance d’innovation; ne pas en déduire une validation statistique complète de l’EKF.

## Autres fichiers

`src/commande_ros2` contient des commandes historiques pointant parfois vers `minos_application`, TurtleBot ou des chemins d’anciens utilisateurs. Ces packages/chemins ne définissent pas la version courante. `src/AMR/Test.py` est vide dans cette archive et n’a aucune intégration dans les bringups.

Le dossier `doc` contient des notes de conversion CAO et un inventaire d’environnement Python. La documentation livrée ici ne reproduit pas les fichiers de clés ni leurs contenus; ils ne sont pas nécessaires aux procédures ROS du wiki.

## Pour réutiliser un prototype

Identifier le besoin exact, isoler le composant dans un package maintenu, corriger ses imports et entrées/sorties, ajouter ses dépendances, remplacer les chemins absolus et définir un test observable. Puis seulement l’intégrer au bringup ou à un mode. Conserver une commande simple de lancement isolé pour le diagnostic.
