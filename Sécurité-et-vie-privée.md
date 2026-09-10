# Sécurité et vie privée

## Principe absolu : MOINDRE PRIVILÈGE

Par défaut, AIgg ne peut **rien** publier, supprimer, migrer, envoyer ni
accéder arbitrairement aux fichiers. Toute capacité doit être explicitement
autorisée par le tuteur (CLI `authorize` ou console web).

`core/permissions.json` (privé) porte les permissions `scope` :

| Action | Défaut |
|---|---|
| publish | false |
| delete | false |
| migrate | false |
| send_external | false |
| arbitrary_file_access | false |

Tous les outils `tools/*` sont `authorized: false` à la naissance. Le Contrat
Commun (`src/contract.js`) bloque toute exécution sans identité / capacité /
permission : codes `IDENTITY`, `CAPACITY`, `PERMISSION`, `EXECUTION`.

## Jamais de secrets dans le public

Exclus du dépôt Git (`.gitignore`) :

- `AIgg/core/` entier (identité, certificat, état, capacités, permissions, besoins, apparence) ;
- `AIgg/memory/`, `journal/`, `inbox/`, `outbox/`, `backups/`, `notebook/`, `senses/` ;
- bibliothèques privées du tuteur et `libraries/_trash/` (seuls
  `libraries/examples/` sont publics — structure sans savoir pré-rempli) ;
- `tools/*/providers.json` (clés éventuelles) ;
- `tools/email/config.json` (configuration SMTP du tuteur — espace privé) ;
- `tools/gmail/config.json` (base d'API surchargable — espace privé) ;
- `web/public/avatar.svg` (artefact généré localement) ;
- « `vault/` » (coffre-fort local — même chiffré, il n'est jamais publié) ;
- `.env`, clés, certificats.

Règles :
- aucun mot de passe / token / clé privée dans Git, HTML, JS public, journal,
  mémoire, prompt, README public ;
- l'e-mail du tuteur n'apparaît que dans `core/identity.json` (exclu) ;
- l'outil `email` ne contient aucun secret : hôte/port/expéditeur dans
  `tools/email/config.json` (hors Git), envoi `send_external=false` par défaut,
  chaque envoi journalisé dans `outbox/` (privé) ;
- test automatisé : avatar et pages publiques vérifiés sans secret.

## Connecteur Gmail — moindre privilège et secrets dans le coffre

- Outil `gmail` : accès via l'API Gmail v1, **scope minimal
  `gmail.metadata`** par défaut ; `read` corps complet exige
  `gmail.readonly`, `send` exige `gmail.send` — tout dépassement est refusé.
- Le `access_token` et les scopes accordés vivent dans le **vault** (clés
  `gmail.access_token`, `gmail.scopes`), jamais dans Git, journal, mémoire
  ou aide CLI.
- Aucun envoi automatique : chaque `send` passe par le Contrat Commun
  (permission + capacité) et est tracé dans `outbox/`.
- Connecteur **révocable** (`revoke gmail`, `vault rm gmail.access_token`).
- Limite honnête : moteur testé contre une API simulée locale ; l'accès réel
  exige les identifiants OAuth2 du tuteur.

## Coffre-fort local (vault)

- Les secrets (tokens OAuth des connecteurs, mots de passe d'une boîte
  e-mail, identifiants applicatifs) vont dans `vault/vault.json`, chiffré en
  **AES-256-GCM** avec clé dérivée par **scrypt** (natif, zéro dépendance).
- Le **mot de passe du coffre n'est jamais stocké** : fourni à chaque commande
  (`AIGG_VAULT_PASSWORD` ou `--password=`) et absent de tout fichier.
- `vault/` est **hors Git** : même chiffré, jamais publié.
- Mot de passe court refusé (min 8) ; mauvais mot de passe → BLOCKED ; si le
  mot de passe est perdu, les secrets sont illisibles (par conception).

## Frontière tuteur / AIgg / outils

- Le tuteur détient l'autorité sur les permissions et peut révoquer à tout
  moment (`revoke`).
- Les outils externes (e-mail, Drive, IA externes…) sont facultatifs,
  révocables, jamais le cerveau obligatoire d'AIgg.
- AIgg ne modifie jamais son apparence silencieusement : toute proposition
  passe par validation du tuteur puis journalisation (`APPEARANCE_*`).
- `appearance set` (CLI) applique directement mais c'est **le tuteur qui
  commande** : l'action est journalisée (`APPEARANCE_SET_BY_TUTOR`) ; AIgg
  n'a aucun chemin pour changer son apparence par lui-même.
- L'avatar reflète l'état (couleur d'anneau, `data-state`) sans jamais
  contenir d'identifiant ni d'e-mail du tuteur (test `avatar_pas_de_secret`).

## Bibliothèques

- Privées par défaut : hors dépôt public (`libraries/*` ignorées par Git, sauf `examples/`).
- Documents importés et code **jamais exécutés** (`NEVER_EXECUTED`).
- Un document n'est jamais une « vérité » automatique ; les contradictions
  restent signalées tant que le tuteur ne les arbitre pas.

## Démarrage sûr et actions dangereuses

- Serveur local sur `127.0.0.1` (pas exposé au réseau).
- Migration : refuse une destination identique ou interne à l'incubateur ;
  copie les données privées vers la destination choisie par le tuteur.
- `MOURIR` (fin d'instance) : **non disponible** ; le mécanisme exigera une
  procédure explicite.
- Suppression de mémoire : réservée au tuteur, journalisée (`MEMORY_DELETE`).