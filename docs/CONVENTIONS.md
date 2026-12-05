# Conventions de développement

## Langue

- Documentation projet : français.
- Identifiants C++, Papyrus, API, logs et noms de protocoles : anglais.
- Messages de commit : l'historique courant utilise majoritairement l'anglais impératif ; conserver ce style pour cohérence.

## C++

Conventions observées, à préserver sauf refactor dédié :

- C++23.
- Namespace OStimTogether.
- Classes en PascalCase.
- Méthodes en PascalCase/camel mixte selon API existante ; ne pas normaliser massivement hors tâche.
- Membres privés préfixés par underscore.
- Singletons via GetSingleton().
- Guard clauses précoces.
- std::chrono pour délais.
- std::atomic et mutex explicites pour état partagé.
- tâches touchant Skyrim routées vers le game thread via SKSE::GetTaskInterface quand nécessaire.

## Organisation

- src/ : noyau natif.
- src/OStimAPI/ : headers d'interface OStim embarqués.
- compat/ : patches de compatibilité obligatoires ou ciblés.
- optional/ : intégrations FOMOD optionnelles.
- package/ : squelette Core distribué.
- fomod/ : métadonnées installateur.
- docs/ : mémoire et documentation du projet.

Ne pas déplacer les sources uniquement pour rendre l'arborescence plus esthétique.

## Logs

Préfixe de référence : OSTNET.

Un log utile doit permettre d'identifier :
- phase/opération ;
- thread/session si pertinent ;
- acteur/FormID ou ConnectionID si pertinent ;
- résultat/raison.

Éviter :
- spam par frame non borné ;
- données personnelles/secrets ;
- messages qui déclarent un succès avant confirmation.

## Gestion d'erreurs

- Échouer explicitement lorsque la compatibilité ABI n'est pas validée.
- Désactiver proprement une intégration optionnelle incompatible.
- Préférer un warning explicite à un fallback silencieux dangereux.
- Ne pas attraper une erreur pour continuer avec un état partiellement inconnu.

## Compatibilité ABI

Toute lecture de layout interne OStim doit :
1. être limitée à une version explicitement reconnue ;
2. utiliser des static_assert/guards quand possible ;
3. rester read-only ;
4. rejeter les versions non validées.

## Papyrus

- Les stubs de Dependencies/Source sont compile-only.
- Ne jamais produire/installer un OActor.pex depuis le stub OCum.
- Pour une Quest persistante, prévoir une méthode publique réinvocable après chargement si les registrations doivent être réparées.
- Tout changement d'un PSC distribué implique de recompiler le PEX correspondant avant packaging.

## RaceMenu/SKEE

- Le vrai PlayerCharacter reste autoritaire.
- Les rebuilds/refresh doivent être coalescés et bornés.
- Ne pas confondre propriété override sérialisée et géométrie réellement visible.

## Réseau

- STRPM uniquement.
- Utiliser ConnectionID/ProxyResolver comme identité.
- Éviter les paquets globaux lorsqu'un routage participant ciblé est disponible.
- Toute extension de protocole doit être rétro-compatible ou explicitement versionnée/documentée.

## Versionnement

- VERSION : source de vérité primaire.
- Patch +1 : correctif ou feature mineure.
- Minor +1 et patch 0 : changement structurel conséquent.
- Mettre en cohérence vcpkg.json, fomod/info.xml et fomod/ModuleConfig.xml.

Ne pas réutiliser le même numéro sur deux branches divergentes.

## Branches

- main : stable.
- dev : développement.
- Pas de force push.
- Pas de rebase destructif d'une branche partagée.
- Fusion dev -> main avec autorisation explicite.

## Commits

Un commit doit :
- avoir un objectif identifiable ;
- ne pas mélanger un refactor non lié ;
- inclure la documentation lorsque le comportement change ;
- éviter les artefacts build/logs/secrets.

## Documentation

Utiliser des liens relatifs.

Éviter la duplication :
- état temporaire -> STATUS/HANDOVER ;
- connaissance durable -> MEMORY ;
- choix -> DECISIONS ;
- bug -> KNOWN_ISSUES ;
- comportement attendu -> REQUIREMENTS ;
- historique version -> CHANGELOG.

## Préférences projet connues

- L'utilisateur préfère des changements concrets plutôt qu'un plan sans exécution.
- Les builds sont généralement exécutés localement sous PowerShell.
- Après une modification de code demandée, publier sur la branche de développement correspondante selon l'instruction permanente du projet.
- Signaler clairement ce qui n'a pas été testé.
