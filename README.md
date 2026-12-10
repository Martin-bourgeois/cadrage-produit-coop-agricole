# Cadrage produit : app de collecte et de paiement pour coopératives agricoles

Ce dépôt montre **comment je cadre un produit numérique avant d'écrire la première ligne de code** : vision, utilisateurs, backlog priorisé, MVP, risques, organisation des sprints et indicateurs de succès.

Le cas est un exemple réaliste mais **fictif** : une coopérative de producteurs de maïs et de soja au Bénin veut enregistrer les collectes sur le terrain, même sans réseau, et payer ses producteurs par mobile money. Il ne reprend aucune donnée de client.

Le MVP décrit ici est implémenté dans trois dépôts de démonstration :

| Brique | Dépôt | Stack |
|---|---|---|
| Application terrain (agents de collecte) | [flutter-coop-agricole](https://github.com/Martin-bourgeois/flutter-coop-agricole) | Flutter |
| API de portefeuille et grand livre | [nestjs-wallet-api](https://github.com/Martin-bourgeois/nestjs-wallet-api) | NestJS, PostgreSQL |
| Back-office web (trésorier de la coopérative) | [react-wallet-dashboard](https://github.com/Martin-bourgeois/react-wallet-dashboard) | React, TypeScript |
| Encaissement mobile money / carte | [laravel-fedapay-demo](https://github.com/Martin-bourgeois/laravel-fedapay-demo) | Laravel, FedaPay |

## Sommaire

1. [Vision et objectifs](docs/01-vision-objectifs.md)
2. [Utilisateurs et personas](docs/02-personas.md)
3. [Backlog priorisé et critères d'acceptation](docs/03-backlog.md)
4. [Périmètre du MVP et feuille de route](docs/04-mvp-roadmap.md)
5. [Registre des risques](docs/05-risques.md)
6. [Organisation : sprints, rituels, définition de « terminé »](docs/06-organisation.md)
7. [Indicateurs de succès](docs/07-indicateurs.md)
8. [Architecture cible](docs/08-architecture.md)

## Ma façon de travailler, en bref

- **Partir du terrain** : qui utilise l'outil, où, avec quel téléphone et quelle connexion.
- **Découper petit** : chaque story apporte une valeur testable par l'utilisateur.
- **Traiter l'argent sérieusement** : idempotence, grand livre, traçabilité, rapprochement.
- **Rendre les risques visibles tôt** plutôt que les découvrir en production.
- **Mesurer** : un produit est réussi quand il est utilisé, pas quand il est livré.

## Auteur

**Martin Gandigbe** : chef de projet, Product Manager et développeur full stack (Laravel, NestJS, React, Flutter), basé à Cotonou. Je pilote aujourd'hui un portefeuille électronique pour les filières agricoles et des plateformes numériques pour des institutions. Disponible en freelance, à distance.
[LinkedIn](https://www.linkedin.com/in/martin-gandigbe)

Contenu sous licence [CC BY 4.0](LICENSE).
