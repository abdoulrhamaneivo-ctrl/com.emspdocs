# EMSP Docs — Vue d’architecture fonctionnelle

> Le schéma ci-dessous décrit les responsabilités visibles et attendues d’une application documentaire web. Il ne présume pas de services externes non confirmés dans le dépôt.

```mermaid
flowchart TB
  USER["Utilisateur"] --> WEB["Interface web"]
  ADMIN["Administrateur"] --> WEB
  WEB --> PHP["Application PHP"]
  PHP --> AUTH["Comptes, sessions et permissions"]
  PHP --> DOC["Dépôt et consultation documentaire"]
  PHP --> MEDIA["Médiathèque et contenus"]
  AUTH --> DB[("Base de données")]
  DOC --> DB
  MEDIA --> DB
  DOC --> STORE["Fichiers documentaires"]
  MEDIA --> STORE
```

## Domaines fonctionnels

- Gestion des comptes, connexion et vérification d’adresse e-mail.
- Dépôt, consultation et téléchargement des documents.
- Organisation des ressources documentaires et de la médiathèque.
- Gestion de contenus institutionnels.
- Fonctions d’administration.

## Points de vigilance

- Vérifier l’identité et les droits d’accès à chaque téléchargement.
- Valider les types, tailles et contenus des fichiers téléversés.
- Stocker les fichiers dans un emplacement non exécutable.
- Protéger les sessions et les formulaires contre les attaques courantes.
- Éviter d’exposer les erreurs techniques et les chemins internes.
- Utiliser HTTPS et des secrets fournis par l’environnement.

## Démonstration recommandée

1. Présenter la bibliothèque documentaire.
2. Montrer une recherche ou une navigation par catégorie.
3. Présenter le parcours de connexion avec un compte de démonstration.
4. Montrer le dépôt et le téléchargement d’un document fictif.
5. Expliquer les règles de droits d’accès et la protection des documents.

Les captures doivent provenir de l’application réellement déployée et ne doivent contenir aucun document confidentiel.
