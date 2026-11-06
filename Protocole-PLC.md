# Protocole TCP entre ROS et le PLC

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Connexions et cadence

`plc_com.py` crée deux serveurs TCP sur l’IPC `192.168.0.2`. Le PLC se connecte au port 2000 pour recevoir les consignes et au port 2005 pour envoyer ses états. Les noms de ports dans certains logs sont inversés. Le thread réseau accumule les octets reçus et extrait des trames de 21 octets; le timer d’émission envoie une commande à 20 Hz.

Le programme PLC, son câblage, sa logique CAN et les firmwares des drives ne sont pas fournis. Les unités suivantes sont celles utilisées par le Python; elles doivent être confrontées au programme PLC avant une mise en service.

## IPC → PLC : 12 octets

Format Python **`>iii`** : big endian, trois entiers signés 32 bits.

| Offset | Taille | Champ | Traitement |
|---:|---:|---|---|
| 0 | 4 | Consigne moteur gauche ERPM | Conversion cinématique, signe gauche −1, rapport 6, 14 paires de pôles |
| 4 | 4 | Consigne moteur droit ERPM | Signe droit +1, même conversion |
| 8 | 4 | Code d’état ROS | Table ci-dessous |

| État ROS | Code envoyé |
|---|---:|
| Arret_Urgence | 0 |
| Stop | 1 |
| Start | 2 |
| Autonome, Manuel | 3 |
| État inconnu | 0 |

Pour une commande `(v, w)`, les cibles par roue sont `vG=v−wL/2` et `vD=v+wL/2`. Une rampe limite les changements à 1,5 m/s² par roue, en utilisant un facteur commun. Le pas de temps est borné à 0,1 s. Si aucune commande n’a été reçue depuis 0,5 s, les cibles deviennent nulles; la rampe reste appliquée. L’ERPM est arrondi puis borné à ±100000 avant l’empaquetage.

## PLC → IPC : 21 octets

Format Python **`>hhhhbBhhhhbBB`**. Les `h` sont des int16 signés, les `b` des int8 signés et les `B` des uint8. Il n’y a pas de padding dans ce format.

| Offset | Taille | Champ | Publication/interprétation |
|---:|---:|---|---|
| 0 | 2 | ID moteur gauche | `MotorState.can_id` |
| 2 | 2 | Position gauche | `pos_deg`, puis radians tronqués en int16 |
| 4 | 2 | Courant gauche | `cur_a`, aucune échelle appliquée dans Python |
| 6 | 2 | Vitesse gauche reçue | Multipliée par −1 puis 10 pour `spd_erpm` |
| 8 | 1 | Température gauche | `temp_c` |
| 9 | 1 | Erreur gauche | `err` |
| 10 | 2 | ID moteur droit | `MotorState.can_id` |
| 12 | 2 | Position droite | `pos_deg`, puis radians tronqués en int16 |
| 14 | 2 | Courant droit | `cur_a` |
| 16 | 2 | Vitesse droite reçue | Multipliée par +1 puis 10 pour `spd_erpm` |
| 18 | 1 | Température droite | `temp_c` |
| 19 | 1 | Erreur droite | `err` |
| 20 | 1 | État PLC | 0→Arret_Urgence, 1→Stop, 2→Start, 3→Idle |

Les messages moteur reçoivent le timestamp de réception côté ROS, pas un timestamp émis par le PLC. `/plc_state` n’est publié que lors d’un changement d’état, avec durabilité transient local. Sa fréquence ne constitue donc pas un heartbeat.

## Points à valider ou corriger

- `MotorState.spd_erpm` est un int16, mais le retour est multiplié par 10 avant affectation. Une valeur hors plage provoquera une erreur de sérialisation/affectation selon le code généré. Définir la plage autorisée avec le PLC ou élargir l’interface et recompiler ses dépendants.
- `pos_rad` est un entier : les radians sont tronqués. Les positions des roues publiées sont intégrées à partir des vitesses; le champ `pos_rad` n’est pas utilisé par `motor_to_odom` pour leur animation actuelle.
- Le publisher `/emergency_stop` est créé dans `plc_com`, mais aucun appel de publication n’apparaît dans son traitement actif des frames. Le retour d’état PLC déclenche en revanche la machine d’états via `/plc_state`.
- Une perte de socket ou un retour moteur figé ne garantit pas l’arrêt de l’intégration odométrique, dont le contrôle de fraîcheur est désactivé.
- Le protocole TCP est un flux : ne pas supposer qu’un appel `recv` correspond à une trame complète. Le buffer de réception le prend en compte; aucun identifiant de trame ou checksum applicatif n’est ajouté par le Python.

## Faux PLC fourni

`fake_plc.py` simule un client TCP et émet bien des frames de 21 octets. Cependant, il décode les commandes comme **`>iiB` (9 octets)** alors que `plc_com` envoie `>iii` (12 octets). Il se désynchronise donc sur le flux sortant. Avant de l’utiliser comme test, corriger la longueur, le découpage et le format du décodeur ensemble. Il n’est pas déclaré dans les entry points ROS et se lance par `python3` dans un environnement d’essai isolé du PLC réel.

Sources : `src/minos_hardware/minos_hardware/plc_com.py`, `config/constants.py`, `fake_plc.py`; schéma des messages dans [minos_interfaces](Package-minos_interfaces).

## Mapping des modes de cette version

Le mode Suiveur a été retiré du mapping d’émission. Un nom de mode inconnu utilise le code par défaut 0 dans `plc_com`. Les formats de trame, ports, signes et constantes physiques restent inchangés entre les deux archives.
