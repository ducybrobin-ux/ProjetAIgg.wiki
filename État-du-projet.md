# État du projet

> Document de **réalité actuelle**, mis à jour à chaque échange de travail.
> Statuts : `IMPLEMENTED` (testé) / `PARTIAL` (partiel) / `PLANNED` (prévu non
> fait) / `BLOCKED` (bloqué). Une fonction n'est jamais déclarée terminée sans
> test réel (PASS).

Dernière mise à jour : 2026-09-11 · CORE_VERSION 0.3.7 · Suite de tests : **180 PASS / 0 FAIL**.

## Socle N0 — grande suite (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Naissance (nom, tuteur, acte) | IMPLEMENTED | TEST_NAISSANCE / TEST_IDENTITE |
| Identité persistante (AIgg_ID immuable) | IMPLEMENTED | TEST_IDENTITE |
| Tuteur (création, permissions, sauvegarde) | IMPLEMENTED | TEST_TUTEUR, CLI + web |
| Mémoire 4 familles + correction | IMPLEMENTED | TEST_MEMOIRE |
| Journal NDJSON (sans clé dupliquée) | IMPLEMENTED | TEST_JOURNAL |
| Capacités (acquis / non acquis) | IMPLEMENTED | TEST_IDENTITE + registres |
| Permissions (moindre privilège, tout bloqué) | IMPLEMENTED | TEST_PERMISSIONS |
| Sens (DISPONIBLE/AUTORISE/ACTIF) — détection réelle | IMPLEMENTED | TEST_SENS |
| Veille / réveil / âge | IMPLEMENTED | TEST_IDENTITE + CLI |
| 8 états (BORN→STOPPED), transition sécurisée | IMPLEMENTED | TEST_IDENTITE (etats_8) |
| Sauvegarde / restauration (manifeste) | IMPLEMENTED | TEST_SAUVEGARDE / TEST_RESTAURATION |
| Interface web (console tuteur) | IMPLEMENTED | TEST_INTERFACE + smoke HTTP |
| Registre d'outils + Contrat Commun | IMPLEMENTED | TEST_PERMISSIONS, TEST_CONTRAT |
| Outils web / notebook / avatar / email | IMPLEMENTED | TEST_OUTILS / TEST_RECHERCHE |

## Corpus du Prompt Maître — 2e descente (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Conversation (zone + moteur honnête) | IMPLEMENTED | TEST_COMMUNICATION + smoke `/api/talk` |
| Cycle d'apprentissage « apprends que X → confirmation » | IMPLEMENTED | TEST_COMMUNICATION |
| Registre de besoins « demander au tuteur » | IMPLEMENTED | TEST_BESOINS + smoke `/api/needs` |
| Apparence contrôlée (proposer→valider→appliquer→journaliser) | IMPLEMENTED | TEST_APPARENCE + smoke |
| Le HTML = corps visible (variables CSS pilotées) | IMPLEMENTED | smoke (style.css / --ap-*) |
| Migration / copie portable (continuité AIgg_ID) | IMPLEMENTED | TEST_MIGRATION |
| Gestion d'erreurs PROBLÈME/CAUSE/SOLUTION/ÉTAT | IMPLEMENTED | CLI `AIgg.js` (web-read, migrate, catch) |
| Tests du corpus (13 tests nommés) | IMPLEMENTED | tests/run-tests.js, 142 vérifications |
| Licence MIT | IMPLEMENTED | LICENSE (racine) + package.json |

## Bibliothèques de spécialisation — cahier appliqué (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Moteur `src/library.js` (100 % natif) | IMPLEMENTED | TEST_LIBRARIES |
| Cycle de vie create / list / update / remove (→ `_trash`) | IMPLEMENTED | TEST_LIBRARIES + CLI + API |
| Source ≠ Document ≠ Connaissance ≠ Compétence | IMPLEMENTED | TEST_LIBRARIES (provenance, NEVER_EXECUTED) |
| Document / code jamais exécuté | IMPLEMENTED | TEST_LIBRARIES (`document_jamais_execute`) |
| Compétence jamais `MASTERED` automatiquement | IMPLEMENTED | TEST_LIBRARIES (`competence_jamais_mastered_auto`) |
| Contradictions signalées (OPEN → RESOLVED) | IMPLEMENTED | TEST_LIBRARIES |
| Annotations du tuteur | IMPLEMENTED | TEST_LIBRARIES |
| Journal local par bibliothèque | IMPLEMENTED | TEST_LIBRARIES |
| Recherche niveaux 1 et 2 (multilingue FR/EN/ES, normalisation, classement expliqué) | IMPLEMENTED | TEST_LIBRARIES (recherche_n2_*) |
| Export / import `aigg-library` v1 (analyse pour confirmer) | IMPLEMENTED | TEST_LIBRARIES |
| Import via CLI (`import --file=… [--confirm]`) | IMPLEMENTED | CLI testé (aperçu par défaut) |
| Privée par défaut (hors dépôt public) | IMPLEMENTED | `.gitignore` (libraries/* sauf examples/) |
| Exemples publics sans savoir inventé | IMPLEMENTED | TEST_LIBRARIES (`exemples_sans_savoir_invente`) |
| API HTTP `/api/libraries*` + onglet web « Bibliothèques » | IMPLEMENTED | smoke HTTP réel (create/source/knowledge/search/export/delete) |
| CLI `AIgg.cmd library …` + aide française | IMPLEMENTED | testé réellement (health/list/search/create/remove/import) |

## Petits travaux P9-P11 (pack du tuteur — testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| P9 — Sondes sens réelles (Windows WINMM/WMI, Linux ALSA/V4L2) | IMPLEMENTED | TEST_SENS (sens_sonde_winmm_honnete, sens_bloque_unknown) |
| P10 — Aide CLI `library` en français reflétant le code réel | IMPLEMENTED | `AIgg.cmd library`, LIBRARIES.md, STATE/CHANGELOG |
| P11 — `docs-check` : audit docs/versions/compteurs, lecture seule | IMPLEMENTED | TEST_DOCS_CHECK (docs_check_ok, docs_check_detecte_divergence) |

## Communication externe — PHASE 4 (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Outil `email` (manifeste + moteur SMTP natif RFC 5321) | IMPLEMENTED | `tools/email/` (manifest.json + email.js) |
| Envoi réel (EHLO/MAIL/RCPT/DATA, dot-stuffing, sans dépendance npm) | IMPLEMENTED | `test_outil_email` (serveur SMTP local, message reçu) |
| Config tutorielle `tools/email/config.json` (hors Git) | IMPLEMENTED | `.gitignore` + test de découverte |
| Traçabilité `outbox/` (SENT/FAILED, privé) | IMPLEMENTED | `email log` / `/api/email/log` |
| CLI `email send/status/log` + aide FR | IMPLEMENTED | `AIgg.cmd email` (testé réellement) |
| API `/api/email/send` (POST) via Contrat Commun | IMPLEMENTED | serveur (route + smoke HTTP réel) |
| Bloqué par défaut (moindre privilège) | IMPLEMENTED | `DEFAULT_TOOLS_BLOCKED` |
| Réception e-mail (IMAP/POP3) | PARTIAL | non encore fait — connecteurs Google (CONN) en cours |

## Coffre-fort local (vault) — secrets chiffrés (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Chiffrement **AES-256-GCM** + KDF **scrypt** (natif, zéro dépendance) | IMPLEMENTED | `src/vault.js` + tests va vault |
| Mot de passe jamais stocké (env `AIGG_VAULT_PASSWORD` / `--password=`) | IMPLEMENTED | TEST_VAULT (secret_jamais_clair) |
| `vault/` hors Git (même chiffré) | IMPLEMENTED | `.gitignore` (`vault/`) + status test |
| CLI `vault init/put/get/list/rm/wipe/status` + aide FR | IMPLEMENTED | testé réellement (init→put→get→rm→wipe) |
| Mot de passe court refusé (min 8), mauvais mdp → BLOCKED | IMPLEMENTED | testé réellement (`sam` refusé) |
| Tests autonettoyants (aucune trace après coup) | IMPLEMENTED | 9 vérifications VAULT |

## Connecteur Gmail (P2) — API Gmail v1 à scopes minimaux (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Outil `gmail` (manifeste + moteur natif) | IMPLEMENTED | `tools/gmail/` (manifest.json + gmail.js) |
| Opérations `list` / `read` / `send` (100 % natif, zéro dépendance npm) | IMPLEMENTED | `test_outil_gmail` (API simulée locale, token Bearer vérifié) |
| Moindre privilège : `gmail.metadata` par défaut, refus sans scope | IMPLEMENTED | `gmail_scope_minimal` |
| Token + scopes dans le coffre (vault), jamais dans Git | IMPLEMENTED | clés `gmail.access_token` / `gmail.scopes` — `.gitignore` |
| CLI `gmail status/list/read/send` + aide FR | IMPLEMENTED | `AIgg.cmd gmail` (testé réellement) |
| Envoi tracé `outbox/` (SENT/FAILED) | IMPLEMENTED | `gmail.js` logRecord |
| Bloqué par défaut, Contrat Commun | IMPLEMENTED | `DEFAULT_TOOLS_BLOCKED` + contract |
| OAuth2 réel (identifiants Google du tuteur) | PARTIAL | en attente — moteur testé contre API simulée locale |

## Apparence avancée (P2-APP) — états visuels + avatar vivant (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| États visuels complets : `STATE_COLORS` (8 états BORN/AWAKE/LEARNING/THINKING/WAITING/SLEEPING/PAUSED/STOPPED) | IMPLEMENTED | `apparence_state_colors` |
| Couleur d'état résolue (`stateColor`, fallback) | IMPLEMENTED | `apparence_state_color` |
| Schéma rétro-compatible (`mergeSchema` complète les fichiers v1) | IMPLEMENTED | `apparence_merge_retrocompat` |
| Reset de l'apparence (journalisé `APPEARANCE_RESET`) | IMPLEMENTED | `apparence_reset`, `apparence_reset_journalise` |
| Avatar vivant : variantes par état (yeux/bouche/anneau couleur) | IMPLEMENTED | `avatar_etats_variantes`, `avatar_data_state`, `avatar_anneau_couleur` |
| CLI `appearance` (status/set/reset/suggest/apply/drop/avatar) | IMPLEMENTED | `AIgg.cmd appearance` (testé) + aide FR |
| Badge coloré par état + 8 sélecteurs d'état dans la console web | IMPLEMENTED | web/public (app.js, index.html, style.css) |
| Avatar régénéré après sleep/wake (web) | IMPLEMENTED | src/server.js (/api/sleep, /api/wake) |
| Sûreté : `appearance set` commandé par le tuteur, jamais par AIgg | IMPLEMENTED | journalisation `APPEARANCE_SET_BY_TUTOR` + docs Sécurité |

## Communication proactive (P1-COM) — première phase (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Conversation persistée (`core/conversation.ndjson`, append/history/clear) | IMPLEMENTED | `conversation_persiste`, `conversation_fichier` |
| Historique rechargé par le serveur (source de vérité, réponse AI écrite après parole tuteur) | IMPLEMENTED | `conversation_histoire`, `conversation_reponse_persistee` |
| Questions ouvertes au tuteur : « je me demande si X » → besoin `QUESTION` + état `WAITING` | IMPLEMENTED | `etat_waiting_question`, `question_need_creee` |
| Réponse du tuteur → mémorisée + besoin `FULFILLED` + retour `AWAKE` | IMPLEMENTED | `question_reponse`, `question_need_acheve`, `question_reponse_memorisee` |
| Proactivité honnête : digest au réveil UNIQUEMENT si des demandes attendent | IMPLEMENTED | `proactif_silence_sans_attente`, `proactif_digest_attente`, `proactif_digest_persiste` |
| État `LEARNING` réel (transition journalisée), confirmation → `AWAKE` | IMPLEMENTED | `etat_learning_prop`, `etat_waiting_confirmation`, `apprentissage_valide_etat_awake` |
| CLI `talk` / `messages [answer]` / `wake` → digest | IMPLEMENTED | `AIgg.cmd talk/messages` (testé) + aide FR |
| Badge clignotant + réponse in situ dans l'onglet Demandes (web) | IMPLEMENTED | web/public (app.js, index.html, style.css) |
| Apprentissage continu (relecture mémoire au réveil, boucle journal→mémoire) | IMPLEMENTED | v0.3.6 (voir section dessous) |

## Presets de connaissances — AIgg connaît déjà Python (v0.3.5, testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Module presets (`src/presets.js` : `listPresets` / `loadPreset`) | IMPLEMENTED | `presets_liste`, `presets_python_load` |
| Chargement idempotent (jamais de doublon, rechargement sûr) | IMPLEMENTED | `presets_python_idempotent` |
| Preset inconnu refusé proprement | IMPLEMENTED | `presets_inconnu` |
| Preset `python` : 27 connaissances fondamentales chargées en mémoire (`PRESET`, confiance 0.85, validées) | IMPLEMENTED | `presets_memoire` (recollect ≥ 10) |
| Tracé `PRESET_LOADED` dans le journal | IMPLEMENTED | `presets_journal` |
| CLI `learn python` (+ `learn` sans argument = mode guidé) | IMPLEMENTED | `AIgg.cmd learn python` (testé réellement, idempotent) |
| Relecture mémoire par la conversation (`KNOWLEDGE_RECALL`) | IMPLEMENTED | réponse réelle : « quel type de null en python ? » → depuis mémoire (testé tuteur) |
| Sûreté : preset = connaissances seulement (jamais une capacité ni un outil) | IMPLEMENTED | source `PRESET`, données hors Git |
| Tests autonettoyants préservant les connaissances pré-existantes | IMPLEMENTED | suite v0.3.5 complète, 167 PASS / 0 FAIL |

## Apprentissage continu (P1-COM, 2e phase) — v0.3.6 (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Module `review.js` (relecture, révision, boucle journal→mémoire) | IMPLEMENTED | `continu_relire`, `continu_revision_*`, `continu_boucle_*` |
| Relecture de la mémoire au réveil (CLI `wake` + `/api/wake`) | IMPLEMENTED | `relireMemoire` (bilan réel, lecture seule) + smoke CLI |
| Révision des acquis — mode `propose` (sec) / `apply` (`LAST_REVIEW`, `REVISION_COUNT`) | IMPLEMENTED | `continu_revision_propose`, `continu_revision_apply` |
| Idempotence de la révision (marge par `--days=N`) | IMPLEMENTED | `continu_revision_idempotente` |
| Demande de révision au tuteur — besoin `PLANIFICATION` unique | IMPLEMENTED | `continu_planification` (1 seul, jamais dupliqué) |
| Boucle journal→mémoire : reconstitution des acquisitions validées absentes | IMPLEMENTED | `continu_boucle_restaure` (1 puis 0 : idempotent) |
| Suppressions explicites du tuteur jamais reconstituées (`MEMORY_DELETE`) | IMPLEMENTED | `continu_boucle_ignore_supprime` |
| CLI `review` (propose/apply/`--days`/`--plan`/`--replay`) | IMPLEMENTED | `AIgg.cmd review` (testé réellement) |
| Sûreté : jamais d'invention, capacités/outils/permissions intouchés | IMPLEMENTED | code + suite 174 PASS / 0 FAIL |

## Culture du tuteur (ARTE) — preset culture — v0.3.7 (testé réellement)

| Composant | Statut | Preuve |
|---|---|---|
| Preset `culture` présent dans `listPresets` | IMPLEMENTED | `culture_preset_liste` |
| Chargement idempotent (0 doublon, rechargement sûr) | IMPLEMENTED | `culture_idempotent` |
| 27 connaissances vérifiées chargées (CULT : ARTE, Europe, art, cinéma, idées, sciences) | IMPLEMENTED | `culture_preset_load` (total=27) |
| Relecture mémoire en conversation : ARTE | IMPLEMENTED | `culture_recall_arte` (KNOWLEDGE_RECALL) |
| Relecture mémoire en conversation : œuvre (Joconde) | IMPLEMENTED | `culture_recall_oeuvre` (réponse depuis mémoire) |
| Honnêteté : question hors culture → UNKNOWN (aucune invention) | IMPLEMENTED | `culture_honnete` |
| Mots-outils interrogatifs enrichis (`quel`/`quelle`/`combien`…) | IMPLEMENTED | relecture « Critique de la raison pure » répond (manuel) |
| CLI `learn culture` | IMPLEMENTED | `AIgg.cmd learn culture` (testé réellement, idempotent) |
| Autonomie : entrées culture réelles préservées par les tests | IMPLEMENTED | `preExisting` snapshot/restore |

## PARTIAL (existe, mais limité / à renforcer)

| Composant | État réel |
|---|---|
| Communication e-mail (Gmail…) | PARTIAL — **envoi SMTP natif fait (v0.3.0)** ; connecteur Gmail fait (moteur, v0.3.2) ; OAuth2 réel en attente ; réception IMAP non faite |
| Recherche Web multi-sources | PARTIAL — DuckDuckGo sans clé implémenté ; Gmail/Drive/Maps non |
| Web `web.search` | PARTIAL — nécessite réseau ; testée réellement (3 résultats) le 2026-09-05 |

## PLANNED (prévu, non fait — on ne prétend pas le contraire)

- Connecteurs Drive / Docs / Sheets (P2 — CONN, suite) à scopes minimaux ;
  réception e-mail Gmail via connecteur (MAIL, PHASE 4). Gmail : moteur fait
  (v0.3.2), OAuth2 réel en attente. Les identifiants Google seront rangés
  dans le **coffre-fort (`vault`)**, jamais dans Git.
- IA externe comme outil (porté par Connecteurs IA : outil, jamais le cerveau).
- Voix (synthèse + reconnaissance), vision (caméra).
- Hébergement Web et publication contrôlée (PHASE 6-7).
- Acquisition autonome d'outils sous contrôle du tuteur (PHASE 8).
- `MOURIR` (fin d'instance) : procédure explicite requise.

## BLOCKED (bloqué — obstacle réel identifié)

| Élément | Cause | Solution |
|---|---|---|
| Exécution de scripts `.ps1` sur la machine du tuteur | Politique PowerShell `Restricted` | Utiliser `AIgg.cmd` |
| Recherche Web hors-ligne | Aucun réseau | Le test passe en `BLOCKED` (jamais `PASS` mensonger) |

Le détail du prochain travail est dans [[Feuille-de-route]].