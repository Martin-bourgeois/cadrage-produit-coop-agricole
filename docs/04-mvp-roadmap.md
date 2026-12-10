# 4. Périmètre du MVP et feuille de route

## MVP : « une collecte saisie au village est payée sans ressaisie »

Stories retenues : **A1, A2, A3, A4, B1, B2, B3, C2, C3** (≈ 41 points).
Équipe type : 1 développeur mobile, 1 développeur back-end, 1 chef de projet / PO à temps partiel.
Vélocité estimée : ~14 points par sprint de 2 semaines → **3 sprints**, plus 1 sprint de pilote.

```mermaid
gantt
    title Feuille de route (exemple)
    dateFormat  YYYY-MM-DD
    section Cadrage
    Ateliers terrain, maquettes        :done,   c1, 2027-01-04, 10d
    section MVP
    Sprint 1 – producteurs, saisie hors ligne :s1, 2027-01-18, 14d
    Sprint 2 – synchronisation, paiements     :s2, after s1, 14d
    Sprint 3 – back-office, rapprochement     :s3, after s2, 14d
    section Pilote
    Pilote avec 3 agents, 1 village           :p1, after s3, 21d
    section Version 1
    SMS, paiement en lot, tableau de bord     :v1, after p1, 28d
```

## Critères de sortie du pilote

- ≥ 90 % des collectes du village pilote saisies dans l'app.
- 0 double paiement, 0 écart non expliqué au rapprochement.
- Délai médian de paiement ≤ 48 h.
- Retour qualitatif des agents : « plus rapide que le cahier ».

## Après le MVP

1. Reçus SMS (B4), paiement en lot (B5), tableau de bord (C1).
2. Carte producteur QR (A6).
3. Étude d'opportunité : avances sur récolte avec un partenaire financier.
