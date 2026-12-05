# Guide de développement

## Environnement

Plateforme de développement attendue : Windows.

Outils :

- Git ;
- CMake >= 3.24 ;
- MSVC / Visual Studio compatible C++23 ;
- vcpkg ;
- CommonLibSSE-NG ;
- SKSE ;
- Papyrus Compiler pour les scripts ;
- sources Papyrus vanilla, SKSE et OStim nécessaires selon le composant.

Le projet a été principalement testé avec Skyrim SE/AE 1.6.1170.

## Dépendances natives

vcpkg.json dépend de commonlibsse-ng.

vcpkg-configuration.json utilise le registry colorglass avec baseline :
9eae9f03f03e0ca96fce5031f44f4e64cd6debdc.

Les APIs OStim utilisées sont partiellement embarquées sous src/OStimAPI/.

STRPluginMessagingAPI est une dépendance runtime Skyrim Together interrogée dynamiquement via les exports décrits dans src/STRPMApi.h.

## Préparer un nouveau clone

1. Cloner le dépôt.
2. Basculer sur dev pour le développement.
3. Vérifier l'état avec git status --short --branch, git branch -vv et Get-Content .\VERSION.
4. Configurer VCPKG_ROOT, par exemple $env:VCPKG_ROOT="C:\dev\vcpkg".
5. Vérifier que le toolchain vcpkg existe.

## Compiler les scripts Papyrus obligatoires

Les PEX sont ignorés par Git. Un nouveau clone doit donc les générer.

### Consentement Add Actor

    .\compat\OStimUIConsent\compile-ui-consent.ps1 -SkyrimDir "<Skyrim Special Edition>"

Produit localement :
- compat/OStimUIConsent/package/Data/Scripts/OSKSE.pex ;
- compat/OStimUIConsent/package/Data/Scripts/OStimTogetherNative.pex.

Le script utilise des stubs compile-only pour éviter de recompiler l'arbre OStim/SkyUI.

### OCum optionnel

    .\optional\OCumIntegration\compile-ocum-integration.ps1 -SkyrimDir "<Skyrim Special Edition>"

Produit :
- optional/OCumIntegration/package/Data/Scripts/OStimTogetherOCum.pex.

Ne jamais compiler/installer optional/OCumIntegration/Dependencies/Source/OActor.psc comme OActor.pex.

## Build natif et Core

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-vortex.ps1

Étapes :
- configure CMake ;
- applique le workaround du fichier CommonLib généré si nécessaire ;
- compile Release ;
- copie OStimTogether.dll dans package/Data/SKSE/Plugins ;
- superpose les PEX de consentement ;
- produit dist/OStimTogether-v<VERSION>-Core-Vortex.zip.

## Build FOMOD

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-fomod.ps1

Le script :
- appelle build-vortex.ps1 ;
- vérifie l'ESP et le PEX OCum ;
- refuse un PEX OCum plus ancien que sa source ;
- vérifie le marqueur PPA ;
- vérifie les PEX de consentement ;
- assemble 00 Core, 10 OCum Ascended, 20 Procedural Penis Animations ;
- produit dist/OStimTogether-v<VERSION>-FOMOD.zip.

## Compatibilité OStim 7.5c au build

Point de dette important : CMakeLists.txt lit src/OStimBridge.cpp, vérifie des patterns précis puis génère une copie modifiée dans build/generated/OStimBridge.cpp pour :
- accepter OStim.dll 7.5.0.3 ;
- partager le layout 7.5b/7.5c ;
- normaliser la version Threads packée.

Si CMake échoue sur un pattern absent, ne pas retirer le FATAL_ERROR. Cela signifie qu'OStimBridge.cpp a changé et que la compatibilité doit être revalidée.

## Débogage

Log principal natif :
- OStimTogether.log dans le répertoire de logs SKSE.

Préfixes utiles :
- OSTNET STRPM ;
- OSTNET MIRROR ;
- OSTNET PHASE ;
- OSTNET ALIGN ;
- OSTNET ADDON ;
- OSTNET OCUM ;
- OSTNET PPA.

Pour un problème multiplayer, conserver les logs des deux clients avec horodatage.

## Déploiement local

Le dépôt ne connaît pas la configuration Vortex/MO2 de chaque machine. Ne pas coder en dur les chemins utilisateur.

Le FOMOD est le paquet de test préféré lorsqu'il faut valider les options OCum/PPA.

## Git

Avant toute opération distante, exécuter :

    git status --short --branch
    git fetch origin
    git branch -vv

Le dépôt distant ne permet pas à un agent de voir les changements locaux non commités.

Branches :
- main stable ;
- dev travail courant.

## .codex et Entire

Le dépôt contient .codex/hooks.json qui appelle Entire CLI si celui-ci est installé, ainsi que .entire/settings.json avec telemetry=false et checkpoints git-refs.

Ces fichiers sont auxiliaires. Ils ne sont pas la mémoire canonique du projet et le projet doit rester reprenable sans Entire.

Ne jamais ajouter des données d'authentification Codex à .codex.

## Secrets

Le .gitignore exclut les artefacts de build, logs, archives et plusieurs emplacements d'état local. Toujours examiner le diff avant commit.

Ne jamais stocker de token GitHub, OpenAI, Nexus, Discord ou autre service.
