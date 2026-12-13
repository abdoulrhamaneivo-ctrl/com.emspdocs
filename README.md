# EMSP Docs

**Plateforme documentaire de l’École Multinationale Supérieure des Postes (EMSP).**

EMSP Docs est une application web destinée à centraliser le partage et la consultation de ressources documentaires au sein de l’établissement. Le dépôt contient notamment les espaces d’authentification, de gestion documentaire, de médiathèque et de suivi des contenus.

> Projet institutionnel — dépôt de développement. Les fonctionnalités et procédures décrites doivent être rapprochées de l’environnement réellement déployé avant toute mise en production.

## Fonctionnalités repérées dans le dépôt

- Comptes utilisateurs : inscription, connexion, vérification d’adresse e-mail et réinitialisation du mot de passe.
- Dépôt, consultation, prévisualisation et téléchargement de documents.
- Bibliothèque et médiathèque de ressources.
- Gestion de contenus institutionnels, formations et informations.
- Espace d’administration et journalisation de certaines actions.
- Interface web avec ressources statiques et configuration serveur PHP.

## Technologies et structure

Le dépôt est principalement constitué de PHP, avec Composer pour les dépendances et des ressources front-end.

| Répertoire / fichier | Rôle |
| --- | --- |
| `admin/` | Fonctions d’administration |
| `ajax/` | Points d’entrée asynchrones |
| `assets/` | Ressources front-end |
| `includes/` | Composants et fonctions partagés |
| `tests/` | Tests du projet |
| `composer.json` | Dépendances PHP |
| `.htaccess` | Règles de configuration Apache |

## Installation locale

Prérequis : PHP compatible avec les dépendances du projet, Composer et un serveur web avec les extensions requises.

```bash
git clone https://github.com/abdoulrhamaneivo-ctrl/com.emspdocs.git
cd com.emspdocs
composer install
```

Configure ensuite les variables d’environnement à partir du modèle fourni, puis prépare la base de données selon la configuration de l’application. Ne réutilise jamais des identifiants de production dans un environnement local.

## Configuration et sécurité

- Conserver les secrets dans des variables d’environnement, jamais dans le dépôt.
- Ne pas exposer les répertoires de développement, dépendances ou résultats de tests.
- Vérifier les permissions d’accès aux documents et aux fonctions d’administration.
- Utiliser HTTPS en production et maintenir les dépendances à jour.

## Déploiement

Une note de déploiement est disponible dans [DEPLOYMENT_PROFREEHOST.md](DEPLOYMENT_PROFREEHOST.md). Elle décrit les principaux éléments à transférer et les contrôles fonctionnels à effectuer. Adapter les paramètres à l’hébergeur réellement utilisé.

## Auteur

Projet développé dans le cadre de la digitalisation des services et de l’amélioration des outils numériques de l’EMSP.

**Dépôt :** [abdoulrhamaneivo-ctrl/com.emspdocs](https://github.com/abdoulrhamaneivo-ctrl/com.emspdocs)


## Architecture et démonstration

- [Vue d’architecture et guide de démonstration](docs/ARCHITECTURE_OVERVIEW.md)
