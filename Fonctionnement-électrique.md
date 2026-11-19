# Fonctionnement électrique du robot

## Vue d'ensemble

L'architecture électrique du système repose sur un robot autonome mobile (AMR) servant de plateforme principale. Celui-ci fournit l'alimentation nécessaire aux différents modules électroniques et assure les communications entre les composantes du projet. Les principaux éléments reliés au robot sont un ordinateur industriel (IPC), un automate programmable industriel (PLC), un moteur de commande, un capteur lidar ainsi qu'une interface utilisateur accessible par le Web.

## Distribution de l'énergie

L'énergie électrique est fournie par la batterie du robot. Cette énergie est distribuée aux différents équipements embarqués grâce à un système de conversion et de protection électrique permettant d'obtenir les niveaux de tension requis par chacun des composants. Des dispositifs de sécurité, tels que des fusibles et des interrupteurs de protection, assurent la fiabilité du système.

## Ordinateur industriel (IPC)

L'ordinateur industriel constitue l'unité principale de traitement. Il exécute les logiciels de navigation, de contrôle et de supervision du robot. Il reçoit les informations provenant des capteurs, traite les données en temps réel et transmet les commandes aux différents actionneurs.

## Automate programmable (PLC)

L'automate programmable industriel (PLC) assure la gestion des entrées et sorties ainsi que le contrôle des fonctions industrielles du système. Il permet d'interfacer le robot avec les équipements externes tout en garantissant une exécution fiable et sécuritaire des opérations.

## Capteur lidar

Le lidar est utilisé pour la perception de l'environnement. Il mesure en continu les distances entre le robot et les obstacles afin de créer une cartographie de l'espace de travail. Ces données sont transmises à l'IPC pour permettre la localisation du robot et la planification des déplacements.

## Commande du moteur

Le moteur est piloté à partir de consignes générées par l'ordinateur industriel. La communication entre le contrôleur et le moteur permet de réguler la vitesse, la position et le couple selon les besoins de l'application. Les informations de retour du moteur sont également utilisées pour assurer un contrôle précis du système.

## Communication ROS2

L'ensemble des composantes logicielles communique à l'aide du middleware ROS2 (Robot Operating System 2). Cette infrastructure permet l'échange de données entre les capteurs, les algorithmes de navigation et les actionneurs. ROS2 facilite également le développement modulaire du projet et l'intégration de nouvelles fonctionnalités.

## Interface Web

Une interface Web a été développée afin de permettre la supervision et le contrôle du robot à distance. Cette interface communique avec l'IPC par l'intermédiaire du réseau du robot et permet de consulter l'état du système, les diagnostics ainsi que les informations relatives aux missions exécutées.

## Schéma fonctionnel simplifié

<img width="1039" height="679" alt="image" src="https://github.com/user-attachments/assets/3ad9455e-71c0-4005-8655-9dc1427968c3" />

