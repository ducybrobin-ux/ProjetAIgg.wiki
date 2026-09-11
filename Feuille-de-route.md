# Feuille de route

Organisé avec le tuteur (2026-09-06, v0.2.0 publiée). Priorité d'ordre
décroissant ; chaque item garde un critère observable. Une fonction n'est
jamais déclarée terminée sans test réel (PASS).

## Maîtrise de la pile web (tuteur)

- [ ] Consulter la console web http://127.0.0.1:8070/ : onglets Conversation,
      Demandes, Apparence, Bibliothèques (créer une bibliothèque privée,
      ajouter une source + connaissance + compétence, vérifier la recherche) —
      critère : aucune erreur console, données visibles après rechargement.
- [ ] Décider de la prochaine fonctionnalité et le noter avant de commencer.

## Tâches ponctuelles en attente

- [x] **Re-migrer l'installation portable en v0.3.1** : lecteur G: remonté
      (2026-09-07) — migration ok (561 fichiers, continuité AIgg_ID vérifiée),
      suite **132 PASS / 0 FAIL** validée sur place.
- [x] **Re-migrer l'installation portable en v0.3.2** (connecteur Gmail) :
      le 2026-09-07 — migration ok (593 fichiers, AIgg_ID
      `4b2d9d01-…-b316fd6` conservé), suite **134 PASS / 0 FAIL** sur place.
- [ ] **Pause migration G:** (décision tuteur 2026-09-10) : **plus aucune
      re-migration vers G:** tant qu'AIgg n'est pas **pleinement fonctionnel** —
      communication réelle avec le tuteur + apprentissage continu réels.
      L'installation portable G: reste figée en v0.3.2 tant que la condition
      n'est pas remplie.

## Améliorations techniques courtes

- [x] Carnet de laboratoire : `runTest()` et le test nettoyent leurs entrées
      (réglé en v0.1.3).
- [x] Test mémoire : l'entrée `{question:'test', answer:'ok'}` est supprimée à
      la fin (réglé en v0.1.3 ; 0 résidu constaté).
- [x] Aide CLI `library` détaillée en français (`AIgg.cmd library` sans
      argument) → **P10, fait en v0.2.0**.
- [x] Recherche bibliothèque **niveau 2** : multilingue FR/EN/ES, classement
      expliqué, filtres, import réel CLI (P9-P11 + N2, fait en v0.2.0).
- [x] Envoi e-mail SMTP natif (PHASE 4) → **fait en v0.3.0** ; réception IMAP
      et connecteur Gmail restent à faire (MAIL).

## Évolutions prévues par les cahiers (non commencées — on ne prétend pas le contraire)

- [x] **P2 — Connecteur Gmail** (moteur de l'API v1, scopes minimaux, secrets
      dans le coffre) — **fait en v0.3.2** ; OAuth2 réel en attente des
      identifiants Google du tuteur.
- [x] **P2 — Apparence avancée (APP)** — **fait en v0.3.3** : états visuels
      complets (`STATE_COLORS` pour les 8 états), avatar vivant (variantes par
      état + anneau de couleur), CLI `appearance`, console web enrichie.
- [ ] **P1 — Communication proactive (COM)** — **première phase faite en v0.3.4** :
      conversation persistée, questions ouvertes au tuteur (état `WAITING` réel),
      proactivité honnête au réveil (digest). **Presets de connaissances faits en
      v0.3.5** : AIgg connaît déjà Python (`learn python`, 27 connaissances),
      la conversation relit sa mémoire (réponse depuis les acquis, sans invention).
      **Apprentissage continu fait en v0.3.6** : relecture de la mémoire au réveil,
      révision des acquis (`review`, marques `LAST_REVIEW`, besoins de révision),
      boucle journal→mémoire (reconstitution idempotente, suppressions
      respectées). **Preset culture fait en v0.3.7** : AIgg a la culture du
      tuteur (`learn culture` — 27 connaissances vérifiées inspirées d'ARTE).
      Prochaines pistes : autres presets (géopolitique type « Le Dessous des
      Cartes », histoire de l'art) — à discuter avec le tuteur.
- [ ] **P2 — Connecteur Drive / Docs / Sheets** (suite CONN) : mêmes règles
      (scopes minimaux, identifiants dans le coffre `vault`).
- [ ] **P3 — E-mail réception** : lecture Gmail via le connecteur (MAIL,
      PHASE 4) — envoi SMTP déjà livré en v0.3.0.
- [ ] **P4 — IA externe** comme outil facultatif, jamais le cerveau (EXT_AI).
- [ ] Voix (synthèse + reconnaissance), vision (caméra).
- [ ] Hébergement Web et publication contrôlée (PHASE 6-7).
- [ ] `MOURIR` (fin d'instance) : procédure explicite requise.

## Déviations documentées vis-à-vis de l'arborescence cible

- `start/` → remplacé par `AIgg.cmd` / `AIgg.ps1` à la racine de l'incubateur.
- `config/` → les réglages privés (apparence, besoins) vivent dans `core/`.
- `web/` → les fichiers sont sous `web/public/` (index.html, style.css, app.js).

Le statut détaillé est dans [[État-du-projet]].