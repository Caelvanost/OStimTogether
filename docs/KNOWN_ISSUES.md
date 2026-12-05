# Problèmes connus

## KI-001 — OCum 3D sur proxy STR : état logique et visibilité divergents

- Statut : ouvert, diagnostic en cours.
- Gravité : moyenne pour l'intégration OCum ; n'affecte pas le cœur OStim.
- Composants : src/OCumStateSync.*, src/AddonBridge.*, OStim/OCum upstream.
- Types concernés : ocumvagmesh, ocumanmesh.

### Symptômes

- Un mesh peut apparaître sur le vrai PlayerCharacter d'un client mais pas sur le proxy de ce même joueur chez l'autre client.
- En 0.37.4, OActor rapportait pourtant l'objet comme équipé sur le proxy.
- Dans des tests plus récents, la chance de creampie configurée localement change le résultat.

### Reproduction récente

Test A :
- Player2 100 %, Player1 0 % ;
- mesh chez Player2 seulement ;
- retrait à la fin de scène.

Tests B/C :
- Player1 100 %, Player2 0 % ;
- aucun mesh ;
- identique avec jauge de Kahel vide ou pleine ;
- les overlays VaginalCreampie 2D continuent d'évoluer.

### Attendu

Une décision fiable sur le statut de support distant : soit reproduction déterministe par OCum local, soit synchronisation explicite fiable, soit limitation documentée.

### Observé

Le bool OActor et la visibilité ne sont pas équivalents. Le backing armor peut aussi intervenir dans la garde OCum avant EquipObject.

### Cause

HYPOTHÈSE : état backing armor ou equip-object résiduel/invisible sur le proxy, ou limitation de la logique OStim/OCum appliquée à un proxy STR.

### Solutions déjà essayées

- ADDONOBJ réseau ;
- retries bornés ;
- vérification EquipObject bool ;
- readback T+250/T+1250 ;
- désactivation du réseau 3D en 0.37.5 ;
- variation des chances OCum et de la jauge.

### Diagnostic actuel

0.38.0 logue en lecture seule :

    OSTNET OCUM 3D DIAG ... backingArmorWorn=... ostimEquipped=...

### Contournement

Ne pas dépendre des meshes 3D pour la parité visuelle multiplayer. Utiliser les CumOverlays RaceMenu, qui constituent le chemin supporté.

## KI-002 — Collision historique du numéro 0.37.6

- Statut : résolu en 0.38.0.
- Gravité : processus/versionnement.
- Symptôme : deux branches divergentes ont utilisé 0.37.6 pour des contenus différents.
- Cause : développement parallèle après 0.37.5.
- Résolution : merge historique des deux lignées dans dev 0.38.0 et documentation explicite.
- Prévention : vérifier VERSION + branches avant tout bump.

## KI-003 — Compatibilité OStim 7.5c injectée par transformation CMake

- Statut : ouvert / dette technique.
- Gravité : moyenne pour la maintenabilité.
- Fichier : CMakeLists.txt.
- Description : le build lit OStimBridge.cpp, cherche des chaînes précises puis génère une version modifiée pour 7.5c et la normalisation Threads.
- Risque : un refactor anodin de la source peut casser les patterns et faire échouer CMake.
- Point positif : les gardes FATAL_ERROR empêchent un build silencieusement incorrect.
- Solution proposée : intégrer directement la logique validée dans la source C++ lors d'une tâche dédiée.

## KI-004 — Absence de CI et de tests automatisés

- Statut : ouvert.
- Gravité : moyenne.
- Symptôme : les régressions de compilation et version metadata sont détectées tardivement.
- Contournement : build local systématique + matrice manuelle à deux clients.
- Proposition : CI de compilation et checks de cohérence hors runtime Skyrim.

## KI-005 — Fichiers et noms historiques encore présents

- Statut : ouvert, faible priorité.
- Éléments :
  - COMPILE-FIX-v0.18.7a.txt ;
  - COMPILE-FIX-v0.18.10a.txt ;
  - VERSION-FIX-v0.18.11.txt ;
  - src/UdpTransport.h comme alias ;
  - commentaires historiques strpm dans certaines sources/configurations.
- Impact : bruit cognitif, pas de défaut runtime identifié.
- Action : ne pas supprimer/renommer sans autorisation ; traiter dans une passe dédiée.

## KI-006 — PEX non versionnés

- Statut : comportement voulu mais friction de bootstrap.
- Gravité : faible.
- Cause : *.pex est ignoré par Git.
- Effet : un nouveau clone ne peut pas produire le FOMOD sans compiler d'abord OSKSE.pex, OStimTogetherNative.pex et OStimTogetherOCum.pex.
- Contournement : suivre DEVELOPMENT.md.

## KI-007 — FreeSceneRootSync présent mais désactivé

- Statut : connu.
- Gravité : faible tant qu'un développeur ne suppose pas qu'il est actif.
- Symptôme : fichiers source présents mais aucune initialisation dans main.cpp.
- Raison documentée par le log : no-useful-root-delta ; skeletonWrites=0.
- Action : conserver comme diagnostic historique, ou supprimer plus tard uniquement avec autorisation.

## KI-008 — État local Git inaccessible aux agents distants

- Statut : limitation d'outillage.
- Gravité : processus.
- Description : GitHub montre uniquement ce qui est poussé ; il ne peut pas voir les fichiers modifiés/non suivis du clone utilisateur.
- Contournement : git status --short --branch obligatoire au début de session.

## Problèmes résolus utiles à connaître

### KR-001 — Rebuild storms RaceMenu/SKEE

Des approches agressives de rebuild/relink ont été remplacées par un pipeline coalescé. Ne pas réintroduire de refresh périodique non borné.

### KR-002 — SetSpeed comme replay free-scene

Observé comme destructeur de l'ancrage dans le cas player+player libre. Le fallback est supprimé dans ce cas.

### KR-003 — OStim 7.5c rejeté comme runtime inconnu

Résolu par support explicite 7.5.0.3 puis normalisation Threads en 0.37.7.
