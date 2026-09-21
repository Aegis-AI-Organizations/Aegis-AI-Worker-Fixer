# 📊 Télémétrie du Worker Fixer

Le Fixer rapporte le cycle de vie de chaque tâche de remédiation. Sa valeur
opérationnelle est un chemin entièrement traçable, d'une vulnérabilité confirmée
jusqu'à un changement généré.

---

## Signaux recommandés

| Signal                       | Objectif                                                  |
| ---------------------------- | ----------------------------------------------------- |
| Id du job de remédiation     | Corréler avec le workflow Temporal                       |
| Id de la vulnérabilité       | Relier la proposition à sa vulnérabilité                 |
| Nom de la règle de remédiation | Quelle règle a produit le patch                       |
| Couche cible                 | `app` / `iac` / `kubernetes`                            |
| Nombre de patchs générés     | Volume de propositions par job                          |
| Résultat de validation       | Le changement généré a-t-il passé la validation locale   |
| Résultat de PR               | Créée / ignorée / échouée, plus classe d'erreur fournisseur |
| Durée                        | Temps entre réception de la tâche et proposition prête   |

---

## Visibilité du scaling (KEDA)

Le pool Fixer scale sur la profondeur de la file de tâches de remédiation et
descend à **0 réplica** au repos. Suivez le retard de file et le temps de
démarrage à froid, pas seulement le nombre de réplicas.

---

## Exigences d'audit

Toute remédiation acceptée doit être traçable depuis l'action utilisateur
déclenchante jusqu'au changement généré et à son statut final. Chaque action
(création de PR, mise à jour de manifeste) est enregistrée avec l'acteur, le
tenant et le contexte de la vulnérabilité.

## Redaction

Ne jamais loguer de tokens de fournisseur Git, d'identités de déploiement,
d'identifiants client ni de données sensibles brutes. Les secrets sont injectés à
l'exécution et jamais écrits sur disque.

---

*Remédiation et Automatisation Aegis AI — 2026*
