# OPB-001 — Matrice comparative / Project matrix

> **Mise à jour : 2026-11-16 UTC.** Apache Fineract : première vérification documentaire effectuée. Les lignes historiques restent conservées ; les compléments du 19 décembre figurent ci-dessous. La matrice ne certifie aucun système bancaire de production.

| Écosystème | Catégorie | Dépôt(s) officiel(s) | Licence vérifiée | Gouvernance | Guide contributeur | Communauté | Vérification | Incertitudes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Apache Fineract** | Core banking, comptes, prêts; backend API REST sans UI intégrée | [apache/fineract](https://github.com/apache/fineract) | Apache License 2.0 ([README](https://github.com/apache/fineract/blob/develop/README.md)) | Projet Apache Software Foundation | [CONTRIBUTING](https://github.com/apache/fineract/blob/develop/CONTRIBUTING.md) : JIRA, PR, tests, commits GPG, politique IA | Mailing-list développeurs et JIRA indiqués dans le README | 2026-11-16 (branche develop) | État des tickets accessibles aux débutants à confirmer; aucune issue upstream sélectionnée |
| Mojaloop | Paiements interopérables | À vérifier | À vérifier | À vérifier | À vérifier | À vérifier | Non vérifié ici | Composants, versions et environnements |
| Mifos | Applications financières | À vérifier | À vérifier | À vérifier | À vérifier | À vérifier | Non vérifié ici | Relation précise avec Fineract |
| FINOS | Fondation de projets financiers | Sélectionner un projet | Selon projet | À vérifier | Selon projet | À vérifier | Non vérifié ici | Ne pas traiter FINOS comme application unique |
| GNU Taler | Paiements numériques | À vérifier | À vérifier | À vérifier | À vérifier | À vérifier | Non vérifié ici | Fonctionnalités et licences par composant |

## Sources et vérifications — Apache Fineract
- [Dépôt / README officiel](https://github.com/apache/fineract) : backend bancaire, communauté, JIRA, architecture et démarrage local.
- [Guide officiel CONTRIBUTING](https://github.com/apache/fineract/blob/develop/CONTRIBUTING.md) : mailing list, contribution non-code, tests, PR, signatures des commits et politique IA.
- [Licence indiquée dans le README](https://github.com/apache/fineract/blob/develop/README.md) : Apache 2.0.
- [Documentation officielle](https://fineract.apache.org/docs/stable/) : à exploiter pour une prochaine vérification des prérequis techniques.

## Consignes
- Toute affirmation ajoutée doit pointer vers une source primaire datée ou consultée à date connue.
- Revalider les exigences de la branche concernée avant toute PR.
- Une tâche « good first issue » ne sera listée que si son statut est vérifié.
- Aucun système, compte, donnée ni paiement réel.


## Compléments de qualification — 2026-12-19 UTC

Lecture documentaire des sources primaires ; **partiellement vérifié** uniquement. Aucun tag/SHA, guide de contribution, test ni validation de conformité ajouté. La licence exacte doit être confirmée sur le tag réellement utilisé. Les lignes Mojaloop et autres références historiques ne constituent pas des doublons de projets : la présente section documente les nouveaux constats datés.

| Projet | Fonction | Source primaire | Licence déclarée / état | Limite |
|---|---|---|---|---|
| jPOS | Monétique ISO8583 | https://github.com/jpos/jPOS/blob/main/COPYRIGHT | AGPL-3.0-or-later | Fonction et licence déclarées ; édition commerciale distincte |
| Moov ISO8583 | Bibliothèque Go ISO8583 | https://github.com/moov-io/iso8583 | Apache-2.0 | Bibliothèque, non switch complet |
| Hyperswitch | Orchestration | https://github.com/juspay/hyperswitch | Apache-2.0 | Dépôt principal ; modules et édition cloud distincts |
| TigerBeetle | Base transactionnelle | https://github.com/tigerbeetle/tigerbeetle | À vérifier sur tag | Fonction confirmée, aucune performance testée |
| Formance Ledger | Ledger programmable | https://github.com/formancehq/ledger/blob/main/LICENSE | MIT | Cœur seulement |
| Mifos Payment Hub EE | Intégration de paiements | https://github.com/openMF/mifos-documentation/blob/master/payment-hub-ee/business-overview/README.md | MPL-2.0 déclarée | Dépôts et modules exacts à qualifier |
| Open Bank Project API | Open banking | https://www.openbankproject.com/licenses/ | AGPL-3.0 ou licence commerciale | Vérifier version et obligations |
| Rune XSD Importer | Transformation de schémas | https://www.finos.org/blog/bridging-xml-standards-executable-models-rune-xsd-importer-contributed-to-finos | À vérifier | Admission FINOS Labs ; dépôt et version à figer |
| Prowide ISO 20022 | Messages ISO 20022 | https://github.com/prowide/prowide-iso20022 | À vérifier | Fonction confirmée ; profils locaux distincts |
| Tazama | Détection fraude | https://www.tazama.org/about/ | À vérifier par module | Fonction confirmée ; aucun test |
| Jube | Monitoring transactionnel | https://www.jube.io/docs/Concepts/Architecture/index.html | À vérifier | Fonction déclarée ; édition à contrôler |
| SoftHSM | PKCS#11 logiciel | https://www.softhsm.org/ | À vérifier | Test uniquement ; aucun HSM paiement homologué |
| OpenSanctions Yente | Recherche et rapprochement | https://www.opensanctions.org/docs/opensource/ | MIT pour composants listés | Données distinctes : https://www.opensanctions.org/docs/commercial/exemption/ |
| OpenEMV emv-utils | Outils EMV | https://github.com/openemv/emv-utils | À vérifier | Non terminal certifié |
| Mojaloop | Paiements interopérables | https://docs.mojaloop.io/product/features/ml-feature-list.html | À vérifier par composant | Ne pas assimiler au règlement ou aux rails régionaux |
| Besu | Client Ethereum | https://www.lfdecentralizedtrust.org/projects | Apache-2.0 déclarée | Version et dépôt à figer |

Les autres entrées du [catalogue](ecosystem-candidates.md) sont des pistes à examiner ; compléter cette matrice par projet après revue de la source primaire. Aucune opportunité upstream n'est revendiquée comme disponible sans vérification de son état.
