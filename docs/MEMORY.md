# Mémoire persistante du projet

## Convention de fiabilité

Les marqueurs suivants sont utilisés :

- CONFIRMÉ CODE : directement déductible du code ou des scripts.
- CONFIRMÉ GIT : appuyé par l'historique Git.
- OBSERVÉ RUNTIME : issu de tests/logs multiplayer déjà analysés.
- HYPOTHÈSE : explication plausible mais non démontrée.
- PROPOSÉ : idée future non implémentée.

Cette mémoire ne remplace ni REQUIREMENTS.md ni ARCHITECTURE.md.

## Contexte et objectif

CONFIRMÉ CODE — OStim Together est un plugin SKSE/CommonLibSSE-NG destiné à synchroniser OStim Standalone entre participants Skyrim Together Reborn.

CONFIRMÉ GIT — Le projet a progressivement abandonné son ancien transport UDP au profit de STRPluginMessagingAPI. UdpTransport.h n'est plus qu'un alias de compatibilité vers STRPMTransport.

CONFIRMÉ CONVERSATIONS — L'objectif de développement est de rendre l'expérience OStim multijoueur suffisamment déterministe et maintenable pour une diffusion publique, notamment Nexus Mods, sans dépendre d'une mémoire ChatGPT/Codex.

## Préférences et exigences de développement

CONFIRMÉ CONVERSATIONS / INSTRUCTION PROJET :

- documentation en français, identifiants techniques conservés en anglais ;
- main est la branche stable ; dev est la branche de développement ;
- publier les travaux demandés sur le dépôt du projet ;
- correctif/feature mineure : patch +1 ;
- changement structurel conséquent : minor +1, patch remis à 0 ;
- préserver le code existant et éviter les modifications hors périmètre ;
- l'utilisateur construit généralement localement sous PowerShell ;
- ne jamais force-push ni réécrire l'historique partagé.

## Topologie de test historique

OBSERVÉ RUNTIME — Les tests multiplayer récents utilisent deux clients :

- Player1 : personnage Kahel ;
- Player2 : personnage Elir.

Ces noms sont utiles pour lire les logs, mais ne doivent jamais être codés en dur dans le logiciel.

L'environnement de test principal est Skyrim SE/AE 1.6.1170.

## Transport et identité

CONFIRMÉ CODE — STRPMTransport utilise les interfaces STRPluginMessagingAPI suivantes :

- interface message v2 ;
- diagnostics v2 ;
- ProxyResolver v1.

Le ConnectionID fourni par STRPM est l'identité réseau authentifiée. ActorResolver et STRPMTransport maintiennent la correspondance ConnectionID <-> FormID du proxy dynamique.

CONFIRMÉ GIT — Le fallback UDP a été supprimé ; ne pas le réintroduire comme correctif rapide.

## Consentement et contrôle partagé

CONFIRMÉ CODE / GIT — Les démarrages ciblant un proxy joueur et le flux OStim Add Actor passent par un consentement explicite. Le patch OSKSE.pex est une partie obligatoire du Core depuis la série 0.26.x.

CONFIRMÉ CODE — Après acceptation, les participants disposent d'un contrôle partagé NODE / SPEED / STOP ; l'initiateur sert de relais/séquenceur, pas de propriétaire disposant d'un veto permanent.

Piège : OSKSE.pex doit gagner le conflit de fichiers face au script OStim original.

## Alignement et scènes

CONFIRMÉ GIT — Les scènes distantes utilisent un mobilier réel si celui-ci est résolu. Sans mobilier physique exploitable, OStim Together crée un XMarkerHeading vanilla base 00000034 comme ancre virtuelle au centre autoritaire.

CONFIRMÉ CODE — Pour les scènes free-standing, le projet évite les écritures continues sur le vrai PlayerCharacter. ParticipantAlignmentSync transporte l'ActorAlignmentData de chaque vrai joueur vers son proxy. FreeScenePhaseSync coordonne la phase.

OBSERVÉ RUNTIME / CODE — Un fallback SetSpeed() peut relancer l'alignement et déplacer une scène libre déjà correctement ancrée. Il est donc supprimé pour les scènes player+player libres ordinaires.

CONFIRMÉ CODE — FreeSceneRootSync existe encore mais n'est pas activé dans main.cpp ; le démarrage logue explicitement ROOT TRANSLATION DISABLED. Ne pas considérer ce module comme une fonctionnalité active.

## PPA / Accurate Penetration

CONFIRMÉ CODE — L'intégration PPA est optionnelle et valide un build exact d'AccuratePenetration avant installation des hooks. Les hooks utilisent des sauts absolus x64 et appellent le refresh runtime validé après application distante.

Le hash documenté dans OStimTogether.ini pour le binaire validé est :
0BD68B935E54211EEA71BE064AEB628B2AA268A7F35229FF554ED65A88EED087.

Ne pas élargir l'allowlist binaire sans analyse et test runtime.

## OCum Ascended — overlays RaceMenu

CONFIRMÉ CODE / OBSERVÉ RUNTIME — Les CumOverlays RaceMenu 2D sont le chemin supporté. Le vrai PlayerCharacter reste autoritaire sur son rendu local. OStim Together capture les propriétés/visibilités et les reproduit sur le proxy distant.

Les overlays texture/decal ne doivent pas être confondus avec les meshes 3D ocumvagmesh / ocumanmesh.

CONFIRMÉ GIT — Des essais historiques de relink/rebuild agressifs ont été supprimés ou remplacés. Les refresh RaceMenu doivent rester bornés/coalescés afin d'éviter les storms SKEE.

## OCum Ascended — meshes 3D : histoire exacte

### Diagnostic 0.37.4

OBSERVÉ RUNTIME — Sur le client receveur :

- le paquet ADDONOBJ arrivait ;
- le proxy distant était résolu ;
- OActor.EquipObject("ocumvagmesh") renvoyait true ;
- OActor.IsObjectEquipped restait true à T+250 ms et T+1250 ms ;
- le mesh n'était pourtant pas visible.

Cette observation a conduit à la décision 0.37.5 de désactiver la synchronisation réseau des deux meshes 3D.

### Tests postérieurs qui ont rouvert l'enquête

OBSERVÉ RUNTIME — Après réglage des chances OCum :

Test A :
- Player2 Creampie Chance = 100 % ;
- Player1 = 0 % ;
- le mesh apparaît chez Player2, pas chez Player1 ;
- il disparaît à la fin de la scène.

Tests B/C :
- Player1 = 100 % ;
- Player2 = 0 % ;
- aucun mesh 3D n'apparaît sur aucun client ;
- le résultat est identique avec la jauge de Kahel vide ou remplie ;
- des VaginalCreampie*.dds 2D continuent pourtant d'être appliqués, donc le climax est traité.

Conclusion actuelle : la quantité de cum de Kahel n'explique pas B/C. Le comportement peut dépendre de l'état du proxy sur Player1.

HYPOTHÈSE active — Le proxy peut conserver un état backing armor ou OStim equip-object déjà actif mais visuellement absent, empêchant OCum de refaire EquipObject.

### Logique OCum upstream vérifiée

Dans l'upstream OCum Ascended étudié au commit 526306a2cabb8f6bde848b1e7437d433e2cc59fd :

- ApplyCumVaginal équipe ocumvagmesh uniquement si ThreadID == 0, meshes non désactivés, backing armor non équipé et ChanceRoll(creampieChance) réussi ;
- ApplyCumAnal fait l'équivalent avec ocumanmesh et analpieChance ;
- les overlays Vag/An RaceMenu sont un mécanisme distinct ;
- Enable NPC Scene Support ne bloque que les threads > 0, donc il n'explique pas à lui seul un test thread 0.

### Diagnostic dev réintégré en 0.38.0

Le diagnostic read-only de l'ancienne branche dev interroge chaque acteur du thread pour :

- backingArmorWorn ;
- OActor.IsObjectEquipped(ocumvagmesh) ;
- OActor.IsObjectEquipped(ocumanmesh).

Il logue OSTNET OCUM 3D DIAG sans envoyer ADDONOBJ et sans appeler EquipObject/UnequipObject.

Voir KNOWN_ISSUES.md#ki-001 et TESTING.md.

## Compatibilité OStim 7.5c

OBSERVÉ RUNTIME / CONFIRMÉ GIT — OStim 7.5c utilise OStim.dll 7.5.0.3 et conserve le préfixe GraphActor nécessaire déjà validé pour 7.5b.

Le premier support 7.5c a montré que ThreadInterface::getVersion() peut renvoyer le token plugin empaqueté 0x07050003 au lieu de l'ordinal ABI historique. La 0.37.7 normalise ce token vers ABI v3 avant les checks de capacité.

Dette : cette adaptation est actuellement appliquée par une transformation CMake d'OStimBridge.cpp vers un fichier généré au build, plutôt que directement dans la source historique.

## Approches à ne pas répéter sans nouvelle preuve

- Réintroduire UDP en fallback.
- Rejouer SetSpeed de manière non bornée sur une scène free-standing déjà ancrée.
- Écrire continuellement la position du vrai PlayerCharacter pour corriger l'alignement.
- Écrire le skeleton/root distant comme solution générique.
- Faire des rebuilds RaceMenu/SKEE agressifs et périodiques.
- Conclure qu'un bool OActor true prouve la visibilité d'un mesh 3D.
- Confondre CumOverlays 2D et equip-object 3D.
- Réactiver les retries ADDONOBJ OCum 3D avant de résoudre KI-001.

## Collision historique de version

CONFIRMÉ GIT — Après 0.37.5, deux branches ont utilisé le numéro 0.37.6 pour des contenus différents :
- lignée main : support OStim 7.5c ;
- lignée dev : diagnostic OCum 3D.

La 0.38.0 réconcilie les deux histoires sans réécriture. Éviter à l'avenir de publier le même numéro sur deux lignes divergentes.

## Informations indisponibles à cette restructuration

- État des modifications non commitée dans le clone local de l'utilisateur : inaccessible depuis GitHub.
- Mémoire locale privée de Codex non commitée : inaccessible.
- Checkpoints Entire locaux non présents dans Git : non consultés.
- Logs runtime historiques complets : certains enseignements sont conservés dans les conversations et commits, mais tous les fichiers bruts ne sont pas dans le dépôt.

Ces absences doivent être signalées, pas comblées par invention.
