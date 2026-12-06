# Architecture du worker Fixer

Le Fixer est une **bibliothèque Go prototype**, pas un moteur de remédiation autonome déployé. L'exécutable n'affiche que des messages de démarrage, et aucun worker Temporal n'est raccordé.

## Ce que fait la bibliothèque

Pour un dépôt et une vulnérabilité, elle peut cloner le dépôt, appliquer l'un des **deux** patchs de remplacement SQL pris en charge, valider le résultat via une interface de scanner injectée, committer, pousser et ouvrir une pull request ou merge request. Des fournisseurs GitHub et GitLab existent, mais rien ne les raccorde à l'exécution. Les résultats sont `pr_opened` ou `failed_validation`, avec la branche, l'URL de la pull request et des logs.

## Non implémenté

- moteurs de hotfix Terraform, CloudFormation ou Kubernetes et réconciliation de dérive ;
- un scanner embarqué (c'est une interface) ;
- une piste d'audit cryptographique ou une garantie d'idempotence ;
- une intégration KEDA, RBAC ou gestionnaire de secrets (toute affirmation de ce type n'est pas vérifiée).

L'implémentation clone dans des répertoires temporaires : ne supposez pas que les secrets ne touchent jamais le disque.
