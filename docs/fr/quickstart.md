# 🚑 Quickstart : Worker Fixer

Le Worker Fixer est un worker backend en Go piloté par l'`Aegis-AI-Brain` via
Temporal. Il n'est pas appelé directement par les utilisateurs ; ce guide couvre
le développement local et le déploiement.

---

## Prérequis

- Go 1.22+.
- Accès à un frontend Temporal (pour le mode worker).
- Un token de fournisseur Git (GitHub/GitLab) pour la remédiation par PR, injecté
  via des secrets Kubernetes / Infisical — jamais sur disque.

---

## Développement local

```bash
go test ./...
go run ./cmd/fixer
```

Le worker se connecte à Temporal et enregistre ses activités de remédiation.
Sans endpoint Temporal configuré, il s'arrête avec une erreur explicite.

## Build du conteneur

```bash
docker build -t aegis-worker-fixer .
```

## Configuration

| Variable              | Objectif                                                    |
| --------------------- | -------------------------------------------------------- |
| `TEMPORAL_HOST`       | Adresse du frontend Temporal                               |
| `TEMPORAL_NAMESPACE`  | Namespace Temporal                                         |
| `FIXER_TASK_QUEUE`    | File de tâches interrogée par le worker                    |
| `GIT_PROVIDER_TOKEN`  | Token utilisé pour ouvrir les pull requests de remédiation (depuis un secret) |

---

## Ce qu'il fait

À partir d'une vulnérabilité confirmée et de son contexte, le Fixer produit une
**proposition de remédiation** sur trois couches :

- **Logique applicative** — correctifs pour les vulnérabilités web courantes
  (SQLi, XSS).
- **Infrastructure-as-Code** — corrections de mauvaises configurations Terraform /
  CloudFormation.
- **Ressources Kubernetes** — mises à jour de `NetworkPolicy`, `SecurityContext`,
  `PodDisruptionBudget`.

La sortie est de type PR par défaut. Rien n'est appliqué sauf autorisation
explicite du workflow (`allow_patch_apply`, `allow_pr_create`).

---

## Checklist d'implémentation

- Ajouter des tests unitaires pour chaque règle de remédiation.
- Garder la sortie structurée ; retourner des erreurs actionnables au Brain
  plutôt que de paniquer.
- S'assurer que les patchs générés sont cloisonnés au tenant.
- Garder les tokens Git et identités de déploiement hors des patchs et des logs.

---

*Remédiation et Automatisation Aegis AI — 2026*
