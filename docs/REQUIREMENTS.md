# Exigences

## Légende

- MUST : exigence impérative.
- SHOULD : comportement attendu sauf contrainte documentée.
- MAY : optionnel.

## Fonctionnelles

### FR-001 — Synchronisation de session OStim

MUST synchroniser entre participants acceptés le démarrage et l'arrêt d'une scène OStim.

Critère : un START autoritaire crée un mirror distant avec les participants résolus ; STOP ferme le mirror correspondant.

### FR-002 — Synchronisation NODE et SPEED

MUST propager les changements de node et de vitesse entre participants de la session.

Critère : les clients convergent vers le même node/speed sans créer de boucle d'écho.

### FR-003 — Contrôle partagé

MUST permettre aux participants acceptés d'émettre les contrôles de scène supportés.

Le participant qui a démarré la scène ne doit pas conserver un veto propriétaire permanent sur NODE/SPEED/STOP.

### FR-004 — Consentement joueur

MUST demander un consentement avant :
- démarrage OStim direct ciblant un proxy joueur STR ;
- Add Actor lorsqu'un autre joueur est sélectionné.

Un refus ou timeout MUST annuler l'action ciblée.

### FR-005 — Résolution fiable des participants

MUST utiliser l'identité STRPM/ProxyResolver lorsqu'elle est disponible.

Un scan par nom ne doit pas être la source d'identité principale pour un joueur distant.

### FR-006 — Scènes mobilier, mur et libres

MUST conserver la sémantique OStim du type de scène.

SHOULD utiliser le mobilier réel résolu. Sans mobilier exploitable, MAY utiliser l'ancre virtuelle XMarkerHeading 00000034 comme référence de centre.

### FR-007 — Alignement free-standing

MUST éviter les corrections continues du vrai PlayerCharacter.

SHOULD synchroniser l'ActorAlignmentData owner-authored et la phase afin de limiter les divergences visuelles.

### FR-008 — Sécurité équipement/outfit

MUST préserver/restaurer l'état d'équipement concerné par les scènes et nettoyer les locks orphelins.

Les armures OCum doivent rester exemptées des suppressions NPC prévues par EquipmentLock.

### FR-009 — PPA optionnel

MAY synchroniser les targets runtime PPA lorsque :
- le composant FOMOD est installé ;
- le binaire AccuratePenetration correspond au build validé ;
- les APIs OStim/STRPM requises sont disponibles.

En cas d'incompatibilité, l'intégration MUST se désactiver proprement.

### FR-010 — OCum CumOverlays

MAY synchroniser les RaceMenu CumOverlays d'OCum.

Le vrai PlayerCharacter MUST rester autoritaire pour son rendu local.

### FR-011 — OCum meshes 3D

Le produit stable ne MUST PAS annoncer ocumvagmesh / ocumanmesh comme synchronisés tant que KI-001 n'est pas résolu.

Le diagnostic MAY interroger leur état en lecture seule.

## Techniques

### TR-001 — Transport unique

MUST utiliser STRPluginMessagingAPI. Aucun fallback UDP supporté.

### TR-002 — Versions OStim explicitement validées

MUST rejeter les layouts internes inconnus avant lecture ABI.

Versions actuellement admises :
- 7.4.0.3 ;
- 7.5.0.2 ;
- 7.5.0.3.

### TR-003 — Écritures runtime bornées

Les retries, rebuilds et corrections spatiales MUST être bornés/coalescés.

### TR-004 — Pas de skeleton/root write générique

MUST NOT écrire le skeleton/root distant comme mécanisme générique de synchronisation sans décision et validation nouvelles.

### TR-005 — Compatibilité sauvegarde

Les changements Papyrus attachés à des Quests persistantes doivent tenir compte du fait que OnInit ne se rejoue pas nécessairement sur une sauvegarde existante.

### TR-006 — Logs

Les opérations réseau/synchronisation significatives SHOULD produire des logs structurés préfixés OSTNET, sans données sensibles.

### TR-007 — Packaging

VERSION MUST piloter la version de build. vcpkg.json et les métadonnées FOMOD MUST rester cohérentes avec la version publiée.

### TR-008 — Secrets

Le dépôt MUST NOT contenir tokens, mots de passe, cookies ou fichiers d'authentification.

## Compatibilité et installation

### CR-001

Les deux clients multiplayer SHOULD utiliser la même version d'OStim Together.

### CR-002

Le patch OSKSE.pex du Core MUST gagner le conflit face au script OStim d'origine pour garantir le consentement Add Actor.

### CR-003

Les stubs Papyrus dans Dependencies/Source MUST servir uniquement à la compilation et ne doivent jamais être installés comme runtime.

## Maintenabilité

### MR-001 — Mémoire persistante

Toute connaissance durable non évidente dans le code doit être ajoutée à docs/MEMORY.md, DECISIONS.md ou KNOWN_ISSUES.md selon sa nature.

### MR-002 — Traçabilité

Une modification de comportement significative SHOULD référencer l'exigence et/ou décision concernée.

### MR-003 — Tests honnêtes

Un test non exécuté MUST être indiqué comme non exécuté. Une compilation supposée ne doit jamais être qualifiée de réussie.
