# COSS-20261229-06 — eTresorNiger : paiements publics

**Statut :** brouillon revue | **Priorité :** P1 | événement 24/12, reportage 28/12/2026 ; vérification 29/12/2026.

## Faits et sources
[ONEP/Le Sahel, 28/12](https://www.lesahel.org/plateforme-etresorniger-la-dgtcp-acheve-la-sensibilisation-de-ses-agents-dans-les-huit-regions-du-niger/) : clôture à Niamey le 24/12 de la campagne de sensibilisation des agents des huit régions. Reportage institutionnel, distinct d'un communiqué direct DGTCP. [Trésor public](https://tresor.ne/), [guide usagers](https://etresor.finances.gouv.ne/guide-client) : sources officielles de service ; la licence, l'architecture et le volume de transactions ne sont pas confirmés. Ce n'est ni un appel d'offres ni une preuve d'usage open source.

## Impact et opportunité OSEF
Trésors publics, régies, banques/PSP francophones : paiement de services publics, quittances, rapprochement et audit. ADVISE : cartographie des flux et exigences ; BUILD : simulateur indépendant, journal et rapprochement ; OPERATE : supervision, qualité et continuité. Faisabilité haute en laboratoire ; risques confidentialité, réglementation, disponibilité, intégration. Outils candidats PostgreSQL, Keycloak, Hyperswitch ; vérifier licences exactes par version. Partenaires potentiels : intégrateurs GovTech et établissements financiers, sans relation confirmée. Rattacher à l'offre de paiement existante.

## Lab / Meetup / contribution
Étendre [rapprochement #35](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/35). Trois jours-ingénieur proposés : facturation fictive → paiement simulé → quittance → journal → réconciliation ; tests de double soumission, annulation, reprise. Critères : chaque règlement est traçable, aucune double comptabilisation, écarts signalés ; pas de connexion à eTresorNiger. Meetup 60 min « Paiements publics et interopérabilité », trésoriers/DSI ; contributions possibles à des tests génériques de standards, après identification du projet amont. Action : cadrer le démonstrateur, vérifier réglementation et éligibilité avant démarche commerciale.

## Validation / limites
Revue documentaire au 29/12/2026 ; aucun essai, contrat, partenariat, prix, conformité ou résultat de production confirmé. Les actions, responsables-types et délais sont des propositions. Pas de nouveau SKU ; réutiliser les offres référencées après validation. Aucune prise de contact ni soumission upstream.
