# Intégration optionnelle OCum Ascended

Ce composant active la synchronisation supportée de l'apparence OCum.

Documentation canonique :
- [Mémoire du projet](../../docs/MEMORY.md)
- [Problèmes connus](../../docs/KNOWN_ISSUES.md)
- [Stratégie de test](../../docs/TESTING.md)

## Supporté

OStim Together reproduit les RaceMenu CumOverlays du vrai PlayerCharacter sur le proxy Skyrim Together correspondant. OCum/RaceMenu restent propriétaires du rendu local.

## Meshes 3D

ocumvagmesh et ocumanmesh ne sont pas synchronisés par le réseau OStim Together dans le chemin supporté.

La 0.38.0 contient dans le Core natif un diagnostic read-only pour déterminer l'état réel de ces objets sur les proxies. Il n'appelle ni EquipObject ni UnequipObject et n'envoie pas ADDONOBJ.

Voir [KI-001](../../docs/KNOWN_ISSUES.md).

## Papyrus

OStimTogetherOCum.psc reste attaché à la Quest Start Game Enabled de OStimTogether_OCum.esp. main.cpp rappelle RegisterIntegration après chargement d'une sauvegarde pour réparer les registrations persistantes.

Le script actuel n'a pas besoin d'être modifié pour le diagnostic 0.38.0, qui est natif.

## Build

Si le PEX n'existe pas localement ou si la source PSC a changé :

    .\optional\OCumIntegration\compile-ocum-integration.ps1 -SkyrimDir "<Skyrim Special Edition>"

Puis :

    $env:VCPKG_ROOT="C:\dev\vcpkg"
    .\build-fomod.ps1

Ne jamais installer le stub Dependencies/Source/OActor.psc.
