# AIgg — au-delà du chatbot

**AIgg** est l'incubateur d'un petit être numérique (l'« œuf ») : identité,
mémoire, journal, capacités, permissions, besoins, apparence et outils.
Il est indépendant de toute IA externe obligatoire : **Node.js natif uniquement**
(`http`, `fs`, `crypto`, `readline`), aucune dépendance npm.

> L'expérience : un être volontairement limité à ses débuts, mais capable de
> grandir sous le contrôle d'un **tuteur** (moindre privilège).

## État actuel

- Version : **0.3.7** · suite de tests : **180 PASS / 0 FAIL** (le 2026-09-11).
- Dépôt public : https://github.com/ducybrobin-ux/ProjetAIgg
- Releases : v0.1.0 (socle), v0.1.1 (bibliothèques), v0.1.2 (naissance réparée), v0.1.3 (carnet révocable), v0.2.0 (recherche N2 + sens réels + docs-check), v0.2.1 (import BOM + retrait dossier privé), v0.2.2 (installation portable), v0.3.0 (envoi e-mail SMTP natif), v0.3.1 (coffre-fort local chiffré), v0.3.2 (connecteur Gmail à scopes minimaux), v0.3.3 (apparence avancée : états visuels + avatar vivant), v0.3.4 (communication proactive : conversation persistée, questions au tuteur), v0.3.5 (presets de connaissances : AIgg connaît déjà Python), v0.3.6 (apprentissage continu : relecture au réveil, révision des acquis, boucle journal→mémoire), v0.3.7 (culture du tuteur : preset `culture` inspiré d'ARTE).

Voir [[État-du-projet]].

## Fonctionnalités clés

- **Naissance interactive** : nom, tuteur, acte de naissance, identité UUID immuable.
- **Mémoire** en 4 familles (autobiographique, connaissances, relationnelle, procédurale), corrigeable.
- **Journal** d'événements NDJSON.
- **État interne** : 8 états (BORN → STOPPED), veille / réveil, âge.
- **Sens** : détection réelle de la machine — écran, clavier, fichiers, horloge,
  réseau, et sonde micro / camera / haut-parleurs (DISPONIBLE / AUTORISE / ACTIF,
  jamais d'état inventé).
- **Capacités et permissions** : moindre privilège, tout est bloqué par défaut.
- **Contrat Commun** : toute action passe par IDENTIFIER → CAPACITÉ → PERMISSION → EXÉCUTER → JOURNALISER → RETOURNER → MÉMORISER.
- **Conversation honnête** : « Je ne sais pas encore faire cela. » + cycle d'apprentissage « apprends que X → confirmation ».
- **Besoins** : AIgg peut demander de l'aide au tuteur (visible dans la console).
- **Apparence** : proposition → validation → application → journalisation ; le HTML est le corps visible.
- **Apparence avancée** : états visuels complets (8 couleurs d'état `STATE_COLORS` contrôlées par le tuteur) et **avatar vivant** (variantes par état : yeux, bouche, anneau de couleur d'état) ; CLI `appearance`.
- **Communication proactive** : conversation **persistée** (`core/conversation.ndjson`), questions ouvertes du tuteur (état `WAITING` réel), proactivité honnête au réveil (digest uniquement si des demandes attendent).
- **Presets de connaissances** : AIgg **connaît déjà Python** (`learn python` — 27 connaissances fondamentales) et **a la culture du tuteur** (`learn culture` — 27 connaissances vérifiées inspirées d'ARTE : chaîne, Europe, art, cinéma, idées, sciences) ; la conversation **relit sa mémoire** (`KNOWLEDGE_RECALL`) et répond tant qu'elle ressemble à une connaissance — sans invention.
- **Apprentissage continu** : au réveil, AIgg relit sa mémoire ; `review` révise les acquis (marques `LAST_REVIEW`), et la **boucle journal→mémoire** reconstitue en mémoire les acquisitions validées absentes (suppressions tuteur respectées).
- **Outils** : `web` (lecture + recherche), `notebook` (carnet de laboratoire), `avatar` (SVG déterministe, sans secret), `email` (envoi SMTP natif, outbox tracé).
- **Coffre-fort local (`vault`)** : secrets (tokens OAuth, mots de passe) chiffrés en AES-256-GCM + scrypt, `vault/` hors Git, mot de passe jamais stocké.
- **Connecteur Gmail (`gmail`)** : API Gmail v1 à scopes minimaux, token + scopes dans le coffre, envoi tracé, bloqué par défaut.
- **Bibliothèques de spécialisation** : environnement d'apprentissage
  structuré, privé par défaut, avec recherche **niveau 2 multilingue**
  (FR/EN/ES) et import/export via CLI.
- **Console du tuteur** : interface web locale (http://127.0.0.1:8070/).
- **Sauvegardes et migration** portables (continuité de l'AIgg_ID).

## Premiers pas

1. Installe un Node.js ≥ 18 (aucune dépendance npm).
2. Lance `.\AIgg.cmd birth` dans le dossier `AIgg/` — réponds aux questions.
3. Puis `.\AIgg.cmd status`, `.\AIgg.cmd server` (console web), `.\AIgg.cmd tests`.

Détails : [[Démarrage-rapide]] et [[Référence-CLI]].

## Principes non négociables

- **Jamais de secrets dans le public** : identité, mémoire, journal, sauvegardes,
  bibliothèques privées et clés restent hors du dépôt Git.
- **Aucune fonction n'est déclarée terminée sans test réel** (PASS).
- **Un outil externe n'est jamais le cerveau d'AIgg** : facultatif, révocable, permissionné.

Voir [[Sécurité-et-vie-privée]].

## Sommaire du wiki

- [[État-du-projet]] — implémenté / partiel / prévu / bloqué, preuves par les tests.
- [[Démarrage-rapide]] — installation et lancement.
- [[Référence-CLI]] — toutes les commandes.
- [[Architecture]] — modules, contrat commun, états, outils.
- [[Outils]] — web, notebook, avatar, email, flux d'acquisition.
- [[Bibliothèques-de-spécialisation]] — environs d'apprentissage structurés.
- [[Sécurité-et-vie-privée]] — moindre privilège et frontière tuteur / AIgg.
- [[Feuille-de-route]] — prochain travail et évolutions prévues.
- [[Journal-des-versions]] — changelog v0.1.0 → v0.3.7.