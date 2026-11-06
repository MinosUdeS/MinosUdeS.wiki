# Prérequis et conventions

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Plateforme visée

Utiliser **Ubuntu 24.04 Noble + ROS 2 Jazzy** pour reprendre cette version. Gazebo Harmonic est l’association recommandée avec Jazzy par le projet Gazebo. Le nom « Gazebo » désigne ici `gz sim`, avec `ros_gz`, et non les anciens launchs de Gazebo Classic. [Références officielles](Sources-officielles).

Pour la simulation, prévoir un environnement graphique fonctionnel et une accélération 3D. Le rendu du LiDAR GPU et de la caméra dépend de Gazebo; la physique seule ne garantit pas la présence des images. Sur l’IPC réel, la GUI peut tourner sur un autre ordinateur : [Réseau](Reseau-et-materiel).

## Conventions

| Notation | Signification |
|---|---|
| `~/Minos` | Workspace complet : `src`, puis `build`, `install`, `log` après compilation |
| `src/minos_navigation/...` | Chemin relatif au workspace |
| `/map`, `/scan` | Topics ROS absolus |
| `map`, `odom`, `base_footprint` | Frames TF, sans `/` initial |
| `use_sim_time:=true` | Temps de `/clock` en simulation |
| `use_sim_time:=false` | Horloge réelle |
| x, y, z | Mètres, axes ROS x vers l’avant, y vers la gauche, z vers le haut |
| roll, pitch, yaw | Radians, sauf un script indiquant explicitement des degrés |

Une **frame** n’est pas un topic. `/odom` transporte un `Odometry`; `odom` est un repère. Ne pas remplacer un nom de frame par `/odom` : les slashs initiaux dans les noms de frames provoquent notamment des erreurs TF/RTAB-Map.

## Les notions ROS utiles

Un package rassemble du code ou de la configuration. Un nœud est un processus ou composant ROS en cours d’exécution. Un topic diffuse des messages, un service traite une requête ponctuelle et une action représente une tâche longue, comme `navigate_to_pose`. Un fichier launch compose plusieurs nœuds et transmet des arguments.

Le **sourcing** ajoute les packages installés à l’environnement du terminal. Il ne compile rien et ne démarre aucun nœud. Il faut le refaire dans chaque terminal utilisé, ou l’automatiser dans sa configuration shell.

```bash
source /opt/ros/jazzy/setup.bash
source "$HOME/Minos/install/setup.bash"
```

Un changement de fichier Python ou de configuration peut être reflété par `--symlink-install`, selon la manière dont le fichier est installé. Une modification du manifeste, des fichiers installés, des entry points, d’une interface ou du C++ exige une recompilation. Recompiler le package concerné reste une méthode explicite et simple.

## Vérifier la machine

```bash
lsb_release -a
uname -m
locale
echo "$SHELL"
```

Attendu : Ubuntu 24.04, architecture disposant des binaires Jazzy et locale UTF-8. La présence d’un autre ROS dans `.bashrc` peut expliquer qu’un terminal charge des packages incompatibles. Vérifier `echo "$ROS_DISTRO"` après sourcing.
