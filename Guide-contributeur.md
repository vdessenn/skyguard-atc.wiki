# Guide contributeur

## Build
`make help` liste les cibles. Principales : `make dev` (développement), `make prod` puis `make run-prod` (serveur + frontend embarqué, port 7500).
Tests backend : `cd backend && go test -race ./...`

## Issues, labels, milestones
- Labels : `type: *`, `area: *`, `prio: *`. Une issue = au moins un `type`, une `area`, une `prio`.
- Chaque issue est rattachée à un milestone (v0.3.0 durcissement, v0.4.0 alignement modèle, v0.5.0 AIXM 5.1.1).
- Le workflow *Project sync* ajoute l'issue au Project et renseigne Status/Area depuis le label `area:`.

## Commits et PR
Messages de commit en français, à l'impératif. Une PR suit le template (Quoi / Pourquoi / Test) et référence son issue (`Closes #n`).

## En-têtes de licence
Chaque fichier source (`.go`, `.js`, `.jsx`) commence par :
```
// SPDX-License-Identifier: AGPL-3.0-or-later
// Copyright (C) <année> <auteur>
```
Les fichiers existants listent les quatre auteurs du projet AI30 ; les nouveaux fichiers ne portent que le nom de leur auteur.

Un hook pre-commit (`.githooks/pre-commit`) refuse un commit si un `.go`, `.js` ou `.jsx` n'a pas cet en-tête. Il s'active avec `make install` (ou `git config core.hooksPath .githooks`).
