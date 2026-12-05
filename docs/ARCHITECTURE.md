# Architecture technique

## Vue d'ensemble

OStim Together est un plugin natif SKSE/CommonLibSSE-NG. Il écoute OStim et Skyrim Together, construit une représentation de session coopérative, transporte les événements par STRPluginMessagingAPI puis crée/contrôle un thread OStim miroir sur les autres clients.

```mermaid
flowchart LR
    O[OStim Standalone] --> B[OStimBridge / CoopSessionManager]
    B --> N[NetworkProbe]
    N --> T[STRPMTransport]
    T --> S[STRPluginMessagingAPI / Skyrim Together]
    S --> T2[STRPMTransport distant]
    T2 --> R[ActorResolver]
    R --> M[OStimBridge miroir]
    M --> O2[OStim Standalone distant]

    O --> A[AddonBridge / OCumStateSync]
    A --> T
    P[PPAIntegration] --> T
    T2 --> P2[PPAIntegration distante]
    T2 --> A2[AddonBridge distant]
```

## Entrée et cycle de vie

Fichier principal : src/main.cpp.

### SKSEPluginLoad

Responsabilités :

- initialise OStimTogether.log ;
- initialise SKSE ;
- enregistre PapyrusConsentBridge ;
- enregistre le listener SKSE.

### kPostPostLoad

Initialise les composants qui dépendent des interfaces SKSE/OStim mais pas encore de la connexion STR :

- RaceMenuOverlayBridge ;
- PreflightGuard ;
- OStimBridge ;
- FreeSceneAlignmentFix ;
- FreeScenePhaseSync ;
- ParticipantAlignmentSync ;
- FreeSceneSelfOriginLock ;
- OCumStateSync ;
- ProxyOnlyThreadCleanup ;
- CoopSessionManager ;
- SharedSceneControl ;
- MirrorUndressRepair ;
- AddonStateRepair.

FreeSceneRootSync est volontairement non activé ; main.cpp journalise que la root translation est désactivée.

### kDataLoaded

- AddonBridge::Register ;
- EquipmentLock::Start ;
- STRPMTransport::Start ;
- démarrage des transports FreeScenePhaseSync / ParticipantAlignmentSync ;
- préinstallation puis initialisation PPA ;
- refresh de l'intégration Papyrus OCum ;
- VisualKeepAlive::Start.

### kPreLoadGame

Nettoie les états runtime transitoires : équipements, outfits, sessions, mirrors, phase/alignment, OCum, PPA.

### kPostLoadGame

Réappelle OStimTogetherOCum.RegisterIntegration afin de réparer les registrations Papyrus persistées dans les sauvegardes existantes.

## Modules principaux

| Module | Fichiers | Responsabilité |
| --- | --- | --- |
| Bootstrap | src/main.cpp | Cycle SKSE, ordre d'initialisation, logs |
| Transport | src/STRPMTransport.* ; src/STRPMApi.h | Canal réseau unique, identités ConnectionID, ProxyResolver |
| Résolution | src/ActorResolverSTRPM.cpp ; src/ActorResolver.h | Mapping participants -> acteurs/proxies |
| Session coop | src/CoopSessionManager.* | Consentement, ownership de séquence, routage NODE/SPEED/STOP, mirrors |
| OStim | src/OStimBridge.* | Interface OStim, création et contrôle des threads miroirs |
| Probes OStim | src/OStimInternalGraphProbe.h ; src/OStimAPI/* | Layouts read-only et APIs OStim embarquées |
| Réseau scène | src/NetworkProbe.* | Sérialisation START/NODE/SPEED/STOP, centre, poses, mobilier |
| Alignement | src/FreeSceneAlignmentFix.* | Arrêt/libération de translations dans scènes libres |
| Phase | src/FreeScenePhaseSync.* | Barrière temporelle et replay borné |
| Alignement participant | src/ParticipantAlignmentSync.* | ActorAlignmentData owner-authored vers proxy |
| Origine proxy | src/FreeSceneSelfOriginLock.* | Origine logique du proxy distant au centre commun |
| Root sync dormant | src/FreeSceneRootSync.* | Ancien mécanisme de root translation, actuellement désactivé |
| Équipement | src/EquipmentLock.* | Protection/strip contrôlé des NPC |
| Outfit | src/DefaultOutfitGuard.* | Snapshot/restauration de default outfit et armures |
| Nettoyage | src/ProxyOnlyThreadCleanup.* | Suppression des threads proxy-only orphelins |
| Contrôle partagé | src/SharedSceneControl.* | Réactivation sûre du contrôle OStim sur mirrors |
| Préflight | src/PreflightGuard.* | Classement du thread de consentement avant autres listeners |
| Addons | src/AddonBridge.* | Protocole générique overlays/objets |
| RaceMenu | src/RaceMenuOverlayBridge.* | Capture/apply d'overrides et matérialisation des overlays |
| OCum | src/OCumStateSync.* ; src/OCumOverlayVisibility.* | Snapshot CumOverlays, visibilité, diagnostic meshes 3D |
| PPA | src/PPAIntegration.* ; src/PPAAbsoluteHooks.cpp | Hooks exact-build et synchronisation des targets |
| Papyrus | src/PapyrusConsentBridge.* | Fonctions natives consommées par OSKSE.pex |
| Boucle runtime | src/VisualKeepAlive.* | Tick périodique de maintenance |
| Entrées clavier | src/Input.* | Raccourcis et interception avant OStim |

## Flux de scène

### Émetteur

1. OStim crée/modifie un thread local.
2. OStimBridge et CoopSessionManager observent les événements.
3. NetworkProbe sérialise participants, centre, poses, node, speed et mobilier.
4. STRPMTransport route aux participants autorisés.
5. Les contrôles locaux des participants peuvent aussi être routés comme requêtes partagées.

### Récepteur

1. STRPMTransport reçoit avec ConnectionID.
2. ActorResolver associe les participants aux proxies STR locaux.
3. OStimBridge crée ou retrouve un thread miroir.
4. Le mobilier réel est utilisé si résolu ; sinon une ancre XMarkerHeading virtuelle peut fournir le centre autoritaire.
5. Les modules d'alignement/phase appliquent uniquement les corrections bornées prévues.

## Identité réseau

src/STRPMApi.h fixe :

- Interface messages : v2 ;
- Diagnostics : v2 ;
- ProxyResolver : v1.

STRPMTransport maintient deux maps :

- ConnectionID -> proxy FormID ;
- proxy FormID -> ConnectionID.

Les noms d'acteur servent encore à certains caches/bridges génériques, mais la résolution STRPM doit être préférée à un scan par nom.

## Scènes free-standing

Points importants :

- pas de position lock continu du vrai PlayerCharacter ;
- les offsets OStim sont lus via les layouts validés ;
- chaque vrai joueur publie son ActorAlignmentData ;
- le proxy distant peut être maintenu logiquement sur le centre commun ;
- le replay SetSpeed est supprimé dans le cas free player où il détruirait l'ancrage natif ;
- les écritures skeleton/root ne sont pas une stratégie active.

## Mobilier et ancres

OStimBridge::StartRemoteMirror reçoit un RE::TESObjectREFR de mobilier quand disponible.

Sans mobilier physique fiable, le projet utilise un XMarkerHeading vanilla base 00000034 comme référence stable. Cette ancre est traitée comme sémantiquement free-standing pour éviter les anciens replays de démarrage.

## Addons et apparence

### AddonBridge

Écoute le ModEvent ostimtogether_addon et gère deux familles historiques :

- OVR : overlays RaceMenu ;
- OBJ : equip-objects OStim.

Le chemin OBJ OCum 3D est désactivé dans le support courant. Le chemin OVR reste actif.

### OCum

Le vrai PlayerCharacter est l'autorité d'apparence. RaceMenuOverlayBridge capture les CumOverlays et AddonBridge les applique au proxy.

OCumOverlayVisibility ajoute une métadonnée wire-only pour refléter la visibilité live sans remplacer l'autorité locale OCum/RaceMenu.

La 0.38.0 conserve en plus un diagnostic read-only dans OCumStateSync sur tous les acteurs OStim.

### PPA

PPAIntegration valide le binaire AccuratePenetration.dll avant hooks. Les setters runtime locaux sont interceptés, envoyés aux autres participants puis appliqués via les originaux préservés, suivis du refresh runtime validé.

## Persistance

Le plugin natif conserve principalement son état en mémoire et le réinitialise au chargement de sauvegarde.

Exception importante : l'intégration OCum est portée par une Quest Start Game Enabled dans OStimTogether_OCum.esp. Les registrations Papyrus peuvent être persistées dans une sauvegarde ; main.cpp réappelle RegisterIntegration après chargement.

La mémoire de développement n'est pas un état runtime : elle est désormais persistée dans docs/ et Git.

## Compatibilité OStim

Layouts explicitement reconnus :

- 7.4.0.3 -> GraphLayout OStim74c ;
- 7.5.0.2 -> GraphLayout OStim75b ;
- 7.5.0.3 -> même préfixe OStim75b.

Les versions inconnues doivent rester rejetées tant que leur layout n'est pas vérifié.

La compatibilité 7.5c est actuellement injectée au build par CMakeLists.txt qui génère une copie modifiée d'OStimBridge.cpp. Voir KI-003.

## Build et packaging

- CMake >= 3.24, C++23.
- Dépendance vcpkg : commonlibsse-ng.
- build-vortex.ps1 construit le DLL et le Core.
- build-fomod.ps1 assemble Core + OCum + PPA + fomod.
- Les PEX sont générés localement et ignorés par Git.
- VERSION alimente CMake et le nom des archives.

## Points d'extension

- Nouvel addon visuel : privilégier AddonBridge et RaceMenuOverlayBridge plutôt qu'une écriture locale directe.
- Nouveau contrôle OStim : passer par les APIs publiques ModThreadControl/ModSceneControl et le routage de session.
- Nouveau runtime OStim : ajouter une validation explicite de version/layout et des guards avant toute lecture ABI.
- Nouvelle intégration binaire : suivre le modèle PPA exact-build avec validation stricte.
