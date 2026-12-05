# Feuille de route

Les tâches sont séparées entre demandes explicites et suggestions. Une suggestion n'est pas un engagement produit.

## Court terme — demandé / prioritaire

### P0 — Finaliser le diagnostic OCum 3D

Statut : en cours.

Objectif : déterminer précisément l'état du proxy lorsque Player1 a une chance de creampie à 100 % et Player2 à 0 %.

Critère :
- obtenir dans OStimTogether.log, pour Elir proxy sur Player1, les valeurs backingArmorWorn et ostimEquipped avant/après climax ;
- distinguer état absent, backing armor résiduel ou equip-object OStim invisible.

Dépendance : build local 0.38.0 puis test à deux clients.

Référence : KI-001, TESTING.md.

### P0 — Décider le statut public des meshes OCum 3D

Statut : bloqué par le diagnostic précédent.

Choix possibles :
- rester explicitement non supportés ;
- documenter un comportement local-deterministic si les tests le démontrent ;
- reprendre une synchronisation réseau uniquement avec une preuve d'un mécanisme fiable.

Ne pas réactiver ADDONOBJ/retries avant cette décision.

### P0 — Préparer la publication publique

Demande historique : préparer le projet pour Nexus lorsque le comportement OCum est suffisamment clarifié.

Critères :
- build propre ;
- smoke test deux clients ;
- documentation des limitations ;
- version et FOMOD cohérents ;
- main mis à jour uniquement sur autorisation.

## Moyen terme — demandé indirectement / dette reconnue

### P1 — Remplacer la transformation CMake de OStimBridge

Statut : proposé comme dette technique.

La compatibilité 7.5c est actuellement injectée au build dans CMakeLists.txt. Après validation, déplacer cette logique dans la source C++ normale réduirait la fragilité des remplacements texte.

Critère : comportement identique 7.4c/7.5b/7.5c et build validé.

### P1 — Ajouter une validation de build automatisée

Statut : suggestion.

Au minimum :
- configuration CMake ;
- compilation Release avec vcpkg ;
- vérification de cohérence VERSION/vcpkg/FOMOD.

La compilation Papyrus et le runtime Skyrim resteront probablement des étapes séparées.

### P1 — Réduire les métadonnées de version dupliquées

Statut : suggestion.

VERSION est déjà source de vérité pour CMake et archives, mais vcpkg.json et ModuleConfig.xml sont encore mis à jour manuellement.

## Moyen terme — qualité

### P2 — Nettoyer les artefacts historiques racine

Statut : reporté.

Candidats :
- COMPILE-FIX-v0.18.7a.txt ;
- COMPILE-FIX-v0.18.10a.txt ;
- VERSION-FIX-v0.18.11.txt.

Ne pas supprimer ni déplacer sans autorisation. Leur contenu est désormais indexé comme historique dans KNOWN_ISSUES.md.

### P2 — Renommer les abstractions héritées

Statut : reporté.

UdpTransport est un alias de STRPMTransport et certains commentaires parlent encore de l'ancienne branche strpm. Renommer du code est non prioritaire et potentiellement bruyant.

## Long terme — suggestions

- Banc de test reproductible pour scénarios multi-client.
- Tests unitaires des parseurs/encodeurs de paquets hors Skyrim.
- Documentation automatique des marqueurs de logs.
- Validation structurée des versions de dépendances externes.

## Fonctionnalités abandonnées / non actives

- fallback UDP : abandonné.
- FreeSceneRootSync runtime : désactivé, source conservée.
- synchronisation réseau OCum 3D : désactivée dans le chemin supporté, investigation read-only uniquement.
