# Changelog

Ce fichier ne reconstitue que les versions pour lesquelles le dépôt et l'historique Git fournissent des éléments suffisamment fiables. Les versions plus anciennes existent dans l'historique mais ne sont pas inventoriées ici de manière exhaustive.

## 0.38.0 — 2026-12-06

### Ajouts

- Mise en place de AGENTS.md et de la documentation persistante sous docs/.
- Ajout d'une mémoire de projet indépendante de la mémoire ChatGPT/Codex.
- Ajout d'un registre de décisions, exigences, problèmes connus, roadmap, stratégie de test et passation.
- Intégration dans dev du diagnostic OCum 3D read-only issu de l'ancienne ligne dev 0.37.6.

### Modifications

- Réconciliation sans réécriture d'historique des deux lignes issues de 0.37.5 :
  - main : compatibilité OStim 7.5c et normalisation Threads jusqu'à 0.37.7 ;
  - dev : diagnostic OCum 3D read-only 0.37.6.
- Documentation générale réécrite en français.
- Renforcement du .gitignore pour les états locaux d'authentification/agents.
- Version structurelle portée à 0.38.0 conformément à la convention du projet.

### Comportement runtime

- Les fonctionnalités runtime de 0.37.7 sont conservées.
- La synchronisation réseau des meshes OCum ocumvagmesh / ocumanmesh reste désactivée.
- Le diagnostic OCum 3D est read-only et n'équipe/déséquipe aucun objet.

### Tests

- Aucun build Skyrim n'a été exécuté par l'agent distant lors de cette restructuration.
- La cohérence Git et documentaire est vérifiée séparément ; le build 0.38.0 reste à exécuter localement.

## 0.37.7 — 2026-08-25

- Normalisation de ThreadInterface::getVersion() lorsque OStim 7.5c renvoie un token de version empaqueté plutôt qu'un ordinal ABI.
- OStim 7.5b/7.5c normalisés vers Threads ABI v3 ; 7.4c conserve le chemin ABI v2.
- Commits principaux : bb80103346e6, 832bf3664df1, 218485213ce7, 7402260c273b, 541d426ad925.

## 0.37.6 — deux lignées historiques divergentes

Le numéro 0.37.6 a été utilisé sur deux branches différentes après 0.37.5. Cette collision est un fait historique important.

### Lignée devenue main

- Ajout du support explicite OStim 7.5c / OStim.dll 7.5.0.3.
- Validation du layout GraphActor partagé 7.5b/7.5c.
- Commits principaux : a8b735f40a1d, 202a536738ae, a0b5f3be7108, 7489bc41cbb3, cd0c50f0535a.

### Ancienne lignée dev

- Ajout d'un diagnostic read-only OCum 3D sur tous les acteurs d'un thread.
- Journalisation du backing armor et de OActor.IsObjectEquipped() pour ocumvagmesh / ocumanmesh.
- Cette lignée a été réintégrée en 0.38.0.

## 0.37.5 — 2026-08-25

- Suppression des tentatives réseau et retries de synchronisation des meshes OCum 3D.
- Conservation de la synchronisation RaceMenu CumOverlays.
- Commit de finalisation : e59cca6c4b6e.

## 0.37.4 — 2026-08-25

- Diagnostic du chemin ADDONOBJ jusqu'à OActor.
- Journalisation du résultat de EquipObject et du readback IsObjectEquipped à T+250 ms et T+1250 ms.
- Commit principal : 1e765ed3bc54.

## Série 0.37.0 à 0.37.3 — 2026-08-25

Historique vérifiable orienté OCum :

- 0.37.0 : live visibility owner-authored pour les overlays OCum ;
- 0.37.1 : rebuild RaceMenu pour proxies visibles ;
- 0.37.2 / 0.37.3 : relink des overlays vers le body/skin courant du proxy.

Voir l'historique Git pour les détails et docs/MEMORY.md pour les enseignements durables.

## Historique antérieur

Le dépôt contient de nombreuses versions antérieures et des fichiers historiques COMPILE-FIX / VERSION-FIX. Ils ne sont pas transformés en faux changelog détaillé. Les décisions importantes reconstituées sont conservées dans docs/DECISIONS.md.
