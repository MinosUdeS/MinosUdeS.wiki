# Installer ces pages dans le wiki GitHub

[Accueil](Home) · [Packages](Packages) · [Dépannage](Depannage) · [Index](Index)

Le livrable contient des pages Markdown à placer **à la racine du dépôt Git propre au wiki**. Les fichiers `Home.md`, `_Sidebar.md` et `_Footer.md` définissent respectivement l’accueil, la navigation latérale et le pied de page. Les noms des fichiers déterminent les URLs des pages; les liens internes n’utilisent pas l’extension `.md`.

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
