# Configuration de l'IMU

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Avec une [IMU TransducerM TM151/TM171](https://www.syd-dynamics.com/transducerm_tm151-tm171/), certaines données ne sont pas publiées par défaut dans ROS 2. Pour configurer l’IMU, installer le logiciel du fabricant à partir du [centre de téléchargements](https://www.syd-dynamics.com/download-center/), sous `GUI Configuration Software IMU Assistant & User Guide`. Le package ROS, déjà inclus dans le dépôt Minos, se trouve sous `C/C++ Communication Example and Library Code`.

## Utilisation du logiciel

Le logiciel de configuration a été testé sous Windows. Une version Linux est aussi disponible.

1. Installer le logiciel du fabricant.
2. Brancher l’IMU à l’ordinateur.
3. Lancer la détection de l’IMU dans le logiciel, puis s’y connecter. Si l’IMU n’apparaît pas, débrancher et rebrancher son câble USB, puis relancer la détection.
4. Vérifier que les options de l’IMU correspondent à celles de l’image ci-dessous.

   <img width="1446" height="497" alt="Options de configuration de l’IMU dans le logiciel du fabricant" src="https://github.com/user-attachments/assets/bb9d9723-908e-44da-b39f-b0fc35fd75b9" />

5. Enregistrer la configuration dans le logiciel.
6. **Vérifier les mesures de l’IMU dans ROS 2.** Fermer le logiciel de configuration, puis brancher l’IMU à la machine Ubuntu où Minos est installé.

   Dans un premier terminal où l’environnement ROS 2 de Minos est chargé, lancer le pilote de l’IMU.

   ```bash
   ros2 launch tm_imu imu.launch.py
   ```

   Laisser le pilote en cours d’exécution. Dans un deuxième terminal où le même environnement est chargé, afficher les mesures en direct.

   ```bash
   ros2 topic echo /imu/data
   ```

   Des messages doivent défiler avec les champs `orientation`, `angular_velocity` et `linear_acceleration`. Incliner doucement l’IMU et vérifier que l’orientation change et que la vitesse angulaire réagit pendant le mouvement. Appuyer sur `Ctrl+C` pour arrêter l’affichage.

Page suivante : [Configuration des moteurs](Configuration-Moteurs)