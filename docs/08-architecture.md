# 8. Architecture cible

```mermaid
flowchart LR
    subgraph Terrain
        A[App Flutter<br/>agents de collecte<br/>stockage local]
    end
    subgraph Siège
        W[Back-office React<br/>trésorière, direction]
    end
    subgraph Serveur
        API[API NestJS<br/>portefeuilles + grand livre]
        DB[(PostgreSQL)]
        PAY[Service d'encaissement<br/>Laravel + FedaPay]
    end
    MM[[Opérateurs mobile money<br/>via FedaPay]]

    A -- "collectes (Idempotency-Key)" --> API
    W -- "consultation, paiements" --> API
    API --> DB
    PAY -- "approvisionnement" --> API
    PAY <-- "paiement / webhook signé" --> MM
```

## Choix structurants

- **Hors connexion d'abord** sur le mobile : la donnée naît sur le téléphone et n'est jamais perdue.
- **Grand livre en partie double** côté API : le solde est toujours recalculable et vérifiable.
- **Idempotence partout où l'argent bouge** : un rejeu ne paie jamais deux fois.
- **Webhooks signés et statut relu chez l'opérateur** : on ne croit jamais une URL de retour.
- **Montants entiers en F CFA** : pas de décimales, pas d'erreurs d'arrondi.
