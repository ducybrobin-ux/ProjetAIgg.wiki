# Référence CLI

Lanceur officiel : **`AIgg.cmd`** (cmd et PowerShell, indépendant de la
politique d'exécution Windows). Équivalent facultatif : `AIgg.ps1` (bloqué si
la politique est `Restricted`).

## Cycle de vie

| Commande | Rôle |
|---|---|
| `.\AIgg.cmd birth` | Naissance interactive (nom, tuteur, e-mail, informations facultatives) |
| `.\AIgg.cmd status` | État complet : identité, capacités, permissions, sens, outils, mémoire, âge |
| `.\AIgg.cmd wake` / `sleep` | Veille / réveil |
| `.\AIgg.cmd backup` | Sauvegarde avec manifeste dans `backups/` |
| `.\AIgg.cmd migrate <dest>` | Copie portable (continuité de l'AIgg_ID) |
| `.\AIgg.cmd berceau [set <taille>|check|level]` | Quota d'espace (1 Go par défaut) : statut, `set` change l'allocation (ex. 2G), `check` mesure et demande si à l'étroit, `level` nomme l'habitation selon le quota (v0.3.12, `level` en v0.3.13) — les seuils sont prédictifs, jamais une obligation (v0.3.14) |
| `.\AIgg.cmd health` | Santé du système : les 14 points du plan (état, niveau, espace, bibliothèques, outils, compétences, permissions, sens, tâches, erreurs récentes, sauvegardes) — v0.3.13 |
| `.\AIgg.cmd conscience [status\|sync\|moi\|files]` | Couche de synthèse fonctionnelle de soi (v0.4.0) : `sync` (re)génère `AIgg/Conscience/` (19 fichiers, dont `Moi.json`), `moi` affiche la synthèse, `files` liste les sections, défaut = état du dossier. Chaque section cite ses `SOURCES`, jamais une 2e base ; `Conscience/` est privé et ignoré par Git |
| `.\AIgg.cmd relations [list\|add\|trust\|log\|rm\|restore]` | Relations natives (v0.4.1) : source privée `relations/relations.ndjson` ; catégories Tuteur/TuteurIgg/AmiHumain/AmiIgg/Parent/Autres ; confiance explicite progressive traçable (0→3, `trust` = +1), une relation entre tuteurs ne crée jamais automatiquement de confiance entre AIgg ; Parent = filiation structurelle jamais propriété ; archivage réversible |
| `.\AIgg.cmd interests [list\|add\|intensify\|log\|rm\|restore\|priorities]` | Intérêts (v0.4.2) : priorités internes (APPRENDRE, COMPRENDRE, INTEGRITE, EXPLORER, COMMUNIQUER, COMPETENCES, OBJECTIFS) + centres d'intérêt natifs, source privée `interests/interests.ndjson` ; intensité explicite progressive traçable (0→3, plafond 3, `intensify` = +1, TRANSACTIONS) ; jamais de contournement des permissions (capacité ≠ permission), aucune reproduction ni action externe automatique ; archivage réversible ; `priorities` liste les priorités et la règle |
| `.\AIgg.cmd competences [tree\|branches\|levels\|check\|propose\|honor\|log\|status]` | Arbre compétences/badges (v0.4.3) : source privée `competences/badges.ndjson` ; 8 branches minimales (SOCLE, INFORMATIQUE, RAISONNEMENT, DEVELOPPEMENT, RECHERCHE, COMMUNICATION-SENS, SOCIAL, OUTILS) — 84 compétences ; niveaux 0→6 (inconnu → transmettre/construire), prérequis non contournables ; **badge jamais automatique** (preuve + validation explicite du tuteur requises), capacité ≠ permission ; `propose` trace une proposition d'apprentissage, `honor` n'attribue un badge que sur validation explicite, `check` calcule PRÊT/OBSTACLES |
| `.\AIgg.cmd descendance [list\|propose\|consent\|authorize\|refuse\|check\|compat\|log\|rm\|restore\|status]` | Descendance / procréation — **socle** (v0.4.4) : source privée `descendance/descendances.ndjson` ; nouvelle identité **jamais une copie** ; héritage **jamais automatique** des secrets privés, permissions et accès aux outils ; **accord explicite des deux AIgg** (`consent`, dissocié par partie) + **autorisation des deux tuteurs** (`authorize`, subordonnée aux accords) ; refus tracé bloquant, archivage réversible ; besoins/intérêts = `compat` **signal uniquement**, jamais un déclenchement ; statuts PROPOSED→CONSENTED→AUTHORIZED/REFUSED ; **état maximal AUTORISÉ, aucune création réelle** en socle |
| `.\AIgg.cmd cognition "question" [--perceive]` | Cognition / orchestration cognitive — **socle** (v0.5.0) + **perception outils** (v0.5.1) : rappel mémoire score ≥ 0.6 jamais d'invention, rappel bibliothèque titre exact ou score ≥ 12, manque diagnostiqué + plan 3 étapes + stratégie web/ia/email/gmail/notebook, outils candidats = installed && authorized (capacité ≠ permission) ; besoin QUESTION via needs.js (« apprends-moi X ») ; journal COGNITION_* ; **`--perceive`** exécute réellement le Web multi-sources quand web est utilisable et autorisé (`perceive()` : search/read, maxSources 3, concordance ≥ 2 mots → haute 0.8/moyenne 0.5/faible 0.3, échec honnête `PAS_DE_REPONSE_FIABLE`, jamais une vérité automatique) ; **IA externe JAMAIS automatique** (outil `ia` à sollicitation explicite) |
| `.\AIgg.cmd tests` | Auto-diagnostics (297 vérifications en v0.5.1) |
| `.\AIgg.cmd docs-check` | Audit des docs (versions, compteurs) — lecture seule |

## Conversation et mémoire

| Commande | Rôle |
|---|---|
| `.\AIgg.cmd learn` | Apprentissage guidé (« apprends que X → confirmation ») |
| `.\AIgg.cmd learn python` | Charge le preset de connaissances Python (27 connaissances, idempotent) |
| `.\AIgg.cmd learn culture` | Charge le preset de culture du tuteur, inspiré d'ARTE (27 connaissances vérifiées, idempotent) |
| `.\AIgg.cmd review` | Révision des acquis — sec (`propose`) ; `review apply [--days=N] [--plan]` applique (+ demande `PLANIFICATION`) ; `review --replay` = boucle journal→mémoire |
| `.\AIgg.cmd needs` | Liste des demandes d'AIgg (besoins) |
| `.\AIgg.cmd talk <texte>` | Conversation one-shot persistée |
| `.\AIgg.cmd messages [answer <id> <rép>]` | Liste des demandes en attente / répondre au tuteur |

## Outils — flux d'acquisition

BESOIN → RECHERCHE → PROPOSITION → AUTORISATION → TEST → INSTALLATION → UTILISATION.

| Commande | Rôle |
|---|---|
| `.\AIgg.cmd discover` | Outils découverts (registre) |
| `.\AIgg.cmd propose <outil>` | Proposer l'acquisition d'un outil |
| `.\AIgg.cmd authorize <outil>` | Autoriser (action du tuteur) |
| `.\AIgg.cmd install <outil>` | Installer et acquérir la capacité |
| `.\AIgg.cmd test <outil>` | Test réel (PASS / FAIL / BLOCKED / NOT_TESTED) |
| `.\AIgg.cmd revoke <outil>` | Révoquer (permission + capacité) |

## Outils installés

| Commande | Rôle |
|---|---|
| `.\AIgg.cmd web-read <url>` | Lire une page web (via le contrat, outil `web`) |
| `.\AIgg.cmd web-search <q>` | Recherche web (DuckDuckGo sans clé par défaut) |
| `.\AIgg.cmd notebook-add <question> [hypothèse]` | Ajouter une expérience au carnet |
| `.\AIgg.cmd notebook-del <id>` | Supprimer une expérience du carnet |
| `.\AIgg.cmd avatar [état]` | Générer la représentation SVG (déterministe, sans secret) ; avec un état (BORN/AWAKE/…) : variante de celui-ci + anneau de couleur d'état |
| `.\AIgg.cmd appearance status` | État de l'apparence (version, couleur d'état, champs) |
| `.\AIgg.cmd appearance set <clé>=<valeur> ...` | Modifier l'apparence (COLORS, `state.<ÉTAT>.bg`…, font, notes) — action du tuteur journalisée |
| `.\AIgg.cmd appearance reset` | Réinitialiser l'apparence (journalisé `APPEARANCE_RESET`) |
| `.\AIgg.cmd appearance suggest` / `apply` | Proposition → application contrôlée |
| `.\AIgg.cmd appearance drop` | Abandonner la proposition |
| `.\AIgg.cmd appearance avatar [état]` | Régénérer l'avatar pour un état donné |
| `.\AIgg.cmd email status` | Config SMTP + outbox (outil `email`) |
| `.\AIgg.cmd email send --to=<dest> --subject=<s> --body=<b> [--host=.. --port=..]` | Envoyer un e-mail (via le contrat, outil `email`) — nécessite `authorize email` + `install email` |
| `.\AIgg.cmd email log` | Journal `outbox/` (SENT / FAILED) |

## Connecteur Gmail

`.\AIgg.cmd gmail <sous-commande>` (token + scopes dans le coffre, classe
`--password=` ou `AIGG_VAULT_PASSWORD`) :

| Commande | Rôle |
|---|---|
| `gmail status` | État (base API, scopes présents, opérations possibles) |
| `gmail list [--max=<n>]` | Métadonnées des messages (scope `gmail.metadata`) |
| `gmail read --id=<id> [--format=metadata\|full]` | Lire un message (corps complet : `gmail.readonly`) |
| `gmail send --to=<dest> --from=<exp> --subject=<s> --body=<b>` | Envoyer (scope `gmail.send`), tracé `outbox/` |

Préparation (par le tuteur) : projet Google Cloud + OAuth2, puis
`vault put gmail.access_token "<token>"` et `vault put gmail.scopes "[…]"` ;
reste à autoriser/installer l'outil (`authorize gmail`, `install gmail`).

## Coffre-fort (vault)

`.\AIgg.cmd vault <sous-commande> [--password=...]` (ou variable d'environnement `AIGG_VAULT_PASSWORD`) :

| Commande | Rôle |
|---|---|
| `vault init` | Créer le coffre (`vault/vault.json`, chiffré AES-256-GCM) |
| `vault put <clé> <valeur>` | Stocker un secret (mot de passe, token OAuth…) |
| `vault get <clé>` | Récupérer un secret (nécessite le bon mot de passe) |
| `vault list` | Lister les clés (sans les valeurs) |
| `vault rm <clé>` | Supprimer une clé |
| `vault wipe` | Détruire tout le coffre (destructif) |
| `vault status` | État du coffre (format, version, chiffrement, hors Git) |

Le mot de passe n'est **jamais stocké** : à fournir à chaque commande. Mot de
passe court refusé (min 8 caractères) ; mauvais mot de passe → BLOCKED.

## Bibliothèques de spécialisation

`.\AIgg.cmd library <sous-commande>` :

| Commande | Rôle |
|---|---|
| `library list` | Liste (y compris les exemples publics) |
| `library health` | Dossiers + modèles |
| `library create <nom> --domain=<d> --private` | Créer une bibliothèque |
| `library show <id>` | Afficher les détails |
| `library source-add <id> <titre> --trust=A --type=PDF --url=...` | Ajouter une source |
| `library knowledge-add <id> <contenu> --source=<sourceId>` | Ajouter une connaissance (avec provenance) |
| `library competence-add <id> <nom>` | Ajouter une compétence (jamais MASTERED automatiquement) |
| `library competence-set <id> <comp> MASTERED` | Changer d'état (exige une preuve du tuteur) |
| `library contradiction-add <id> <a> <b>` | Signaler une contradiction |
| `library note-add <id> <texte>` | Annotation du tuteur |
| `library import --file=<fichier> [--confirm]` | Importer (aperçu par défaut, remplace si même id) |
| `library search <requête> [--language=..] [--type=..] [--tags=..] ...` | Recherche niveau 2 multilingue (FR/EN/ES, filtres, score + cause) |
| `library export <id>` | Export au format `aigg-library` v1 |
| `library remove <id>` | Supprimer (→ corbeille `_trash`) |

## Serveur

| Commande | Rôle |
|---|---|
| `.\AIgg.cmd server` | Console du tuteur → http://127.0.0.1:8070/ |

Les commandes inconnues affichent l'aide et une gestion d'erreurs
`PROBLÈME / CAUSE / SOLUTION / ÉTAT`.