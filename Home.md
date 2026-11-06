# Minos — Wiki technique

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

Documentation de reprise du projet Minos : installation, simulation, robot réel, SLAM, navigation et maintenance. Le point d’entrée logiciel est **`minos_bringup`**. Les procédures utilisent Bash et un workspace placé dans **`~/Minos`**, car plusieurs launchs enregistrent les cartes dans ce chemin précis.

## Commencer selon son objectif

| Objectif | Parcours |
|---|---|
| Installer sur une machine neuve | [Prérequis](Prerequis) → [Installer ROS 2](Installation-ROS2) → [Dépendances et compilation](Installation-Minos) |
| Voir Minos dans Gazebo | [Simulation pas à pas](Simulation) |
| Démarrer le robot physique | [Réseau et matériel](Reseau-et-materiel) → [Robot réel](Robot-reel) |
| Faire une carte | [SLAM et cartes](SLAM-et-cartes) |
| Reprendre une carte existante | [Localisation](Localisation) |
| Envoyer un objectif Nav2 | [Navigation](Navigation) |
| Comprendre ou modifier le logiciel | [Architecture](Architecture) → [Packages](Packages) → [Développement](Developpement) |
| Installer ces pages dans GitHub | [Publication du wiki](Publication-du-wiki) |

## Ce qui est documenté

Ce wiki est basé sur **`src(1).zip`**, fourni pour cette documentation, et non sur une branche Git supposée. Il couvre les **15 packages ROS détectés**, le dossier historique `minos_simulation_nav2`, les principaux fichiers de configuration et tous les launchs des packages.

Le robot est une plateforme différentielle. En réel, ROS échange avec le PLC par TCP; l’odométrie des roues et l’IMU alimentent un EKF. RTAB-Map produit la carte et la correction `map → odom`. Nav2 calcule les commandes de déplacement. [Voir l’architecture](Architecture).

## État de référence

| Élément | Constat dans l’archive |
|---|---|
| Environnement visé | Ubuntu 24.04, ROS 2 Jazzy, Gazebo Harmonic |
| Entrée simulation | `ros2 launch minos_bringup sim.launch.py world:=office` |
| Entrée robot | `ros2 launch minos_bringup robot.launch.py` |
| SLAM simulation | `rtabmap_cam.launch.py` : RGB-D + scan, odométrie externe |
| SLAM réel | `rtabmap.launch.py` : entrées caméra désactivées dans ce fichier |
| Contrôleur Nav2 | Regulated Pure Pursuit, et non MPPI |
| Carte réelle par défaut | `~/Minos/src/minos_navigation/maps/minos_real.db` |
| Carte simulation par défaut | `~/Minos/src/minos_navigation/maps/minos_sim_<world>.db` |
| UR et Nuketown | Package `minos_ur_sim` et monde Nuketown absents de cette archive |

**À lire avant le premier lancement : [État du code et corrections](Etat-du-code).** La version transmise contient des incohérences de téléopération, de routage des vitesses et de paramètres EKF. Le wiki décrit les fichiers tels qu’ils sont et identifie séparément les corrections proposées. Les exemples portant la mention « après corrections » en dépendent.

## Comment lire les pages

- **Constat source** : directement observable dans l’archive.
- **Procédure à exécuter** : commande destinée à la machine Ubuntu du projet; son résultat attendu est expliqué.
- **À valider** : dépend de la version installée, de la calibration, du PLC ou du matériel.
- **Correction proposée** : changement recommandé, non appliqué à l’archive.

La rédaction repose sur une analyse statique. Aucun lancement ROS, aucune compilation ROS et aucun essai physique n’ont été exécutés dans l’environnement de rédaction, qui ne contient pas ROS. Les vérifications réalisées et l’empreinte de l’archive figurent dans [Périmètre et validation](Perimetre-et-validation).
