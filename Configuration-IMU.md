# Configuration de l'IMU

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

En utilisant un [IMU TransducerM TM151/TM171](https://www.syd-dynamics.com/transducerm_tm151-tm171/), certaines données ne sont pas publiées dans ROS par défaut. Afin de s'assurer que l'IMU est bien configurer il faut installer de logiciel du fabricant sur leur [centre de téléchargements](https://www.syd-dynamics.com/download-center/). Sur ce site, il est possible de trouver le logiciel sous la section `GUI Configuration Software IMU Assistant & User Guide` et le package ROS (déjà présent dans ce repo Github) sous `C/C++ Communication Example and Library Code`.


## Utilisation du logiciel
La vérification se fait selon les étapes suivantes. La vérification a été fait sur un ordi Windows. Une version Linux du logiciel est disponible, mais n'a pas été testé.
    
1. Installer le logiciel (voir lien du premier paragraphe).
2. Brancher l'IMU à un ordinateur.
3. Se connecter à l'IMU avec le logiciel. Le scan ne semble pas toujours fonctionner du premier coup. Dans ce cas, débrancher le cable USB de l'IMU, le rebrancher et reprendre le scan semble fonctionner.
4. S'assurer que les options du nouvel IMU sont les mêmes que celles de l'image ci-dessous.
5. Enregister la configuration dans le logiciel.
6. S'assurer que l'IMU publie les bonnes informations dans son topic dans ROS.
<br>
<img width="1919" height="1079" alt="image" src="https://github.com/user-attachments/assets/7fd4230f-1afb-463a-81fb-8531dee243ac" />

