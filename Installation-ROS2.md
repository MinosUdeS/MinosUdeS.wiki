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

Une locale française déjà en UTF-8 convient aussi.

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

## 6. Charger ROS 2 et Minos automatiquement dans chaque terminal

Faites cette configuration **une seule fois par compte utilisateur**. Bash lit le fichier `~/.bashrc` à l’ouverture d’un terminal standard sous Ubuntu. En y ajoutant les lignes ci-dessous, la commande `ros2` sera disponible automatiquement et les paquets de Minos seront chargés dès que le projet aura été compilé.

### 6.1 Ouvrir le fichier de configuration

Ouvrez le terminal avec **Ctrl + Alt + T**, puis tapez cette commande et appuyez sur **Entrée**.

```bash
nano ~/.bashrc
```

`~` désigne votre dossier personnel. La commande ouvre le fichier `.bashrc` dans l’éditeur Nano avec votre compte utilisateur.

### 6.2 Ajouter les lignes à la fin du fichier

Dans Nano, descendez à la fin du fichier avec les flèches du clavier. Placez le curseur sur une nouvelle ligne, puis collez le bloc suivant avec **Ctrl + Maj + V**.

```bash
# Charger ROS 2 Jazzy
source /opt/ros/jazzy/setup.bash

# Charger les paquets de Minos une fois le projet compilé
if [ -f "$HOME/MinosUdeS/install/setup.bash" ]; then
  source "$HOME/MinosUdeS/install/setup.bash"
fi
```

- La première commande charge ROS 2 Jazzy. Si cette ligne est déjà présente, gardez-la une seule fois, au-dessus du bloc Minos. Si une ligne charge une autre distribution de ROS, par exemple Humble, ajoutez un `#` au début de cette ligne pour la désactiver.
- Le bloc `if` vérifie si le fichier `install/setup.bash` de Minos existe avant de le charger. Ce fichier est créé lors de la compilation du projet avec `colcon build`. Vous pouvez donc ajouter ce bloc dès maintenant et poursuivre l’installation de Minos ensuite.
- `$HOME/MinosUdeS` correspond au dossier `MinosUdeS` dans votre dossier personnel. Si vous avez placé le projet ailleurs, remplacez `$HOME/MinosUdeS` par son chemin dans **les deux lignes** du bloc.

### 6.3 Enregistrer et quitter Nano

1. Appuyez sur **Ctrl + O** (la lettre O) pour enregistrer.
2. Appuyez sur **Entrée** pour confirmer le nom du fichier proposé.
3. Appuyez sur **Ctrl + X** pour quitter Nano et revenir au terminal.

### 6.4 Vérifier dans un nouveau terminal

Ouvrez une **nouvelle fenêtre de terminal** avec **Ctrl + Alt + T**, puis exécutez les deux commandes suivantes.

```bash
echo "$ROS_DISTRO"
command -v ros2
```

La première commande doit afficher `jazzy`. La deuxième doit afficher le chemin de la commande `ros2`, normalement `/opt/ros/jazzy/bin/ros2`.

**Une fois Minos compilé**, ouvrez un nouveau terminal et lancez cette commande pour vérifier que ROS 2 trouve les paquets du projet.

```bash
ros2 pkg list | grep '^minos_'
```

La commande devrait afficher les noms des paquets qui commencent par `minos_`. Si aucun paquet ne s’affiche après la compilation, vérifiez que le chemin dans `~/.bashrc` correspond au dossier où vous avez lancé `colcon build` et que ce dossier contient bien `install/setup.bash`.

**Page suivante** · [Installer Minos](Installer-Minos)  
**Documentation ROS 2** · [Installation de Jazzy sur Ubuntu](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html)

Ne pas sourcer plusieurs distributions ROS dans un même shell.

Les dépendances propres à Minos sont à la page suivante : [Installer Minos](Installation-Minos).

Source : [installation Ubuntu officielle](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html).
