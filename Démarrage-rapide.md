# Démarrage rapide

## Prérequis

- **Node.js ≥ 18** (aucune dépendance npm).
- Windows : la politique PowerShell peut être `Restricted` — on utilise
  toujours le lanceur `AIgg.cmd` (fonctionne dans cmd et PowerShell).
- Linux/macOS : `node AIgg.js <commande>` fonctionne de la même façon.

## Installation

```powershell
# Télécharge la dernière release (ou clone le dépôt)
# https://github.com/ducybrobin-ux/ProjetAIgg/releases
# Décompresse le fichier (ex. dans G:\ProjetAIgg-0.2.0\), puis :
cd AIgg
```

## Naissance interactive

La première commande lance la naissance : nom de l'AIgg, tuteur, e-mail du
tuteur (facultatif : autres informations). L'acte de naissance et l'identité
(UUID) sont écrits dans `core/` (privé).

```powershell
.\AIgg.cmd birth
```

Ou simplement `.\AIgg.cmd` sans arguments sur une installation fraîche.

## État et console

```powershell
.\AIgg.cmd status          # identité, état, capacités, permissions, sens
.\AIgg.cmd server          # console du tuteur → http://127.0.0.1:8070/
.\AIgg.cmd tests           # auto-diagnostics (122 vérifications, PASS/FAIL réels)
.\AIgg.cmd docs-check      # audit des docs (versions, compteurs) — lecture seule
```

La console web s'ouvre dans le navigateur sur `http://127.0.0.1:8070/`
(serveur local uniquement, jamais exposé au réseau).

> Si `.\AIgg.ps1` est bloqué par la politique d'exécution Windows, c'est
> attendu : utilise `AIgg.cmd`.

## Premier tour d'essai

```powershell
.\AIgg.cmd status                    # qui suis-je ?
.\AIgg.cmd learn                     # apprentissage guidé
.\AIgg.cmd notebook-add "Bien formuler une hypothèse" "Ne pas utiliser absolu"
.\AIgg.cmd library list              # bibliothèques (y compris les exemples publics)
.\AIgg.cmd web-read https://example.com
```

Voir [[Référence-CLI]] pour la liste complète et [[Outils]] pour le détail des outils.