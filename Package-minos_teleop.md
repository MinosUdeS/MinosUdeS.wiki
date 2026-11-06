# Package — minos_teleop

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Rôle

Package CMake de ressources launch/config : aucun nœud maison n’est compilé. Il démarre `joy_node`, `teleop_twist_joy/teleop_node` et éventuellement `twist_mux`. Le clavier Minos appartient à `minos_hardware`, pas à ce package.

| Launch | Contenu |
|---|---|
| `joystick.launch.py` | Joystick et conversion Joy → Twist sur `/cmd_vel_joy` |
| `teleop.launch.py` | Inclut joystick, crée un mux et publie une fois `/manuel_active=true` |

## Configuration

`joystick.yaml` règle les axes 1 et 0, les échelles normales/turbo, la deadzone et les boutons d’autorisation 4/5. `twist_mux.yaml` définit quatre sources et trois verrous, identiques à la copie du bringup dans l’archive. La source de plus haute priorité autorisée l’emporte; une manette qui continue à publier peut empêcher Nav2 de commander.

## Défauts constatés

`joystick.launch.py` cherche la configuration dans `get_package_share_directory('teleop')`, absent du ZIP, au lieu de `minos_teleop`. `teleop.launch.py` impose le temps simulé aux deux composants et ne déclare pas son propre argument de temps. Le bringup réel crée déjà un mux, donc `teleop=true` peut en créer deux une fois le problème de nom corrigé.

## Utilisation après correction

Conserver le mux d’infrastructure et lancer seulement la manette :

```bash
ros2 launch minos_teleop joystick.launch.py use_sim_time:=false
ros2 topic echo /joy
```

Les deux commandes ci-dessus se lancent dans des terminaux séparés si le launch reste actif. Le launch joystick seul n’envoie pas le signal de sélection automatique Manuel; utiliser le panneau ou la demande de mode appropriée. En simulation, passer `use_sim_time=true`.

Vérifier d’abord `/joy`, puis `/cmd_vel_joy`, le mux, `/cmd_vel` et la transmission par la machine d’états sur le réel. Les mappages de touches et les limitations sont détaillés dans [Téléopération](Teleoperation). Le bouton « enable » du driver de vitesse et le mode Manuel de Minos sont deux conditions distinctes.

## Dépendances déclarées dans le manifeste

Cette liste décrit `package.xml`; elle peut être incomplète pour le runtime. Les groupes à installer sont dans [Installation Minos](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `buildtool_depend` | `ament_cmake` |
| `exec_depend` | `joy` |
| `exec_depend` | `teleop_twist_joy` |
| `exec_depend` | `twist_mux` |
| `test_depend` | `ament_lint_auto` |
| `test_depend` | `ament_lint_common` |

## Exécutables installés ou déclarés

Aucun exécutable autonome propre à ce package; ressources de launch/configuration, interfaces ou plugin selon son rôle décrit plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `joystick.launch.py` | `ros2 launch minos_teleop joystick.launch.py --show-args` |
| `teleop.launch.py` | `ros2 launch minos_teleop teleop.launch.py --show-args` |

Les valeurs déclarées et leurs lignes source sont recensées dans [Référence des launchs](Reference-launchs). Une commande d’inspection peut échouer si une dépendance ou ressource manque déjà au chargement du launch.

## Fichiers sources de référence

Chemins relatifs au workspace d’origine. Les fichiers volumineux de meshes et les bibliothèques tierces incluses ne sont pas recopiés dans le wiki.

| Chemin | Fonction du fichier |
|---|---|
| `src/minos_teleop/CMakeLists.txt` | Cibles et installation CMake |
| `src/minos_teleop/config/joystick.yaml` | Paramètres/configuration |
| `src/minos_teleop/config/twist_mux.yaml` | Paramètres/configuration |
| `src/minos_teleop/launch/joystick.launch.py` | Composition de nœuds et arguments |
| `src/minos_teleop/launch/teleop.launch.py` | Composition de nœuds et arguments |
| `src/minos_teleop/package.xml` | Manifeste, nom ROS et dépendances |
