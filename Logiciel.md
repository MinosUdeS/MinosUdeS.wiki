# Logiciel — Documentation technique

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Documentation de la partie logicielle de MINOS : installer ROS 2 et les dépendances, compiler, utiliser la simulation ou le robot réel, comprendre les packages, cartographier, naviguer et diagnostiquer. Le point d’entrée est **`minos_bringup`**. Les commandes utilisent Bash et le workspace **`~/Minos`**.

Cette édition correspond à **`src(2).zip`**, analysé le **5 novembre 2026**. Elle remplace la documentation du premier ZIP. Les valeurs et schémas décrivent cette archive et les configurations qui y sont présentes.

## Commencer selon son objectif

| Objectif | Parcours |
|---|---|
| Installer sur une machine neuve | [Prérequis](Prerequis) → [Installer ROS 2](Installation-ROS2) → [Installer et compiler Minos](Installation-Minos) |
| Voir et piloter le modèle | [Simulation pas à pas](Simulation) |
| Démarrer le robot physique | [Réseau et matériel](Reseau-et-materiel) → [Robot réel](Robot-reel) |
| Comprendre les nouveaux circuits | [Changements de version](Changements-version) → [Caméra et ICP](Camera-et-ICP) |
| Faire puis conserver une carte | [SLAM et cartes](SLAM-et-cartes) |
| Reprendre une carte | [Localisation](Localisation) |
| Envoyer un objectif | [Navigation](Navigation) |
| Vérifier une installation | [Validation progressive](Validation-pas-a-pas) |
| Modifier le logiciel | [Architecture](Architecture) → [Packages](Packages) → [Développement](Developpement) |
| Publier dans GitHub | [Publication du wiki](Publication-du-wiki) |

## Configuration de cette version

| Élément | Valeur observée |
|---|---|
| Environnement visé | Ubuntu 24.04, ROS 2 Jazzy, Gazebo Harmonic |
| Bringup réel | `ros2 launch minos_bringup robot.launch.py` |
| Bringup simulation | `ros2 launch minos_bringup sim.launch.py world:=office` |
| SLAM par défaut des deux bringups | `rtabmap_cam.launch.py`, RGB-D + scan |
| Odométrie visuelle | Désactivée dans les deux bringups |
| Odométrie ICP | Activée, sortie distincte `/icp_odom`, sans TF publié |
| EKF | `/odom` + `/icp_odom` + `/imu/data` → `/odometry/filtered` |
| TF locaux / globaux | EKF : `odom → base_footprint`; RTAB-Map : `map → odom` |
| Commande Nav2 | `/cmd_vel_nav` → `/cmd_vel_smoothed` → `/cmd_vel_nav_safe` → mux |
| Mux des bringups | Lancé par défaut en réel **et en simulation** |
| Contrôleur Nav2 | Regulated Pure Pursuit, fréquence demandée 50 Hz |
| Clavier Minos | Limites ±0,25 m/s et ±0,3 rad/s |
| Modes ROS | Start, Manuel, Autonome, Stop, Arret_Urgence |
| Bases cartographiques fournies | **Aucune `.db` dans cette archive** |

## Périmètre et niveau de preuve

Les **15 packages avec manifeste**, leurs exécutables, les launchs, les configurations et les interfaces sont documentés. Le dossier historique `minos_simulation_nav2`, les notes et prototypes sont distingués du parcours principal. Les sources UR/Nuketown ne figurent toujours pas dans cette archive.

Les informations sont issues d’une lecture statique du source et de références officielles. La compilation ROS, les lancements Gazebo et les essais PLC restent à réaliser sur les machines du projet. Les contrôles effectivement réalisés sur la documentation sont consignés dans [Périmètre et validation](Perimetre-et-validation).
