# Index de la documentation

La documentation sous docs/ est la mémoire persistante et maintenue du projet. Elle doit permettre une reprise sans accès aux anciennes conversations ni à une mémoire d'agent.

## Ordre de lecture recommandé

1. [AGENTS.md](../AGENTS.md) — règles impératives et protocole de session.
2. [STATUS.md](STATUS.md) — état immédiat du projet.
3. [HANDOVER.md](HANDOVER.md) — reprise de la tâche en cours.
4. [MEMORY.md](MEMORY.md) — connaissances historiques et implicites.
5. [ARCHITECTURE.md](ARCHITECTURE.md) — organisation technique.
6. [DECISIONS.md](DECISIONS.md) — pourquoi les choix importants existent.
7. [KNOWN_ISSUES.md](KNOWN_ISSUES.md) — problèmes actifs et pièges.
8. [REQUIREMENTS.md](REQUIREMENTS.md) — comportement attendu.
9. [DEVELOPMENT.md](DEVELOPMENT.md) et [TESTING.md](TESTING.md) — produire et valider une modification.

## Fichiers

### [MEMORY.md](MEMORY.md)

Mémoire durable : contexte historique, préférences utilisateur, enseignements de runtime, approches rejetées et connaissances non évidentes dans le code.

À lire lorsqu'une décision semble étrange ou qu'une piste de debug risque de répéter un essai ancien.

### [ARCHITECTURE.md](ARCHITECTURE.md)

Architecture technique, responsabilités des modules, flux de données, cycle de vie SKSE, dépendances et points d'extension.

À lire avant un changement transversal ou réseau.

### [DECISIONS.md](DECISIONS.md)

Registre ADR chronologique. Les décisions remplacées ou contestées sont conservées.

À lire avant de modifier transport, synchronisation, consentement, alignement, OCum/PPA ou compatibilité OStim.

### [ROADMAP.md](ROADMAP.md)

Priorités, travaux explicitement demandés et suggestions séparées.

À consulter pour choisir la prochaine tâche après un blocage ou une reprise.

### [STATUS.md](STATUS.md)

Photo actuelle : version, branches, fonctionnalités, travail en cours, tests et prochaine action.

Doit être mis à jour à chaque session significative.

### [KNOWN_ISSUES.md](KNOWN_ISSUES.md)

Problèmes actifs et historiques avec reproduction, cause, essais, contournements et statut.

À lire avant tout debug.

### [REQUIREMENTS.md](REQUIREMENTS.md)

Exigences fonctionnelles et techniques avec identifiants stables.

À utiliser pour vérifier qu'une implémentation répond au besoin et ne transforme pas une préférence en comportement non demandé.

### [CONVENTIONS.md](CONVENTIONS.md)

Conventions C++, Papyrus, logs, versions, branches, commits et documentation.

### [DEVELOPMENT.md](DEVELOPMENT.md)

Installation de l'environnement, dépendances, build, Papyrus, packaging, débogage et Git.

### [TESTING.md](TESTING.md)

Stratégie de validation, matrice manuelle, critères avant publication et résultats connus.

### [HANDOVER.md](HANDOVER.md)

Passation opérationnelle pour un nouvel agent sans mémoire préalable.

## Documentation racine

- [README.md](../README.md) : présentation utilisateur/développeur.
- [CHANGELOG.md](../CHANGELOG.md) : historique fiable de versions.
- [AGENTS.md](../AGENTS.md) : protocole obligatoire.

## Sources de vérité

- Comportement implémenté : code source et commit courant.
- Version de build : [VERSION](../VERSION).
- Comportement attendu : [REQUIREMENTS.md](REQUIREMENTS.md).
- Décisions : [DECISIONS.md](DECISIONS.md).
- État temporaire : [STATUS.md](STATUS.md) et [HANDOVER.md](HANDOVER.md).
- Connaissances implicites : [MEMORY.md](MEMORY.md).

En cas de contradiction, documenter la divergence au lieu de choisir silencieusement une version des faits.
