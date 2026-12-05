# Passation

Ce document est destiné à un nouvel agent ne disposant d'aucune mémoire préalable.

## À lire immédiatement

1. ../AGENTS.md
2. STATUS.md
3. MEMORY.md — section OCum 3D
4. KNOWN_ISSUES.md — KI-001
5. TESTING.md — OCum 3D diagnostic
6. ARCHITECTURE.md si une modification de code est nécessaire

## Contexte essentiel

OStim Together synchronise OStim Standalone entre joueurs Skyrim Together Reborn. Le transport est exclusivement STRPluginMessagingAPI.

Le projet a deux intégrations optionnelles importantes :
- PPA / Accurate Penetration ;
- OCum Ascended.

Les RaceMenu CumOverlays OCum sont supportés. Les meshes 3D ocumvagmesh / ocumanmesh ne sont pas actuellement déclarés supportés à distance.

## État Git à la passation

Avant restructuration :
- main = 0.37.7, commit 541d426ad925 ;
- dev = 0.37.6 diagnostic OCum, commit 5b84bf5496aa ;
- les deux divergeaient depuis 0.37.5 e59cca6c4b6e.

La 0.38.0 sur dev réconcilie ces deux lignes par merge sans force push ni réécriture.

main doit rester sur 0.37.7 tant que l'utilisateur n'autorise pas explicitement un merge dev -> main.

## Travail en cours prioritaire

KI-001 : comprendre pourquoi le mesh OCum 3D peut être absent sur un proxy alors que la logique locale/état OStim semble parfois actif.

La 0.38.0 contient le diagnostic read-only anciennement développé sur dev :
- tous les acteurs du thread ;
- backing armor OCum ;
- OActor.IsObjectEquipped pour vaginal/anal ;
- poll 250 ms ;
- logs OSTNET OCUM 3D DIAG.

Aucun ADDONOBJ 3D n'est réactivé.

## Prochain test concret

Configuration :
- Player1 / Kahel : Creampie Chance 100 % ;
- Player2 / Elir : Creampie Chance 0 % ;
- Enable NPC Support ON des deux côtés ;
- Enable Vag/An Overlays ON ;
- redémarrage complet des deux jeux.

Scène :
- une scène vaginale ;
- un climax de Kahel ;
- laisser plusieurs polls ;
- terminer.

Récupérer :
- Player1 OStimTogether.log ;
- Player2 OStimTogether.log.

Comparer Elir proxy sur Player1, surtout backingArmorWorn et ostimEquipped.

## Derniers enseignements

- La jauge de Kahel vide/pleine n'a pas changé les tests B/C.
- Les VaginalCreampie DDS 2D continuaient à être appliqués : le climax était traité.
- Enable NPC Support ne devrait pas expliquer à lui seul un thread 0 selon le code OCum upstream.
- Les chances de creampie sont évaluées localement par OCum ; à 30 %, deux clients peuvent diverger naturellement.
- Un bool IsObjectEquipped=true n'est pas une preuve de visibilité 3D.

## Compatibilité récente

main 0.37.7 apporte :
- OStim 7.5c / OStim.dll 7.5.0.3 ;
- layout 7.5b/c partagé ;
- normalisation du ThreadInterface version token vers ABI v3.

Attention : cette logique est injectée via CMakeLists.txt dans un OStimBridge.cpp généré. Ne pas supprimer les guards FATAL_ERROR.

## Build

Nouveau clone : compiler d'abord les PEX, car ils sont ignorés par Git.

    .\compat\OStimUIConsent\compile-ui-consent.ps1 -SkyrimDir "<Skyrim>"
    .\optional\OCumIntegration\compile-ocum-integration.ps1 -SkyrimDir "<Skyrim>"

Puis :

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-fomod.ps1

## Précautions

- Ne pas réactiver la sync réseau 3D OCum avant conclusion du diagnostic.
- Ne pas toucher à main sans autorisation.
- Ne pas réintroduire UDP.
- Ne pas faire de force push.
- Vérifier les changements locaux du clone avant pull.
- Ne jamais installer les stubs Papyrus.
- Documenter le résultat du prochain test dans MEMORY, KNOWN_ISSUES, STATUS et HANDOVER.

## Connaissances manquantes

L'agent qui a effectué la restructuration n'avait pas accès :
- au git status du clone local ;
- à une mémoire Codex locale non commitée ;
- à tous les logs bruts historiques.

Ces informations doivent être demandées/inspectées si elles deviennent nécessaires.
