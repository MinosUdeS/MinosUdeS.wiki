# Package — realsense_d415

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Rôle

Wrapper launch local du nœud externe `realsense2_camera_node`. Le nom du package ne fournit ni la bibliothèque caméra, ni une restriction matérielle forcée à une D415. Le `device_type` et le numéro de série sont vides par défaut; identifier le modèle connecté avec le pilote et les outils USB.

Le namespace et le nom valent `camera`, d’où `/camera/camera/...`. Les profils couleur et profondeur sont 640,480,15. Le bringup réel active sync et profondeur alignée, alors que le launch seul a ces options false par défaut.

## Commande autonome

```bash
ros2 launch realsense_d415 rs_launch.py \
  align_depth.enable:=true enable_sync:=true
```

Ne pas démarrer simultanément le même périphérique depuis le bringup. Avec plusieurs caméras, fixer explicitement `serial_no` et les noms/namespace; revoir les topics consommés par la machine d’états, RViz et RTAB-Map.

## Fichiers YAML

`config/global_settings.yaml` choisit `use_lifecycle_node=false` : le launch crée un Node normal. Passer ce réglage à true ne fournit pas à lui seul un gestionnaire de lifecycle et une séquence de configuration/activation.

L’argument `config_file` attend ici un dictionnaire plat de paramètres supportés par ce launch. Sa fonction `yaml_to_dict` ne dépile pas un arbre ROS `nom_du_noeud: ros__parameters:`. Respecter la forme attendue par ce wrapper et la version du pilote externe.

Le fichier global est recherché avec `os.path.dirname(__file__)/../config`, potentiellement fragile sous symlink-install. En cas de FileNotFoundError alors que le fichier existe dans le share, corriger ce chemin avec l’index ament. Les avertissements « unsupported parameter » peuvent aussi porter sur des arguments hérités du parent, car le code parcourt toutes les launch configurations du contexte; distinguer ces avertissements des vraies erreurs du pilote.

## Paramètres et contrôle

Les options caméra, filtres et profils sont listées dans [Référence des launchs](Reference-launchs). Cette liste est celle déclarée par le fichier local, pas une garantie que chaque périphérique et version installée supporte chaque option. Commencer avec les flux nécessaires et les profils simples, confirmer images/CameraInfo, puis activer les fonctions additionnelles une à une.

Le Xacro publie `base_link → camera_link` et un frame optique générique; le pilote publie son sous-arbre propre avec `publish_tf=true`. Vérifier la connexion des frames des images avant d’ajouter un TF arbitraire. [Capteurs](Capteurs).

## Dépendances déclarées dans le manifeste

Cette liste reflète le nouveau `package.xml`; elle peut rester incomplète pour le runtime. [Installation et compléments](Installation-Minos).

| Catégorie | Dépendance |
|---|---|
| `depend` | `launch` |
| `depend` | `launch_ros` |
| `depend` | `realsense2_camera` |
| `exec_depend` | `python3-yaml` |
| `test_depend` | `ament_copyright` |
| `test_depend` | `ament_flake8` |
| `test_depend` | `ament_pep257` |
| `test_depend` | `python3-pytest` |

## Exécutables installés ou déclarés

Aucun entry point Python. Les exécutables C++/plugins et commandes applicables sont décrits plus haut.

## Launchs présents

| Fichier | Commande d’inspection |
|---|---|
| `rs_launch.py` | `ros2 launch realsense_d415 rs_launch.py --show-args` |

Les arguments, défauts et lignes de déclaration sont recensés dans [Référence des launchs](Reference-launchs). Un chargement peut échouer avant l’inspection si une dépendance manque.

## Interfaces déclarées dans les modules Python locaux

Lecture statique des appels non commentés; les launchs peuvent renommer et remapper les nœuds. La déclaration ne prouve pas une publication effective ni la disponibilité du composant externe.

Les interfaces C++ ou celles des composants externes sont décrites dans le contrat fonctionnel ci-dessus et dans [Topics et interfaces](Topics-et-interfaces).

## Fichiers sources de référence

Chemins relatifs au workspace. Les assets volumineux, bibliothèques tierces et fichiers sensibles ne sont pas reproduits.

| Chemin | Fonction |
|---|---|
| `src/realsense_d415/config/global_settings.yaml` | Configuration |
| `src/realsense_d415/launch/rs_launch.py` | Composition, arguments, remappings |
| `src/realsense_d415/package.xml` | Manifeste et dépendances déclarées |
| `src/realsense_d415/realsense_d415/__init__.py` | Implémentation ou ressource |
| `src/realsense_d415/setup.cfg` | Configuration |
| `src/realsense_d415/setup.py` | Installation / compilation |
