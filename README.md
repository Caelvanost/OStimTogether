# OStim Together

OStim Together synchronise des scènes OStim Standalone entre joueurs Skyrim Together Reborn via un plugin SKSE/CommonLibSSE-NG.

## État du projet

- Branche stable : main, actuellement v0.37.7.
- Branche de développement : dev, v0.38.0 après la restructuration documentaire et la réconciliation des lignes 0.37.7 / diagnostic OCum.
- Transport : STRPluginMessagingAPI uniquement, sans fallback UDP.
- Documentation de reprise : [docs/INDEX.md](docs/INDEX.md).

La version 0.38.0 ne déclare pas les meshes 3D OCum comme supportés à distance. Elle conserve le diagnostic read-only permettant de comprendre leur état sur les proxies STR.

## Fonctionnalités

Le projet fournit notamment :

- synchronisation du démarrage et de l'arrêt des scènes OStim ;
- synchronisation des changements de node et de vitesse ;
- contrôle partagé des scènes par les participants acceptés ;
- consentement obligatoire pour les démarrages ciblant un autre joueur et pour Add Actor ;
- résolution des proxies Skyrim Together via STRPluginMessagingAPI ;
- gestion des scènes avec mobilier, murales et free-standing ;
- ancrage distant sur mobilier réel ou XMarkerHeading virtuel ;
- synchronisation d'alignement par participant et synchronisation de phase des scènes libres ;
- protections d'équipement et de default outfit ;
- nettoyage ciblé des threads OStim proxy-only orphelins ;
- intégration optionnelle PPA / Accurate Penetration ;
- synchronisation optionnelle des RaceMenu CumOverlays d'OCum Ascended.

Voir [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) pour la liste traçable des exigences et [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) pour les composants.

## Compatibilité

Runtimes OStim explicitement supportés par le code courant :

- OStim 7.4c : OStim.dll 7.4.0.3 ;
- OStim 7.5b : OStim.dll 7.5.0.2 ;
- OStim 7.5c : OStim.dll 7.5.0.3.

OStim 7.5b et 7.5c partagent le même préfixe de layout GraphActor utilisé par les probes read-only. La 0.37.7 normalise aussi le token de version Threads empaqueté de 7.5c vers l'ABI validée.

L'environnement de test principal utilisé pendant le développement est Skyrim SE/AE 1.6.1170. Ce numéro décrit l'environnement validé du projet ; il ne remplace pas les gardes runtime du code.

## Prérequis utilisateur

- Skyrim Together Reborn ;
- SKSE compatible avec l'installation Skyrim ;
- OStim Standalone dans une version supportée ;
- STRPluginMessagingAPI disponible côté Skyrim Together ;
- pour OCum : OCum Ascended et RaceMenu sur les deux clients ;
- pour PPA : l'intégration n'est activée que pour le binaire AccuratePenetration validé par le code.

Les deux joueurs doivent utiliser la même version d'OStim Together et des versions compatibles des dépendances.

## Installation

Le paquet FOMOD contient :

- 00 Core : DLL, configuration et patch Papyrus de consentement Add Actor ;
- 10 OCum Ascended : intégration optionnelle OCum ;
- 20 Procedural Penis Animations : intégration optionnelle PPA.

Le fichier OSKSE.pex fourni par le Core doit gagner son conflit face au script OStim d'origine afin que la pause de consentement Add Actor fonctionne.

## Configuration

Configuration principale : package/Data/SKSE/Plugins/OStimTogether.ini.

Valeurs actuellement distribuées :

- ToggleKey = 68 ;
- ClearKey = 87 ;
- IntervalMs = 25 ;
- DebugNotifications = 1 ;
- Equipment SlotMask = 140.

Les commentaires du fichier INI contiennent aussi des notes historiques de développement ; ils ne constituent pas la mémoire canonique. Voir [docs/MEMORY.md](docs/MEMORY.md) et [docs/DECISIONS.md](docs/DECISIONS.md).

## OCum Ascended

Supporté :

- RaceMenu CumOverlays et leur état de visibilité owner-authored.

Non déclaré supporté à distance :

- ocumvagmesh ;
- ocumanmesh.

Les essais récents ont montré que le comportement 3D dépend aussi de la logique locale d'OCum, notamment des chances de creampie/analpie. Une instrumentation read-only est conservée sur dev pour distinguer armor backing et état OActor. Voir [KI-001](docs/KNOWN_ISSUES.md).

## Compilation

Nouveau clone : les PEX sont ignorés par Git et doivent être générés localement.

    .\compat\OStimUIConsent\compile-ui-consent.ps1 -SkyrimDir "<Skyrim>"
    .\optional\OCumIntegration\compile-ocum-integration.ps1 -SkyrimDir "<Skyrim>"

Puis :

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-fomod.ps1

Archive attendue :

    dist\OStimTogether-v0.38.0-FOMOD.zip

Pour le Core seul :

    .\build-vortex.ps1

Voir [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) pour l'environnement complet.

## Tests

Il n'existe pas encore de suite automatisée ni de CI de compilation. Les validations de runtime nécessitent actuellement deux clients Skyrim Together et l'analyse de OStimTogether.log.

Voir [docs/TESTING.md](docs/TESTING.md).

## Branches

- main : état stable/publiable ; ne pas fusionner automatiquement.
- dev : travail actif et intégration des diagnostics.

L'ancienne branche nommée strpm a été renommée dev. Les commentaires historiques utilisant le mot strpm peuvent encore exister dans le code ; ils désignent l'architecture STRPluginMessagingAPI, pas une branche active.

## Documentation

- [docs/INDEX.md](docs/INDEX.md) — index.
- [docs/STATUS.md](docs/STATUS.md) — état immédiat.
- [docs/HANDOVER.md](docs/HANDOVER.md) — passation.
- [docs/MEMORY.md](docs/MEMORY.md) — mémoire persistante.
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — architecture.
- [docs/DECISIONS.md](docs/DECISIONS.md) — décisions.
- [docs/ROADMAP.md](docs/ROADMAP.md) — feuille de route.
- [docs/KNOWN_ISSUES.md](docs/KNOWN_ISSUES.md) — problèmes connus.
- [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) — exigences.
- [docs/CONVENTIONS.md](docs/CONVENTIONS.md) — conventions.
- [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) — développement.
- [docs/TESTING.md](docs/TESTING.md) — tests.
- [CHANGELOG.md](CHANGELOG.md) — historique fiable reconstitué.
