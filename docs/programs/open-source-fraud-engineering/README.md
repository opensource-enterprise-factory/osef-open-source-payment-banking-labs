# OSEF — Open Source Fraud Engineering (OSEF)

**Statut : programme proposé et documenté, lancement opérationnel à valider.**
**Périmètre : Afrique francophone, avec veille et contributions upstream internationales.**
**Date de cadrage : 19 novembre 2026.**

## 1. Vision et finalité

Former et mobiliser un collectif d'ingénieurs capables **d'évaluer, déployer en laboratoire, intégrer, tester, sécuriser, exploiter et contribuer** à plusieurs solutions open source de lutte contre la fraude financière. Construire des éléments de preuve reproductibles plutôt que promouvoir un seul moteur.

L'OSEF n'est **pas** un système antifraude de production, une certification de conformité ni une offre commerciale validée.

## 2. Objectifs mesurables — objectifs cibles, non résultats acquis

| Objectif cible | Mesure de succès | Échéance proposée |
|---|---|---|
| Référencer 5 approches principales | Fiches sourcées Tazama, Jube, Ojuri, Flink/Kafka, Fraud Detection Handbook et étude spécifique de Marble source-available | Sprint 1 |
| Obtenir au moins 2 moteurs installés | Logs de déploiement, commits, versions, essais sur transactions fictives | Sprint 2–3 |
| Construire 1 corpus transversal | Jeu de transactions entièrement synthétiques, dictionnaire, oracle de tests et conditions de réutilisation | Sprint 2 |
| Produire 1 comparaison documentée | Métriques précises, ressources, licences, limites, cas d'échec et scripts reproductibles | Sprint 4–6 |
| Démontrer 1 chaîne de partage d'alerte | FRAUD-001/002 validés, adaptation contrôlée et journal d'audit | Sous condition des gates |
| Tenir 2 meetups démonstratifs | Enregistrement/compte rendu autorisé, démos réellement testées et retours | Après validation technique |
| Soumettre au moins 1 contribution upstream | Lien vers issue/PR acceptée ou ouverte, sans présumer du merge | Après revue du mainteneur |

Ces échéances sont un **cadencement suggéré** dépendant de volontaires ; aucune date d'exécution ou affectation n'a été confirmée.

## 3. Six workstreams

| Workstream | Responsabilité | Livrable principal | Référence |
|---|---|---|---|
| **WS1 — Technology Intelligence & Licensing** | Inventaire, licences, dépendances, CVE, maintenance, frontières OSS / source-available | Matrice de licences et fiches d'évaluation | [FRAUD-008 #83](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/83) |
| **WS2 — Detection Engines & ML** | Déployer Tazama/Jube/Ojuri, comparer règles, scoring, dérive, faux positifs | Configurations, résultats, hypothèses et limites | [#50](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/50), [#80](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/80), [#81](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/81) |
| **WS3 — Performance, Reliability & SRE** | Charge reproductible, p50/p95/p99, mémoire, disponibilité, panne et replay | Rapport comparatif sans extrapolation production | [#80](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/80), [#82](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/82) |
| **WS4 — Interoperability & Fraud Intelligence** | Contrats de signaux minimisés, mapping, politiques de partage, dédoublonnage | Schémas, adaptateurs, traces et tests d'isolement | [#43](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/43), [#63](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/63) |
| **WS5 — Investigation & Case Management** | Cas d'investigation, traçabilité, corrections de faux positifs, revue humaine | Scénarios et matrice d'accès, sans sanction automatique | [#63](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/63) |
| **WS6 — Community, Learning & Upstream** | Meetups, onboarding, guides lab, contribution upstream | Supports, enregistrements autorisés, PR et rétrospectives | [Catalogue](../../strategy/OPEN-SOURCE-FRAUD-ENGINEERING-CATALOGUE.md) |

## 4. Programme technique et technologies

| Produit / approche | Rôle | Modalités de qualification |
|---|---|---|
| **Tazama** | Pipeline de surveillance, règles, résultats, modules d'investigation | Installer Core puis caractériser précisément API, licences par composant, ressources et résultats |
| **Jube** | Plateforme de surveillance et workflow AML/fraude | Vérifier licence **AGPLv3**, interfaces et possibilité de reproduire le même corpus |
| **Ojuri** | Piste ML, scoring et investigation annoncés par son dépôt | Vérifier licence **MIT**, maturité, interfaces, dépendances, dérive et transparence du scoring |
| **Apache Kafka + Flink** | Construire un pipeline de règles événementielles | Évaluer exploitation, latence, idempotence, fenêtres et reprise ; **pas un moteur antifraude clé en main** |
| **Fraud Detection Handbook** | Matériel pédagogique et protocole ML | Vérifier licences du code et des jeux de données séparément |
| **Marble** | Comparaison fonctionnelle et étude de licence uniquement | **Elastic License 2.0, source-available, non open source OSI** ; ne pas assimiler à une solution libre exploitable en SaaS |

L'architecture de référence **n'impose pas** l'intégration directe de ces moteurs entre eux : privilégier des **adaptateurs testés** et des schémas OSEF explicitement non officiels.

## 5. Gouvernance proposée pour 20 ingénieurs en soirée/week-end

**Rôles à pourvoir volontairement**, sans désignation automatique : un coordinateur OSEF, un référent par workstream (cumul possible), un relecteur indépendant des résultats, et un point de contact sécurité/licences.

Rythme conseillé : un planning asynchrone hebdomadaire, un créneau de revue technique, un sprint de contribution en week-end, et une démonstration mensuelle uniquement si preuves suffisantes.

**Definition of Ready (DoR)** : source/version/licence renseignées, objectif métier testable, environnement et données fictives définis, budget matériel et risques identifiés.

**Definition of Done (DoD)** : PR relue, README de reproduction, versions figées, tests positifs/négatifs, journaux expurgés, limites consignées, nettoyage, absence de secrets et validation métier/sécurité. Une issue simplement ouverte ne vaut pas un lab validé.

## 6. Séquencement et gates

1. **Gate G0 — Inventaire fiable.** Valider licences, version des sources et contrats de données. Propriétaire : WS1.
2. **Gate G1 — Labs élémentaires reproductibles.** Valider les scénarios FRAUD-001 et le déploiement Tazama FRAUD-002 avec résultats mesurés. Propriétaires : WS2/WS4.
3. **Gate G2 — Corpus commun & mesure.** Corpus synthétique et protocole de benchmark validés ; exécuter Jube/Tazama séparément. Propriétaires : WS2/WS3.
4. **Gate G3 — Interopérabilité.** Confirmer le contrat réel des sorties Tazama/Jube avant mapping ; tests d'isolement, faux positifs et erreurs. Propriétaires : WS4/WS5.
5. **Gate G4 — Contributions et démonstrations.** Revue indépendante, publication de résultats documentés, meetup et remontée upstream éventuelle. Propriétaire : WS6.

**FRAUD-004** garde son périmètre de contribution Tazama existant ; ne pas le remplacer par un nouveau lab.

## 7. Roadmap de référence — 12 semaines relatives

| Semaines | Focus | Gate et livrables attendus |
|---|---|---|
| 1–2 | WS1 : sources, licences, environnement ; générateur et corpus synthétiques | G0 + matrice sourcée |
| 3–4 | FRAUD-001/002 : exécution indépendante, tests, versions et outils | G1 + rapports d'exécution |
| 5–6 | FRAUD-005 : Jube vs Tazama, seuils, métriques et mesures | G2 + benchmark initial |
| 7–8 | FRAUD-006/007 : ML, dérive, Kafka/Flink et fiabilité | Benchmarks complémentaires |
| 9–10 | FRAUD-003 et investigations : corrélation, permissions et dédoublonnage | G3 + scénario de bout en bout |
| 11–12 | Relecture, documentation, rapports et meetups | G4 + bilan et backlog upstream |

Il s'agit d'un **modèle de calendrier**, pas d'une tâche planifiée ni d'un engagement de ressources.

## 8. Risques et garde-fous

- **Données** : seulement des identités `demo-` et opérations synthétiques ; jamais PAN, MSISDN, données KYC ou comptes réels.
- **Fraude suspectée ≠ fraude avérée** : toute investigation et décision reste revue par un humain ; aucune sanction automatisée.
- **Conformité** : cadre local pays par pays, protection des données et secret bancaire à faire analyser avant projet réel.
- **Licences** : les obligations d'AGPLv3, MIT, ELv2 et dépendances sont examinées au regard de l'usage précis, sans avis juridique implicite.
- **Sécurité / fiabilité** : réseau local isolé, aucun service exposé au public, secrets hors GitHub, suppression contrôlée des environnements.
- **Performance** : charges et caractéristiques matérielles publiées ; aucun résultat de VM labo ne justifie une promesse SLA de production.
- **Propriété / gouvernance** : attribution claire des contributions, revues et droits de réutilisation.

## 9. Mesures de pilotage

Données hebdomadaires à **renseigner à partir de preuves**, non inventées : nombre de labs reproductibles, jeux de données validés, % tests réussis, résultats benchmark sourcés, PR relues, issues upstream effectivement ouvertes, contributeurs actifs volontaires, meetups tenus et feedback documenté.

## 10. Références et traçabilité

- [Étude comparative officielle OSEF](../../strategy/OPEN-SOURCE-FRAUD-ENGINEERING-COMPARATIF-2026-11.md)
- [Catalogue existant des labs et meetups](../../strategy/OPEN-SOURCE-FRAUD-ENGINEERING-CATALOGUE.md)
- [Méthodologie de benchmark et schéma de preuve](BENCHMARK-PROTOCOL.md)
- [Backlog et contributions](BACKLOG.md)
- Tazama : https://github.com/tazama-lf/tazama-stack
- Jube : https://github.com/jube-home/aml-fraud-transaction-monitoring
- Ojuri : https://github.com/ojuri-io/ojuri
- Marble : https://github.com/checkmarble/marble
- Apache Flink / Kafka : https://github.com/apache/flink et https://github.com/apache/kafka

**Statut : programme documenté, équipe à mobiliser et jalons à valider.**


---

## 11. Extension fédératrice 2027 — OSEF Financial Crime & Compliance Engineering

Proposition du 30 décembre 2026, rattachée à [#88](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/88). OSEF est le nom du programme; les références historiques restent traçables; les six WS, gates et documents précédents restent applicables. Cette extension ne constitue ni certification ni offre approuvée. Aucun nouveau dépôt, SKU ou ticket de lab créé.

### Six domaines fonctionnels (complémentaires aux WS historiques)

| Domaine | Références existantes | Livrable cible / gate |
|---|---|---|
| Fraud Engineering | #43, #50, #63, #68, #80 | Relais et moteurs reproductibles, revue indépendante |
| AML & CFT | #110, #50, #80 | Scénarios synthétiques, surveillance et triage humain |
| Identity & Screening | #110, #135, #113 | Attestations fictives, screening, homonymes et revue |
| Financial Investigation | #63 | Dossiers, corrélation, accès séparés et preuves |
| AI & Data Engineering | #81, #82 | Corpus versionné, métriques, dérive et reprise |
| Regulatory Engineering | #83, #110, #135 | Matrice exigences/contrôles/preuves par juridiction, revue juridique |

### Registre de reprise (liens relatifs au dépôt)
| Lab | État documentaire | Action et dépendances |
|---|---|---|
| [FRAUD-001 #43](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/43) | Clôturé, T01–T11 rapportés | Reproduire sans rouvrir automatiquement; preuve PR #59 |
| [FRAUD-002 #50](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/50) | Recette technique rapportée, revue ouverte | 83 tests Python, 39 assertions Newman rapportés; PV, licences, sauvegarde et charge; PR #76/#77 |
| [FRAUD-003 #63](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/63) | Ouvert | Dépend #43/#50; examiner PR #79 ouverte avant implémentation |
| [FRAUD-004 #68](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/68) | Ouvert, déploiement non confirmé | Examiner PR #69 ouverte; cluster isolé, SHA Helm, tests et revue TSC |
| [FRAUD-005 #80](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/80) | Proposé | #50/#83 et corpus commun; comparer Tazama/Jube |
| [FRAUD-006 #81](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/81) | Proposé | Corpus, licences, séparation temporelle, précision/rappel et dérive |
| [FRAUD-007 #82](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/82) | Proposé | Kafka/Flink, oracle, latence et reprise |
| [FRAUD-008 #83](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/83) | Proposé | Matrice licence par SHA et usage; revue juridique avant OPERATE |
| [KYC-AML-001 #110](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/110) | Ouvert | Workflow, screening fictif, revue humaine et audit |
| [SHARED-KYC-001 #135](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/135) | Proposé LAB ONLY | #110/#113; attestations, révocation, responsabilité et minimisation |

### Extensions AML (candidats sans identifiant nouveau)
- Transaction monitoring : enrichir #110 et #80; comparer règles AML distinctes de fraude, Tazama/Jube et Marble en comparatif documentaire sous réserve de licence.
- Sanctions/PEP : enrichir #110/#135; qualifier Watchman, Yente et OpenSanctions (licences code/données séparées); mesurer faux rapprochements et revue humaine.
- Graph intelligence : enrichir #63; qualifier FollowTheMoney et Apache AGE; provenance des liens, contrôle d'accès et correction.
- Case management : #63/#110; vérifier interfaces Tazama Case Management ou Flowable avant choix; journal et séparation des rôles.
- Reporting UMOA : #110/#135; matrice pays, textes BCEAO/GAFI/CENTIF, export fictif et validation juridique; aucune déclaration réelle.
- Simulation : corpus du protocole existant, AMLSim candidat sous réserve de licence; seed, oracle et reproductibilité.
- Intégration : assembler seulement les composants validés, via adaptateurs versionnés; aucun nouveau lab avant audit de doublons.

### Meetups existants
#46 (interopérabilité), #66 (corrélation), #84 (Tazama/Jube), #85 (ML), #86 (streaming), #87 (licences), #117 (KYC/AML), #136 (KYC interopérable), #115 (identité). Réutiliser les issues; public DSI/RSSI/conformité/ingénieurs; démo uniquement après recette; date, budget, intervenants à confirmer. Mesurer participants et retours réels, sans annoncer d'événement tenu.

### Dépendances inter-dépôts
Payment & Banking Labs pilote #88. Compliance Engineering : #14 OSCAL, #15 OPA, #18 preuves, #19 GRC, #21 conformité continue (références citées par #135, à relire individuellement). Digital Investigation Engineering : chaîne de preuve et accès; AI Engineering : scoring et explicabilité; Enterprise Data Engineering : contrats et qualité; Financial DevSecOps : CI/SBOM; System Automation Operations : déploiement et SRE; Support Enterprise : tickets/MCO; Tech Intelligence : WATCH et catalogue, notamment lab OFTA #182 à rapprocher de #43/#63. Responsabilités proposées, pas d'affectations confirmées.

### ADVISE / BUILD / OPERATE — rattachements, pas de SKU nouveaux
ADVISE : diagnostic maturité Financial Crime, architecture et licences (#83), stratégie LCB-FT (#110/#135). BUILD : moteur fraude (#50/#68), AML/screening (#110), investigation (#63), intégration (#82). OPERATE : support, maintenance règles et SRE après qualification juridique, sécurité, charge et restauration. Rattacher les lots transversaux au catalogue existant #126 Financial DevSecOps, #127 Payment Reliability, #128 Open Core Banking et #129 Microfinance Transformation selon périmètre; éviter double facturation. Business Plan #134 et registre #137 restent références, aucun tarif ni prospect modifié. Offres spécifiques Compliance/AI à rapprocher avant validation commerciale. Aucun SLA, vente, besoin client ou marge réelle affirmé.

### Reprise NAWA sur 30 jours (calendrier proposé)
| Période | Rôles à pourvoir | Livrable / décision |
|---|---|---|
| 1–7 janvier | Coordinateur, relecteur, OSPO | PV #50, matrice #83, revue #90 Twelve-Factor et PR #103; réserves explicites |
| 8–14 janvier | Plateforme, SRE, paiement | Préflight #68, revue #69, cluster isolé et preuves; arrêt si ressources insuffisantes |
| 15–21 janvier | Conformité, data, sécurité | Contrats #110/#135, corpus screening, revue #79 et cartographie AML |
| 22–30 janvier | Architecte, commercial, relecteur | Architecture cible, rattachements offres/meetups, backlog et décision go/no-go |

### Roadmap 2027 (cibles conditionnelles)
T1 : clôture des réserves #50, qualification #68, corpus et licences #83; T2 : benchmark #80/#81/#82, screening et KYC #110/#135; T3 : corrélation #63, intégration et contrôles de résilience, matrice réglementaire; T4 : démonstrations relues, proposition de pilotes contractuels et contributions upstream après autorisation. Conserver la roadmap historique 12 semaines comme trajectoire technique, recalibrer selon capacité NAWA.

### Gouvernance et contrôles
Coordinateur et suppléant volontaires; référents domaines et WS historiques; revue hebdomadaire asynchrone; PR-only. DoR : sources, SHA, licence, corpus synthétique, budget et critères. DoD : tests reproductibles, preuves expurgées, revue indépendante, risques et limites. KPI : labs validés avec preuve, couverture tests, FP/FN, latence p95, restauration, licences revues, PR et meetups effectivement réalisés. Aucune donnée réelle, décision automatique sensible, conformité attestée ou soumission upstream sans validation. Examiner [TSC Helm WG](https://github.com/tazama-lf/technical-steering-committee/discussions/21) et [healthcheck #230](https://github.com/tazama-lf/tazama-stack/issues/230) avant toute contribution; ne pas dupliquer.

### Limites de cette revue
Issue #88 et trois documents historiques lus; huit labs et KYC recensés; PR FRAUD recherchées (dont #69/#79/#103 ouvertes), offres #126–129, #134/#137 consultées. Les diffs complets, commentaires, fichiers de tous les dépôts, textes de licences et sources réglementaires n'ont pas été audités exhaustivement. Les états de test sont des comptes rendus, non des réexécutions. Les références inter-dépôts et extensions sont à valider avant création de tickets. Cette PR est une consolidation documentaire soumise à revue, pas un audit final.
