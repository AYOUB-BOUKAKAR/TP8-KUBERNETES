# TP 8 Kubernetes - CI/CD et GitOps

GL ENSAH, année universitaire 2026-2027. Réalisé par AYOUB BOUKAKAR (GI-3, option GL), encadrante Dr Hayat ROUTAIB.

Un `git push` sur le code de l'API déclenche toute la chaîne :

1. **GitHub Actions** (`.github/workflows/ci.yaml`) lance les tests (`pytest`), construit l'image et la publie sur **GHCR** (`ghcr.io/ayoub-boukakar/ensah-api:<sha du commit>`).
2. Le workflow met à jour le tag dans `ensah-app/values-dev.yaml` et pousse ce commit.
3. **Argo CD** (dans le cluster kind) détecte le changement et synchronise le namespace `dev`.

Git est la seule source de vérité.

## Organisation

| Chemin | Rôle |
|---|---|
| `api/` | Code de l'API Flask, Dockerfile, test `pytest` de `/api/health` |
| `ensah-app/` | Chart Helm (TP 7) avec `values-dev.yaml` et `values-prod.yaml` |
| `.github/workflows/ci.yaml` | Pipeline : test, build, push GHCR, mise à jour du tag |
| `argocd/app-dev.yaml` | Application Argo CD `dev` (synchronisation automatique, prune, selfHeal) |
| `argocd/app-prod.yaml` | Application Argo CD `prod` (synchronisation manuelle, promotion par pull request) |

## Secrets

Les mots de passe PostgreSQL des fichiers de valeurs sont des valeurs de démonstration pour un cluster kind local. Dans un vrai dépôt GitOps public, ils seraient chiffrés (Sealed Secrets, SOPS) ou tirés d'un coffre externe (External Secrets Operator + Vault). Voir la question 3 du compte rendu.
