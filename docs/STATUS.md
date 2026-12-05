# État actuel

Dernière mise à jour documentaire : 2026-12-06.

## Version et branches

- dev : 0.38.0, branche de développement cible après réconciliation.
- main : 0.37.7 stable au commit 541d426ad925.
- Ancien dev avant réconciliation : 0.37.6 diagnostic OCum au commit 5b84bf5496aa.
- Base commune des deux lignées : 0.37.5, commit e59cca6c4b6e.

La 0.38.0 réunit sans réécriture :
- la compatibilité OStim 7.5c / Threads normalization de main ;
- le diagnostic OCum 3D read-only de l'ancienne branche dev ;
- la nouvelle documentation persistante.

## Modifications significatives récentes

- 0.37.7 : normalisation de ThreadInterface::getVersion() pour OStim 7.5c.
- 0.37.6 lignée main : support explicite OStim.dll 7.5.0.3.
- 0.37.6 lignée dev : diagnostic OCum 3D read-only sur tous les acteurs.
- 0.38.0 : réconciliation des deux lignées + architecture documentaire autonome.

## Fonctionnalités opérationnelles dans le code

- transport STRPM-only ;
- START/NODE/SPEED/STOP OStim ;
- consentement direct et Add Actor ;
- résolution de proxies STR ;
- mirrors OStim avec mobilier réel ou ancre virtuelle ;
- synchronisation de phase et d'alignement free-scene ;
- contrôle partagé ;
- équipement/default outfit safety ;
- cleanup proxy-only ;
- PPA optionnel ;
- OCum RaceMenu CumOverlays optionnel ;
- compatibilité OStim 7.4c, 7.5b, 7.5c.

Le fait qu'une fonction soit présente dans le code ne signifie pas que chaque combinaison a été retestée en 0.38.0.

## En cours

### OCum 3D

La synchronisation réseau ocumvagmesh / ocumanmesh reste désactivée.

Le diagnostic read-only est actif dans le développement 0.38.0 et doit être utilisé pour le prochain test Player1 100 % / Player2 0 %.

Voir KI-001.

## Fonctionnalités à vérifier

- compilation de la branche 0.38.0 après fusion des deux lignées ;
- smoke test OStim 7.5c ;
- non-régression CumOverlays 2D ;
- diagnostic 3D OCum ;
- PPA si une release publique est préparée.

## Travaux interrompus ou dormants

- FreeSceneRootSync : source présente mais non initialisée.
- anciens chemins de rebuild/relink OCum supprimés dans l'historique.
- anciens transports UDP supprimés ; seul l'alias de compatibilité UdpTransport.h reste.

## État des tests

Confirmations historiques disponibles :
- 0.37.4 : ADDONOBJ -> EquipObject -> IsObjectEquipped confirmé dans les logs ;
- 0.37.5 : réseau 3D supprimé ;
- tests ultérieurs : la chance OCum locale influence l'apparition 3D ;
- 0.37.7 : l'historique/README indique un test multiplayer 7.5c réussi après normalisation.

Non exécuté lors de cette restructuration :
- build 0.38.0 ;
- test Skyrim 0.38.0 ;
- CI, car aucune CI n'existe actuellement.

## Blocages actuels

- KI-001 : état exact du mesh OCum 3D sur proxy non déterminé.
- KI-003 : compatibilité 7.5c dépend d'une transformation CMake fragile.
- absence de tests automatisés.

## État local non observable

L'agent GitHub ne peut pas voir les modifications non commitée du clone local de l'utilisateur. Avant un pull/merge local, exécuter :

    git status --short --branch
    git branch -vv

Ne jamais supposer que le clone local est propre.

## Prochaine action recommandée

1. Récupérer dev 0.38.0.
2. Compiler localement.
3. Installer le même build sur les deux clients.
4. Exécuter le scénario OCum diagnostic décrit dans TESTING.md.
5. Envoyer les deux OStimTogether.log.
6. Mettre à jour KI-001, MEMORY.md, STATUS.md et HANDOVER.md avec le résultat.
