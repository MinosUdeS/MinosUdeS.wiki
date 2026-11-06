# Installer ces pages dans le wiki GitHub

[Projet](Home) · [Mécanique](Mecanique) · [Électrique](Electrique) · [Logiciel](Logiciel)

[Accueil Logiciel](Logiciel) · [Packages](Packages) · [Dépannage](Depannage) · [Index logiciel](Index)

Le livrable contient des pages Markdown à placer **à la racine du dépôt Git propre au wiki**. Les fichiers `Home.md`, `_Sidebar.md` et `_Footer.md` définissent respectivement l’accueil général, la navigation latérale et le pied de page. `Logiciel.md` est l’accueil de la documentation technique; `Mecanique.md` et `Electrique.md` sont des sections à compléter. Les noms des fichiers déterminent les URLs des pages; les liens internes n’utilisent pas l’extension `.md`.

## 1. Initialiser le wiki

Dans le dépôt GitHub du projet, activer le Wiki si nécessaire, ouvrir l’onglet Wiki et créer une première page. GitHub indique que cette première création est nécessaire avant de cloner le dépôt wiki.

Copier l’URL de clone du wiki. Elle se termine habituellement par `NOM_DU_DEPOT.wiki.git`; ce n’est pas l’URL Git du code source.

## 2. Cloner localement

Dans le terminal de son ordinateur, renseigner l’URL réelle :

```bash
MINOS_WIKI_URL='https://github.com/PROPRIETAIRE/DEPOT.wiki.git'
git clone "$MINOS_WIKI_URL" Minos.wiki
cd Minos.wiki
git status
```

Remplacer `PROPRIETAIRE/DEPOT` avant d’exécuter. L’URL précise du projet n’était pas fournie avec le ZIP; aucun dépôt distant n’a été modifié pendant la rédaction.

## 3. Copier les pages

Décompresser `Minos-Wiki.zip`, puis copier le **contenu** du dossier `Minos-Wiki` à la racine du clone `Minos.wiki`. Ne pas copier le dossier englobant comme sous-dossier du wiki.

Si le wiki existe déjà, comparer les fichiers de même nom et conserver les pages de l’équipe qui ne sont pas remplacées volontairement. `Home.md`, `_Sidebar.md` et `_Footer.md` écraseraient leurs équivalents si on copie sans comparaison; faire ce choix intentionnellement.

Dans le clone :

```bash
git status --short
git diff --stat
git diff -- Home.md _Sidebar.md _Footer.md
git branch --show-current
```

La branche courante du clone doit être celle utilisée par le wiki. Ne pas supposer que son nom est `main` ou `master` et ne pas forcer un push.

## 4. Publier après relecture

```bash
git add -- '*.md'
git commit -m "Documenter l’installation et l’architecture de Minos"
git push
```

Ces commandes publient les changements dans le wiki distant; elles sont à exécuter par l’équipe après vérification des différences. Le livrable seul ne publie rien.

## 5. Vérifier le rendu GitHub

Ouvrir l’accueil, la sidebar, une fiche package, la référence des launchs et un diagramme Mermaid. Vérifier les accents, tableaux et liens. Les schémas sont des blocs Mermaid Markdown; si un environnement d’export ne les affiche pas, le texte et les tableaux adjacents conservent les informations utiles.

Les pages utilisent des liens relatifs de wiki, ce qui évite de figer le nom du propriétaire GitHub. Les chemins `src/...` sont des références textuelles au code, pas des URLs GitHub inventées. Une fois le commit documentaire décidé, l’équipe peut les convertir en liens permanents vers ce commit.

Sources : [édition locale des wikis](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages), [sidebar et footer](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki).


## Mettre à jour le wiki déjà publié

Cette réorganisation conserve les noms des pages techniques maintenues. L’ancien accueil technique devient `Logiciel.md`; `Home.md` présente maintenant le projet complet. La sidebar place les guides techniques sous Logiciel.

Dans le clone existant du wiki, remplacer les fichiers de documentation par ceux de ce ZIP, y compris `Home.md`, `_Sidebar.md`, `_Footer.md` et les trois nouvelles pages. Copier les fichiers à la racine, sans créer de sous-dossier `Logiciel` : la hiérarchie est assurée par les liens et la navigation.

Pour le dossier Windows utilisé pendant la publication de MINOS, ouvrir PowerShell puis :

```powershell
Set-Location "$HOME\Downloads\MinosUdeS.wiki"
git status --short
git add -- '*.md'
git commit -m "Organiser le wiki MINOS par discipline"
git push
```

Les liens Projet, Mécanique, Électrique et Logiciel servent de navigation entre les pages du wiki. Le visualiseur HTML propose aussi des onglets visuels. Ces pages n’ajoutent pas d’onglets à la barre générale Code/Issues/Wiki du dépôt GitHub.
