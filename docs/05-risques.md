# 5. Registre des risques

Probabilité (P) et impact (I) notés de 1 à 3. Criticité = P × I.

| # | Risque | P | I | Crit. | Réponse | Responsable |
|---|---|---|---|---|---|---|
| R1 | Double paiement lors d'une resynchronisation | 2 | 3 | **6** | Clé d'idempotence = identifiant de la collecte ; tests automatisés du rejeu | Dév. back-end |
| R2 | Perte de saisies (téléphone perdu, batterie) | 2 | 3 | **6** | Synchronisation dès que possible ; indicateur visible « X collectes non envoyées » | Dév. mobile |
| R3 | Faible adoption par les agents | 2 | 3 | **6** | Co-conception sur le terrain, formation courte, pilote avant déploiement | Chef de projet |
| R4 | Solde de la coopérative insuffisant au moment des paiements | 3 | 2 | **6** | Paiement « en échec » relançable, alerte trésorière, prévision des besoins | PO |
| R5 | Indisponibilité de l'opérateur mobile money | 2 | 2 | 4 | Statut « en attente », reprise automatique, communication aux producteurs | Dév. back-end |
| R6 | Fraude sur les pesées | 1 | 3 | 3 | Traçabilité (agent, heure, GPS), contrôles par échantillonnage | Direction |
| R7 | Glissement du périmètre (demandes de crédit, marketplace…) | 2 | 2 | 4 | Hors périmètre écrit et validé ; arbitrage en revue de sprint | Chef de projet |
| R8 | Données personnelles des producteurs | 1 | 3 | 3 | Minimisation, accès par rôle, chiffrement en transit | Dév. back-end |

Le registre est revu à chaque revue de sprint ; un risque dont la criticité atteint 6 est traité en priorité dans le sprint suivant.
