# Installer les dépendances et compiler Minos

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## 1. Cloner le workspace

Le dépôt **est** le workspace ROS (il contient `src/`). Le cloner dans `~/Minos` : les launchs enregistrent les cartes dans `~/Minos/src/minos_navigation/maps`.

```bash
git clone https://github.com/MinosUdeS/MinosUdeS.git "$HOME/Minos"
cd "$HOME/Minos"

git clone --branch jazzy \
  https://github.com/UniversalRobots/RTDE_ROS2_Publisher.git \
  src/RTDE_ROS2_Publisher

ls src/minos_bringup/package.xml src/RTDE_ROS2_Publisher/package.xml
```

## 2. Installer les dépendances

```bash
sudo apt update
sudo apt install \
  ros-jazzy-ros-gz \
  ros-jazzy-navigation2 ros-jazzy-nav2-bringup \
  ros-jazzy-robot-localization ros-jazzy-rtabmap-ros \
  ros-jazzy-xacro ros-jazzy-robot-state-publisher \
  ros-jazzy-joy ros-jazzy-teleop-twist-joy ros-jazzy-twist-mux \
  ros-jazzy-realsense2-camera ros-jazzy-tf2-tools \
  python3-yaml qtbase5-dev
```

Les pilotes `sllidar_ros2` et `tm_imu` sont fournis en source avec leur SDK.

## 3. Installer les dépendances avec rosdep

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src --rosdistro jazzy -y \
  --skip-keys "ament_python libqt5-widgets"
```

## 4. Compiler

Dans un terminal qui ne charge que Jazzy :

```bash
cd "$HOME/Minos"
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
source install/setup.bash
```

La compilation doit se terminer par Summary: 14 packages finished, avec ur_rtde_publisher inclus. Le SDK du lidar sllidar_ros2 peut afficher des avertissements pendant la compilation.

## 5. Vérifier l’installation

Après la compilation, charger ROS 2 Jazzy et les packages MINOS dans le terminal utilisé pour les vérifications.

```bash
source /opt/ros/jazzy/setup.bash
source "$HOME/Minos/install/setup.bash"
```

| Commande | Résultat attendu |
|---|---|
| `ros2 pkg executables minos_hardware` | Affiche les exécutables du package, dont `key_controller`, `motor_to_odom` et `sim_state_machine`. |
| `ros2 interface show minos_interfaces/msg/MotorState` | Affiche la définition du message `MotorState`, avec des champs comme `can_id` et `spd_erpm`. |
| `ros2 launch minos_bringup sim.launch.py --show-args` | Affiche les arguments de lancement, dont `world`, `navigation` et `rtabmap`, puis revient au terminal. |
| `ros2 pkg executables ur_rtde_publisher` | Affiche `ur_rtde_publisher_node`, utilisé par la démonstration avec le bras UR. |

Si ROS affiche `Package not found`, recharger les deux scripts ci-dessus dans le même terminal. Si l’erreur persiste, vérifier que la compilation s’est terminée avec `14 packages finished`.

## 6. Recompiler après une modification

```bash
cd "$HOME/Minos"
colcon build --symlink-install --packages-select minos_PACKAGEMODIFIE
source install/setup.bash
```

Après une modification de `minos_interfaces`, recompiler aussi ses dépendants (`--packages-up-to`). Relancer les nœuds pour qu'ils relisent leurs paramètres.

## Cartes

Aucune base RTAB-Map `.db` n'est fournie. Le dossier `~/Minos/src/minos_navigation/maps` est créé au lancement; la première cartographie crée la base. [SLAM et cartes](SLAM-et-cartes).

Une fois les vérifications réussies, passer à la [simulation Gazebo](Simulation).
