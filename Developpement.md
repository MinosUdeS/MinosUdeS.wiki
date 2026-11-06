# Développement et maintenance

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Organisation du travail

Le README de l’équipe demande des branches dédiées et une pull request relue avant fusion dans `main`. Conserver une branche par évolution identifiable, des commits descriptifs et des changements de configuration traçables. Le wiki doit suivre la version du code qu’il décrit.

Avant une modification :

```bash
git status
git branch --show-current
git rev-parse HEAD
```

Ces commandes supposent un clone Git : l’archive reçue n’a pas fourni d’historique. Conserver ses modifications locales avant de changer de branche et éviter les commandes de reset destructrices comme méthode de synchronisation routinière.

## Où modifier quoi

| Besoin | Fichier/package de départ |
|---|---|
| Ajouter/retirer un composant au démarrage | `minos_bringup/launch/robot.launch.py` ou `sim.launch.py` |
| Poses capteurs et géométrie | Xacro installé de `minos_description` + `sensors_sim.yaml` |
| Topic ponté ROS/Gazebo | `minos_description/config/bridge_config.yaml` |
| Paramètres EKF principal | `minos_localization/config/ekf.yaml` |
| Conversion moteurs, IP/ports PLC | `minos_hardware/.../config/constants.py` et `plc_com.py` |
| Nouvel état ou condition de mode | `minos_hardware/.../stateMach.py` |
| Schéma de retour moteur/événement | `minos_interfaces/msg/*.msg` |
| Priorités/verrous | Config mux du bringup; vérifier la copie téléop |
| Paramètres Nav2 | `minos_navigation/config/nav2_params.yaml` |
| Abonnements et stratégie RTAB | Les deux launchs `minos_rtabmap` selon le parcours |
| Affichage et requêtes de modes | `minos_rviz_panel` et `minos_bringup/rviz/minos.rviz` |
| Exploration | `minos_explorer/custom_explorer` |

## Ajouter un nœud Python

Créer le module dans le vrai package Python avec son `__init__.py`, déclarer un entry point `nom_executable = package.module:main`, ajouter les dépendances au manifeste puis installer les nouveaux launchs/configs via `data_files`. Un fichier posé dans un dossier frère du package n’est pas nécessairement importable : l’entry point clavier description en est un exemple.

Pour un nouveau topic, définir le type, l’unité, le frame, le sens du flux, la fréquence attendue, les QoS et le comportement sur absence de données. Utiliser des paramètres ROS pour les choix variant entre simulation et réel plutôt que déduire le mode de la seule présence de `/clock`.

## Modifier une interface

Un changement de `.msg` modifie un contrat binaire ROS. Recompiler `minos_interfaces` et tous ses dépendants, redémarrer les processus et mettre à jour les machines qui échangent ces messages. Pour `MotorState`, revoir conjointement l’échelle PLC, les plages numériques et les conversions odométriques.

```bash
cd "$HOME/Minos"
colcon build --symlink-install --packages-up-to minos_hardware minos_rviz_panel
source install/setup.bash
ros2 interface show minos_interfaces/msg/MotorState
```

## Vérifications adaptées

Pour une modification documentaire : vérifier les liens et les commandes citées. Pour un launch : `--show-args`, résolution des fichiers puis lancement isolé. Pour une transformation : inspecter l’arbre et le mouvement réel. Pour du matériel : tester les unités/signes hors déplacement avant de composer les fonctions.

Les tests présents dans plusieurs packages sont principalement les gabarits ament (formatage, docstrings, copyright); ils ne valident pas le fonctionnement du robot. Sur la machine ROS :

```bash
colcon test --packages-select minos_navigation
colcon test-result --verbose
```

Cela ne remplace pas les vérifications Nav2 et matérielles. Ne pas annoncer une chaîne fonctionnelle sur la seule base d’un build réussi.

## Réduire les divergences

Les deux Xacro et les deux YAML mux sont identiques dans l’archive mais vivent à des emplacements différents. Choisir un fichier faisant autorité, adapter les installateurs/launchs, puis retirer ou générer les copies. Garder les prototypes dans une zone clairement séparée du chemin principal pour éviter de lancer deux EKF ou deux publishers de TF.

Nettoyer `build/install/log` peut être utile lors d’un changement de structure, mais faire un déplacement de sauvegarde ciblé avant de supprimer des dossiers en cas de doute. Les cartes `.db` sont sous `src/minos_navigation/maps`, pas dans les dossiers de build; les protéger séparément.

## Mettre le wiki à jour

Lors d’une évolution, revoir au minimum la fiche du package, le guide utilisateur touché, les tableaux topics/TF et la page d’état du code. Consigner les essais obtenus avec leur branche, commit et date. Conserver un lien vers la version documentée.

## Mettre à jour la documentation après un changement

Conserver l’identité du ZIP ou du commit, actualiser les contrats de topics et les tableaux de paramètres, puis vérifier les deux profils réel/simulation. Les 16 fichiers modifiés et le retrait de la base sont recensés dans [Changements de version](Changements-version). Les tests manuels à consigner sont dans [Validation progressive](Validation-pas-a-pas).
