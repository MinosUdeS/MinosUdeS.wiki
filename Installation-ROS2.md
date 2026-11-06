# Installer ROS 2 Jazzy depuis zéro

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Cette procédure prépare Ubuntu 24.04. Si Jazzy est déjà installé et que le test talker/listener fonctionne, passer à [Installer Minos](Installation-Minos). Les commandes d’installation s’exécutent sur la machine Ubuntu cible, avec un accès administrateur et Internet.

## 1. Préparer Ubuntu

```bash
sudo apt update
sudo apt install locales software-properties-common curl git build-essential cmake
sudo locale-gen en_US en_US.UTF-8
sudo update-locale LANG=en_US.UTF-8
export LANG=en_US.UTF-8
sudo add-apt-repository universe
```

Une locale française ou canadienne déjà en UTF-8 convient aussi; le choix anglais ci-dessus facilite la comparaison des messages de diagnostic.

## 2. Ajouter les dépôts ROS

La procédure officielle utilise `ros2-apt-source`. Dans le même terminal :

```bash
sudo apt update
sudo apt install python3
MINOS_ROS_APT_VERSION="$(curl -fsSL https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | python3 -c 'import json,sys; print(json.load(sys.stdin)["tag_name"])')"
MINOS_UBUNTU_CODENAME="$(. /etc/os-release; echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")"
curl -fL -o /tmp/minos-ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${MINOS_ROS_APT_VERSION}/ros2-apt-source_${MINOS_ROS_APT_VERSION}.${MINOS_UBUNTU_CODENAME}_all.deb"
sudo dpkg -i /tmp/minos-ros2-apt-source.deb
```

Ne pas poursuivre si le téléchargement ou `dpkg` échoue : consulter la [procédure officielle Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html) pour un éventuel changement de publication.

## 3. Installer ROS et les outils

```bash
sudo apt update
sudo apt upgrade
sudo apt install ros-jazzy-desktop ros-dev-tools python3-colcon-common-extensions python3-rosdep python3-vcstool
source /opt/ros/jazzy/setup.bash
echo "$ROS_DISTRO"
```

Attendu : `jazzy`. Le profil desktop inclut RViz et les exemples nécessaires à la vérification. Sur un IPC sans GUI, `ros-jazzy-ros-base` peut remplacer desktop, mais les packages de visualisation et de compilation utilisés ensuite restent à installer selon les fonctions conservées.

## 4. Initialiser rosdep

```bash
sudo rosdep init
rosdep update
```

`rosdep init` est à faire une seule fois par machine. S’il indique que le fichier de sources existe déjà, conserver cette initialisation et exécuter `rosdep update` avec l’utilisateur courant.

## 5. Valider ROS avant Minos

Terminal A :

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_cpp talker
```

Terminal B :

```bash
source /opt/ros/jazzy/setup.bash
ros2 run demo_nodes_py listener
```

Le listener doit recevoir les messages du talker. Arrêter les deux avec `Ctrl+C`. Cette vérification isole l’installation ROS des problèmes propres à Minos.

## 6. Faciliter les prochains terminaux

Ajouter une seule fois à `~/.bashrc` :

```bash
source /opt/ros/jazzy/setup.bash
if [ -f "$HOME/Minos/install/setup.bash" ]; then
  source "$HOME/Minos/install/setup.bash"
fi
```

Pour compiler depuis un environnement propre, ouvrir un terminal qui ne charge que `/opt/ros/jazzy` : [Compilation](Installation-Minos). Ne pas sourcer plusieurs distributions ROS dans un même shell.

Source : [installation Ubuntu par le projet ROS](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html). La sélection des dépendances spécifiques à Minos est expliquée à la page suivante.

## Version de cette procédure

Procédure revue pour cette édition du 5 novembre 2026. La cible du projet reste Ubuntu 24.04/Jazzy; ne pas remplacer la distribution par la plus récente sans adapter les dépendances. En cas de conflit de dépendances de `ros-dev-tools`, vérifier les suites Ubuntu activées (`noble`, `noble-updates`, `noble-backports`) selon la documentation ROS avant de modifier les sources apt.

Le texte source officiel peut être consulté dans [le dépôt de documentation ROS, branche Jazzy](https://github.com/ros2/ros2_documentation/blob/jazzy/source/Installation/Ubuntu-Install-Debs.rst), notamment si le site HTML applique une protection d’accès.
