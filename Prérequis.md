# Prérequis et conventions

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Plateforme visée

Le projet est basé sur **ROS 2 Jazzy** sur **Ubuntu 24.04 Noble**. L'installation de ROS peut se faire en suivant [les instructions officielles](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).

Pour la simulation, prévoir un environnement graphique fonctionnel et une accélération 3D. Le rendu du LiDAR GPU et de la caméra dépend de Gazebo; la physique seule ne garantit pas la présence des images. Sur l’IPC réel, la GUI peut tourner sur un autre ordinateur : [Réseau](Reseau-et-materiel).


[Références officielles](Sources-officielles) contient les informations utiles en lien avec les différents packages externes utilisés dans le projet.
## Dépendances

Le projet est basé sur ROS2. Il est fortement recommendé d'avoir une bonne connaissance des bases de ROS2 avant de travailler sur ce projet. Les principes de bases ne sont pas expliqués dans cette documentation. Il en va de même pour les packages ROS externes utilisés dans ce projet.

| Nom | Description |
|---|---|
|[ROS 2 Jazzy](https://docs.ros.org/en/jazzy/index.html) | Intergiciel critique au fonctionnement de la partie logicielle |
|[Nav2](https://docs.nav2.org/jazzy/) | Gère la navigation autonome |
|[RTAB-Map](https://introlab.github.io/rtabmap/)| Gère la cartographie et la localisation (SLAM) |
|[Robot localization](https://docs.ros.org/en/noetic/api/robot_localization/html/index.html) | EKF qui filtre l'odométrie |
|[Joy](https://index.ros.org/p/joy/) |Permet de lire les entrées d'une manette de jeu |
|[twist_mux](https://wiki.ros.org/twist_mux) | Permet de gérer plusieurs sources de commandes moteur |
|[Gazebo](https://gazebosim.org/docs/harmonic/getstarted/) | Simulation du robot |

## Vérifier la machine

```bash
lsb_release -a
uname -m
locale
echo "$SHELL"
```

Attendu : Ubuntu 24.04, architecture disposant des binaires Jazzy et locale UTF-8. La présence d’un autre ROS dans `.bashrc` peut expliquer qu’un terminal charge des packages incompatibles. Vérifier `echo "$ROS_DISTRO"` après sourcing.
