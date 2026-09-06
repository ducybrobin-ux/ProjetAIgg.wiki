# Développement

Guide pour reprendre ou étendre le projet sans la conversation d'origine.
À lire aussi : [[Architecture]], [[État-du-projet]], [[Outils]],
[[Sécurité-et-vie-privée]], [[Journal-des-versions]].

## Principe directeur

**NE RIEN INVENTER.** Vérifier l'état réel. Réparer avant d'ajouter. Toute
fonction annoncée doit être testée réellement (PASS / FAIL / BLOCKED /
NOT_TESTED). Les exigences détaillées sont dans le « Prompt Maître » (ressource
d'information du tuteur, consultée — pas un cahier à intégrer d'office).

## Conventions

- Code et messages internes en français ; sorties « library » (API, données)
  en anglais ; messages destinés à l'utilisateur en français.
- JSON jolifié en écriture atomique (`util.writeJson` : `.tmp` + rename).
- Journal : NDJSON, une clé par événement, pas de doublon.
- Ajouts de fonctionnalités : documenter dans `CHANGELOG.md` et `STATE.md`
  AVANT de considérer le travail terminé.
- Tout fichier privé par défaut ; tout ce qui part dans Git est du public
  (vérifier `git status` avant de pousser).

## Ajouter un outil

1. Créer `tools/<nom>/manifest.json` avec les champs attendus :
   `name, title, version, category, need, capability, description,
   needs_permissions, interactions, risks, independence,
   requires_external_ai, reversibility`.
2. Créer `tools/<nom>/<nom>.js` exportant une ou plusieurs fonctions + un
   `runTest()` réel (test local sans réseau par défaut).
3. `AIgg.cmd discover` → `propose <nom>` → `authorize <nom>` → `install <nom>`
   (acquiert la capacité) → `test <nom>`.
4. Documenter l'outil dans `docs/TOOLS.md`.
5. **Ne jamais** mettre de clé/token partagé ; `providers.json` est exclu.

## Ajouter un test réel

Dans `tests/run-tests.js` : créer une section numérotée et un `report(...)`
avec un critère observable. Marquer `PASS` uniquement si vérifié, `FAIL` si
l'échec est réel, `BLOCKED` si obstacle environnemental (réseau absent,
politique système…). Ne jamais écrire `PASS` parce que le code « semble »
correct.

## Bibliothèque de spécialisation (rappel de conception)

- Une bibliothèque appartient au **tuteur**, est **privée par défaut**, et
  n'est ni la mémoire ni le cerveau d'AIgg.
- Ne pas confondre SOURCE / DOCUMENT / CONNAISSANCE / COMPÉTENCE ; conserver
  la provenance de chaque connaissance.
- **Jamais** `MASTERED` automatiquement (preuve du tuteur requise) ; **jamais**
  d'exécution d'un document ou code importé.
- `TEST_LIBRARIES` couvre le cycle de vie, la provenance, l'interdiction
  d'auto-`MASTERED`, les contradictions, l'export/import, la corbeille.

## Checklist « fin de tâche »

- [ ] `.\AIgg.cmd tests` → PASS au moins aussi bon qu'avant
- [ ] smoke réel de l'API (navette HTTP)
- [ ] `docs/STATE.md` reflète l'état réel
- [ ] `docs/CHANGELOG.md` documente la modification
- [ ] aucun secret / mail réel dans l'index Git