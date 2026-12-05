# AGENTS.md — OStim Together

Ce fichier est le point d'entrée obligatoire de tout agent ou développeur intervenant sur le dépôt.

## Projet

OStim Together est un plugin SKSE/CommonLibSSE-NG qui synchronise des scènes OStim Standalone entre joueurs Skyrim Together Reborn. Le transport applicatif est STRPluginMessagingAPI uniquement. Les intégrations optionnelles maintenues sont OCum Ascended et PPA / Accurate Penetration.

La mémoire canonique du projet est dans le dépôt Git, principalement sous docs/. Ne pas dépendre d'une mémoire ChatGPT, Codex, Entire ou d'un historique de conversation pour comprendre le projet.

## Début de session — obligatoire

Avant toute modification :

1. Lire AGENTS.md.
2. Lire [docs/STATUS.md](docs/STATUS.md).
3. Lire [docs/HANDOVER.md](docs/HANDOVER.md).
4. Consulter [docs/INDEX.md](docs/INDEX.md).
5. Lire les sections pertinentes de [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DECISIONS.md](docs/DECISIONS.md), [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) et [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md).
6. Exécuter git status --short --branch et git branch -vv dans le clone local.
7. Identifier et préserver toute modification locale non commitée.
8. Vérifier la branche active et la version dans VERSION.
9. Examiner l'historique Git pertinent avant de reprendre une approche déjà essayée.

Un agent distant qui ne peut pas voir le clone local doit le dire explicitement et ne jamais prétendre connaître l'état des modifications non poussées.

## Règles impératives

- Ne jamais réécrire l'historique partagé.
- Ne jamais faire de force push.
- Ne jamais supprimer, déplacer ou renommer un fichier source sans justification technique claire.
- Préserver les fonctionnalités existantes et limiter les modifications au périmètre demandé.
- Ne jamais ajouter de secret, mot de passe, jeton, cookie ou fichier d'authentification.
- Ne jamais compiler ou distribuer les stubs Papyrus de Dependencies/Source comme scripts runtime.
- Ne pas réintroduire de transport UDP : STRPluginMessagingAPI est l'unique transport supporté.
- Ne pas utiliser une écriture directe du squelette, du root 3D ou du PlayerCharacter local comme correctif générique d'alignement sans nouvelle décision documentée.
- Ne pas réactiver la synchronisation réseau des meshes OCum ocumvagmesh / ocumanmesh tant que l'investigation KI-001 n'est pas résolue.
- Ne pas présenter un test comme réussi s'il n'a pas été réellement exécuté.
- Distinguer dans la documentation : fait confirmé, observation runtime, hypothèse et proposition.

## Branches et publication

- main : branche stable/publiable.
- dev : branche de développement active.
- Une fusion dev -> main nécessite l'autorisation explicite de l'utilisateur.
- Les travaux demandés dans ce projet sont publiés sur le dépôt correspondant conformément à l'instruction permanente du projet ; ne jamais utiliser de force push.
- Si l'utilisateur demande explicitement de ne pas publier une tâche donnée, cette instruction plus récente prévaut.

## Versionnement

VERSION est la source de vérité pour CMake et les archives.

Convention utilisateur :
- correctif ou ajout mineur : augmenter le dernier nombre ;
- changement structurel conséquent : augmenter le deuxième nombre et remettre le patch à 0.

Synchroniser aussi vcpkg.json et les métadonnées FOMOD lorsqu'une version change.

## Compilation

Prérequis principaux : Windows, CMake >= 3.24, toolchain MSVC compatible C++23, vcpkg, CommonLibSSE-NG, SKSE et les sources Papyrus nécessaires.

Nouveau clone ou PEX absents :

    .\compat\OStimUIConsent\compile-ui-consent.ps1 -SkyrimDir "<Skyrim>"
    .\optional\OCumIntegration\compile-ocum-integration.ps1 -SkyrimDir "<Skyrim>"

Build FOMOD :

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-fomod.ps1

Build Core/Vortex :

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-vortex.ps1

Ne recompiler le Papyrus OCum que si sa source a changé ou si le PEX local est absent/obsolète.

## Validation

Il n'existe actuellement ni suite de tests automatisés ni CI de build dans le dépôt. La compilation et les tests Skyrim à deux clients sont donc essentiels. Voir docs/TESTING.md.

Le log natif principal est OStimTogether.log dans le répertoire de logs SKSE.

## Maintenance documentaire

Toute modification de comportement doit mettre à jour les documents concernés. À minima, en fin de tâche, évaluer :

- docs/STATUS.md ;
- docs/HANDOVER.md ;
- docs/MEMORY.md si une connaissance durable a été acquise ;
- docs/DECISIONS.md si une décision importante a été prise ;
- docs/KNOWN_ISSUES.md si un problème a été identifié ou résolu ;
- docs/ROADMAP.md si les priorités changent ;
- docs/REQUIREMENTS.md si le comportement attendu évolue ;
- CHANGELOG.md si la modification est significative.

Éviter la duplication : placer le détail dans le document spécialisé et faire des liens relatifs.

## Opérations nécessitant une autorisation explicite

- fusion de dev vers main ;
- suppression de branches partagées ;
- suppression/déplacement/renommage de sources ;
- changement de dépendance majeure ou de version OStim supportée sans validation ;
- changement de protocole réseau ou de format de paquet incompatible ;
- changement qui modifie les sauvegardes, l'ESP optionnel ou le contrat public des scripts ;
- publication Nexus ou création d'une release publique.

## Fin de session — obligatoire

1. Examiner le diff complet.
2. Exécuter les validations pertinentes lorsque possible.
3. Mettre à jour docs/STATUS.md.
4. Mettre à jour docs/HANDOVER.md.
5. Mettre à jour les autres documents impactés.
6. Vérifier que VERSION et les métadonnées associées sont cohérentes.
7. Vérifier qu'aucun secret ou artefact local n'est ajouté.
8. Fournir un bilan précis : modifications, tests réellement exécutés, tests non exécutés, risques et prochaine action.

## Documentation prioritaire

- [docs/INDEX.md](docs/INDEX.md) — navigation.
- [docs/STATUS.md](docs/STATUS.md) — état courant.
- [docs/HANDOVER.md](docs/HANDOVER.md) — reprise immédiate.
- [docs/MEMORY.md](docs/MEMORY.md) — mémoire durable.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — architecture.
- [docs/DECISIONS.md](docs/DECISIONS.md) — décisions et approches rejetées.
- [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) — problèmes actifs et historiques.
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) — environnement/build.
- [docs/TESTING.md](docs/TESTING.md) — validation.
