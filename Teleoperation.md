# Téléopération au clavier et à la manette

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Choisir un seul chemin de commande

| Outil | Commande | Sortie |
|---|---|---|
| Clavier Minos | `ros2 run minos_hardware key_controller` | Réel : `/cmd_vel_teleop` <br> si `/clock` détecté : `/cmd_vel` |
| Clavier standard | `ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r cmd_vel:=/cmd_vel_teleop` | `/cmd_vel_teleop` |
| Manette | Launch `minos_teleop joystick.launch.py` | `/cmd_vel_joy` |
| Mux autonome | `ros2 launch minos_bringup twist_mux.launch.py` | `/cmd_vel` |


## Clavier Minos

Lancer le programme dans un terminal interactif ayant le focus. Les limites sont codées dans le module, pas déclarées comme paramètres ROS.

| Touche | Effet |
|---|---|
| W / S | Augmenter/diminuer la consigne x, bornée à ±0,25 m/s |
| A / D | Augmenter/diminuer la rotation, bornée à ±0,3 rad/s |
| Espace | Mettre les deux consignes à zéro |
| P | Demande Manuel |
| O | Demande Autonome |
| U | Demande Urgence |
| Y | Demande fin d’urgence |
| Ctrl+C | Quitter et tenter d’envoyer une commande nulle |

La consigne est republiée à 10 Hz et reste active entre les touches. Les deux axes peuvent s’additionner. `X` est annoncé par certains logs mais son traitement est commenté. Les commandes Stop/Start `T/R` existent côté machine d’états, mais le clavier actuel ne les publie pas.

## Manette
La configuration de la manette se fait à partir du fichier de configuration `joystick.yaml` dans le package `minos_teleop`. La configuration des boutons a été fait avec une manette Xbox 360. Si une autre manette est utilisée, il est possible que le nœud devra être reconfiguré.
###  Configuration des boutons

| Fonction | Bouton|
|---|---|
| Deadman switch | `LB` |
| Bouton turbo | `RB` |
### Configuration pour la machine à états
| Mode | Bouton | Index |
|---|---|---|
| Autonome | `A` | `index 0` |
| Manuel | `B` | `index 1` |
| Urgence | `Logo` | `index 8` |
| Fin urgence | `Start` | `index 7` |

## Diagnostiquer une absence de mouvement

1. Vérifier que `/joy` ou `/cmd_vel_teleop` reçoit des messages.
2. Vérifier les types `Twist` et la sortie `/cmd_vel_joy`.
3. Vérifier les sources actives et verrous du mux.
4. Vérifier `/cmd_vel` puis `/cmd_vel_state_mach` sur le réel.
5. Vérifier l’état ROS accepté et le retour PLC `Start`.
6. Vérifier les deux connexions TCP et les retours moteurs.

Ne pas publier directement sur `/cmd_vel_state_mach` pour faire disparaître un blocage de mode : cela contournerait la logique que l’on cherche à diagnostiquer.
