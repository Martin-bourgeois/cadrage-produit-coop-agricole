# 3. Backlog priorisé

Priorisation **MoSCoW** (Must, Should, Could, Won't) et estimation en points (suite de Fibonacci).

## Épopée A : Enregistrer les collectes sur le terrain

| ID | Story | Priorité | Points |
|---|---|---|---|
| A1 | En tant qu'agent, je veux enregistrer un producteur (nom, téléphone, village) pour pouvoir lui attribuer ses livraisons. | Must | 3 |
| A2 | En tant qu'agent, je veux saisir une livraison (produit, poids, prix au kilo) **sans réseau**, pour ne pas bloquer la file d'attente. | Must | 5 |
| A3 | En tant qu'agent, je veux voir le montant calculé avant de valider, pour l'annoncer au producteur. | Must | 2 |
| A4 | En tant qu'agent, je veux que mes saisies partent automatiquement quand le réseau revient. | Must | 8 — *livré* : relance toutes les 30 s tant qu'il reste des collectes en attente |
| A5 | En tant qu'agent, je veux corriger une saisie non encore synchronisée. | Should | 3 — *livré* : tap sur une collecte en attente ; une collecte déjà envoyée ne se modifie plus |
| A6 | En tant qu'agent, je veux scanner la carte du producteur (QR) pour éviter les homonymes. | Could | 5 |

### Critères d'acceptation : A2 et A4

```gherkin
Scénario : saisie hors connexion
  Étant donné que le téléphone n'a pas de réseau
  Quand l'agent enregistre 50 kg de maïs à 200 F CFA/kg pour Adjoa
  Alors la collecte est enregistrée localement avec le statut « en attente »
  Et le montant affiché est 10 000 F CFA

Scénario : synchronisation sans double paiement
  Étant donné une collecte « en attente » dont l'envoi a été coupé en cours de route
  Quand le réseau revient et que l'app renvoie la collecte
  Alors le producteur n'est payé qu'une seule fois
  Et la collecte passe au statut « payée »
```

## Épopée B : Payer les producteurs

| ID | Story | Priorité | Points |
|---|---|---|---|
| B1 | En tant que trésorière, je veux approvisionner le portefeuille de la coopérative par mobile money. | Must | 5 |
| B2 | En tant que système, je veux payer chaque collecte validée sur le portefeuille du producteur, **une seule fois**. | Must | 8 — *livré* : clé d'idempotence par collecte, testée en parallèle sur PostgreSQL |
| B3 | En tant que trésorière, je veux voir les paiements échoués (solde insuffisant…) et les relancer. | Must | 3 |
| B4 | En tant que productrice, je veux recevoir un SMS avec le détail de ma livraison et du paiement. | Should | 3 |
| B5 | En tant que trésorière, je veux payer en lot toutes les collectes d'une journée. | Could | 5 |

## Épopée C : Piloter

| ID | Story | Priorité | Points |
|---|---|---|---|
| C1 | En tant que directeur, je veux voir volumes collectés, montants dus et payés, par semaine. | Should | 5 |
| C2 | En tant que trésorière, je veux exporter le rapprochement mensuel (collectes ↔ paiements). | Must | 3 — *livré* : export CSV depuis l'app, séparateur « ; » |
| C3 | En tant qu'administrateur, je veux gérer les comptes des agents et leurs droits. | Must | 3 — *partiel* : clés API par rôle dans l'API (agent, caisse, administrateur) ; pas encore de gestion des comptes dans l'app |
| C4 | Prévisions de récolte par village. | Won't (cette version) | — |

## Épopée D : Contrôler les mouvements d'argent

| ID | Story | Priorité | Points |
|---|---|---|---|
| D1 | En tant que trésorière, je veux qu'un producteur ne puisse recevoir de paiement qu'après vérification de son identité (nom et numéro confirmés). | Must | 5 — *livré* : API, back-office (confirmation du nom), app (contrôle sur place puis confirmation) |
| D2 | En tant que trésorière, je veux un plafond journalier par portefeuille, pour limiter l'effet d'une erreur ou d'une fraude. | Must | 3 — *livré dans l'API* |
| D3 | En tant que trésorière, je veux qu'un paiement qui dépasse le plafond soit refusé avec un motif clair, et non perdu. | Must | 2 — *livré dans l'API* : refus en 422, aucun solde modifié |
| D4 | En tant que directeur, je veux consulter le journal des vérifications et des refus de plafond. | Should | 3 — *livré dans l'API* : `GET /audit` |

Le plafond est appliqué au total des sorties (retraits, transferts et remboursements) du jour, calendrier UTC. Un refus ne modifie aucun solde.

## Épopée E : Rembourser une erreur

| ID | Story | Priorité | Points |
|---|---|---|---|
| E1 | En tant que trésorière, je veux rembourser une collecte payée par erreur, avec une écriture inverse traçable, sans effacer le paiement d'origine. | Must | 5 — *livré* : API et back-office |
| E2 | En tant que système, je veux qu'un remboursement ne dépasse jamais le montant payé et ne soit exécuté qu'une fois, même rejoué. | Must | 3 — *livré dans l'API* |
| E3 | En tant que producteur, je veux que mon relevé affiche le remboursement lié à un paiement. | Should | 2 — *livré* : relevé dans l'app, remboursements inclus |

## Épopée F : Interfaces et design

| ID | Story | Priorité | Points |
|---|---|---|---|
| F1 | En tant qu'agent, je veux me connecter avec une clé remise par la coopérative, et voir clairement quand elle est refusée. | Must | 3 — *livré* : écran de connexion, clé vérifiée auprès de l'API, refus signalé |
| F2 | En tant qu'agent, je veux des écrans lisibles en plein soleil et utilisables d'une seule main, validés sur le terrain. | Should | 5 — *partiel* : thème centralisé dans l'app ; revue des contrastes, des cibles tactiles et test terrain restent à faire |
| F3 | En tant que trésorière, je veux un tableau de bord sobre, dont la mise en page reprend des conventions d'interfaces financières éprouvées. | Should | 5 — *livré* : refonte du dashboard React, inspirée des conventions visuelles de shadcn/ui (sans copie de code) |

Les références de design sont choisies parmi des modèles publiés et cités dans le dépôt, puis adaptés ; aucune maquette n'est générée de zéro sans validation terrain.

