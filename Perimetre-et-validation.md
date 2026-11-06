# Périmètre, provenance et validation de la documentation

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

## Référence du code

| Élément | Valeur |
|---|---|
| Archive source | `src(1).zip` |
| SHA256 | `132c169919e4026ee09bdfbdf60ceff3c215725de88295eaf3022fe3e3971143` |
| Fichiers dans l’archive | 375 |
| Taille décompressée déclarée | 319834424 octets |
| Packages avec manifeste | 15 |
| Branch/commit | Non disponibles dans l’archive |
| Date de rédaction | 1er novembre 2026, heure de Montréal |

Le ZIP source n’a pas été modifié. Le livrable est un ensemble distinct de pages wiki, sans copie des meshes, bibliothèques constructeur ni fichiers de clés.

## Travail d’analyse

Lecture des manifestes, installateurs Python/CMake, launchs, configurations actives, interfaces et implémentations des nœuds personnalisés. Distinction entre éléments déclarés, effectivement lancés et prototypes hors parcours principal. Vérification des commandes d’installation avec la documentation des projets concernés.

Une analyse syntaxique de **112 fichiers Python** de l’archive a relevé une erreur dans `minos_simulation_nav2/minos_simulation_nav2/controller/first_controller.py`, ligne 387. Les autres fichiers passent cette analyse syntaxique; cela ne garantit ni imports corrects, ni absence d’erreurs à l’exécution. Tous les YAML ont été parsés; les noms de paramètres erronés de l’EKF restent syntaxiquement valides.

Les deux copies du Xacro principal ont le même SHA256 dans l’archive. Le protocole PLC a été relu en suivant les formats `struct`, les constantes de ports et le buffer, plutôt que les commentaires contradictoires.

## Vérifications du livrable

Vérification des liens internes, des pages de navigation, de la couverture des 15 packages, des références de fichiers sources, des clôtures de blocs de code et de la structure des tableaux. Les commandes Bash ont été soumises à une vérification de syntaxe sans exécuter les installations ou actions décrites.

## Ce qui reste à exécuter sur le projet

- Compilation sur une Ubuntu 24.04 équipée de ROS 2 Jazzy et des versions retenues.
- Vérification des API `ros_gz`, launchs et plugins Nav2 de la machine.
- Application/validation des corrections identifiées, séparément de ce livrable.
- Essais de simulation avec capteurs, SLAM, carte sauvegardée et goal Nav2.
- Confirmation du protocole et handshake avec le programme PLC réel.
- Mesure des géométries et poses capteurs; vérification des signes, unités et délais.
- Validation des arrêts et du comportement sur perte d’un composant selon la plateforme.
- Ajout de la documentation UR/Nuketown quand les sources correspondantes seront disponibles.

Ces limites sont mentionnées ici pour rendre la documentation vérifiable. Les résultats de ces essais devront être ajoutés avec leur commit et versions; ils ne sont pas annoncés comme déjà réussis.
