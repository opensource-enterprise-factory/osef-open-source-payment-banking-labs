# COSS-20261229-05 — KCB / Pesapal : prise de participation finalisée

**Statut :** brouillon revue | **Priorité :** P1 | annonce 22/12/2026 ; vérification 29/12/2026.

## Faits et sources primaires
[Communiqué KCB Group du 22/12/2026](https://kcbgroup.com/download/eyJpdiI6Ik45M256T1hla2o4dS9ld0hEKzVURkE9PSIsInZhbHVlIjoiMmpaa1RkZEdCWFRMbkFsZzhHVlhtUElsMnpSUnV0ZnV1eDhhemVPbzM3UWVHb2dQbHFCVmVEaDJXQW83bklPeURzSFkzanp1T0FiZFhtNHhpM2lZUTFJUkViazMzY3JqNE5qN1dXYW1FTXM9IiwibWFjIjoiNmRiNDA1YmE3OGVhYWY1M2JjN2IyMmZlYzU3ZWFiZTY3Mzk4M2YzZjY2NjMwM2IwMzkyNWY2YmQ5ZTkzYzljMyIsInRhZyI6IiJ9?signature=85876e5aa9a5f8af42c07c4fc3a04aa37cd4ec98ceb241a0bdfbc80828934722) : finalisation d'une participation après autorisations ; Pesapal sert les commerçants dans cinq pays (Kenya, Ouganda, Tanzanie, Rwanda, Zambie). Montant et pourcentage non confirmés dans le communiqué. Aucune licence open source Pesapal ni architecture interne vérifiée ; signal de marché, pas une acquisition COSS avérée.

## Impact et opportunité OSEF
Banques acquéreuses, PSP, commerçants UEMOA/CEMAC : modernisation des flux marchands. ADVISE : cartographie, risques, rapprochement ; BUILD : orchestration et simulateurs ; OPERATE : disponibilité, maintenance et fraude. Candidats : Hyperswitch Apache-2.0, TigerBeetle et Tazama (licences par version à vérifier). Faisabilité haute sur transactions fictives ; PCI, confidentialité, réglementation, idempotence. Partenaires candidats : communautés Hyperswitch/Tazama, intégrateurs, pas KCB/Pesapal présumés partenaires. Rattacher aux offres Finance existantes sans nouveau SKU.

## Lab / Meetup / contribution
Étendre [Financial DevSecOps #38](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/38) et [rapprochement #35](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/35). Trois jours-ingénieur : simulateur marchand, paiements/réversals fictifs, rapprochement et alertes ; critères : aucun doublon comptable, rapprochement explicable, traces et rollback. Meetup 60 min « Merchant Payment Reliability », DSI/monétique. Contribution possible aux tests de connecteurs génériques, aucun accès aux systèmes de Pesapal. Préserver [TigerBeetle #167](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/167) sans modification.

## Validation / limites
Revue documentaire au 29/12/2026 ; aucun essai, contrat, partenariat, prix, conformité ou résultat de production confirmé. Les actions, responsables-types et délais sont des propositions. Pas de nouveau SKU ; réutiliser les offres référencées après validation. Aucune prise de contact ni soumission upstream.
