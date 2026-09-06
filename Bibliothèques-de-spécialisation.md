# Bibliothèques de spécialisation

Une **bibliothèque** n'est pas un dossier de liens : c'est un **environnement
d'apprentissage structuré** qui appartient au **tuteur** et n'est, par défaut,
jamais partagé. Moteur : `src/library.js`, 100 % natif (JSON + fs), aucune IA externe.

## Distinctions absolues

- **BIBLIOTHÈQUE ≠ MÉMOIRE ≠ CERVEAU ≠ IDENTITÉ.** La bibliothèque est un
  support d'apprentissage ; la mémoire reste la mémoire d'AIgg.
- **SOURCE ≠ DOCUMENT ≠ CONNAISSANCE ≠ COMPÉTENCE.** Une source est une
  référence ; un document est un texte stocké ; une connaissance est un savoir
  déclaré avec provenance ; une compétence est une capacité pratiquée et
  prouvée.

## Règles fondamentales

1. **Un document n'est jamais une vérité automatique.** Stocké, jamais exécuté,
   jamais considéré vrai sans analyse.
2. **Le code importé n'est jamais exécuté.** `NEVER_EXECUTED: true` sur chaque
   document.
3. **Une compétence n'est jamais `MASTERED` automatiquement.** À la création,
   toujours `UNKNOWN` ; tout passage à un état supérieur exige une preuve et
   l'action du tuteur.
4. **Privée par défaut.** `privacy: 'private'` à la création ; corbeille
   `_trash/` exclue du dépôt. Seuls les exemples `libraries/examples/` sont
   publics.
5. **Moteur local.** Aucune IA externe requise pour chercher, classer ou
   comprendre.

## Arborescence

```
libraries/
  _trash/                      # suppression = déplacement ici (corbeille)
  examples/science/ ...        # exemples publics (structure, sans savoir inventé)
  <id>/
    library.json               # métadonnées (propriétaire, domaines, notes, contradictions)
    sources.json               # références (A-E : confiance de la source)
    curriculum.json            # étapes d'apprentissage (niveau, sujets)
    competencies.json          # compétences + preuves + historique d'états
    knowledge/<fichiers>.json  # connaissances déclarées (avec provenance)
    documents/<fichiers>.json  # documents stockés, JAMAIS exécutés
    exercises/<fichiers>.json  # exercices (question, attendu, indices)
    journal/events.ndjson      # journal local de la bibliothèque
```

## États et confiance

- **États de connaissance** : `UNKNOWN, DISCOVERED, LEARNING, UNDERSTOOD, REQUIRES_REVIEW`.
- **États de compétence** : `UNKNOWN, LEARNING, PRACTICED, PARTIALLY_MASTERED, MASTERED, REQUIRES_REVIEW` — jamais `MASTERED` automatiquement.
- **Niveaux de confiance d'une source** : `A` (référence officielle) à `E` (non
  vérifiée). La provenance de chaque connaissance cite la source utilisée.

## Contradictions

Les contradictions entre connaissances sont **signalées et conservées** :
`knowledge_a`, `knowledge_b`, statut `OPEN` puis `RESOLVED` après arbitrage du
tuteur. On ne supprime jamais silencieusement un conflit.

## Recherche (niveau 2 — implémenté)

`searchL2(requête, options)` : normalisation accents/casse/ponctuation,
arrêts FR/EN/ES, racinisation, classement pondéré et expliqué (`exact`, `title`,
`tags`, `concepts`, `content`, `notes`, `provenance`), filtres
`library` / `language` / `type` / `status` / `tags` / `provenance` / `limit`.
Résultats multilingues. Disponible en CLI (`library search`), API
(`GET /api/libraries/search`) et console web (sélecteurs Langue / Type,
score + cause).

## Import / Export (`aigg-library` v1)

- `importAnalyse(bundle)` : analyse sans rien écrire (id proposé, existence, comptages).
- `importActivate(bundle, identity, confirmed)` : remplace une bibliothèque
  existante seulement avec `confirmed=true`. Les compétences importées ne
  changent d'état que si l'export l'avait déjà prouvé (jamais d'auto-`MASTERED`).

## Usage

CLI (voir aussi [[Référence-CLI]]) :

```
AIgg.cmd library list
AIgg.cmd library create Mathématiques --domain=maths --private
AIgg.cmd library source-add <id> <titre> --trust=A --type=PDF --url=...
AIgg.cmd library knowledge-add <id> <contenu> --source=<sourceId>
AIgg.cmd library competence-add <id> <nom>
AIgg.cmd library contradiction-add <id> <a> <b>
AIgg.cmd library search <requête>
AIgg.cmd library remove <id>     # → _trash (corbeille)
```

Console web : onglet **« Bibliothèques »** (liste, détail, création privée,
recherche) + API `/api/libraries*`.

## Exemples publics

`libraries/examples/science/` et `libraries/examples/programming/` montrent
**la structure** (sources, curriculum, compétences) mais **aucune connaissance
pré-remplie** : aucun savoir inventé n'est livré. Le tuteur construit son propre
contenu.