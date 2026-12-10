# 3. Backlog priorisé

Priorisation **MoSCoW** (Must, Should, Could, Won't) et estimation en points (suite de Fibonacci).

## Épopée A : Enregistrer les collectes sur le terrain

| ID | Story | Priorité | Points |
|---|---|---|---|
| A1 | En tant qu'agent, je veux enregistrer un producteur (nom, téléphone, village) pour pouvoir lui attribuer ses livraisons. | Must | 3 |
| A2 | En tant qu'agent, je veux saisir une livraison (produit, poids, prix au kilo) **sans réseau**, pour ne pas bloquer la file d'attente. | Must | 5 |
| A3 | En tant qu'agent, je veux voir le montant calculé avant de valider, pour l'annoncer au producteur. | Must | 2 |
| A4 | En tant qu'agent, je veux que mes saisies partent automatiquement quand le réseau revient. | Must | 8 |
| A5 | En tant qu'agent, je veux corriger une saisie non encore synchronisée. | Should | 3 |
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
| B2 | En tant que système, je veux payer chaque collecte validée sur le portefeuille du producteur, **une seule fois**. | Must | 8 |
| B3 | En tant que trésorière, je veux voir les paiements échoués (solde insuffisant…) et les relancer. | Must | 3 |
| B4 | En tant que productrice, je veux recevoir un SMS avec le détail de ma livraison et du paiement. | Should | 3 |
| B5 | En tant que trésorière, je veux payer en lot toutes les collectes d'une journée. | Could | 5 |

## Épopée C : Piloter

| ID | Story | Priorité | Points |
|---|---|---|---|
| C1 | En tant que directeur, je veux voir volumes collectés, montants dus et payés, par semaine. | Should | 5 |
| C2 | En tant que trésorière, je veux exporter le rapprochement mensuel (collectes ↔ paiements). | Must | 3 |
| C3 | En tant qu'administrateur, je veux gérer les comptes des agents et leurs droits. | Must | 3 |
| C4 | Prévisions de récolte par village. | Won't (cette version) | — |
