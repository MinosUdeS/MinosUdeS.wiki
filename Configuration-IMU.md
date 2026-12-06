# Configuration de l'IMU

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

En utilisant un [IMU TransducerM TM151/TM171](https://www.syd-dynamics.com/transducerm_tm151-tm171/), certaines données ne sont pas publiées dans ROS par défaut. Afin de s'assurer que l'IMU est bien configurer il faut installer de logiciel du fabricant sur leur [centre de téléchargements](https://www.syd-dynamics.com/download-center/). Sur ce site, il est possible de trouver le logiciel sous la section `GUI Configuration Software IMU Assistant & User Guide` et le package ROS (déjà présent dans ce repo Github) sous `C/C++ Communication Example and Library Code`.


## Utilisation du logiciel
La vérification se fait selon les étapes suivantes. La vérification a été fait sur un ordinateur Windows. Une version Linux du logiciel est disponible, mais n'a pas été testé.
    
1. Installer le logiciel (voir lien du premier paragraphe).
2. Brancher l'IMU à un ordinateur.
3. Se connecter à l'IMU avec le logiciel. Le scan ne semble pas toujours fonctionner du premier coup. Dans ce cas, débrancher le cable USB de l'IMU, le rebrancher et reprendre le scan.
4. S'assurer que les options du nouvel IMU sont les mêmes que celles de l'image ci-dessous.
<img width="1446" height="497" alt="image" src="https://github.com/user-attachments/assets/bb9d9723-908e-44da-b39f-b0fc35fd75b9" />
5. Enregister la configuration dans le logiciel. <br>
6. Vérifier les mesures de l’IMU dans ROS 2.
   Fermer le logiciel de configuration, puis brancher l’IMU à la machine Ubuntu où Minos est installé.

   Dans un premier terminal, ouvrir l’environnement ROS 2 du projet et lancer le pilote de l’IMU.

   ```bash
   cd "$HOME/Minos"
   ros2 launch tm_imu imu.launch.py
   ```

   Laisser le pilote en cours d’exécution. Dans un deuxième terminal, afficher les mesures en direct.

   ```bash
   cd "$HOME/Minos"
   ros2 topic echo /imu/data
   ```

   Des messages doivent défiler avec les champs `orientation`, `angular_velocity` et `linear_acceleration`. Incliner doucement l’IMU et vérifier que l’orientation change et que la vitesse angulaire réagit pendant le mouvement. Appuyer sur `Ctrl+C` pour arrêter l’affichage.


