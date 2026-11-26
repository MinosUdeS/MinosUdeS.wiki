# Installer les dépendances et compiler Minos

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## 1. Créer le workspace


```bash
git clone https://github.com/Boie0601/MinosUdeS.git
cd "$HOME/MinosUdeS"
test -f src/minos_bringup/package.xml
```

## 2. Installer les dépendances utilisées par les launchs

Les manifestes ne déclarent pas toutes les dépendances effectives. Installer explicitement les groupes ci-dessous en complément de rosdep.

```bash
sudo apt update
sudo apt install \
  ros-jazzy-ros-gz \
  ros-jazzy-navigation2 ros-jazzy-nav2-bringup \
  ros-jazzy-robot-localization ros-jazzy-rtabmap-ros \
  ros-jazzy-xacro ros-jazzy-robot-state-publisher \
  ros-jazzy-joint-state-publisher ros-jazzy-joint-state-publisher-gui \
  ros-jazzy-joy ros-jazzy-teleop-twist-joy ros-jazzy-twist-mux \
  ros-jazzy-teleop-twist-keyboard ros-jazzy-realsense2-camera \
  ros-jazzy-slam-toolbox ros-jazzy-tf-transformations ros-jazzy-tf2-tools \
  ros-jazzy-rqt-graph ros-jazzy-rqt-image-view \
  python3-numpy python3-scipy python3-yaml \
  qtbase5-dev libqt5widgets5
```

Le launch Nav2 de cette archive démarre également `nav2_route` et `opennav_docking`. Vérifier leur disponibilité et les installer si le métapaquet ne les a pas apportés :

```bash
apt-cache policy ros-jazzy-nav2-route ros-jazzy-opennav-docking
sudo apt install ros-jazzy-nav2-route ros-jazzy-opennav-docking
```

Le pilote `sllidar_ros2` et `tm_imu` sont déjà fournis en source; leur SDK C/C++ est inclus. `plc_com.py` utilise la bibliothèque standard Python (`socket`, `struct`), pas un pilote CAN Python pour le transport ROS–PLC.

## 3. Résoudre les manifestes

```bash
cd "$HOME/MinosUdeS"
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src --rosdistro jazzy -y
```

Deux déclarations méritent une attention particulière : `numpy` dans `minos_explorer/package.xml` et `libqt5-widgets` dans `minos_rviz_panel/package.xml`. Si rosdep les signale comme inconnues, les équivalents Ubuntu sont déjà installés ci-dessus. Après avoir vérifié que ce sont bien les seules clés en cause :

```bash
rosdep install --from-paths src --ignore-src --rosdistro jazzy \
  --skip-keys "numpy libqt5-widgets" -y
```

À terme, corriger les manifestes et vérifier les clés avec `rosdep resolve`. Ne pas contourner au hasard d’autres dépendances manquantes. Le package `test_script` déclare aussi `python3-statsmodels`, mais son import actif de statistiques vient de SciPy : l’installation explicite de `python3-scipy` reste nécessaire.



## 4. Compiler

Dans un shell de compilation propre, charger seulement Jazzy avant le build :

```bash
cd "$HOME/MinosUdeS"
source /opt/ros/jazzy/setup.bash
colcon list
colcon build --symlink-install
source install/setup.bash
```

`colcon list` doit identifier 15 packages, dont **`tm_imu`**, même si son dossier s’appelle `imu`. `minos_simulation_nav2` n’a pas de manifeste ni de fichier d’installation et n’est pas un seizième package compilable dans cette archive.

Sur un IPC limité en RAM/CPU, remplacer la commande de build par :

```bash
colcon build --symlink-install --executor sequential
```

## 5. Vérifier l’installation

```bash
ros2 pkg prefix minos_bringup
ros2 pkg prefix tm_imu
ros2 pkg executables minos_hardware
ros2 interface show minos_interfaces/msg/MotorState
ros2 launch minos_bringup sim.launch.py --show-args
```

Les exécutables déclarés ne garantissent pas que leur import réussit. Exemple : l’entry point clavier de `minos_description` référence un module absent. Utiliser `ros2 run minos_hardware key_controller` dans les guides.

## 6. Vérifier les API de simulation installées

`minos_description/display.launch.py` importe les actions `GzServer` et `RosGzBridge` et inclut `gz_spawn_model.launch.py`. Vérifier ces éléments avec les packages de la machine :

```bash
python3 -c 'from ros_gz_sim.actions import GzServer; from ros_gz_bridge.actions import RosGzBridge; print("Actions ros_gz disponibles")'
ls "$(ros2 pkg prefix --share ros_gz_sim)/launch/gz_spawn_model.launch.py"
gz sim --versions
```

Si une API manque, mettre à jour les packages Jazzy compatibles, puis vérifier la documentation de cette version. Le wiki ne prétend pas qu’un ancien paquet `ros_gz` expose toutes les actions récentes utilisées par le code fourni.

## 7. Recompiler après une modification

```bash
cd "$HOME/MinosUdeS"
colcon build --symlink-install --packages-select minos_navigation
source install/setup.bash
```

Pour les dépendants d’une interface modifiée, utiliser `--packages-up-to` pour la cible ou recompiler le workspace. Arrêter les nœuds concernés puis les relancer : un processus déjà lancé ne recharge pas automatiquement tous ses paramètres.

## Cartes

La nouvelle archive ne fournit aucune base RTAB-Map `.db`. Le dossier de cartes est créé par les bringups. En mode cartographie, choisir un nom de base de session; en mode localisation, fournir un fichier non vide sauvegardé auparavant. Le retrait de `minos_sim_office.db` n’est pas une erreur de compilation.
