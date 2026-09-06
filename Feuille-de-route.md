# Feuille de route

Organisé avec le tuteur (2026-09-06, v0.1.3 publiée). Priorité d'ordre
décroissant ; chaque item garde un critère observable. Une fonction n'est
jamais déclarée terminée sans test réel (PASS).

## Maîtrise de la pile web (tuteur)

- [ ] Consulter la console web http://127.0.0.1:8070/ : onglets Conversation,
      Demandes, Apparence, Bibliothèques (créer une bibliothèque privée,
      ajouter une source + connaissance + compétence, vérifier la recherche) —
      critère : aucune erreur console, données visibles après rechargement.
- [ ] Décider de la prochaine fonctionnalité et le noter avant de commencer.

## Améliorations techniques courtes

- [x] Carnet de laboratoire : `runTest()` et le test nettoyent leurs entrées
      (réglé en v0.1.3).
- [x] Test mémoire : l'entrée `{question:'test', answer:'ok'}` est supprimée à
      la fin (réglé en v0.1.3 ; 0 résidu constaté).
- [ ] Observer si le mode `library` CLI a besoin d'une aide en français plus
      détaillée (`AIgg.cmd library` sans argument l'affiche déjà).

## Évolutions prévues par les cahiers (non commencées — on ne prétend pas le contraire)

- [ ] Recherche bibliothèque **niveau 2** : import/export réel multi-fournisseur,
      calcul de similarité, multilingue (§18 et §24 du cahier bibliothèque).
- [ ] Communication externe e-mail (PHASE 4 du Prompt Maître).
- [ ] Connecteurs Gmail / Drive / Docs / Sheets (PHASE 4-5).
- [ ] IA externe comme OULE (porté par Connecteurs IA : outil, jamais le cerveau).
- [ ] Voix (synthèse + reconnaissance), vision (caméra).
- [ ] Hébergement Web et publication contrôlée (PHASE 6-7).
- [ ] `MOURIR` (fin d'instance) : procédure explicite requise.

## Déviations documentées vis-à-vis de l'arborescence cible

- `start/` → remplacé par `AIgg.cmd` / `AIgg.ps1` à la racine de l'incubateur.
- `config/` → les réglages privés (apparence, besoins) vivent dans `core/`.
- `web/` → les fichiers sont sous `web/public/` (index.html, style.css, app.js).

Le statut détaillé est dans [[État-du-projet]].