# TP11 - Spring Data REST

Ce projet est une démonstration complète de l'utilisation de Spring Data REST, Spring Data JPA, H2 Database, Lombok et DevTools pour exposer automatiquement des entités JPA en tant qu'API RESTful.

## Fonctionnalités principales
- Exposition automatique des entités `Compte` et `Client` via Spring Data REST
- Base de données en mémoire H2 avec console accessible
- Initialisation automatique de données de test
- Projections pour personnaliser les réponses JSON
- Recherche dynamique par type de compte
- Relations entre clients et comptes
- Pagination et tri intégrés

## Lancement
1. Cloner le dépôt
2. Lancer la commande :
   ```bash
   mvn spring-boot:run
   ```
3. Accéder à l'API sur [http://localhost:8082/api](http://localhost:8082/api)
4. Console H2 : [http://localhost:8082/h2-console](http://localhost:8082/h2-console)

## Endpoints principaux
- `/api/comptes` : opérations CRUD sur les comptes
- `/api/clients` : opérations CRUD sur les clients
- `/api/comptes/search/byType?t=EPARGNE` : recherche par type
- Projections : `?projection=solde`, `?projection=mobile`, `?projection=clientDetails`

## Auteur
- Hassane Guedad

