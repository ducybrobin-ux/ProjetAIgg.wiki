# Journal des versions

Format : `[version] date — type : description`.

## v0.5.1 — 2026-09-13
**Ajout : la PERCEPTION outils — auto-perception Web multi-sources réellement exécutée et comparée, concordance, jamais IA externe automatique**

- **`perceive()` (async)** dans `src/cognition.js` : l'orchestrateur **exécute**
  réellement l'outil Web multi-sources via le **Contrat Commun**
  (`contract.executeTool`, jamais contourné) — uniquement quand la stratégie a
  choisi `web` (question factuelle) et que web est utilisable (installé ET autorisé).
- **`perceptionQuery()`** : question transformée en requête (ponctuation retirée).
- **Recherche + lecture multi-sources** : `search` / `read`, `maxSources` 3,
  `readTimeout` 10 s.
- **`concordance()`** : deux sources s'accordent si ≥ 2 mots de contenu partagés →
  haute (0.8) / moyenne (0.5) / faible (0.3) — jamais d'invention.
- Succès → `J_AI_TROUVE` + provenance ; échec honnête → `PAS_DE_REPONSE_FIABLE`
  (« je ne sais pas encore ») ; sans outil web → travail cognitif inchangé.
- Rappel systématique : « une information trouvée sur le Web n'est jamais une
  vérité automatique ». **IA externe JAMAIS automatique** (l'outil `ia` reste à
  sollicitation explicite du tuteur).
- **Tunnel conversation** : `talk.respond` (wrapper synchrone, moteur interne
  `_respond` async) auto-perçoit quand web est le meilleur outil → intent
  `PERCEPTION`, `cognition.perception` exposé ; `/api/talk` envoie le résultat ;
  CLI `AIgg.cmd cognition "..." --perceive`.
- Tests : **297 PASS / 0 FAIL** (7 nouveaux autonettoyants §37, tout injecté,
  aucun réseau réel).

## v0.5.0 — 2026-09-13
**Ajout : le SOCLE de la Cognition / orchestration cognitive — rappel mémoire/bibliothèque, diagnostic du manque, plan, capacité jamais une permission**

- Module `src/cognition.js` : l'orchestration est du **code** (11 états :
  `RAPPEL_MÉMOIRE`→`JE_SAIS`, `RAPPEL_BIBLIOTHEQUE`→`J_AI_TROUVE`,
  `UNKNOWN`→`JE_PEUX_CHERCHER` / `JE_N_AI_PAS_OUTIL_PERMISSION`,
  `J_AI_BESOIN_DE_PRECISION`, etc.).
- **Rappel mémoire `recall()`** : score ≥ 0.6 et ≥ 2 mots, **jamais d'invention**.
- **Rappel bibliothèque** : titre exact ou score ≥ 12 (`MIN_LIBRARY_SCORE`).
- **Manque diagnostiqué et journalisé** : `missing` + plan en 3 étapes + sources.
- **Outils candidats `catalogTools()` = installed && authorized** — **aucun outil
  exécuté**, capacité ≠ permission, jamais de contournement de `contract.js`.
- **Besoin `QUESTION`** posé via `needs.js` quand l'apprentissage est ouvert
  (« apprends-moi X ») ; réponse traitée.
- **Activités console réelles** (jamais fictives) ; stratégie ordonnée
  `web → ia → email → gmail → notebook` ; journal `COGNITION_*`
  (MEMORY_HIT, LIBRARY_HIT, UNKNOWN, AMBIGUOUS).
- **Tunnel conversation** : le fallback de `talk.js` → orchestration ; le champ
  `.cognition` est exposé (`cognitiveResult` : workId, status, intent, confiance,
  activités, sources, plan, manque, besoin, stratégie, candidats) ;
  `/api/talk` renvoie aussi `cognition`.
- CLI : `AIgg.cmd cognition "question"` + aide FR ; `AIgg.cmd` sans argument
  lance désormais le serveur web (http://127.0.0.1:8070/).
- **IA externe (Web/IA) = v0.5.1** : perception des outils multi-sources, jamais
  le cerveau (outil facultatif, révocable, permissionné).
- Tests : **290 PASS / 0 FAIL** (8 nouveaux autonettoyants §36).

## v0.4.4 — 2026-09-12
**Ajout : le SOCLE de la Descendance / procréation — filiation, consentement et autorisation explicites, héritage jamais automatique**

- Module `src/descendance.js` : le socle est du **code** ; source d'état privée
  **`descendance/descendances.ndjson`** (ignorée par Git, comme `core/`,
  `memory/`, `relations/`, `interests/`, `competences/`).
- **Capacité avancée, jamais une création réelle** : l'état maximal atteignable
  est `AUTORISÉ` (accord des deux AIgg + autorisation des deux tuteurs).
  Aucune descendance n'est réellement créée en v0.4.4.
- **Nouvelle identité, JAMAIS une copie** (`NOUVELLE_IDENTITE_JAMAIS_COPIE`).
- **Héritage jamais automatique** : `JAMAIS_HERITES` = secrets privés,
  permissions, accès aux outils ; la liste blanche refuse toute catégorie
  interdite.
- **Accord EXPLICITE des DEUX AIgg** (`consent`), dissocié par partie
  (PROPOSEUR/PARTENAIRE) et tracé ; un partenaire inexistant
  (`PRÉSENCE: PROVISOIRE`) ne peut pas consentir — aucune création simulée.
- **Autorisation EXPLICITE des DEUX tuteurs** (`authorize`), subordonnée aux
  accords AIgg ; **refus** tracé et bloquant ; **archivage réversible**.
- **Besoins/centres d'intérêt = signal uniquement** (`compat`) : jamais un
  déclenchement automatique de reproduction.
- Flux `PROPOSED → CONSENTED → AUTHORIZED` (+ `REFUSED`) ; traçabilité de la
  filiation (FID, TRANSACTIONS, journal `DESCENDANCE_*`, souvenir mémoire
  famille `relations`). **Capacité de création NON implémentée**, signalée
  honnêtement dans `Limites.json`.
- CLI : `AIgg.cmd descendance [list|propose|consent|authorize|refuse|check|compat|log|rm|restore|status]`
  + aide FR ; API `GET/POST /api/descendance` + champ `descendance` dans `/api/state`.
- Conscience : `Conscience/Relations.json` (bloc `DESCENDANCE`), `Moi.json` et
  `Limites.json` citent la source native — jamais une 2e base.
- Tests : **282 PASS / 0 FAIL** (14 nouveaux autonettoyants §35).

## v0.4.3 — 2026-09-12
**Ajout : l'Arbre de compétences / badges — branches, niveaux, prérequis, preuves**

- Module `src/badges.js` : l'arbre est du **code** (jamais une 2e base) ;
  source d'état privée **`competences/badges.ndjson`** (ignorée par Git).
- **8 branches minimales** du Prompt Maître : SOCLE, INFORMATIQUE,
  RAISONNEMENT, DÉVELOPPEMENT, RECHERCHE, COMMUNICATION-SENS, SOCIAL,
  OUTILS — **84 compétences**.
- **Niveaux 0→6** : inconnu → découverte → compréhension → pratique → autonome
  sous contrôle → maîtrise → transmettre/construire. **Chaîne** : Connaissance →
  Exercice → Expérience/Test → Résultat → Validation → Badge → Capacité →
  Outil → Nouvelles compétences.
- **Rust structurant sans réécriture** : Rust I → II → III → système/réseau →
  WebAssembly (prérequis enchaînés).
- **PRÉREQUIS non contournables** ; **niveau décroissant refusé**.
- **RÈGLE D'OR** : un badge ne s'obtient **JAMAIS automatiquement** — preuve
  réelle (`PREUVE`) et validation explicite du tuteur (`PAR`) requises, chaque
  badge est tracé (TRANSACTIONS) et journalisé (`BADGE_HONORED`,
  `BADGE_PROPOSED`). **Capacité ≠ permission** : un badge atteste d'une
  compétence, jamais d'une autorisation.
- **Propositions d'apprentissage** tracées (`propose`) : pourquoi, ressources,
  expériences souhaitées.
- CLI : `AIgg.cmd competences [tree|branches|levels|check|propose|honor|log|status]`
  + aide FR ; API `GET/POST /api/competences` + champ `competences` dans `/api/state`.
- Conscience : `Conscience/Competences.json` (`ARBRE_COMPETENCES`, `NIVEAUX`,
  `CHAINE`, `REGLE`, `BADGES`) et `Moi.json` (`badges_natives`,
  `competences_en_proposition`, `COMPETENCES_NATIVES`) citent la source native —
  jamais une 2e base.
- Tests : **268 PASS / 0 FAIL** (14 nouveaux autonettoyants §34).

## v0.4.2 — 2026-09-12
**Ajout : les Intérêts — priorités internes + centres d'intérêt natifs**

- Module `src/interests.js` ; source privée **`interests/interests.ndjson`**
  (ignorée par Git, comme `core/`, `memory/`, `journal/`). La couche Conscience
  reste une synthèse dérivée qui cite cette source.
- **7 priorités internes** : `APPRENDRE`, `COMPRENDRE`, `INTEGRITE` (maintenir
  mon intégrité), `EXPLORER`, `COMMUNIQUER`, `COMPETENCES` (développer des
  compétences), `OBJECTIFS`.
- **Centre d'intérêt** = sujet + priorité + intensité **EXPLICITE,
  PROGRESSIVE et TRACABLE** : 0 non exprimé → 1 intérêt déclaré → 2 intérêt
  approfondi → 3 intérêt engagé, plafond 3 ; chaque action est consignée dans
  `TRANSACTIONS` (`CREATION`, `INTENSITE:N`, `ARCHIVE`, `RESTORE`),
  journalisée (`INTEREST_ADDED` / `INTEREST_INTENSIFIED` / `INTEREST_ARCHIVED`
  / `INTEREST_RESTORED`) et mémorisée (famille `knowledge`).
- **Règle d'or** : les priorités/intérêts ne contournent **jamais** les
  permissions (capacité ≠ permission) et ne peuvent jamais déclencher
  automatiquement une reproduction ni une action externe.
- **Archivage réversible** et tracé.
- CLI : `AIgg.cmd interests [list|add|intensify|log|rm|restore|priorities]` +
  aide FR ; API `GET/POST /api/interests` + champ `interests` dans `/api/state`.
- Conscience : `Conscience/Besoins.json` (`PRIORITES_INTERNES` + `REGLE`),
  `CentresInterets.json` (intérêts natifs + `POIDS_REELS_PAR_DOMAINE`),
  Intentions, Objectifs et `Moi.json` (`BESOINS_ET_CENTRES_D_INTERET`) citent
  la source native — jamais une 2e base.
- Tests : **254 PASS / 0 FAIL** (12 nouveaux autonettoyants §33).

## v0.4.1 — 2026-09-12
**Ajout : la fonction native Relations — confiance explicite, progressive et traçable**

- Module `src/relations.js` ; source privée **`relations/relations.ndjson`**
  (ignorée par Git, comme `core/`, `memory/`, `journal/`). La couche Conscience
  reste une synthèse dérivée qui cite cette source.
- **Catégories** (Prompt Maître) : `Tuteur`, `TuteurIgg` (tuteur d'un autre
  AIgg), `AmiHumain`, `AmiIgg`, `Parent`, `Autres`.
- **CONFIANCE EXPLICITE** : toute relation démarre au niveau 0, jamais
  implicite. **Règle centrale** : une relation entre tuteurs ne crée JAMAIS
  automatiquement une relation de confiance entre AIgg.
- **CONFIANCE PROGRESSIVE et TRACABLE** : `trust` augmente d'exactement 1
  niveau (0 inconnue → 1 connaissance explicite → 2 confiance progressive →
  3 confiance établie), plafond 3 ; chaque action est consignée dans
  `TRANSACTIONS` (CREATION, TRUST:N, ARCHIVE, RESTORE), journalisée
  (RELATION_ADDED / RELATION_TRUST / RELATION_ARCHIVED / RELATION_RESTORED) et
  mémorisée (famille `relations`).
- **Parent = filiation structurelle, jamais une propriété** : la descendance
  porte sa propre identité et n'hérite jamais automatiquement de secrets,
  permissions ni accès aux outils.
- **Archivage réversible** et tracé.
- CLI : `AIgg.cmd relations [list|add|trust|log|rm|restore]` + aide FR ; API
  `GET/POST /api/relations` + champ `relations` dans `/api/state`.
- Conscience : `Conscience/Relations.json` cite la source native
  (tuteur dérivé de `core/identity.json` + relations natives) et expose
  `REVUE`, `PARENT`, `CATEGORIES` ; `Moi.json` → `RELATIONS` à jour.
- Tests : **242 PASS / 0 FAIL** (12 nouveaux autonettoyants §32).

## v0.4.0 — 2026-09-12
**Ajout : la couche Conscience — socle + Moi.json (synthèse fonctionnelle de soi)**

- Module `src/conscience.js` : AIgg se **représente** en lisant ses vraies
  sources (core/identity.json, core/state.json, capabilities, permissions,
  senses, memory/, journal/, libraries/, berceau, toolkit) et génère
  `AIgg/Conscience/` — 19 fichiers dont `Moi.json`, `Relations.json`,
  `Competences.json`, `README.md` et `JournalConscient.ndjson` (append-only).
  Chaque section cite ses `SOURCES` ; **aucune valeur n'est inventée** (ce
  n'est jamais une 2e base de données).
- **Conscience = architecture fonctionnelle**, jamais conscience
  philosophique/biologique ni émotions simulées (`Emotions.json` = marqueur
  d'état réel : BORN, AWAKE, LEARNING, THINKING, WAITING, SLEEPING, PAUSED,
  STOPPED).
- **`Moi.json`** répond aux critères du Prompt Maître : QUI SUIS-JE,
  IDENTIFIANT, TUTEUR, OÙ SUIS-JE, ÉTAT, JE SAIS, JE PEUX, JE NE PEUX PAS,
  LIMITES, J'APPRENDS, BESOINS ET CENTRES D'INTÉRÊT, RELATIONS, OUTILS
  DISPONIBLES ET AUTORITÉ, FAIT RÉCENT, APPRIS, **PROCHAINE ACTION
  AUTORISÉE** (= capacité + permission, jamais une initiative autonome).
- **Limites honnêtes** : méta-modèle des relations natif annoncé pour v0.4.1
  (catégories Tuteur, Tuteurs d'autres AIgg, Amis, Parent — confiance
  explicite/progressive/traçable) ; arbre compétences/badges pour v0.4.3 ;
  chaîne cognitive détaillée annoncée.
- **Vie privée** : `Conscience/` est généré sur la machine et **ignoré par
  Git** (comme `core/`, `memory/`, `journal/`).
- CLI : `AIgg.cmd conscience [status|sync|moi|files]` + aide FR ; API
  `GET /api/conscience` + `POST /api/conscience/sync`.
- Tests : **230 PASS / 0 FAIL** (10 nouveaux autonettoyants §31, génération
  dans un dossier temporaire — jamais dans le dépôt).

## v0.3.7 — 2026-09-11 — la culture du tuteur (preset `culture`, inspiré d'ARTE)

- **Preset `culture` — 27 connaissances vérifiées** dans l'esprit de la ligne
  éditoriale d'ARTE (« la plateforme culturelle européenne ») :
  - **ARTE** : création 1991, premières émissions 30 mai 1992, siège de
    Strasbourg, précurseur « La Sept », Le Dessous des Cartes, Karambolage,
    28 minutes, Tracks ;
  - **Europe** : Charlemagne (800), traité de l'Élysée (1963), traité de Rome
    (1957), Strasbourg ;
  - **Art & cinéma** : Renaissance, Joconde, impressionnisme, Nouvelle Vague,
    Festival de Cannes, documentaire ;
  - **Idées & sciences** : Descartes, Kant, Lumières, Einstein, Galilée,
    Copernic, Gutenberg, hymne européen (Ode à la joie).
- **Relecture enrichie** : mots-outils interrogatifs ajoutés (`quel`, `quelle`,
  `quels`, `quelles`, `combien`, `ce`) — les questions « quel… ? » répondent
  plus justement depuis la mémoire, toujours sans invention (sinon UNKNOWN).
- **CLI** : `AIgg.cmd learn culture` (idempotent comme Python).
- Suite complète : **180 PASS / 0 FAIL** (6 nouveaux autonettoyants :
  `culture_preset_liste`, `culture_preset_load`, `culture_recall_arte`,
  `culture_recall_oeuvre`, `culture_idempotent`, `culture_honnete` — les
  entrées culture pré-existantes du tuteur sont préservées).

## v0.3.6 — 2026-09-10 — apprentissage continu (P1-COM, 2e phase)

- **Module `src/review.js`** — trois mécanismes, uniquement sur données réelles
  (mémoire + journal), aucune invention :
  - **Relecture de la mémoire au réveil** (`relireMemoire`) : à chaque réveil
    (CLI `wake` et `/api/wake`), AIgg re-parcourt ses 4 familles et dresse un
    bilan réel (total, connaissances, acquises, en attente) — lecture seule.
  - **Révision des acquis** (`revisionAcquis`) : les connaissances « validées »
    non relues depuis N jours (7 par défaut) sont marquées
    (`LAST_REVIEW`, `REVISION_COUNT`) ; CLI `review [propose|apply] [--days=N]` ;
    `--plan` demande un rendez-vous de révision au tuteur (besoin
    `PLANIFICATION`, unique tant qu'il est actif). `propose` est sec.
  - **Boucle journal→mémoire** (`journalToMemory`) : relit le journal et
    reconstitue en mémoire les acquisitions validées (`LEARN_VALIDATED` /
    `QUESTION_ANSWERED`) absentes — idempotente et SAUF suppression explicite
    (`MEMORY_DELETE` respectée) ; la suppression via console web journalise
    désormais la question pour honorer ce respect.
- **CLI `wake`** : réveil → relecture de la mémoire + boucle journal→mémoire,
  puis digest proactif honorable (silence si rien en attente).
- **Sûreté** : révision et reconstitution ne modifient jamais une capacité, un
  outil ou une permission ; la boucle ne touche que les connaissances.
- Suite complète : **174 PASS / 0 FAIL** (7 nouveaux autonettoyants :
  `continu_relire`, `continu_revision_propose`, `continu_revision_apply`,
  `continu_revision_idempotente`, `continu_planification`,
  `continu_boucle_restaure`, `continu_boucle_ignore_supprime`).

## v0.3.5 — 2026-09-10 — presets de connaissances (AIgg connaît déjà Python)

- **Presets de connaissances** : module `src/presets.js` — `listPresets()`,
  `loadPreset()`, fiches par domaine dans `src/presets/*.json`, chargement
  **idempotent** (jamais de doublon), tracé `PRESET_LOADED`, entrées source
  `PRESET` (confiance 0.85, statut validé).
- **Preset `python`** : **27 connaissances fondamentales** (blocs par
  indentation, `None`, types, fonctions/paramètres, classes et héritage, GIL,
  slicing, listes/dicts/sets/tuples, décorateurs, générateurs, `dataclass`,
  annotations, `with`/`try`/`assert`, POO, modules, *args/**kwargs, lambda,
  mémoire/GC, exceptions, `fstrings`, PEP 8…).
- **CLI** : `AIgg.cmd learn python` charge le preset (idempotent) ; `learn`
  sans argument reste le mode guidé interactif.
- **Relecture mémoire par la conversation** (`KNOWLEDGE_RECALL`) : quand la
  question du tuteur ressemble à une question mémorisée (≥ 0.6 de mots
  significatifs communs, ≥ 2 mots), AIgg répond depuis sa mémoire — **jamais
  d'invention** : sinon il avoue ignorer.
- Suite complète : **167 PASS / 0 FAIL** (7 nouveaux autonettoyants :
  `presets_liste`, `presets_python_load`, `presets_python_domaine`,
  `presets_python_idempotent`, `presets_inconnu`, `presets_memoire`,
  `presets_journal` — le nettoyage préserve les connaissances pré-existantes
  du tuteur).

## v0.3.4 — 2026-09-10 — communication proactive (P1-COM)

- **Conversation persistée** : module `src/conversation.js` (append/history/
  clear), historique `core/conversation.ndjson` — le fil est conservé entre
  les sessions et rechargé à chaque visite (source de vérité serveur) ; la
  réponse d'AIgg est écrite après la parole du tuteur.
- **Questions ouvertes au tuteur** : « je me demande si X » crée un besoin
  `QUESTION`, passe l'état à `WAITING` ; le tuteur répond dans l'onglet
  Demandes (console web) ou via `messages answer <id> <rép>` (CLI) → réponse
  mémorisée, besoin `FULFILLED`, retour `AWAKE`.
- **Proactivité honnête** : au réveil (`wake`), AIgg n'adresse un message QUE
  si des besoins QUESTION/CONFIRMATION sont réellement en attente
  (`proactiveDigest`) — sinon silence, aucune illusion.
- **État WAITING réel** : déclenché par les besoins ouverts, retour automatique
  à `AWAKE` quand tous sont résolus ; `LEARNING` confirmé par le tuteur → `AWAKE`.
- **Console web** : fil reconstruit depuis le serveur (conversation persistée
  affichée au chargement), badge rouge clignotant sur l'onglet Demandes quand
  des questions attendent, champ de réponse in situ pour chaque demande.
- **CLI** : nouvelles commandes `talk <texte>` (conversation one-shot persistée),
  `messages [answer <id> <rép>]` (liste et réponse aux demandes du tuteur) ;
  `wake` déclenche le digest.
- Suite complète : **160 PASS / 0 FAIL** (18 nouveaux, autonettoyants :
  `conversation_persiste`, `conversation_histoire`, `conversation_reponse_persistee`,
  `conversation_fichier`, `etat_waiting_question`, `question_need_creee`,
  `question_reponse`, `question_need_acheve`, `question_reponse_memorisee`,
  `etat_awake_apres_reponse`, `question_reponse_tracee`, `proactif_silence_sans_attente`,
  `proactif_digest_attente`, `proactif_digest_persiste`, `etat_learning_prop`,
  `etat_waiting_confirmation`, `apprentissage_valide_etat_awake`,
  `apprentissage_memorise`).

## v0.3.3 — 2026-09-07 — apparence avancée (P2-APP)

- **États visuels complets** : `STATE_COLORS` — 8 couleurs d'état
  (BORN/AWAKE/LEARNING/THINKING/WAITING/SLEEPING/PAUSED/STOPPED) contrôlées
  par le tuteur, `appearance.json` version 2, compatibilité avec les fichiers
  v1 (`mergeSchema` migre sans rien perdre).
- **Avatar vivant** : variantes SVG par état (yeux ouverts/fermés/demi,
  bouche, anneau de couleur d'état, `data-state`) — l'avatar reflète l'état.
- **CLI `appearance`** : `status|set|reset|suggest|apply|drop|avatar [état]`
  + aide française complète (`APPEARANCE_HELP_FR`).
- **Console web enrichie** : badge coloré de l'état, 8 sélecteurs de couleurs
  d'état dans l'onglet Apparence, anneau avatar dynamique, variables CSS
  `--ap-state-*`.
- **Routes serveur** : `POST /api/appearance/set` et `/api/appearance/reset` ;
  avatar régénéré après `/api/sleep` et `/api/wake`.
- **Sûreté** : `appearance set` commandé par le tuteur uniquement (journalisé),
  aucun chemin pour AIgg de changer son apparence lui-même ; avatar jamais
  porteur de secret ou d'identifiant.
- Suite complète : **142 PASS / 0 FAIL** (8 nouveaux : `apparence_state_colors`,
  `apparence_state_color`, `apparence_merge_retrocompat`, `apparence_reset`,
  `apparence_reset_journalise`, `avatar_etats_variantes`, `avatar_data_state`,
  `avatar_anneau_couleur`).
- Re-migration portable : **G: en pause** (décision tuteur 2026-09-10) — plus
  aucune re-migration vers G: tant qu'AIgg n'est pas pleinement fonctionnel
  (communication réelle avec le tuteur + apprentissage continu). L'installation
  portable reste figée en v0.3.2.

## v0.3.2 — 2026-09-07 — connecteur Gmail (P2, scopes minimaux)

- **Outil `gmail`** (`tools/gmail/`) : moteur **100 % natif** de l'API Gmail
  v1 — `list` (métadonnées), `read`, `send` — `fetch` Node ≥ 18, aucune
  dépendance npm.
- **Moindre privilège** : scope minimal `gmail.metadata` par défaut ; corps
  complet exige `gmail.readonly`, envoi exige `gmail.send` — tout dépassement
  est refusé explicitement.
- **Secrets dans le coffre** : `gmail.access_token` et `gmail.scopes` rangés
  dans le `vault` (AES-256-GCM, hors Git), mot de passe fourni à chaque
  commande, jamais stocké.
- **Envoi tracé** dans `outbox/` (SENT/FAILED, même dossier que `email`) ;
  chaque action via le Contrat Commun ; bloqué par défaut.
- CLI `AIgg.cmd gmail status|list|read|send` + aide FR ;
  `tools/gmail/config.json` hors Git.
- **Test réel** : API Gmail simulée locale (token Bearer vérifié, refus sans
  scope, coffre temporaire autonettoyé) — suite **134 PASS / 0 FAIL**.
- Re-migration portable : **G: remonté** le 2026-09-07 — v0.3.2 installée,
  suite **134 PASS / 0 FAIL** sur place.
- Limite honnête : l'accès réel exige les identifiants OAuth2 du tuteur
  (projet Google Cloud) rangés dans le coffre.

## v0.3.1 — 2026-09-07 — coffre-fort local chiffré (vault)

- **Coffre-fort local `vault`** : secrets (mot de passe boîte e-mail, tokens
  OAuth des futurs connecteurs) chiffrés en **AES-256-GCM**, clé dérivée par
  **scrypt** (natif, zéro dépendance npm).
- **Mot de passe jamais stocké** : fourni à chaque commande via
  `AIGG_VAULT_PASSWORD` ou `--password=` ; absent de Git, journal, mémoire.
- **`vault/` hors Git** (`.gitignore`) : même chiffré, jamais publié.
- CLI : `AIgg.cmd vault init|put|get|list|rm|wipe|status` (+ aide FR).
- Mot de passe court refusé (min 8), mauvais mot de passe → BLOCKED.
- 9 vérifications VAULT ajoutées (tests autonettoyants) — suite **132 PASS /
  0 FAIL**, docs et état alignés.
- Préparation P2 : les identifiants Google prêts à être rangés dans le coffre
  quand les connecteurs seront implémentés.

## v0.3.0 — 2026-09-07 — outil email (envoi SMTP natif, PHASE 4)

- **Première communication externe réelle** : outil `email`
  (`tools/email/`) — envoi de courrier via SMTP **100 % natif** (RFC 5321,
  EHLO/MAIL/RCPT/DATA/QUIT, dot-stuffing), **aucune dépendance npm**.
- **Test réel** : `runTest()` démarre un serveur SMTP local sur port éphémère,
  envoie un message et vérifie sa réception (autonettoyant) → PASS.
- **Config tutorielle** : `tools/email/config.json` (`host`, `port`, `from`,
  `timeout_ms`) — **hors Git**.
- **Traçabilité** : journal `outbox/` (privé) — chaque envoi avec
  statut SENT / FAILED.
- **CLI** : `email send|status|log` (+ `authorize email`, `install email`) ;
  **API** : `/api/email/send` (POST), `/api/email/log` (GET) via le Contrat
  Commun ; **web** : bouton d'envoi.
- **Moindre privilège** : `email` ajouté aux outils bloqués par défaut ;
  envoi `send_external=false` par défaut ; aucun secret dans Git.
- Suite de tests : **123 PASS / 0 FAIL** (`test_outil_email` ajouté,
  `outils_essentiels` étendu à 4 outils).

## v0.2.2 — 2026-09-06 — installation portable vérifiée

- AIgg installé sur un autre lecteur via `AIgg.cmd migrate` (continuité
  d'identité) ; suite **122 PASS / 0 FAIL** validée sur le lecteur cible.
- §21 des tests ne dépend plus du `README.md` racine du projet (inexistant
  dans une copie portable) — lecture conditionnelle via `fs.existsSync`.

## v0.2.1 — 2026-09-06 — finalisation N2 : import robuste + docs exactes

- **Import CLI** : un BOM UTF-8 éventuel en tête du fichier `--file` est
  ignoré (plus d'échec `JSON.parse` avec un fichier signé Windows/PowerShell).
- Smoke de bout en bout validé : create → search → export → import → remove.
- Cause de classement `notes` ajoutée à `LIBRARIES.md` (§18).
- Suite de tests : **122 PASS / 0 FAIL**.

## v0.2.0 — 2026-09-06 — recherche niveau 2 + sens réels + aide CLI + docs-check

- **Recherche bibliothèque niveau 2** : `searchL2(query, options)` — 
  normalisation accents/casse/ponctuation, arrêts FR/EN/ES, racinisation,
  classement pondéré et expliqué (cause par champ), filtres
  bibliothèque/langue/type/statut/tags/provenance/limit, résultats multilingues.
- **Import réel via CLI** : `library import --file=… [--confirm]` (aperçu par
  défaut), remplacement d'une bibliothèque de même id ; `addKnowledge` /
  `addSource` / `addDocument` enrichis (id stables, TITLE, TAGS, CONCEPTS,
  LANGUAGE), dialectes `aigg-library` v1 acceptés.
- **Sens réels (P9)** : sondes natives sans prérequis (Windows WINMM/WMI,
  Linux ALSA/V4L2), états jamais inventés (sonde bloquée → `UNKNOWN`).
- **Aide CLI `library` en français (P10)** reflétant le code réel.
- **`docs-check` (P11)** : audit lecture seule (versions, compteurs de tests)
  — `AIgg.cmd docs-check`.
- Correction `library.remove()` (journal recréé avant déplacement vers `_trash`).
- Dossier privé tuteur retiré du dépôt public.
- Suite de tests : **122 PASS / 0 FAIL**.

## v0.1.3 — 2026-09-06 — carnet : entrées révocables, autonomie des tests

- Nouvelle interaction `notebook.remove(id)` (suppression d'une expérience,
  données locales uniquement).
- `runTest()` du carnet **autonettoyant** (plus de trace après les tests).
- Test `NOTEBOOK RÉEL` supprime son entrée et vérifie la suppression →
  **94 PASS / 0 FAIL**.
- CLI `notebook-del <id>`, API `POST /api/notebook/remove`, bouton
  **supprimer** dans la console web.
- Purge des données résiduelles de test ; les messages du tuteur sont exclus
  de Git.

## v0.1.2 — 2026-09-06 — correction naissance interactive

- **Naissance interactive réparée depuis la release** : `process.stdin.close
  is not a function` → remplacement par la fermeture stable de l'interface
  `readline` (`rl.close()`).
- Vérifié : naissance de bout en bout en bac à sable, exit 0, état `AWAKE`,
  `status` correct ensuite.
- Suite de tests à 93 PASS / 0 FAIL (le parcours TTY n'est pas couvert par
  `tests/run-tests.js`).

## v0.1.1 — 2026-09-05 — bibliothèques de spécialisation

- Moteur `src/library.js` (100 % natif) : cycle de vie, sources, documents
  (`NEVER_EXECUTED`), connaissances (provenance), compétences (jamais
  `MASTERED` auto), curriculum, exercices, contradictions, annotations,
  journal local, recherche niveau 1, import/export `aigg-library` v1.
- Templates + exemples publics de structure (aucun savoir pré-rempli).
- Privées par défaut (exclues du dépôt).
- CLI `AIgg.cmd library …`, API `/api/libraries*`, onglet web « Bibliothèques ».
- 93 PASS / 0 FAIL (+25 vérifications TEST_LIBRARIES).

## v0.1.0 — 2026-09-05 — socle N0 + corpus du Prompt Maître

- Naissance, identité immuable, tuteur, acte de naissance.
- Mémoire 4 familles, journal NDJSON, sens (3 états), capacités, permissions
  (moindre privilège), veille/réveil/âge, sauvegardes.
- Registre d'outils + Contrat Commun ; outils `web`, `notebook`, `avatar`.
- Console web du tuteur ; 8 états ; conversation honnête ; besoins ; apparence
  contrôlée (HTML = corps visible) ; migration portable ; gestion d'erreurs
  PROBLÈME/CAUSE/SOLUTION/ÉTAT ; licence MIT.
- Tests du corpus : 68 vérifications PASS.

## v0.0.1 — 2026-09-05 — embryon (avant audit)

- Structure du socle, modules de base, tests 37 PASS. Historique remplacé par
  un audit propre (aucune valeur perdue).
## v0.3.8 — 2026-09-11
**Ajout : la culture des arts (preset art, esprit ARTE)**
- 27 connaissances vérifiées d'histoire de l'art européen : gothique, chapelle Sixtine et Cène (Michel-Ange, Vinci), clair-obscur et baroque (Caravage, Rembrandt, Bernin), Siècle d'or néerlandais (Ronde de nuit, Jeune Fille à la perle), Velázquez et le Prado, romantisme (Géricault, Delacroix), Manet, van Gogh, cubisme (Picasso, Braque), Guernica, surréalisme (Dalí, Magritte), abstraction (Kandinsky), Bauhaus, ready-made (Duchamp), photographie, art nouveau, grands musées (Louvre, Orsay, Prado, Offices, Rijksmuseum).
- CLI : AIgg.cmd learn art (idempotent). La relecture mémoire distingue les proches doublons (« qui a peint / où est la Joconde »).
- Tests : 186 PASS / 0 FAIL (6 nouveaux autonettoyants, section 26).

## v0.3.9 — 2026-09-11
**Ajout : la géopolitique par les cartes (preset geo, esprit Le Dessous des Cartes)**
- 27 faits vérifiés de géographie/géopolitique : plus grand pays (Russie), pays le plus peuplé (Inde), ONU et Conseil de sécurité (P5), UE (27), OTAN (32), G20, canal de Suez, détroit de Malacca, Corne de l'Afrique, capitales pièges (Canberra, Brasília, Ottawa, Ankara, Berne, Moscou, Wellington), Everest, mer Morte, plus grand désert (Antarctique), plus longue frontière (Canada-États-Unis), Brexit, Nigeria, Groenland, Route de la soie, menace océanique sur les petits États insulaires — faits objectifs sans parti pris.
- Cohabitation fine des presets : peinture vs capitale ; relectures croisées testées ; hors sujet → UNKNOWN.
- CLI : AIgg.cmd learn geo (idempotent).
- Tests : 192 PASS / 0 FAIL (6 nouveaux autonettoyants, section 27).

## v0.3.10 — 2026-09-11
**Ajout : l'IA externe comme OUTIL, jamais comme cerveau (1er pas EXTAI)**
- Outil ia (tools/ia) : connecteur IA externe compatible chat completions (ex. OpenAI), 100 % natif. CLI ia status|ask ; routes web /api/ia/status et /api/ia/ask.
- Jamais cerveau : réponse marquée source EXTERNAL_IA, avertissement « à vérifier », jamais mémorisée automatiquement ; capacité CONSULTATION.
- Moindre privilège : bloqué par défaut (authorize ia + install ia) ; clé d'API dans le coffre local (vault put ia.api_key), base d'API dans tools/ia/config.json (hors Git) ; sans clé → refus explicite sans réseau.
- Tests : 195 PASS / 0 FAIL (manifeste outil-pas-cerveau, endpoint /v1/chat/completions simulé localement avec Bearer vérifié, refus sans clé).

## v0.3.11 — 2026-09-11
**Amélioration : EXTAI — multi-fournisseurs et traçabilité outbox (outil ia)**
- Multi-fournisseurs : tools/ia/providers.json (hors Git) ajoute des endpoints chat completions (openai par défaut ; ollama local, openrouter, mistral…) ; ia ask --provider=<nom> ; ia status liste fournisseurs/modèles/couverture des clés.
- Clé par fournisseur : vault put ia.api_key.<provider>, sinon clé commune ia.api_key. Aucune clé dans Git, aide, journal, mémoire ni outbox/.
- Traçabilité : chaque demande tracée dans outbox/ (ID, date, fournisseur, modèle, prompt, statut SENT/FAILED, réponse bornée, usage) ; CLI ia log ; API /api/ia/log.
- Sûreté : fournisseur inconnu ou clé absente → refus explicite sans réseau ; toujours source EXTERNAL_IA, jamais mémorisée automatiquement.
- Tests : 198 PASS / 0 FAIL (ia_outbox_tracee, ia_provider_inconnu_refus, ia_log_sans_cle).

## v0.3.14 — 2026-09-11
**Clarification : les seuils d'habitation sont PRÉDICTIFS, jamais une obligation**
- Principe §1 clarifié : franchir (ou approcher) le seuil d'une habitation ne force PAS AIgg à déménager. Les seuils (Graine 100 Mo → Écosystème 250 Go+) indiquent seulement quand un quota plus grand devient pertinent.
- AIgg reste et continue : tant qu'il a encore de l'espace disponible dans son quota, il continue d'acquérir badges, compétences et outils, quelle que soit sa proximité du seuil suivant. Le niveau n'est nommé que par le quota réellement alloué par le tuteur.
- Seul déclencheur : le déménagement n'est jamais automatique — soit le tuteur réalloue un quota plus grand (berceau set), soit AIgg devient à l'étroit (≥ 85 %) et DEMANDE (AGRANDIR).
- Textes alignés : réponse de conversation (LEVEL), statusText(), AIgg.cmd berceau level (champ predictif explicite), aide berceau.
- Tests : 220 PASS / 0 FAIL (2 nouveaux autonettoyants §29 : habitation_predictif_non_obligatoire, habitation_predictif_message).

## v0.3.13 — 2026-09-11
**Ajout : les Habitations (niveaux d'espace) et la Santé du système (§18)**
- Habitations : le quota alloué par le tuteur nomme l'habitation d'AIgg (src/berceau.js) — Graine 100 Mo, Berceau 1 Go, Studio 2 Go, Appartement 5 Go, Maison 10 Go, Atelier 20 Go, Laboratoire 50 Go, Centre 100 Go, Écosystème 250 Go et plus. CLI : AIgg.cmd berceau level ; réponse en conversation (« où habites-tu ? ») → habitations réelle (intent LEVEL).
- Honnêteté absolue : l'équipement listé à chaque niveau est le PLAN du tuteur, jamais annoncé comme acquis (seuls les outils réellement installés le sont) ; plus d'espace ≠ plus intelligent.
- Santé du système : module src/health.js — introspection consolidée réellement mesurée (les 14 points du plan) : état, nom du niveau, espace total/utilisé/libre, bibliothèques présentes, outils présents, compétences acquises/en cours/bloquées, permissions actives, sens disponibles, tâches, erreurs récentes, sauvegardes.
- Accès : CLI health ; API /api/health + champ health dans /api/state ; console web — onglet « Santé » avec carte Habitation et les 14 points.
- Tests : 218 PASS / 0 FAIL (11 nouveaux autonettoyants §29 habitation_* + §30 sante_*).

## v0.3.12 — 2026-09-11
**Ajout : le Berceau — AIgg se connaît en taille et en espace, quota alloué par le tuteur**
- Module src/berceau.js : mesure réelle de soi (poids + fichiers des données vivantes ; exclusions : backups/ = archives de protection, node_modules/, .git/).
- Quota « Berceau » : 1 Go par défaut, persisté dans core/berceau.json (privé). Le tuteur décide toujours : AIgg.cmd berceau set <taille> (ex. 2G, 1500M, 1,5Go) ou AIgg.cmd migrate <dest> (core/berceau.json suit la migration).
- Sonde d'espace libre réelle du disque (fs.statfs, natif) ; indisponible → « inconnu » honnête, jamais un chiffre inventé.
- Seuil tight (≥ 85 % du quota, ou disque trop plein) → besoin AGRANDIR unique « Je suis à l'étroit… peux-tu agrandir mon berceau ou me migrer ? », journalisé BERCEAU_TIGHT, rappelé proactivement au réveil comme une question. Jamais d'action automatique.
- Conversation : « quelle est ta taille ? / ton berceau ? / combien pèses-tu ? » → réponse réelle (intent TAILLE) ; API /api/berceau + champ berceau dans /api/state.
- Tests : 207 PASS / 0 FAIL (9 nouveaux autonettoyants §28 : berceau_mesure, berceau_human, berceau_alloc_defaut, berceau_parse_taille, berceau_statut, berceau_libre, berceau_demande_unique, berceau_conversation, berceau_proactif).
