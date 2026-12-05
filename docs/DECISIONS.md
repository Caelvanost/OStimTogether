# Registre des décisions

Les décisions restent dans ce fichier même lorsqu'elles sont remplacées. Les dates correspondent aux commits ou aux échanges lorsque disponibles.

## ADR-001 — STRPluginMessagingAPI comme transport unique

- Date : 2026-08-19 à 2026-08-21.
- Statut : acceptée.
- Contexte : coexistence historique de transports et besoin d'identité/proxy fiable.
- Décision : utiliser STRPluginMessagingAPI comme unique transport applicatif ; aucun fallback UDP.
- Justification : intégration directe à Skyrim Together, ConnectionID et ProxyResolver.
- Alternatives : UDP propriétaire/fallback.
- Conséquences : UdpTransport.h reste un alias de compatibilité source seulement.
- Références : src/STRPMTransport.*, src/STRPMApi.h, commits 250d48865d9d, 563bfce9511a, 61e583185da5.

## ADR-002 — Consentement obligatoire avant interaction OStim ciblant un autre joueur

- Date : 2026-08-22.
- Statut : acceptée.
- Décision : les démarrages directs et Add Actor visant un proxy STR sont suspendus jusqu'à acceptation.
- Conséquence : OSKSE.pex modifié est obligatoire dans le Core et doit gagner le conflit.
- Références : src/CoopSessionManager.*, src/AddActorConsentGate.cpp, compat/OStimUIConsent/, commits 4db77c5c0c02, 83d33ad8c76a.

## ADR-003 — Contrôle partagé des scènes acceptées

- Date : connue par l'implémentation actuelle, date initiale non reconstituée précisément.
- Statut : acceptée.
- Décision : les participants acceptés disposent d'un accès multi-master NODE/SPEED/STOP ; l'initiateur n'a pas de veto propriétaire permanent.
- Références : CoopSessionManager, SharedSceneControl, commentaires de OStimTogether.ini.

## ADR-004 — Ancre distante unifiée, mobilier réel ou XMarkerHeading virtuel

- Date : 2026-08-24.
- Statut : acceptée.
- Décision : résoudre le mobilier réel quand possible ; sinon créer un XMarkerHeading vanilla 00000034 au centre autoritaire.
- Justification : donner à OStim une référence stable sans transformer une scène libre en logique de mobilier à offsets.
- Références : OStimBridge, commit 1b8d061c3fff.

## ADR-005 — Ne pas rejouer SetSpeed sur une scène player libre déjà correctement ancrée

- Date : 2026-08-23.
- Statut : acceptée.
- Problème : SetSpeed relance playAnimation/alignment et a été observé comme déplaçant la scène d'environ 25 unités.
- Décision : supprimer ce fallback pour le cas free-standing player+player ; conserver les chemins nécessaires pour mobilier/mur.
- Références : src/FreeScenePhaseSync.h, commit 450b7f1e7a1e.

## ADR-006 — Autorité d'apparence au vrai PlayerCharacter

- Date : consolidée dans la série 0.36.x/0.37.x.
- Statut : acceptée.
- Décision : OCum/RaceMenu restent propriétaires du rendu local ; OStim Together lit et reproduit sur le proxy.
- Conséquence : éviter les écritures locales correctives agressives.
- Références : AddonBridge, RaceMenuOverlayBridge, OCumStateSync.

## ADR-007 — Synchroniser les CumOverlays RaceMenu, pas les meshes OCum 3D

- Date : 2026-08-25, v0.37.5.
- Statut : acceptée pour le chemin supporté, investigation rouverte.
- Contexte : en 0.37.4, EquipObject et IsObjectEquipped réussissaient sur le proxy sans rendu visible.
- Décision : supprimer le trafic/retry réseau ocumvagmesh / ocumanmesh.
- Évolution : des tests ultérieurs ont montré que la logique locale d'OCum et ses chances influencent aussi le résultat. La 0.38.0 conserve un diagnostic read-only ; la feature n'est pas réactivée.
- Références : commits 1e765ed3bc54, e59cca6c4b6e, KI-001.

## ADR-008 — Hooks PPA exact-build et sauts absolus x64

- Date : 2026-08-24.
- Statut : acceptée.
- Décision : valider exactement AccuratePenetration.dll, installer des hooks absolus, préserver les originaux, déclencher le refresh runtime après writes distants.
- Alternatives rejetées : hooks dépendants d'un rel32/ASLR non garanti.
- Références : PPAIntegration, PPAAbsoluteHooks, commits b6ea03d11eb8, 478f3bff6767.

## ADR-009 — Allowlist stricte des runtimes OStim et probes read-only

- Date : historique, étendue le 2026-08-25.
- Statut : acceptée.
- Décision : ne lire les layouts internes que pour les versions explicitement vérifiées.
- Versions : 7.4.0.3, 7.5.0.2, 7.5.0.3.
- Évolution 0.37.7 : normaliser le token ThreadInterface packed de 7.5c vers ABI v3.
- Références : OStimInternalGraphProbe.h, CMakeLists.txt, commit bb80103346e6.

## ADR-010 — Pas de correction continue du vrai PlayerCharacter ni de skeleton/root write générique

- Date : consolidée durant le travail free-scene.
- Statut : acceptée.
- Décision : préférer l'autorité OStim, les alignments publics et des corrections bornées. Le module FreeSceneRootSync reste désactivé.
- Références : main.cpp, FreeSceneSelfOriginLock, FreeSceneAlignmentFix, FreeScenePhaseSync.

## ADR-011 — Branches main stable / dev développement

- Date : 2026-12, après renommage de strpm.
- Statut : acceptée.
- Décision : main reste stable/publiable ; dev porte le travail actif. Fusion dev -> main uniquement sur autorisation explicite.
- Conséquence : les mentions historiques de branche strpm sont obsolètes.

## ADR-012 — Versionnement patch/minor

- Date : instruction permanente du projet.
- Statut : acceptée.
- Décision : patch pour correctif/feature mineure ; minor + reset patch pour changement structurel conséquent.
- Conséquence : la restructuration documentaire et la réconciliation des branches passent le développement à 0.38.0.

## ADR-013 — Documentation Git comme mémoire canonique

- Date : 2026-12-06.
- Statut : acceptée.
- Problème : la mémoire d'un compte ChatGPT/Codex, d'un poste ou d'une session n'est pas portable.
- Décision : AGENTS.md + docs/ deviennent la mémoire persistante du projet ; STATUS/HANDOVER sont mis à jour à chaque session.
- Alternatives : dépendre de mémoire interne, de .codex ou d'Entire seul.
- Conséquence : une modification de comportement n'est pas terminée sans mise à jour documentaire pertinente.

## Décisions dont la justification historique reste incomplète

Certaines classes ou noms hérités, notamment UdpTransport et FreeSceneRootSync, sont conservés pour stabilité alors que leur fonction actuelle a changé. La raison exacte de chaque conservation n'est pas toujours identifiable dans les sources disponibles. Ne pas inventer d'explication supplémentaire.
