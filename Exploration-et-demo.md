# Exploration autonome et démonstration aller-retour

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## État des outils d’exploration

Les trois exécutables de `minos_explorer` envoient des `NavigateToPose`. Ils ne sont pas lancés par le bringup et restent des prototypes à essayer d’abord en simulation.

| Exécutable | Méthode | Limites observées |
|---|---|---|
| `explorer` | Cellules libres voisines d’inconnu | Position robot figée à (0,0) dans la grille; ne représente pas sa pose réelle |
| `explorer_zigzag` | Balayage de rangées espacées de 1 m | Souscrit `/amcl_pose`, absent du parcours RTAB principal; rangées marquées visitées dès génération |
| `explorer_coverage` | Grille de points espacés de 0,8 m | Même dépendance `/amcl_pose`; résultat d’action non vérifié par son statut de réussite |

Ces scripts souscrivent `/map` avec une QoS simple de profondeur 10. Si une carte latched n’est publiée qu’avant leur démarrage, adapter la durabilité ou provoquer une nouvelle publication selon la source. Les conversions grille/monde n’appliquent pas la rotation de `map.info.origin`; elles supposent une grille alignée.

## Essai reproductible

1. Valider manuellement cartographie, localisation et un goal Nav2.
2. Corriger la source de pose vers TF `map → base_footprint` ou une pose cohérente réellement publiée.
3. Vérifier le statut final des actions et distinguer échec, annulation et réussite.
4. Lancer un seul explorateur dans un domaine de simulation.

Exemple de commande après ces adaptations :

```bash
ros2 run minos_explorer explorer_coverage --ros-args -p use_sim_time:=true
```

La commande elle-même ne corrige pas les limites listées. Les constantes `GRID_SPACING`, `ROW_SPACING`, etc. sont dans les modules Python, pas dans un fichier de paramètres chargé par launch.

## Démo aller-retour A/B

`ros2 run minos_navigation megageniale_demo` lance le nœud `aller_retour`. Il alterne les goals après un statut `SUCCEEDED` et commence vers B.

Valeurs source : `point_a=[0.0,0.0,0.0]` et `point_b=[-4.763,1.982,3.14]`, dans `map`, format `[x,y,yaw]`. Remplacer par deux poses validées dans sa carte :

```bash
ros2 run minos_navigation megageniale_demo --ros-args \
  -p use_sim_time:=true \
  -p point_a:='[0.0, 0.0, 0.0]' \
  -p point_b:='[1.0, 0.0, 3.14159]'
```

La démo écoute **`/minos/state_request`**, pas `/robot_state` : la souscription d’état réel est commentée. Une requête `Autonome` active la boucle même si la machine la refuse. Une autre chaîne la désactive et demande l’annulation du goal courant. Pour un robot réel, modifier la démo pour suivre l’état accepté et ses conditions d’autorisation.

En simulation seulement, une fois la démo lancée et Nav2 validé, une requête peut être émise depuis le panneau ou par CLI :

```bash
ros2 topic pub --once /minos/state_request std_msgs/msg/String "{data: Autonome}"
```

Si Nav2 n’est pas disponible au premier essai, `send_next_goal` retourne sans programmer de retry. Une démo peut rester active sans goal; il faut comprendre cet état avant de répéter les commandes.

## Synchronisation avec le bras UR

Le source comporte un TODO pour attendre un signal de fin du bras avant de repartir. Aucun protocole de coordination ni package UR n’est livré dans l’archive. La démo actuelle n’attend donc pas un bras et ne doit pas être documentée comme une cellule AMR–UR opérationnelle.

## Périmètre de la nouvelle archive

Les trois explorateurs et `megageniale_demo.py` sont inchangés entre les ZIP. Le nouveau mode de fusion ICP ne répare pas leurs sources de pose ni leur gestion des actions. Suiveur a été retiré du contrôle principal; cela n’intègre pas un explorateur au mode Autonome.
