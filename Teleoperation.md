# Téléopération au clavier et à la manette

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Choisir un seul chemin de commande

| Outil | Commande | Sortie |
|---|---|---|
| Clavier Minos | `ros2 run minos_hardware key_controller` | Réel : `/cmd_vel_teleop`; si `/clock` détecté : `/cmd_vel` |
| Clavier standard | `ros2 run teleop_twist_keyboard teleop_twist_keyboard --ros-args -r cmd_vel:=/cmd_vel_teleop` | `/cmd_vel_teleop` |
| Manette | Launch `minos_teleop joystick.launch.py` après C01 | `/cmd_vel_joy` |
| Mux autonome | `ros2 launch minos_bringup twist_mux.launch.py` | `/cmd_vel` |

La téléopération complète `teleop.launch.py` crée elle-même un mux. Sur le réel, le bringup en crée déjà un par défaut. Il faut en conserver **une seule instance**. [C02](Etat-du-code) explique aussi l’horloge simulation forcée dans ce launch.

## Clavier Minos

Lancer le programme dans un terminal interactif ayant le focus. Les limites sont codées dans le module, pas déclarées comme paramètres ROS.

| Touche | Effet |
|---|---|
| W / S | Augmenter/diminuer la consigne x, bornée à ±0,6 m/s |
| A / D | Augmenter/diminuer la rotation, bornée à ±0,8 rad/s |
| Espace | Mettre les deux consignes à zéro |
| P | Demande Manuel |
| O | Demande Autonome |
| I | Demande Suiveur via la chaîne clavier |
| U | Demande Urgence |
| Y | Demande fin d’urgence |
| Ctrl+C | Quitter et tenter d’envoyer une commande nulle |

La consigne est republiée à 10 Hz et reste active entre les touches. Les deux axes peuvent s’additionner. `X` est annoncé par certains logs mais son traitement est commenté. Les commandes Stop/Start `T/R` existent côté machine d’états, mais le clavier actuel ne les publie pas.

La détection de simulation se base sur le nombre de publishers de `/clock`, pas sur `use_sim_time`. Une simulation présente sur le même domaine que le robot réel peut donc modifier le topic choisi. Séparer les domaines ou rendre ce choix explicite dans une évolution du code.

## Manette

Après la correction du nom de package dans `joystick.launch.py`, on peut démarrer uniquement les deux nœuds de joystick, et garder le mux du bringup :

```bash
ros2 launch minos_teleop joystick.launch.py use_sim_time:=false
```

Le launch seul ne publie pas `/manuel_active`. Sur le réel, sélectionner Manuel depuis le panneau ou avec le bouton de mode B. Vérifier le mapping avec `ros2 topic echo /joy` : les indices sont zéro-based et dépendent du contrôleur.

| Configuration de vitesse | Valeur |
|---|---|
| Device | 0 |
| Deadzone / autorepeat | 0,05 / 20 Hz |
| Axe linéaire x | 1 |
| Axe yaw | 0 |
| Échelle normale x / yaw | 0,5 / −0,5 |
| Échelle turbo x / yaw | 1,0 / −1,0 |
| Bouton d’autorisation | index 4 |
| Bouton turbo | index 5 |
| Autorisation requise | oui |

Les commandes de mode lues directement par la machine sont : A/index 0 → Autonome; B/index 1 → Manuel; X/index 2 → Suiveur; logo/index 8 → Urgence; Start/index 7 → fin d’urgence. Le code accède directement à ces indices : une manette produisant trop peu de boutons nécessite une adaptation.

## Diagnostiquer une absence de mouvement

1. Vérifier que `/joy` ou `/cmd_vel_teleop` reçoit des messages.
2. Vérifier les types `Twist` et la sortie `/cmd_vel_joy`.
3. Vérifier les sources actives et verrous du mux.
4. Vérifier `/cmd_vel` puis `/cmd_vel_state_mach` sur le réel.
5. Vérifier l’état ROS accepté et le retour PLC `Start`.
6. Vérifier les deux connexions TCP et les retours moteurs.

Ne pas publier directement sur `/cmd_vel_state_mach` pour faire disparaître un blocage de mode : cela contournerait la logique que l’on cherche à diagnostiquer.
