# Stratégie de test

## État de l'automatisation

Aucune suite de tests unitaires/automatisés et aucun workflow CI n'ont été trouvés dans le dépôt au moment de la restructuration.

Par conséquent :
- un build réussi est une validation de compilation, pas une validation runtime ;
- les fonctionnalités multiplayer nécessitent des tests à deux clients ;
- un test non exécuté doit rester marqué NON EXÉCUTÉ.

## Validation de compilation

Avant un test runtime :

1. Vérifier VERSION.
2. Compiler les PEX nécessaires si absents/obsolètes.
3. Exécuter build-fomod.ps1.
4. Vérifier la présence de l'archive attendue.
5. Installer exactement la même archive sur les deux clients.
6. Effacer ou archiver les anciens OStimTogether.log pour réduire l'ambiguïté.

## Smoke test de base à deux clients

### Démarrage

- Les deux clients chargent sans erreur critique OStim Together.
- STRPM démarre.
- OStim interface exchange réussit.
- Version OStim et Threads ABI sont reconnues.

### Consentement

- Démarrage ciblé sur proxy joueur -> demande de consentement.
- Refus -> aucune scène partagée.
- Acceptation -> scène créée.
- Add Actor vers joueur -> même principe.

### Contrôle de scène

Vérifier depuis chaque participant :
- changement de node ;
- changement de speed ;
- STOP.

Attendu : convergence sans boucle d'écho.

### Types de scènes

Tester séparément :
- free-standing ;
- mobilier réel ;
- scène murale/anchor spécifique si disponible.

Pour free-standing, surveiller l'absence de drift et de repositionnement violent après replay.

### Équipement

- NPC strip/restore ;
- absence de lock résiduel après STOP ;
- OCum armor non supprimée par EquipmentLock.

## PPA

Préconditions :
- composant optionnel installé ;
- AccuratePenetration.dll exact validé ;
- logs PPA enabled.

Scénario :
- changer target/site PPA sur un client ;
- vérifier le même état runtime sur l'autre ;
- vérifier que le refresh runtime est appelé ;
- vérifier l'absence d'écho réseau.

## OCum RaceMenu 2D

Préconditions :
- OCum + RaceMenu sur les deux clients ;
- option FOMOD OCum ;
- Enable Vag/An Overlays activé si le scénario doit produire ces textures.

Vérifier :
- overlay local apparaît ;
- snapshot ADDONOVR part ;
- proxy distant reçoit/applique ;
- overlay unrelated RaceMenu n'est pas effacé ;
- nettoyage en fin de scène cohérent.

## OCum 3D — diagnostic KI-001

La 0.38.0 ne synchronise pas les meshes 3D par réseau. Le test cherche uniquement à comprendre l'état local d'OCum/OStim sur chaque client.

### Configuration recommandée du prochain test

Sur les deux :
- Enable NPC Support = ON pour éviter une différence de configuration, même si thread 0 ne devrait pas en dépendre ;
- Enable Vag/An Overlays = ON.

Chances :
- Player1 : Creampie Chance = 100 % ;
- Player2 : Creampie Chance = 0 %.

Redémarrer complètement Skyrim sur les deux clients avant le test afin de réduire le risque d'état résiduel.

Faire :
- une seule scène vaginale ;
- un seul climax de Kahel ;
- laisser plusieurs polls 250 ms ;
- terminer la scène.

Collecter les deux OStimTogether.log.

### Ligne attendue

    OSTNET OCUM 3D DIAG thread=... phase=... actor=... name="Elir" role=... type=ocumvagmesh backingArmorWorn=... ostimEquipped=...

### Interprétation

Cas 1 : backingArmorWorn=0 et ostimEquipped=0.
Interprétation : OCum/OStim n'a pas équipé l'objet sur ce proxy.

Cas 2 : backingArmorWorn=0 et ostimEquipped=1, visuel absent.
Interprétation : état OStim présent mais matérialisation visuelle absente.

Cas 3 : backingArmorWorn=1 et ostimEquipped=0.
Interprétation : backing armor peut bloquer la garde OCum avant EquipObject.

Cas 4 : backingArmorWorn=1 et ostimEquipped=1, visuel absent.
Interprétation : état logique complet mais rendu absent.

Mettre à jour KI-001 après le test.

## Résultats historiques connus

### 0.37.4 OCum

OBSERVÉ : ADDONOBJ reçu, proxy résolu, EquipObject=true, IsObjectEquipped=true à T250/T1250, mais pas de mesh visible.

### Tests post-0.37.5

OBSERVÉ : avec Player2=100 % / Player1=0 %, le mesh apparaît chez Player2 uniquement et disparaît à la fin.

OBSERVÉ : avec Player1=100 % / Player2=0 %, aucun mesh lors des deux tests rapportés, indépendamment de la jauge de Kahel.

### OStim 7.5c

Le README/historique 0.37.7 indique que le test multiplayer après support 7.5c a confirmé mirror, node, speed, STOP et undress/animation. Les logs bruts correspondants ne sont pas stockés dans le dépôt ; conserver cette nuance.

## Checklist avant publication main/Nexus

- build Release réussi ;
- deux clients même archive ;
- START/NODE/SPEED/STOP ;
- consentement direct et Add Actor ;
- free-standing ;
- mobilier ;
- wall si concerné ;
- équipement/outfit ;
- PPA si annoncé supporté ;
- CumOverlays OCum ;
- limitation 3D OCum clairement documentée ;
- aucune erreur critique répétée dans les logs ;
- VERSION, vcpkg, FOMOD, README, CHANGELOG cohérents ;
- STATUS/HANDOVER mis à jour.
