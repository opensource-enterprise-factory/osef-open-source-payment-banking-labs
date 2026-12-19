# OPB-001 — Journal de preuves / Evidence log

**Date de recherche : 2026-11-16 UTC.** Vérification documentaire, non technique. Aucun environnement exécuté ni PR upstream soumise.

| Date (UTC) | Projet | Point vérifié | Source primaire | Constat | Limites |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Apache Fineract | Identité du dépôt et cas d'usage bancaire | https://github.com/apache/fineract | Confirmé | Fonctionnalités propres aux versions à vérifier |
| 2026-11-16 | Apache Fineract | Licence Apache 2.0 | https://github.com/apache/fineract/blob/develop/README.md | Confirmé dans README | Licences de dépendances et distributions à inspecter séparément |
| 2026-11-16 | Apache Fineract | Backend API REST, sans UI intégrée | https://github.com/apache/fineract/blob/develop/README.md | Confirmé | Pas de test API réalisé |
| 2026-11-16 | Apache Fineract | Contribution possible sans être committer; contributions documentaires accueillies | https://github.com/apache/fineract/blob/develop/CONTRIBUTING.md | Confirmé | Contacter la communauté avant une intervention wiki |
| 2026-11-16 | Apache Fineract | PR avec ticket JIRA, conventions et tests; commits signés GPG | https://github.com/apache/fineract/blob/develop/CONTRIBUTING.md | Confirmé | Relire la version courante avant PR |
| 2026-11-16 | Apache Fineract | Consignes d'utilisation de l'IA dans les contributions | https://github.com/apache/fineract/blob/develop/CONTRIBUTING.md | Confirmé | Se référer à la politique ASF actuelle |
| 2026-11-16 | Apache Fineract | Ticket amont simple disponible et non assigné | https://issues.apache.org/jira/projects/FINERACT | **Non confirmé** | Recherche et validation de l'état nécessaires |

## Relecture
- [x] Sources officielles identifiées pour Fineract
- [x] Licence déclarée et règles générales documentées
- [ ] Statut d'une première issue upstream contrôlé
- [ ] Seconde revue humaine indépendante
- [ ] Premier test local exécuté
- [ ] Contribution upstream proposée ou soumise


## Extension du radar Fintech & Monétique — 2026-12-19 UTC

| Projet | Point documentaire | Source primaire | Constat / limite |
|---|---|---|---|
| jPOS | Fonction / licence | https://github.com/jpos/jPOS/blob/main/COPYRIGHT | AGPL-3.0-or-later ; Fonction et licence déclarées ; édition commerciale distincte |
| Moov ISO8583 | Fonction / licence | https://github.com/moov-io/iso8583 | Apache-2.0 ; Bibliothèque, non switch complet |
| Hyperswitch | Fonction / licence | https://github.com/juspay/hyperswitch | Apache-2.0 ; Dépôt principal ; modules et édition cloud distincts |
| TigerBeetle | Fonction / licence | https://github.com/tigerbeetle/tigerbeetle | À vérifier sur tag ; Fonction confirmée, aucune performance testée |
| Formance Ledger | Fonction / licence | https://github.com/formancehq/ledger/blob/main/LICENSE | MIT ; Cœur seulement |
| Mifos Payment Hub EE | Fonction / licence | https://github.com/openMF/mifos-documentation/blob/master/payment-hub-ee/business-overview/README.md | MPL-2.0 déclarée ; Dépôts et modules exacts à qualifier |
| Open Bank Project API | Fonction / licence | https://www.openbankproject.com/licenses/ | AGPL-3.0 ou licence commerciale ; Vérifier version et obligations |
| Rune XSD Importer | Fonction / licence | https://www.finos.org/blog/bridging-xml-standards-executable-models-rune-xsd-importer-contributed-to-finos | À vérifier ; Admission FINOS Labs ; dépôt et version à figer |
| Prowide ISO 20022 | Fonction / licence | https://github.com/prowide/prowide-iso20022 | À vérifier ; Fonction confirmée ; profils locaux distincts |
| Tazama | Fonction / licence | https://www.tazama.org/about/ | À vérifier par module ; Fonction confirmée ; aucun test |
| Jube | Fonction / licence | https://www.jube.io/docs/Concepts/Architecture/index.html | À vérifier ; Fonction déclarée ; édition à contrôler |
| SoftHSM | Fonction / licence | https://www.softhsm.org/ | À vérifier ; Test uniquement ; aucun HSM paiement homologué |
| OpenSanctions Yente | Fonction / licence | https://www.opensanctions.org/docs/opensource/ | MIT pour composants listés ; Données distinctes : https://www.opensanctions.org/docs/commercial/exemption/ |
| OpenEMV emv-utils | Fonction / licence | https://github.com/openemv/emv-utils | À vérifier ; Non terminal certifié |
| Mojaloop | Fonction / licence | https://docs.mojaloop.io/product/features/ml-feature-list.html | À vérifier par composant ; Ne pas assimiler au règlement ou aux rails régionaux |
| Besu | Fonction / licence | https://www.lfdecentralizedtrust.org/projects | Apache-2.0 déclarée ; Version et dépôt à figer |
| jPOS-EE | Licence déclarée | https://github.com/jpos/jPOS-EE | AGPL-3.0 indiquée ; vérifier modules |
| pyiso8583 | Bibliothèque ISO 8583 | https://pypi.org/project/pyiso8583/ | Fonction confirmée, licence à examiner |
| OpenWallet Foundation | ACA-Py et Credo | https://openwallet.foundation/projects/ | Projets identifiés ; licences exactes à vérifier |
| Inji | Identité vérifiable | https://www.mosip.io/inji | Fonction confirmée ; modules à qualifier |
| FINOS | Projets et standard CCC | https://www.finos.org/projects ; https://ccc.finos.org/ | Distinguer spécifications et code |
| QuantLib / ORE / Strata | Finance quantitative et risque | https://www.quantlib.org/ ; https://github.com/OpenSourceRisk/Engine ; https://strata.opengamma.io/introduction/ | Fonction confirmée, versions/licences à vérifier |
| PCI SSC | Approbation des dispositifs PTS | https://www.pcisecuritystandards.org/ | Aucune homologation d'un outil de test déduite |

### Contrôles de cette extension

- 250 entrées de repérage dans le catalogue, une par nom distinct (modules et projets parents distingués), domaines multiples consolidés.
- Relecture documentaire ciblée : les sources non examinées individuellement restent des points de départ. Pas d'audit exhaustif, pas de résultats de tests.
- Les données OpenSanctions et les éditions à licence restrictive ne sont pas assimilées à du logiciel libre.
- Données entièrement fictives, aucun accès à des réseaux de paiement réels, aucune certification revendiquée.
- Revue humaine indépendante et qualification de chaque version encore nécessaires.
