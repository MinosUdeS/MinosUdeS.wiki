# Configuration des moteurs

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Architecture du système

Les moteurs CubeMars AK60-6 V1.1 KV80 sont commandés par le PLC de MINOS via le CAN bus. La configuration initiale s'effectue avec le logiciel CubeMars Upper Computer et un adaptateur R-Link.

```mermaid
flowchart TD
    A[ROS 2] <-->|TCP/IP| B[PLC]
    B <-->|CAN bus| C[Moteur gauche - ID 1]
    B <-->|CAN bus| D[Moteur droit - ID 0]
```

## Matériel nécessaire

- Moteur CubeMars AK60-6 V1.1 KV80;
- Adaptateur CubeMars R-Link et câbles USB et UART compatibles;
- Alimentation DC compatible avec le moteur;
- Ordinateur Windows et logiciel CubeMars Upper Computer;
- Multimètre;
- Interface CAN bus pour les essais, au besoin.

Configurer un seul moteur à la fois, indépendamment du reste du robot.

## Installation des logiciels

Sur le [site officiel de CubeMars](https://www.cubemars.com/technical-support-and-software-download.html), sélectionner le modèle AK60-6 V1.1 KV80 et télécharger :

- Le logiciel Upper Computer compatible;
- Le pilote USB du R-Link;
- Le manuel du contrôleur et du protocole CAN;
- Le firmware compatible, uniquement si une mise à jour est nécessaire.

### Installation du pilote USB

1. Installer le pilote du R-Link.
2. Brancher le R-Link à l'ordinateur.
3. Ouvrir le gestionnaire de périphériques Windows.
4. Dans `Ports (COM et LPT)`, identifier le port COM correspondant au R-Link.

Si plusieurs ports sont présents, débrancher et rebrancher l'adaptateur pour identifier celui qui apparaît.

## Première connexion au moteur

### Branchement électrique

> [!WARNING]
> Effectuer les branchements hors tension. Respecter la tension, la polarité et le brochage indiqués dans le manuel. Fixer solidement le moteur et dégager son arbre de sortie avant tout essai.

```mermaid
flowchart LR
    A[Ordinateur Windows] -->|USB| B[R-Link]
    B <-->|UART| C[Moteur AK60-6]
    D[Alimentation DC] -->|VCC et GND| C
```

1. Brancher le câble USB entre l'ordinateur et le R-Link.
2. Brancher le câble UART entre le R-Link et le moteur (TX, RX et GND selon le brochage du fabricant).
3. Brancher l'alimentation DC au moteur.
4. Vérifier la polarité et les connexions.
5. Mettre le moteur sous tension.

Le réseau CAN de MINOS n'a pas besoin d'être connecté à cette étape.

### Connexion avec Upper Computer

1. Ouvrir Upper Computer.
2. Sélectionner le port COM identifié précédemment.
3. Établir la communication avec le moteur.
4. Vérifier que les données du moteur sont accessibles.
5. Lire les paramètres avec `Read Parameters`.
6. Sauvegarder les paramètres d'origine avec `Export Settings`, si disponible.

### Configuration du mode de fonctionnement

MINOS utilise le **MIT Mode**.

1. Désactiver le moteur.
2. Accéder à l'onglet `Mode Switch`.
3. Sélectionner `Enter MIT Mode`.
4. Redémarrer le moteur si nécessaire.
5. Rétablir la communication et vérifier que le MIT Mode est actif.

Les intitulés des commandes peuvent varier selon la version d'Upper Computer et du firmware.

## Calibration du moteur

Un moteur neuf peut déjà être calibré en usine. Effectuer une nouvelle calibration si nécessaire, notamment après un remplacement du contrôleur ou lorsque le fabricant l'exige après une mise à jour du firmware.

> [!WARNING]
> Le moteur peut tourner automatiquement pendant la calibration. Fixer son boîtier, retirer les charges mécaniques si possible et s'assurer que l'arbre peut tourner librement. Garder une coupure d'alimentation accessible.

1. Accéder à l'onglet `MIT Control`.
2. Ouvrir la fenêtre `DEBUG`.
3. Entrer et envoyer la commande suivante :

   ```text
   calibrate
   ```

4. Laisser le moteur effectuer sa séquence de calibration.
5. Attendre la confirmation du logiciel et le redémarrage éventuel du contrôleur.
6. Rétablir la connexion et vérifier les données du moteur.

La calibration électrique ne doit pas être confondue avec la définition de la position mécanique zéro (`Set Origin`).

## Configuration de la communication CAN bus

### Identifiants CAN

| Moteur | CAN ID | Hexadécimal |
| --- | ---: | --- |
| Gauche | 1 | `0x01` |
| Droit | 0 | `0x00` |

1. Connecter un seul moteur à Upper Computer.
2. Lire les paramètres actuels.
3. Localiser le paramètre `CAN ID` ou `Motor ID` dans les paramètres de communication.
4. Entrer l'identifiant correspondant au côté du moteur.
5. Enregistrer les paramètres (`Write Parameters` ou commande équivalente selon le firmware).
6. Redémarrer le moteur et relire les paramètres pour confirmer la sauvegarde.
7. Répéter la procédure pour l'autre moteur.

### Débit CAN

| Paramètre | Configuration MINOS |
| --- | --- |
| Mode | MIT Mode |
| Débit CAN | 1 Mbit/s (1 000 kbit/s) |
| CAN ID gauche | 1 |
| CAN ID droit | 0 |

Tous les appareils du réseau doivent utiliser le même débit. Si le firmware permet de modifier ce paramètre, enregistrer la valeur et vérifier sa conservation après redémarrage.

### Résistances de terminaison

Installer une résistance de 120 Ω à chacune des deux extrémités physiques du réseau CAN. Utiliser une paire torsadée pour CAN H et CAN L.

Mesurer la résistance entre CAN H et CAN L lorsque le réseau est entièrement hors tension : elle doit être d'environ 60 Ω. Une mesure de 120 Ω indique généralement une terminaison manquante, tandis qu'une mesure proche de 0 Ω peut indiquer un court-circuit.

## Structure des commandes CAN en MIT Mode

Le format ci-dessous correspond au protocole MIT historique CubeMars. Vérifier sa compatibilité exacte avec le firmware installé et le programme du PLC avant d'envoyer des commandes. Ce format utilise des trames CAN standard de 11 bits avec 8 octets de données pour les commandes de mouvement.

### Commandes spéciales

| Fonction | Données hexadécimales |
| --- | --- |
| Activation | `FF FF FF FF FF FF FF FC` |
| Désactivation | `FF FF FF FF FF FF FF FD` |
| Définition de la position zéro | `FF FF FF FF FF FF FF FE` |

L'identifiant de la trame correspond au moteur ciblé pour ce format historique.

### Commandes de mouvement

| Paramètre | Description | Unité usuelle | Taille |
| --- | --- | --- | ---: |
| P | Position désirée | rad | 16 bits |
| V | Vitesse désirée | rad/s | 12 bits |
| Kp | Gain de position | Nm/rad | 12 bits |
| Kd | Gain de vitesse | Nm/(rad/s) | 12 bits |
| T | Couple anticipatif | Nm | 12 bits |
| **Total** | | | **64 bits** |

```text
Bit 63                                              Bit 0
+------------+---------+---------+---------+---------+
| Position   | Vitesse | Kp      | Kd      | Couple  |
| 16 bits    | 12 bits | 12 bits | 12 bits | 12 bits |
+------------+---------+---------+---------+---------+
```

Les valeurs physiques sont encodées en entiers non signés selon les plages définies par le firmware du moteur. Respecter ces plages et les conventions du PLC.

Pour une commande en vitesse, maintenir Kp à zéro, utiliser un gain Kd approprié et maintenir le couple anticipatif à zéro si celui-ci n'est pas requis.

### Retour d'information

Selon le firmware, le moteur renvoie notamment sa position, sa vitesse, son courant ou couple estimé ainsi que des informations de température et d'erreur.

## Premier essai du moteur

### Validation avec Upper Computer

1. Accéder à `MIT Control` et sélectionner l'identifiant du moteur.
2. Initialiser les consignes et les gains à zéro.
3. Activer le moteur avec `RUN`.
4. Maintenir Kp et le couple anticipatif à zéro.
5. Appliquer une faible consigne de vitesse et un faible gain Kd compatible avec les réglages validés.
6. Envoyer la commande et vérifier le sens de rotation et la vitesse mesurée.
7. Ramener la consigne à zéro et désactiver le moteur avec `EXIT`.
8. Répéter l'essai dans le sens opposé.

Le moteur doit tourner sans vibrations, bruit anormal ni surchauffe. En cas d'anomalie, arrêter l'essai avant de poursuivre.

### Validation avec le PLC

1. Couper l'alimentation, débrancher le R-Link et connecter les moteurs au réseau CAN de MINOS.
2. Soulever et sécuriser le robot afin que les roues puissent tourner librement.
3. Mettre le robot sous tension et démarrer le PLC.
4. Vérifier la réception des données des deux moteurs (gauche : ID 1; droit : ID 0).
5. Envoyer de faibles commandes de déplacement avant, arrière et de rotation.
6. Vérifier le sens de rotation des roues et le retour à l'arrêt.
7. Vérifier l'arrêt d'urgence et le comportement en cas de perte de communication, selon la stratégie de sécurité du robot.

La désactivation du couple ne constitue pas nécessairement un freinage mécanique.

## Mise à jour du firmware (si nécessaire)

Ne pas mettre systématiquement à jour un moteur fonctionnel.

1. Télécharger le firmware correspondant exactement au modèle AK60-6 V1.1 KV80 et à la version du contrôleur.
2. Sauvegarder les paramètres actuels.
3. Dans `Mode Switch`, sélectionner le fichier `.bin` compatible.
4. Activer le `Bootloader` et lancer le transfert selon la procédure du fabricant.
5. Attendre la fin du transfert avant de redémarrer.
6. Vérifier le mode MIT, les paramètres CAN et la calibration.

> [!WARNING]
> Ne jamais couper l'alimentation ou débrancher le R-Link pendant le transfert du firmware.

## Troubleshooting

### Le R-Link ou le moteur n'est pas détecté

| Cause possible | Solution |
| --- | --- |
| Pilote USB absent | Installer ou réinstaller le pilote |
| Câble USB de recharge uniquement | Utiliser un câble permettant le transfert de données |
| Mauvais port COM | Vérifier le gestionnaire de périphériques Windows |
| Port COM déjà utilisé | Fermer les autres logiciels utilisant ce port |
| Moteur non alimenté | Vérifier la tension au connecteur |
| Mauvais branchement UART | Vérifier TX, RX et GND selon le manuel |
| Logiciel incompatible | Vérifier la version d'Upper Computer |
| Contrôleur en Bootloader | Vérifier l'état du firmware |

### La calibration ne fonctionne pas

| Cause possible | Solution |
| --- | --- |
| Mauvais mode | Vérifier que le MIT Mode est actif |
| Arbre bloqué | Retirer les contraintes mécaniques |
| Alimentation instable | Vérifier la tension pendant la calibration |
| Firmware incompatible | Vérifier le modèle KV80 et la version matérielle |
| Encodeur ou paramètres incorrects | Vérifier les données de position et les paramètres compatibles |

### Le moteur fonctionne avec Upper Computer, mais pas avec le PLC

| Cause possible | Solution |
| --- | --- |
| Mauvais CAN ID | Vérifier gauche = 1 et droit = 0 |
| Mauvais débit | Vérifier 1 Mbit/s sur tous les appareils |
| CAN H et CAN L inversés | Vérifier le câblage |
| Mauvaise terminaison | Mesurer environ 60 Ω hors tension |
| Mauvais mode | Vérifier le MIT Mode |
| Mauvais format de trame | Vérifier le firmware et le protocole du PLC |
| Commande d'activation absente | Vérifier la séquence de démarrage |
| Masse de référence absente | Vérifier le raccordement selon le schéma électrique |
| Timeout | Vérifier la fréquence d'envoi des commandes et les protections |

### Le moteur reçoit les commandes, mais ne tourne pas

| Cause possible | Solution |
| --- | --- |
| Moteur désactivé | Vérifier la commande d'activation |
| Consigne nulle ou gain Kd nul | Vérifier les paramètres de commande en vitesse |
| Mauvaise conversion des unités | Vérifier l'encodage et les unités du firmware |
| Protection active | Consulter les codes d'erreur |
| Blocage mécanique | Vérifier la transmission hors tension |

### Autres problèmes

| Problème | Solution |
| --- | --- |
| Les deux moteurs réagissent ensemble | Vérifier que les identifiants sont distincts : gauche 1, droit 0 |
| Le robot tourne sur lui-même au lieu d'avancer | Vérifier les identifiants, les sens de rotation et les conventions de signe du PLC et de `minos_hardware` |
| Paramètres perdus après redémarrage | Enregistrer les paramètres, redémarrer et les relire |
| Communication intermittente | Vérifier les terminaisons, les connecteurs et le câblage CAN |
| Vibrations ou surchauffe | Arrêter immédiatement et vérifier la calibration, les gains, les limites de courant, l'alimentation et la mécanique |

## Checklist de validation

- [ ] Le moteur est détecté par Upper Computer.
- [ ] Les paramètres d'origine sont sauvegardés.
- [ ] Le MIT Mode est actif.
- [ ] La calibration est valide.
- [ ] Le moteur gauche possède le CAN ID 1.
- [ ] Le moteur droit possède le CAN ID 0.
- [ ] Le débit CAN est de 1 Mbit/s.
- [ ] Les paramètres sont conservés après redémarrage.
- [ ] La résistance du réseau CAN est d'environ 60 Ω hors tension.
- [ ] Les moteurs tournent correctement dans les deux directions.
- [ ] La communication avec le PLC fonctionne.
- [ ] L'arrêt d'urgence et la perte de communication ont été validés.

## Documentation de référence

- [CubeMars — Logiciels et téléchargements](https://www.cubemars.com/technical-support-and-software-download.html)
- [CubeMars — Configuration en MIT Mode](https://www.cubemars.com/setup-cubemars-ak60-6-kv80-for-mit-mode.html)
- [MINOS — Dépôt GitHub](https://github.com/MinosUdeS/MinosUdeS)
