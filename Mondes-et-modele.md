# Modèle du robot, poses des capteurs et mondes Gazebo

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Le modèle effectivement installé

`minos_description/setup.py` copie le Xacro depuis :

`src/minos_description/minos_description/description/minos_urdf/robot.urdf.xacro`

Une deuxième copie existe dans `src/minos_description/description/minos_urdf`. Les deux sont identiques dans l’archive. Une modification future d’une seule copie peut créer un écart silencieux. Le launch utilise le fichier **installé dans le share**; `tf_tree.launch.py` utilise pour sa part les ressources du package Python.

Pour vérifier le modèle sans démarrer Gazebo :

```bash
MINOS_DESCRIPTION_SHARE="$(ros2 pkg prefix --share minos_description)"
xacro "$MINOS_DESCRIPTION_SHARE/description/minos_urdf/robot.urdf.xacro" \
  > /tmp/minos-expanded.urdf
```

On peut ensuite l’inspecter ou utiliser `check_urdf` si cet outil est installé. Le fichier `.urdf` non Xacro présent dans les sources n’est pas automatiquement le modèle principal chargé par les launchs.

## Poses capteurs configurables

Le Xacro charge `config/sensors_sim.yaml` par défaut, aussi pour le réel. Chaque capteur a `enabled`, `parent`, x/y/z et roll/pitch/yaw. Le LiDAR a yaw=−π, la caméra est placée en avant du corps et l’IMU a roll=π.

Pour préparer une configuration réelle distincte, copier ce YAML, conserver les clés attendues et reporter les mesures dans le bon repère. Le Xacro accepte `sensor_config:=...`; le launch principal n’expose pas cet argument. Une méthode sans modifier le code est de produire un modèle explicite puis de le passer au launch **description** autonome :

```bash
mkdir -p "$HOME/Minos/config_local"
cp "$MINOS_DESCRIPTION_SHARE/config/sensors_sim.yaml" \
  "$HOME/Minos/config_local/sensors_real.yaml"
# Modifier et mesurer sensors_real.yaml avant de continuer.
xacro "$MINOS_DESCRIPTION_SHARE/description/minos_urdf/robot.urdf.xacro" \
  sensor_config:="$HOME/Minos/config_local/sensors_real.yaml" \
  > "$HOME/Minos/config_local/robot_real.urdf"
ros2 launch minos_description description.launch.py \
  model:="$HOME/Minos/config_local/robot_real.urdf" use_sim_time:=false
```

Ne pas exécuter simultanément le robot_state_publisher du bringup complet avec celui-ci. Pour une intégration permanente, exposer `sensor_config` dans les launchs et transmettre sa valeur au Xacro, puis à travers le bringup. Cette évolution n’est pas appliquée par le wiki.

## Mondes fournis

| Fichier | Nom interne `<world>` | Argument cohérent |
|---|---|---|
| `office.sdf` | office | `world:=office` |
| `my_world.sdf` | my_world | `world:=my_world` |
| `box_medium.sdf` | box_medium | `world:=box_medium` |
| `box_large.sdf` | box_large | `world:=box_large` |
| `world.sdf` | my_world | Incohérence avec `world:=world` |

Les deux mondes box utilisent des modèles de murs NIST présents sous `meshes/box`. Office contient un objet `charge_dock`. Aucun monde Nuketown, modèle GLB correspondant ou package UR n’a été trouvé dans le ZIP.

## Ajouter un monde

1. Créer `src/minos_description/world/nom_du_monde.sdf` avec un `<world name="nom_du_monde">` cohérent.
2. Ajouter les ressources nécessaires dans un dossier installé par le package, ou les déclarer explicitement dans `setup.py`.
3. Vérifier les chemins `package://`, `model://` ou fichiers dans les meshes, collisions et textures.
4. Recompiler `minos_description`, sourcer puis lancer `world:=nom_du_monde`.
5. Vérifier spawn, gravité, échelle et capteurs avant le SLAM.

`display.launch.py` ajoute le parent du share installé à `GZ_SIM_RESOURCE_PATH`, ce qui permet notamment de retrouver `model://minos_description/...`. Un dossier externe de modèles nécessite son propre chemin de recherche. Employer un dossier parent qui contient les noms des modèles, pas nécessairement le dossier du mesh lui-même.

## Import GLB et échelle

Le bringup ne convertit pas un GLB en monde SDF. Une scène importée demande un modèle SDF avec visual, collision adaptée, pose et échelle cohérentes. Une collision très détaillée peut coûter beaucoup plus cher qu’un visuel; utiliser une représentation adaptée au besoin de navigation. Contrôler une dimension connue en mètres avant d’ajuster le robot pour compenser une mauvaise échelle du décor.

## Rendu en difficulté

Si le serveur démarre mais les capteurs GPU ou la GUI échouent, inspecter d’abord le rendu et les logs Gazebo. Comme diagnostic ponctuel, lancer dans un terminal dédié :

```bash
export LIBGL_ALWAYS_SOFTWARE=1
ros2 launch minos_bringup sim.launch.py \
  world:=office navigation:=false main_rviz:=false
```

Le rendu logiciel peut être beaucoup plus lent et n’est pas une optimisation. Le `display.launch.py` principal démarre sa GUI sans argument permettant de la couper; l’ancien `slam.launch.py` expose un `gui`, mais ce n’est pas la même chaîne.
