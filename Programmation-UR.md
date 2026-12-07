# Configuration et utilisation du UR

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

## Architecture du système

Le robot UR10e transfère quatre pièces entre la station fixe située près de sa base et la plateforme de MINOS. MINOS assure le transport des pièces et le UR assure leur chargement et leur déchargement.

```mermaid
flowchart LR
    A[MINOS - ROS 2] <-->|Ethernet - Dashboard et RTDE| B[Contrôleur UR10e]
    B --> C[Préhenseur]
    D[Système de vision] -->|Position de MINOS| B
    C <-->|Transfert de 4 pièces| E[Station fixe et plateforme MINOS]
```

## Programmes disponibles

Les deux programmes sont exécutés dans PolyScope.

| Programme | Fichier PolyScope | Fonction |
|---|---|---|
| DROP | `AA_MINOS_DROP.urp` | Charger MINOS : station fixe vers MINOS |
| PICK | `AA_MINOS_PICK.urp` | Décharger MINOS : MINOS vers station fixe |

Les noms des fichiers doivent correspondre à ceux utilisés dans le programme de démonstration ROS 2. Si un programme est renommé, mettre à jour la configuration de la démonstration.

### DROP — Chargement de MINOS

1. Réinitialiser les signaux de fin de cycle et d'erreur.
2. Déplacer le UR vers la position de prise d'image.
3. Prendre une photo de MINOS et valider sa détection.
4. Déterminer les positions corrigées de dépôt sur MINOS.
5. Récupérer une pièce sur la station fixe avec le préhenseur.
6. Déposer la pièce sur MINOS.
7. Répéter les opérations pour les trois autres pièces.
8. Revenir à une position dégagée et transmettre le signal de fin de cycle.

### PICK — Déchargement de MINOS

1. Réinitialiser les signaux de fin de cycle et d'erreur.
2. Déplacer le UR vers la position de prise d'image.
3. Prendre une photo de MINOS et valider sa détection.
4. Déterminer les positions corrigées de préhension sur MINOS.
5. Récupérer une pièce sur MINOS avec le préhenseur.
6. Déposer la pièce sur la station fixe.
7. Répéter les opérations pour les trois autres pièces.
8. Revenir à une position dégagée et transmettre le signal de fin de cycle.

Les séquences ci-dessus décrivent le fonctionnement général des programmes, et non leurs instructions PolyScope exactes.

## Système de vision

MINOS ne s'immobilise pas exactement au même endroit à chaque déplacement. Sa position selon X et Y ainsi que son orientation peuvent varier.

Au début de chaque cycle PICK ou DROP, le UR prend une photo de MINOS lorsqu'il est immobilisé. Le système de vision détermine la position réelle de sa plateforme afin de corriger les quatre positions de préhension ou de dépôt.

Les positions de la station fixe restent constantes tant que celle-ci n'est pas déplacée.

> [!IMPORTANT]
> MINOS doit rester immobilisé pendant la prise d'image et toute la manipulation. En cas de détection incorrecte, ne pas poursuivre le transfert.

## Calibration du système de vision

Un changement d'éclairage, d'environnement ou de position de la caméra peut affecter la détection de MINOS. Il peut alors être nécessaire d'ajuster les paramètres d'image, de refaire l'apprentissage visuel ou de recalibrer le système.

| Situation | Ajustement à effectuer |
|---|---|
| Variation d'éclairage, ombres ou reflets | Vérifier l'exposition, le contraste et la détection |
| Référence visuelle mal reconnue | Refaire l'apprentissage de la référence |
| Caméra déplacée ou remplacée | Vérifier et refaire la calibration géométrique au besoin |
| Station fixe déplacée | Vérifier et réenseigner ses positions |
| Préhenseur déplacé ou remplacé | Vérifier le TCP et les paramètres de l'outil |

### Procédure générale

1. Positionner MINOS dans la zone de transfert et l'immobiliser.
2. Déplacer le UR vers la position de prise d'image.
3. Ouvrir l'interface du système de vision et prendre une photo.
4. Vérifier la netteté, l'éclairage et la reconnaissance de la référence.
5. Ajuster les paramètres d'image ou refaire l'apprentissage si nécessaire.
6. Vérifier la relation entre la caméra et le référentiel du UR; refaire la calibration géométrique si cette relation a changé.
7. Enregistrer les paramètres et vérifier les quatre positions corrigées.
8. Effectuer les essais PICK et DROP à vitesse réduite, puis répéter avec MINOS légèrement repositionné.

Les manipulations exactes dans l'interface de vision dépendent du modèle de caméra installé. Un éclairage stable et une caméra correctement fixée réduisent les besoins de recalibration.

## Communication entre MINOS et le UR

La communication s'effectue par Ethernet à l'aide du Dashboard Server et du RTDE.

### Dashboard Server

Le Dashboard Server permet à MINOS de charger, démarrer et arrêter les programmes PolyScope, ainsi que de vérifier leur état d'exécution. Le contrôle à distance doit être autorisé dans PolyScope pour permettre le démarrage automatique.

### RTDE

Les registres booléens suivants permettent de transmettre le résultat d'un cycle à MINOS.

| Registre | Variable RTDE | Fonction |
|---|---|---|
| 64 | `output_bit_register_64` | DONE — fin du cycle |
| 65 | `output_bit_register_65` | Échec DROP |
| 66 | `output_bit_register_66` | Échec PICK |

Au début de chaque programme, réinitialiser les registres :

```python
write_output_boolean_register(64, False)
write_output_boolean_register(65, False)
write_output_boolean_register(66, False)
```

À la fin du cycle, une fois le bras dégagé :

```python
write_output_boolean_register(64, True)
```

En cas d'échec DROP ou PICK, utiliser respectivement le registre 65 ou 66. La combinaison des signaux DONE et d'erreur doit respecter la logique de la démonstration ROS 2.

> [!WARNING]
> Le signal DONE n'est pas une fonction de sécurité certifiée. Les mesures de prévention des collisions et les arrêts d'urgence doivent fonctionner indépendamment de ces registres.

## Démarrage de la démonstration

### Préparation

1. Mettre MINOS et le UR en service conformément aux procédures de sécurité.
2. Vérifier que la zone de travail est dégagée, que le préhenseur fonctionne et que les quatre pièces sont correctement positionnées.
3. Vérifier que les programmes PICK et DROP ainsi que leur installation PolyScope sont disponibles.
4. Vérifier que la navigation de MINOS et le système de vision fonctionnent.
5. Autoriser le contrôle à distance du UR dans PolyScope lorsque requis.

### Communication réseau

L'adresse IP du UR utilisée dans la configuration de démonstration est `10.71.30.63`. Adapter cette adresse si le réseau a changé.

Vérifier la communication réseau :

```bash
ping 10.71.30.63
```

Démarrer les interfaces de communication avec le UR :

```bash
ros2 launch minos_demos minos_ur.launch.py robot_ip:=10.71.30.63
```

Une réponse au ping ne confirme pas à elle seule le fonctionnement de Dashboard et RTDE.

### Configuration des points A et B

Le point A correspond à la destination de déplacement de MINOS et le point B à la station de transfert près du UR.

Positionner MINOS au point A, puis exécuter :

```bash
ros2 run minos_demos set_point a
```

Positionner MINOS au point B, puis exécuter :

```bash
ros2 run minos_demos set_point b
```

Les points sont enregistrés dans :

```text
~/Minos/src/minos_navigation/maps/aller_retour_points.yaml
```

Si la carte ou la station de transfert est modifiée, vérifier et réenregistrer les points au besoin.

### Lancement

```bash
ros2 run minos_demos megageniale_demo
```

Placer MINOS en mode autonome lorsque la zone est sécurisée. MINOS se déplace entre les points A et B et alterne les opérations DROP et PICK à la station. Le délai maximal prévu pour un cycle UR est de 180 secondes.

En cas d'échec, la logique de démonstration prévoit un retour au point A avant une nouvelle tentative au point B.

> [!WARNING]
> Si un cycle échoue après avoir transféré une partie des pièces, interrompre la reprise automatique et vérifier leur emplacement avant de relancer le programme. Ne pas recommencer un cycle complet avec des pièces dans des positions inattendues.

## Modification des programmes

Les quatre positions sur MINOS sont corrigées à partir de sa position détectée par le système de vision. Lors d'une modification des programmes :

- Conserver les positions d'approche, de manipulation et de retrait pour éviter les collisions;
- Vérifier les positions de la station fixe et les décalages des pièces sur MINOS;
- Utiliser des trajectoires adaptées : `MoveL` pour les approches et retraits linéaires, `MoveJ` pour les déplacements généraux lorsque la trajectoire est dégagée;
- Vérifier le TCP, la masse et le centre de gravité de l'outil si le préhenseur est modifié;
- Valider les deux programmes et les signaux de communication après chaque modification.

Pour modifier le nombre de pièces, adapter les emplacements, les séquences, les trajectoires et, si nécessaire, le délai maximal du cycle. Vérifier également la charge utile de MINOS.

## Troubleshooting

| Problème | Vérifications et solutions |
|---|---|
| MINOS n'est pas détecté | Vérifier l'éclairage, la netteté, la référence visuelle et la position de prise d'image. Refaire l'apprentissage au besoin. |
| Détection instable entre les cycles | Stabiliser l'éclairage, éliminer les reflets et vérifier la fixation de la caméra. |
| Les quatre pièces présentent le même décalage | Vérifier le TCP, le référentiel et la calibration géométrique. |
| Le décalage varie selon la pièce | Vérifier la correction de l'orientation de MINOS. |
| Le préhenseur ne saisit pas la pièce | Vérifier la position de préhension, l'ouverture et la fermeture du préhenseur. |
| UR inaccessible sur le réseau | Vérifier l'adresse IP, le câblage Ethernet et le ping. |
| Le programme ne démarre pas | Vérifier le contrôle à distance, l'état du UR et la communication Dashboard. Ne pas contourner les protections. |
| Programme introuvable | Vérifier les noms `AA_MINOS_DROP.urp` et `AA_MINOS_PICK.urp`. |
| MINOS ne repart pas après le cycle | Vérifier le signal DONE (registre 64) et la communication RTDE. |
| Échec DROP ou PICK non détecté | Vérifier les registres 65 et 66 ainsi que leur réinitialisation. |
| Cycle interrompu après 180 secondes | Vérifier la durée du programme et la réception des signaux de fin de cycle. |
| MINOS ne se déplace pas | Vérifier le mode autonome et l'état du système de navigation. |
| MINOS se positionne mal devant le UR | Vérifier le point B et le réenregistrer au besoin. |
| Cycle partiellement complété | Arrêter la démonstration, vérifier les quatre emplacements et rétablir une configuration cohérente avant la reprise. |

## Checklist de validation

- [ ] Communication Ethernet, Dashboard et RTDE fonctionnelle.
- [ ] Programmes PICK et DROP disponibles avec leur installation PolyScope.
- [ ] TCP et préhenseur correctement configurés.
- [ ] Détection de MINOS fonctionnelle dans les conditions d'éclairage actuelles.
- [ ] Positions corrigées validées avec plusieurs positionnements de MINOS.
- [ ] Points A et B correctement configurés.
- [ ] Chargement et déchargement des quatre pièces validés à vitesse réduite.
- [ ] Signaux DONE et d'erreur correctement transmis.
- [ ] Arrêts d'urgence et mesures de prévention des collisions vérifiés.

## Sauvegarde des programmes

Conserver les programmes `.urp`, les fichiers `.installation` associés, les scripts `.script`, les fichiers `.variables` si utilisés, ainsi que la configuration du système de vision, du préhenseur et les versions des URCaps nécessaires. Le fichier `.urp` seul peut être insuffisant pour reproduire l'installation.

## Documentation de référence

- [Wiki MINOS](https://github.com/MinosUdeS/MinosUdeS/wiki)
- [Dépôt GitHub MINOS](https://github.com/MinosUdeS/MinosUdeS)
- [Universal Robots — Documentation technique](https://www.universal-robots.com/)
