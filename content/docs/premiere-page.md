+++
date = '2026-12-10T14:28:13+01:00'
draft = false
title = 'Première page'
+++

Cette page illustre les éléments **Markdown** les plus courants, ainsi que le suivi des modifications par Git.

## Mise en forme

Du texte en **gras**, en *italique*, ou ~~barré~~, et un [lien vers Hugo](https://gohugo.io).

> Une citation pour mettre en valeur une remarque importante.

## Listes

1. Installer Hugo
2. Créer le site
3. Committer les pages

- Un point
- Un autre point
  - Un sous-point

## Tableau

| Champ GitInfo | Contenu                          |
|---------------|----------------------------------|
| `AuthorName`  | Auteur du dernier commit         |
| `AuthorDate`  | Date du commit                   |
| `Subject`     | Message du commit                |
| `Ancestors`   | Commits précédents de la page    |

## Exemple de code

```toml
# hugo.toml
enableGitInfo = true
```

## Voir l'historique

Modifiez cette page, committez avec `git commit -am "Mon changement"`, puis relancez `hugo server` : l'historique apparaît en bas de page.
Ajout d'une petite modification.
Et encore une autre.