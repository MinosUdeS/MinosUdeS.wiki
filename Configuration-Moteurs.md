# Configuration des moteurs

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

> Cette procédure concerne les moteurs CubeMars AK60-6 V1.1 KV80. Les identifiants CAN donnés en exemple, le mode, le débit, les unités et les commandes doivent être validés avec le firmware et le programme PLC réellement utilisés avant tout essai.

## Introduction

Le robot mobile autonome MINOS utilise des moteurs CubeMars AK60-6 V1.1 KV80. Ces actionneurs intègrent un moteur électrique sans balais, un réducteur mécanique, un encodeur ainsi qu'un contrôleur électronique permettant de commander le moteur.

L'intégration du contrôleur directement dans l'actionneur permet de réduire le nombre de composants électroniques externes nécessaires au fonctionnement du robot.

La communication entre le système de contrôle principal de MINOS et les moteurs est réalisée à l'aide du protocole CAN bus.

Cette documentation présente les différentes étapes nécessaires à la mise en service d'un nouveau moteur, de sa première connexion à un ordinateur jusqu'à son intégration au réseau de communication CAN bus du robot.

## Objectifs

Cette procédure doit notamment permettre aux prochaines équipes de :

- Configurer un nouveau moteur à la suite d'un remplacement;
- Installer les logiciels nécessaires à la communication;
- Comprendre les différents modes de fonctionnement du contrôleur;
- Effectuer la calibration du moteur;
- Configurer les paramètres de communication CAN bus;
- Vérifier le fonctionnement du moteur avant son intégration;
- Comprendre la structure des commandes envoyées au moteur;
- Diagnostiquer les principaux problèmes de communication et de fonctionnement.

## Présentation du moteur

### Caractéristiques générales

| Caractéristique | Description |
| --- | --- |
| Fabricant | CubeMars |
| Modèle | AK60-6 |
| Version | V1.1 |
| Constante de vitesse du moteur | 80 tr/min/V |
| Type de moteur | Brushless triphasé |
| Rapport de réduction | 6:1 |
| Contrôleur électronique | Intégré |
| Retour de position | Encodeur intégré |
| Communication opérationnelle | CAN bus |
| Communication de configuration | UART |
| Logiciel de configuration | CubeMars Upper Computer |
| Modes de fonctionnement | Servo et MIT |

Il est important de respecter la version du moteur lors du téléchargement des logiciels, des firmwares et des paramètres. Les différentes versions des moteurs CubeMars AK60-6 ne possèdent pas nécessairement les mêmes caractéristiques électriques ni les mêmes paramètres de communication.

### Architecture du système

Le moteur reçoit son alimentation électrique indépendamment des signaux de communication. Le contrôleur intégré reçoit les commandes provenant du système de contrôle et assure la gestion des courants dans les trois phases du moteur.

L'encodeur intégré permet au contrôleur de connaître la position du moteur et de réaliser les différentes boucles d'asservissement.

Le réseau CAN bus permet notamment de transmettre les consignes de mouvement et de récupérer les informations relatives à l'état du moteur.

## Matériel nécessaire pour la configuration

Afin de configurer un nouveau moteur, le matériel suivant est nécessaire :

- Un moteur CubeMars AK60-6 V1.1 KV80;
- Une alimentation électrique compatible avec les caractéristiques du moteur;
- Un adaptateur CubeMars R-Link compatible;
- Un câble USB;
- Un câble de communication UART compatible avec le moteur;
- Un ordinateur Windows;
- Le logiciel CubeMars Upper Computer;
- Une interface CAN bus pour effectuer les essais de communication;
- Un multimètre pour vérifier les connexions électriques.

Il est recommandé d'effectuer la configuration initiale du moteur indépendamment du reste du robot. Cette méthode facilite le diagnostic et évite qu'une mauvaise configuration affecte les autres composants de MINOS.

## Installation des logiciels

### Téléchargement

Les logiciels nécessaires à la configuration sont disponibles sur le site officiel du fabricant CubeMars.

[Centre de téléchargements CubeMars](https://www.cubemars.com/technical-support-and-software-download.html)

Dans la section de téléchargement, sélectionner le modèle AK60-6 V1.1 KV80.

Les fichiers suivants doivent être récupérés :

- Le logiciel Upper Computer compatible avec la version du moteur;
- Le pilote de communication USB correspondant au R-Link;
- Le manuel d'utilisation du moteur;
- Le manuel du protocole de communication;
- Le firmware correspondant au moteur, si nécessaire.

Il est recommandé de conserver une copie de ces fichiers dans le dépôt GitHub de MINOS lorsque leur licence de distribution le permet. Cela permet de retrouver les versions utilisées même si le fabricant modifie son site Internet.

### Installation du pilote de communication

L'adaptateur R-Link permet d'établir une communication série entre le moteur et l'ordinateur.

Après avoir installé le pilote correspondant, brancher l'adaptateur à l'ordinateur et ouvrir le gestionnaire de périphériques de Windows.

Dans la section « Ports (COM et LPT) », un nouveau port de communication devrait apparaître.

Noter le numéro du port COM, puisque celui-ci devra être sélectionné dans le logiciel de configuration.

Si aucun port n'apparaît, vérifier le pilote, le câble USB et la connexion de l'adaptateur.

## Première connexion au moteur

### Branchement électrique

Avant d'effectuer les branchements, s'assurer que l'alimentation électrique est hors tension.

Le moteur doit être alimenté conformément à ses spécifications électriques. Il est important de respecter la polarité de l'alimentation afin d'éviter d'endommager le contrôleur intégré.

Effectuer les connexions suivantes :

| Connexion | Fonction |
| --- | --- |
| VCC | Alimentation positive du moteur |
| GND | Masse de l'alimentation |
| UART TX | Transmission série |
| UART RX | Réception série |
| CAN H | Signal CAN High |
| CAN L | Signal CAN Low |

Le brochage physique des connecteurs doit être vérifié dans le manuel du moteur. Il ne faut pas se fier uniquement à la couleur des fils.

Lors de la configuration initiale, le moteur communique avec l'ordinateur par l'intermédiaire du R-Link. Il n'est donc pas nécessaire de connecter immédiatement le moteur au réseau CAN bus de MINOS.

### Schéma de connexion initiale

```mermaid
flowchart LR
    PC[Ordinateur Windows] -->|USB| R[R-Link]
    R -->|UART| M[Moteur AK60-6]
    A[Alimentation compatible] --> M
```

*Architecture de connexion pour la configuration initiale du moteur.*

### Connexion au logiciel Upper Computer

Une fois les branchements effectués :

1. Mettre le moteur sous tension.
2. Lancer le logiciel CubeMars Upper Computer.
3. Sélectionner le port COM correspondant au R-Link.
4. Établir la communication avec le moteur.
5. Vérifier que les données du moteur sont accessibles.
6. Lire les paramètres actuellement enregistrés dans le contrôleur.
7. Effectuer une sauvegarde des paramètres d'origine.

Il est fortement recommandé de conserver une copie de la configuration initiale avant d'effectuer toute modification. Cette sauvegarde permettra de restaurer les paramètres d'origine en cas de problème.

## Mise à jour du firmware

Le firmware correspond au programme exécuté directement par le contrôleur électronique du moteur. Il assure notamment la gestion des boucles de contrôle, la lecture de l'encodeur et l'interprétation des messages CAN bus.

Une mise à jour du firmware peut être nécessaire lorsqu'un moteur possède une version incompatible avec le programme de MINOS ou lorsqu'un problème de fonctionnement est identifié.

Cependant, il n'est pas recommandé de mettre systématiquement à jour le firmware d'un moteur fonctionnel.

Avant une mise à jour, vérifier :

- Le modèle exact du moteur;
- La version matérielle du contrôleur;
- La constante KV du moteur;
- La compatibilité du firmware;
- La compatibilité avec le protocole CAN utilisé dans MINOS.

L'alimentation et la communication USB ne doivent pas être interrompues pendant la mise à jour.

Après la mise à jour, il est nécessaire de vérifier les paramètres du moteur et de procéder à sa calibration conformément aux instructions du fabricant.

## Modes de fonctionnement du moteur

Les moteurs CubeMars de la série AK disposent de deux principaux modes de fonctionnement : le Servo Mode et le MIT Mode.

### Servo Mode

Le Servo Mode permet de commander le moteur selon différentes stratégies de contrôle.

Selon le firmware, il est notamment possible de contrôler :

- Le courant;
- Le couple;
- La vitesse;
- La position;
- Le freinage;
- Le rapport cyclique.

Ce mode est particulièrement adapté aux applications nécessitant une commande conventionnelle du moteur, notamment pour contrôler la vitesse de rotation d'une roue.

### MIT Mode

Le MIT Mode permet de transmettre simultanément plusieurs paramètres de contrôle dans une même trame CAN bus.

Les cinq paramètres principaux sont les suivants :

| Paramètre | Description | Unité usuelle |
| --- | --- | --- |
| P | Position désirée | rad |
| V | Vitesse désirée | rad/s |
| Kp | Gain proportionnel de position | Nm/rad |
| Kd | Gain associé à l'erreur de vitesse | Nm/(rad/s) |
| T | Couple anticipatif | Nm |

Le principe de fonctionnement peut être représenté par l'équation suivante :

$$
T_{\text{commande}}= K_p(P_d-P_m)+K_d(V_d-V_m)+T_{ff}
$$

Où :

- $P_d$ représente la position désirée;
- $P_m$ représente la position mesurée;
- $V_d$ représente la vitesse désirée;
- $V_m$ représente la vitesse mesurée;
- $T_{ff}$ représente le couple anticipatif.

Cette méthode permet notamment de réaliser un contrôle en position, en vitesse ou en couple selon les gains et les consignes transmis au moteur.

Pour une application de contrôle en vitesse, le gain de position Kp peut être maintenu à zéro, tandis que le gain Kd permet de corriger l'erreur entre la vitesse désirée et la vitesse mesurée.

### Sélection du mode de fonctionnement

Dans le logiciel Upper Computer, accéder à la section de changement du mode de fonctionnement, généralement appelée « Mode Switch ».

Sélectionner le mode correspondant au protocole implémenté dans le contrôleur de MINOS.

Après avoir effectué le changement, redémarrer le moteur si nécessaire et vérifier que le mode sélectionné a été conservé.

> [!WARNING]
> les protocoles CAN bus du Servo Mode et du MIT Mode sont différents. Il est donc essentiel d'utiliser le même mode que celui prévu dans le programme du robot.

## Calibration du moteur

### Principe de la calibration

La calibration permet au contrôleur électronique de déterminer les paramètres nécessaires au fonctionnement du moteur, notamment la relation entre la position mesurée par l'encodeur et la position électrique du rotor.

Une mauvaise calibration peut entraîner :

- Des vibrations;
- Une rotation irrégulière;
- Une consommation excessive de courant;
- Une perte de couple;
- Une surchauffe;
- Une incapacité à contrôler correctement le moteur.

Une nouvelle calibration est notamment nécessaire après une mise à jour du firmware, un remplacement du contrôleur ou une modification du branchement des phases.

Un moteur neuf déjà calibré en usine ne nécessite pas nécessairement une nouvelle calibration.

### Préparation

Avant de procéder à la calibration :

1. Immobiliser correctement le boîtier du moteur.
2. S'assurer que l'arbre peut tourner librement.
3. Retirer les charges mécaniques lorsque possible.
4. Vérifier que l'alimentation est stable.
5. Vérifier la communication avec le logiciel Upper Computer.
6. S'assurer qu'aucun obstacle ne peut entrer en contact avec les composants mobiles.

### Calibration en MIT Mode

Dans les versions compatibles du logiciel Upper Computer :

1. Accéder à la section « MIT Control ».
2. Ouvrir la fenêtre « DEBUG ».
3. Entrer la commande `calibrate`.
4. Laisser le moteur effectuer sa séquence de calibration.
5. Attendre la confirmation de la calibration.
6. Attendre le redémarrage du contrôleur, si celui-ci est effectué automatiquement.
7. Vérifier que le moteur fonctionne normalement.

### Calibration en Servo Mode

La calibration en Servo Mode s'effectue généralement dans les paramètres du moteur.

Elle comprend la mesure des paramètres électriques du moteur, la mise à jour de ces paramètres et l'identification du décalage électrique de l'encodeur.

Les intitulés des boutons peuvent varier selon la version du logiciel. Il est donc nécessaire de suivre la procédure correspondant au manuel du contrôleur installé.

### Différence entre la calibration et la position zéro

Il est important de différencier la calibration électrique du moteur et la définition de sa position mécanique zéro.

La calibration électrique permet au contrôleur de commander correctement le moteur.

La définition de la position zéro permet plutôt de déterminer une référence mécanique à partir de laquelle les positions seront mesurées.

Ces deux opérations sont indépendantes et ne doivent pas être confondues.

## Configuration de la communication CAN bus

### Principe du CAN bus

Le CAN bus est un protocole de communication permettant à plusieurs appareils électroniques de communiquer sur un même réseau.

Il utilise principalement deux conducteurs :

- CAN High (CAN H);
- CAN Low (CAN L).

La transmission différentielle améliore la résistance aux perturbations électromagnétiques, ce qui est particulièrement important dans un environnement comprenant des moteurs électriques et des circuits de puissance.

Dans MINOS, ce réseau permet au contrôleur de transmettre les commandes aux moteurs et de récupérer leurs informations de fonctionnement.

### Configuration des identifiants CAN

Chaque moteur connecté au réseau doit posséder un identifiant unique.

Cet identifiant permet au contrôleur de déterminer à quel moteur une commande est destinée et de reconnaître l'origine des données reçues.

Par exemple :

| Composant | Exemple de CAN ID |
| --- | --- |
| Moteur gauche | 1 |
| Moteur droit | 2 |

Ces valeurs sont fournies à titre d'exemple. Les identifiants réellement utilisés doivent correspondre à ceux configurés dans le programme du contrôleur de MINOS.

Il est recommandé d'effectuer la configuration des identifiants un moteur à la fois afin d'éviter les conflits sur le réseau.

### Configuration du débit de communication

Le débit CAN doit être identique pour l'ensemble des composants connectés au réseau.

Le fabricant recommande généralement un débit de 1 Mbps pour le MIT Mode.

| Paramètre | Configuration |
| --- | --- |
| Débit CAN en MIT Mode | 1 000 kbit/s |
| Identifiant CAN | Unique pour chaque moteur |
| Type de trame en MIT Mode | Standard, 11 bits |
| Longueur de données en MIT Mode | 8 octets |
| Mode de fonctionnement | Selon le programme de MINOS |
| Timeout de communication | Selon les exigences du système |

Après avoir configuré les paramètres, les enregistrer dans la mémoire du contrôleur. Effectuer ensuite un redémarrage et relire les paramètres afin de vérifier qu'ils ont été conservés.

### Résistances de terminaison

Le réseau CAN bus doit comporter deux résistances de terminaison de 120 ohms, situées aux deux extrémités physiques du réseau.

```text
120 Ω                                      120 Ω
  │                                          │
  ├──── CAN H / CAN L ──────┬────────────────┤
  │                        │                │
 PLC                   Moteur gauche    Moteur droit
```

*Exemple de topologie d'un réseau CAN comportant deux moteurs.*

Lorsque le réseau est complètement hors tension, il est possible de mesurer la résistance entre CAN H et CAN L à l'aide d'un multimètre.

Les deux résistances de terminaison étant en parallèle, la résistance équivalente est :

$$
R_{\text{eq}}=\frac{120\times120}{120+120}=60\ \Omega
$$

| Résistance mesurée | Interprétation possible |
| --- | --- |
| Environ 60 Ω | Deux terminaisons présentes |
| Environ 120 Ω | Une seule terminaison présente |
| Environ 40 Ω | Trois terminaisons présentes |
| Près de 0 Ω | Court-circuit possible |
| Résistance très élevée | Terminaisons absentes ou circuit ouvert |

Il est également recommandé d'utiliser une paire torsadée pour les signaux CAN H et CAN L et d'éviter les longues dérivations sur le réseau.

## Structure des commandes CAN en MIT Mode

### Activation du moteur

Avant de transmettre des commandes de mouvement, le moteur doit être activé.

Dans les versions du protocole MIT utilisant les commandes historiques CubeMars, les trames spéciales sont les suivantes :

| Fonction | Données hexadécimales |
| --- | --- |
| Activation | FF FF FF FF FF FF FF FC |
| Désactivation | FF FF FF FF FF FF FF FD |
| Définition de la position zéro | FF FF FF FF FF FF FF FE |

La compatibilité de ces commandes doit être vérifiée dans le manuel associé au firmware installé avant leur utilisation.

### Encodage des commandes de mouvement

Une trame CAN classique contient un maximum de huit octets de données. Les cinq paramètres du MIT Mode doivent donc être convertis et regroupés dans un espace de 64 bits.

Le format MIT couramment utilisé répartit ces données de la manière suivante :

| Paramètre | Nombre de bits |
| --- | --- |
| Position | 16 |
| Vitesse | 12 |
| Kp | 12 |
| Kd | 12 |
| Couple | 12 |
| Total | 64 |

Les valeurs physiques doivent être converties en nombres entiers non signés avant d'être intégrées dans la trame CAN.

La conversion linéaire peut être représentée par l'équation suivante :

$$
X_{\text{int}}= \frac{X-X_{\min}}{X_{\max}-X_{\min}} (2^n-1)
$$

Où :

- $X$ est la valeur physique à transmettre;
- $X_{\min}$ est la valeur minimale autorisée;
- $X_{\max}$ est la valeur maximale autorisée;
- $n$ est le nombre de bits disponibles.

La valeur doit être limitée à sa plage admissible avant la conversion.

Les plages de conversion doivent correspondre exactement au modèle AK60-6 V1.1 KV80 et au firmware installé. Une mauvaise plage de conversion pourrait entraîner l'exécution d'une commande différente de celle demandée.

### Retour d'information du moteur

Le moteur peut transmettre différentes informations au contrôleur, notamment :

- Son identifiant;
- Sa position mesurée;
- Sa vitesse mesurée;
- Son courant ou son couple estimé;
- Sa température;
- Ses codes d'erreur, selon le firmware.

Ces informations permettent au système de contrôle de vérifier l'état des moteurs et de détecter les anomalies.

## Intégration des moteurs dans MINOS

### Architecture de commande

Selon la documentation logicielle de MINOS, la communication entre ROS 2 et le contrôleur logique programmable (PLC) est effectuée par TCP.

Le PLC constitue donc l'interface entre les commandes provenant du système de navigation et la commande matérielle des moteurs.

```mermaid
flowchart LR
    ROS[ROS 2] -->|TCP| PLC[PLC]
    PLC -->|CAN bus| G[Moteur gauche]
    PLC -->|CAN bus| D[Moteur droit]
```

*Architecture générale de commande des moteurs de MINOS.*

### Paramètres mécaniques de MINOS

Les paramètres suivants sont indiqués dans la documentation du package minos_hardware du projet :

| Paramètre | Valeur |
| --- | --- |
| Distance entre les roues | 0,334 m |
| Rayon des roues | 0,04931 m |
| Diamètre des roues | 0,09862 m |
| Rapport de réduction | 6:1 |
| Nombre de paires de pôles | 14 |
| Direction du moteur gauche | −1 |
| Direction du moteur droit | +1 |
| Limite maximale de vitesse linéaire configurée | 0,5 m/s |

Source : [Package minos_hardware](Package-minos_hardware).

### Conversion de la vitesse du robot en vitesse des moteurs

MINOS utilise une architecture de déplacement différentielle. La direction et la vitesse du robot sont déterminées par la vitesse relative de ses deux roues motrices.

Les vitesses angulaires des roues peuvent être calculées à l'aide des équations suivantes :

$$
\omega_g=\frac{v-\frac{L}{2}\Omega}{r}
$$

$$
\omega_d=\frac{v+\frac{L}{2}\Omega}{r}
$$

Où :

- $v$ est la vitesse linéaire désirée du robot en m/s;
- $\Omega$ est la vitesse angulaire désirée du robot en rad/s;
- $L$ est la distance entre les roues;
- $r$ est le rayon des roues;
- $\omega_g$ est la vitesse angulaire de la roue gauche;
- $\omega_d$ est la vitesse angulaire de la roue droite.

Par exemple, pour une vitesse linéaire de 0,5 m/s en ligne droite :

$$
\omega=\frac{0,5}{0,04931} =10,14\ \text{rad/s}
$$

Ce qui correspond à une vitesse de rotation des roues de :

$$
N=\frac{10,14\times60}{2\pi} =96,8\ \text{tr/min}
$$

Avec un rapport de réduction de 6:1, le rotor du moteur tourne alors à environ 581 tr/min.

Il est essentiel de vérifier si la vitesse demandée par le protocole CAN correspond à la vitesse du rotor, à la vitesse de sortie du réducteur ou à une vitesse électrique avant d'appliquer les facteurs de conversion.

### Sens de rotation des moteurs

Puisque les deux moteurs sont installés de manière opposée sur MINOS, leurs sens de rotation doivent être pris en considération.

Une commande de déplacement vers l'avant doit entraîner une rotation permettant aux deux roues de propulser le robot dans la même direction.

Si le robot tourne sur lui-même lorsqu'une commande de déplacement rectiligne est envoyée, il est possible que le sens de rotation d'un moteur soit incorrect.

La correction doit être effectuée conformément aux conventions utilisées dans les programmes de MINOS.

## Validation du fonctionnement

Avant de remettre le robot en service, plusieurs vérifications doivent être effectuées.

### Validation individuelle

Tester chaque moteur séparément.

- Vérifier la communication avec le moteur.
- Vérifier son identifiant CAN.
- Envoyer une commande d'activation compatible.
- Appliquer une faible consigne de vitesse.
- Vérifier le sens de rotation.
- Vérifier la vitesse mesurée.
- Ramener la consigne à zéro.
- Vérifier la désactivation du moteur.

### Validation des deux moteurs

Une fois les essais individuels terminés, connecter les deux moteurs au réseau CAN.

Immobiliser le châssis sur un support approprié afin que les roues puissent tourner librement.

Effectuer les essais suivants :

| Essai | Résultat attendu |
| --- | --- |
| Commande d'arrêt | Les deux roues sont immobiles |
| Déplacement avant | Les roues propulsent le robot vers l'avant |
| Déplacement arrière | Les roues propulsent le robot vers l'arrière |
| Rotation sur place | Les roues propulsent le robot en directions opposées |
| Désactivation | Suppression des commandes actives selon le mode |
| Perte de communication | Transition vers un état sécuritaire défini |
| Arrêt d'urgence | Fonctionnement conforme à la stratégie de sécurité |

La désactivation du couple moteur ne constitue pas nécessairement un freinage mécanique. Le comportement du robot lors d'un arrêt doit être validé séparément.

## Résolution des problèmes

| Problème | Cause possible | Solution |
| --- | --- | --- |
| Moteur non détecté par l'ordinateur | Pilote USB absent | Vérifier l'installation du pilote |
| Port COM absent | Câble ou R-Link défectueux | Vérifier les connexions USB |
| Aucune communication CAN | Mauvais débit | Vérifier le débit de tous les appareils |
| Aucune réponse du moteur | Identifiant incorrect | Relire le CAN ID |
| Moteur alimenté, mais immobile | Moteur non activé | Vérifier la procédure d'activation |
| Moteur qui vibre | Calibration ou paramètres incorrects | Vérifier la configuration |
| Vitesse différente de la consigne | Mauvaise conversion des unités | Vérifier les facteurs de conversion |
| Communication intermittente | Mauvaise terminaison | Vérifier la résistance du réseau |
| Deux moteurs réagissent ensemble | Identifiants identiques | Attribuer des identifiants uniques |
| Robot qui tourne au lieu d'avancer | Mauvais sens de rotation | Vérifier les conventions de signe |
| Surchauffe | Surcharge ou gains trop élevés | Arrêter et vérifier les paramètres |
| Paramètres perdus au redémarrage | Configuration non sauvegardée | Enregistrer les paramètres |

## Documentation de référence

- [CubeMars – Logiciels et téléchargements](https://www.cubemars.com/technical-support-and-software-download.html)
- Manuel du contrôleur AK60-6 V1.1 KV80
- CubeMars – Tutoriel de configuration en MIT Mode
- [MINOS – Dépôt GitHub](https://github.com/MinosUdeS/MinosUdeS)
- [MINOS – Package minos_hardware](Package-minos_hardware)

