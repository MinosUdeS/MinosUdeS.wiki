# Navigation Nav2 et réglages

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Prérequis avant le premier objectif

La carte doit être publiée, le robot correctement situé dans celle-ci, les TF disponibles, le scan cohérent et le circuit de vitesse actuel vérifié de bout en bout. En réel, les états ROS/PLC doivent autoriser la transmission. Garder un moyen d’arrêter la plateforme selon sa procédure de mise en service.

## Démarrer

Après ces validations, lancer le bringup complet en simulation :

```bash
ros2 launch minos_bringup sim.launch.py world:=office navigation:=true teleop:=false
```

Le mux est maintenant inclus en simulation avec `twist_mux=true` : ne pas en démarrer un deuxième. Garder le clavier Minos direct arrêté pendant la navigation. Sur le réel, après création/validation de la base indiquée :

```bash
ros2 launch minos_bringup robot.launch.py \
  navigation:=true rtabmap:=true rviz:=true localization:=true \
  database_path:="$HOME/Minos/src/minos_navigation/maps/labo_reel_01.db"
```

Ces commandes remplacent les bringups de validation précédents; ne pas empiler deux bringups identiques.

## Vérifier le cycle de vie

```bash
ros2 lifecycle nodes
ros2 lifecycle get /controller_server
ros2 lifecycle get /planner_server
ros2 lifecycle get /bt_navigator
ros2 lifecycle get /collision_monitor
ros2 action list -t
```

Les nœuds gérés doivent atteindre `active`. Si un nœud reste `unconfigured`, lire le **premier** échec de configuration dans les logs. Le lifecycle manager gère aussi route et docking; une dépendance/plugin manquant dans l’un de ces nœuds peut empêcher l’activation de l’ensemble. Forcer seulement `bt_navigator` ne répare pas un contrôleur qui a échoué.

## Envoyer un objectif

Dans RViz, sélectionner l’outil Nav2 Goal, cliquer dans une zone libre connue et orienter la flèche. Pour un test par CLI, après avoir choisi des coordonnées libres propres à la carte :

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
  "{pose: {header: {frame_id: map}, pose: {position: {x: 1.0, y: 0.0, z: 0.0}, orientation: {w: 1.0}}}}" \
  --feedback
```

Les coordonnées (1,0) sont un exemple, pas une destination garantie libre. Le quaternion `w=1` impose yaw 0. Attendre le statut final et vérifier la pose observée. L’acceptation d’un goal signifie que l’action l’a reçu, pas que le robot a atteint sa destination.

## Annuler

```bash
ros2 run minos_navigation nav2_cancel_space
```

Dans ce terminal, Espace demande l’annulation de `follow_waypoints`, `navigate_through_poses` et `navigate_to_pose`; Q quitte. Le programme distingue une annulation acceptée, refusée, absente ou sans réponse. Il ne remplace pas l’arrêt matériel.

Pour un namespace, l’outil utilise des noms relatifs :

```bash
ros2 run minos_navigation nav2_cancel_space --ros-args -r __ns:=/minos
```

Le reste de Minos utilise plusieurs topics absolus; ce seul argument ne rend pas tout le projet multi-robot.

## Paramètres actifs importants

| Élément | Valeur source | Effet / interprétation |
|---|---|---|
| Contrôleur | RegulatedPurePursuitController | Suit le chemin avec lookahead et régulation de vitesse |
| Fréquence contrôleur | 50 Hz | À comparer aux performances de l’IPC |
| Odométrie contrôleur | `/odometry/filtered` | Déclarée explicitement dans cette version |
| Vitesse linéaire désirée | 0,5 m/s | Consigne nominale RPP |
| Lookahead | 0,6 m, fixe | Distance du point de poursuite |
| Rotation d’alignement | 0,5 rad/s | Alignement avant de suivre le chemin |
| Tolérance XY / yaw | 0,2 m / 0,2 rad | Critères de réussite du goal |
| Progress checker | 0,5 m en 10 s | Détecte une progression insuffisante |
| Planner | Navfn, `use_astar=false` | Recherche de type Dijkstra, cellules inconnues autorisées |
| Lissage vitesse | 20 Hz, OPEN_LOOP | N’utilise pas un retour vitesse fermé pour sa régulation |
| Limites vitesse smoother | x ±0,5 m/s, yaw ±1 rad/s | Bornes de la sortie lissée |
| Accélération smoother | x 0,5 m/s², yaw 1 rad/s² | Progressivité des commandes |
| Local costmap | 3 × 3 m, résolution 0,05 m | Fenêtre roulante en `odom` |
| Global costmap | Résolution 0,05 m, frame `map` | Carte statique + obstacles + inflation |
| Inflation | 0,75 m, facteur 5 | Coûts croissants près des obstacles |

Les valeurs du code actuel priment sur des essais précédents utilisant MPPI ou une autre fréquence. La [référence des paramètres](Reference-parametres) recense les valeurs du YAML.

## Empreintes et marges à confirmer

L’empreinte locale va de x=−0,3 à +0,3 m et y=±0,25 m. La globale va de x=−0,35 à +0,35 m avec le même y, malgré un commentaire les disant identiques. Le padding est de 0,02 m. Définir les deux selon l’encombrement physique réel et les éléments qui dépassent; ne pas les réduire pour faire passer un robot dans un couloir trop étroit.

Le collision monitor utilise l’empreinte locale publiée et un temps avant collision de 1,2 s, un minimum de 6 points et une source scan expirant à 1 s. Le LiDAR réel n’est pas documenté ici comme dispositif de sécurité certifié; cette surveillance logicielle reste une fonction de navigation à valider sur la plateforme.

## Régler un robot qui oscille près du goal

Observer d’abord le yaw dans TF et l’odométrie : une géométrie ou un signe erroné peut ressembler à un mauvais contrôleur. Ensuite examiner l’adhérence, la précision réellement atteignable, la tolérance yaw et la rotation d’alignement. Les limites du smoother et du PLC doivent rester cohérentes avec RPP.

Modifier un groupe de paramètres à la fois, noter le fichier, la valeur et le comportement observé. Ne pas augmenter les tolérances ou désactiver des protections simplement pour obtenir un statut « succeeded » sans vérifier la pose.

## Composition, route et docking

`use_composition` vaut `False`. Le chemin composé utilise `LoadComposableNodes` dans un container supposé existant; ce launch ne crée pas le container. Il n’est pas un bouton d’optimisation autonome à activer sans adaptation. Les remappings concernés sont dupliqués dans la branche composée et la branche processus : toute correction de commande doit couvrir les deux si les deux sont utilisées.

Le YAML contient des sections route, docking, AMCL et loopback. Route/docking sont effectivement lancés, mais AMCL/loopback ne le sont pas. Aucune base de stations ni détection de dock n’est fournie; le monde Gazebo contenant un objet `charge_dock` ne suffit pas à implémenter une recharge automatique.

## Contrat des commandes de cette version

Le contrôleur et les comportements écrivent `/cmd_vel_nav`, le smoother produit `/cmd_vel_smoothed`, le collision monitor produit `/cmd_vel_nav_safe`, et le mux relaie vers `/cmd_vel`. La sortie surveillée a un nom distinct dans les deux YAML mux. L’ancien nom proposé `/cmd_vel_nav_raw` n’est pas utilisé.

Pour une localisation, le fichier `.db` de l’exemple doit exister et contenir une carte : aucun fichier de ce type n’est livré. La fusion EKF des vitesses ICP est décrite dans [Caméra et ICP](Camera-et-ICP). Vérifier également les chemins docking/clavier qui peuvent publier directement `/cmd_vel`.
