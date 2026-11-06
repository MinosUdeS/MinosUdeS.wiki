# Préparer le réseau et le matériel réel

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Les deux réseaux à distinguer

ROS 2 utilise DDS entre les ordinateurs. Le PLC utilise ici **deux connexions TCP vers des serveurs ouverts par l’IPC**. Un ping valide seulement la connectivité IP; il ne valide ni les ports TCP, ni DDS, ni un serveur RDP.

| Chemin | Configuration constatée |
|---|---|
| Adresse d’écoute IPC | `192.168.0.2`, codée dans `plc_com.py` |
| Port IPC recevant les états PLC | TCP `2005` (`HOST_recv`, `PORT_recv`) |
| Port IPC envoyant les consignes au PLC | TCP `2000` (`HOST_send`, `PORT_send`) |
| Rôle PLC | Client des deux sockets |
| Transport jusqu’aux drives | Relayé par le PLC; son programme n’est pas dans l’archive |

Certains commentaires/logs inversent 2000 et 2005. Les constantes et les appels `bind`/`sendall`/`recv` font foi. **192.168.0.2 doit appartenir à une interface locale de l’IPC**; ce n’est pas l’IP distante à laquelle Python essaie de se connecter.

## Vérifier l’IPC

```bash
hostname
ip -br addr
ip route
ss -ltnp
```

Repérer l’interface reliée au PLC et sa configuration réelle. Si `192.168.0.2` n’est pas local, configurer l’interface selon le plan réseau de la cellule ou adapter les constantes du programme à l’adresse locale retenue. Ne pas attribuer une adresse déjà utilisée. Le masque, la passerelle, l’IP du PLC et le programme PLC restent à documenter sur le matériel.

Une fois `hardware.launch.py` lancé, vérifier :

```bash
ss -ltnp '( sport = :2000 or sport = :2005 )'
ss -tnp '( sport = :2000 or sport = :2005 )'
```

Attendu : deux écoutes puis deux connexions établies lorsque le PLC se connecte. Une erreur `Cannot assign requested address` concerne l’adresse locale; `Address already in use` indique généralement une autre instance.

## Identifier les ports série

```bash
ls -l /dev/serial/by-id/
ls -l /dev/ttyUSB* /dev/ttyACM*
groups
lsusb -t
```

Dans les fichiers actuels : LiDAR A2M12 sur `/dev/ttyUSB0`, IMU sur `/dev/ttyACM0`. Ces noms peuvent changer à la reconnexion. Préférer les chemins stables `/dev/serial/by-id/...` quand disponibles et les reporter dans les configurations correspondantes.

Si les droits série manquent :

```bash
sudo usermod -aG dialout "$USER"
```

Fermer la session Ubuntu et la rouvrir avant de vérifier à nouveau `groups`. Le dossier `sllidar_ros2/scripts` contient des règles udev constructeur; les inspecter et les adapter si plusieurs appareils utilisent le même identifiant USB. Ne pas appliquer un `chmod 777` global comme configuration permanente.

## Connecter le poste de visualisation à l’IPC

Utiliser la même version ROS, les mêmes interfaces personnalisées et le même `ROS_DOMAIN_ID` sur les deux machines. Exemple de domaine choisi pour le robot réel, à adapter au domaine de l’équipe :

```bash
export ROS_DOMAIN_ID=42
export ROS_AUTOMATIC_DISCOVERY_RANGE=SUBNET
ros2 daemon stop
ros2 daemon start
ros2 node list
```

Régler ces variables **avant** le lancement des nœuds. Le domaine 42 est un exemple, pas une valeur trouvée dans le projet. Utiliser un autre domaine pour une simulation exécutée simultanément. Si `ROS_LOCALHOST_ONLY=1` est défini dans un ancien environnement, examiner son effet et retirer ce réglage pour une communication réseau voulue.

Synchroniser les horloges réelles des machines, notamment pour les images et TF. `timedatectl status` permet d’inspecter la synchronisation. Une liaison Ethernet réduit les variations de débit par rapport au Wi-Fi; les images RGB-D peuvent être coûteuses. Le modèle URDF doit être accessible au poste RViz pour charger les meshes.

## CAN et PLC

Les constantes mentionnent `can0`, le code de paquet RPM 3 et des IDs dérivés de `0x2900`, mais le chemin actif `plc_com` communique par sockets TCP. Ne pas considérer `sudo ip link set can0 ...` comme un prérequis universel du bringup ROS : l’emplacement réel du bus et le programme du PLC doivent être confirmés. [Protocole documenté](Protocole-PLC).
