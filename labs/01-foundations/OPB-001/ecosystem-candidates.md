# OPB-001 — Catalogue des candidats Fintech, Finance, Banking & Monétique

**Extension documentaire : 2026-12-19 UTC.** Statut : radar de qualification, non validation technique. Référentiel historique OPB-001 (#1), codes D01–D14 conservés. Une ligne par projet ou composant identifié ; les usages multiples sont enregistrés dans la colonne Domaines. Les SDK, modules et écosystèmes sont distincts de leurs projets parents, pas des produits indépendants. Le numéro est un identifiant local de catalogue, non un numéro d'issue.

Chaque ligne est une fiche de préqualification : identifiant, rattachement, utilité, source initiale et état documentaire. Les licences déclarées concernent le composant indiqué, pas toutes les éditions. Les lignes « candidat » sont des pistes non auditées, leurs liens sont des points de départ à revalider. Aucune certitude de maintenance, de sécurité, de performance ni d'homologation. Voir [preuves](evidence.md) et [matrice](project-matrix.md). Ne pas interpréter ce registre comme une liste intégralement open source.

## Catalogue (250 entrées)

| ID | Domaines | Projet/composant | Utilité envisagée | Source initiale / primaire | Qualification documentaire |
|---|---|---|---|---|---|
| 001 | D01,D02 | Apache Fineract | Comptes, crédit et épargne | https://github.com/apache/fineract | Partiellement vérifié — Apache-2.0; preuve historique du 16/11 |
| 002 | D01,D02 | Mifos X | Écosystème bancaire et microfinance | https://mifos.org/ | Candidat — licence/version à contrôler |
| 003 | D01,D02 | Mifos Web App | Interface bancaire Fineract | https://github.com/openMF/web-app | Candidat — licence/version à contrôler |
| 004 | D02,D05 | Mifos Mobile | Services financiers mobiles | https://github.com/openMF/mifos-mobile | Candidat — licence/version à contrôler |
| 005 | D02 | Mifos Android Client | Opérations de microfinance terrain | https://github.com/openMF/android-client | Candidat — licence/version à contrôler |
| 006 | D03,D04 | jPOS | Framework ISO 8583 et traitement transactionnel | https://github.com/jpos/jPOS | Partiellement vérifié — AGPL-3.0-or-later; édition commerciale distincte |
| 007 | D03,D04 | jPOS-EE | Extensions transactionnelles | https://github.com/jpos/jPOS-EE | Partiellement vérifié — AGPL-3.0 déclarée; vérifier modules |
| 008 | D03 | Moov ISO8583 | Bibliothèque Go ISO 8583 | https://github.com/moov-io/iso8583 | Partiellement vérifié — Apache-2.0 |
| 009 | D03 | pyiso8583 | Bibliothèque Python ISO 8583 | https://github.com/knovichikhin/pyiso8583 | Partiellement vérifié — Fonction confirmée; licence à contrôler |
| 010 | D03 | j8583 | Bibliothèque Java ISO 8583 | https://github.com/sylvaingir/j8583 | Candidat — licence/version à contrôler |
| 011 | D03 | OpenEMV emv-utils | Bibliothèques EMV de test | https://github.com/openemv/emv-utils | Partiellement vérifié — Fonction confirmée; licence à contrôler |
| 012 | D03 | Cardpeek | Analyse de cartes à puce de test | https://github.com/L1L1/cardpeek | Candidat — licence/version à contrôler |
| 013 | D03 | OpenSC | Middleware de cartes à puce | https://github.com/OpenSC/OpenSC | Candidat — licence/version à contrôler |
| 014 | D03 | PCSC-Lite | Interface lecteurs de cartes | https://pcsclite.apdu.fr/ | Candidat — licence/version à contrôler |
| 015 | D03 | libnfc | Communication NFC | https://github.com/nfc-tools/libnfc | Candidat — licence/version à contrôler |
| 016 | D03 | pyscard | Interface Python cartes à puce | https://github.com/LudovicRousseau/pyscard | Candidat — licence/version à contrôler |
| 017 | D03 | GlobalPlatformPro | Gestion d'applications sur cartes compatibles | https://github.com/martijno/globalplatformpro | Candidat — licence/version à contrôler |
| 018 | D04,D05,D08 | Mojaloop | Paiements interopérables; switch de référence | https://github.com/mojaloop | Partiellement vérifié — Fonction confirmée; licences par composant |
| 019 | D04,D05,D11 | Mifos Payment Hub EE | Intégration des prestataires de paiement | https://github.com/openMF | Partiellement vérifié — MPL-2.0 déclarée dans documentation; dépôts exacts à figer |
| 020 | D05,D08 | Rafiki | Infrastructure Interledger | https://github.com/interledger/rafiki | Candidat — licence/version à contrôler |
| 021 | D05 | GNU Taler | Paiements numériques | https://taler.net/ | Candidat — licence/version à contrôler |
| 022 | D05,D08 | Stellar Core | Réseau et transactions d'actifs numériques | https://github.com/stellar/stellar-core | Candidat — licence/version à contrôler |
| 023 | D05,D08 | Stellar SDK | SDK clients; identifier langage et dépôt exact | https://github.com/stellar | Candidat — licence/version à contrôler |
| 024 | D05 | OpenG2P | Distribution de prestations et paiements publics | https://openg2p.org/ | Candidat — licence/version à contrôler |
| 025 | D05 | BTCPay Server | Paiement cryptoactifs; périmètre distinct | https://github.com/btcpayserver/btcpayserver | Candidat — licence/version à contrôler |
| 026 | D05 | Mifos Wallet | Solution wallet intégrée; vérifier composants | https://mifos.gitbook.io/docs/mifos-mojaloop/mifos-wallet-solution | Candidat — licence/version à contrôler |
| 027 | D06 | Open Bank Project API | API comptes, transactions et services | https://github.com/OpenBankProject/OBP-API | Partiellement vérifié — AGPL-3.0 ou licence commerciale selon modalités officielles; vérifier version |
| 028 | D06,D10,D14 | Keycloak | IAM et fédération | https://github.com/keycloak/keycloak | Candidat — licence/version à contrôler |
| 029 | D06 | Ory Hydra | OAuth2/OIDC | https://github.com/ory/hydra | Candidat — licence/version à contrôler |
| 030 | D06,D10 | Ory Kratos | Identités | https://github.com/ory/kratos | Candidat — licence/version à contrôler |
| 031 | D06,D10 | Ory Keto | Autorisations | https://github.com/ory/keto | Candidat — licence/version à contrôler |
| 032 | D06 | X-Road | Échange sécurisé interorganisations | https://github.com/nordic-institute/X-Road | Candidat — licence/version à contrôler |
| 033 | D07 | TigerBeetle | Base transactionnelle financière | https://github.com/tigerbeetle/tigerbeetle | Partiellement vérifié — Fonction confirmée; licence à contrôler par version |
| 034 | D07 | Formance Ledger | Ledger programmable en partie double | https://github.com/formancehq/ledger | Partiellement vérifié — MIT pour le cœur |
| 035 | D07,D12 | LedgerSMB | Comptabilité et ERP | https://ledgersmb.org/ | Candidat — licence/version à contrôler |
| 036 | D07 | Beancount | Comptabilité partie double | https://github.com/beancount/beancount | Candidat — licence/version à contrôler |
| 037 | D07 | hledger | Comptabilité texte | https://hledger.org/ | Candidat — licence/version à contrôler |
| 038 | D07 | GnuCash | Comptabilité | https://www.gnucash.org/ | Candidat — licence/version à contrôler |
| 039 | D07,D12 | ERPNext | ERP et comptabilité | https://github.com/frappe/erpnext | Candidat — licence/version à contrôler |
| 040 | D07,D12 | Odoo Community | ERP; distinguer modules Enterprise | https://github.com/odoo/odoo | Candidat — licence/version à contrôler |
| 041 | D07,D12 | Apache OFBiz | ERP et applications métier | https://ofbiz.apache.org/ | Candidat — licence/version à contrôler |
| 042 | D07,D12 | Tryton | ERP modulaire | https://www.tryton.org/ | Candidat — licence/version à contrôler |
| 043 | D09 | Prowide Core | Messages SWIFT MT | https://github.com/prowide/prowide-core | Candidat — licence/version à contrôler |
| 044 | D09 | Prowide ISO 20022 | Modèles et parseurs MX | https://github.com/prowide/prowide-iso20022 | Partiellement vérifié — Fonction confirmée; licence à contrôler |
| 045 | D09 | Moov ACH | ACH américain; aucune compatibilité UEMOA présumée | https://github.com/moov-io/ach | Candidat — licence/version à contrôler |
| 046 | D09 | Rune XSD Importer | Conversion XSD en modèles exécutables | https://www.finos.org/blog/bridging-xml-standards-executable-models-rune-xsd-importer-contributed-to-finos | Partiellement vérifié — Admission FINOS Labs confirmée; dépôt/licence à figer |
| 047 | D09 | Apache Xerces | Validation XML/XSD | https://xerces.apache.org/ | Candidat — licence/version à contrôler |
| 048 | D09 | JAXB RI | Sérialisation XML Java | https://github.com/eclipse-ee4j/jaxb-ri | Candidat — licence/version à contrôler |
| 049 | D09,D11 | Apache Camel | Médiation de flux | https://camel.apache.org/ | Candidat — licence/version à contrôler |
| 050 | D10 | Tazama | Détection de fraude temps réel | https://www.tazama.org/ | Partiellement vérifié — Fonction confirmée; licence par module à contrôler |
| 051 | D10 | Jube | Surveillance transactionnelle | https://www.jube.io/ | Partiellement vérifié — Fonction confirmée; licence à contrôler |
| 052 | D10 | OpenSanctions Yente | Rapprochement KYC; données commerciales distinctes | https://github.com/opensanctions/yente | Partiellement vérifié — Code ouvert; données sous conditions séparées |
| 053 | D10 | Nomenklatura | Résolution d'entités | https://github.com/opensanctions/nomenklatura | Candidat — licence/version à contrôler |
| 054 | D10 | FollowTheMoney | Modélisation d'investigations | https://github.com/opensanctions/followthemoney | Candidat — licence/version à contrôler |
| 055 | D10 | Aleph | Investigation documentaire | https://github.com/alephdata/aleph | Candidat — licence/version à contrôler |
| 056 | D10,D13 | PyOD | Détection d'anomalies | https://github.com/yzhao062/pyod | Candidat — licence/version à contrôler |
| 057 | D10,D13 | River | ML streaming | https://github.com/online-ml/river | Candidat — licence/version à contrôler |
| 058 | D10,D13 | XGBoost | Scoring | https://github.com/dmlc/xgboost | Candidat — licence/version à contrôler |
| 059 | D10,D13 | Scikit-learn | ML classification | https://github.com/scikit-learn/scikit-learn | Candidat — licence/version à contrôler |
| 060 | D10 | NetworkX | Analyse de graphes | https://github.com/networkx/networkx | Candidat — licence/version à contrôler |
| 061 | D10 | Drools | Règles métier | https://www.drools.org/ | Candidat — licence/version à contrôler |
| 062 | D10 | MOSIP | Identité numérique | https://www.mosip.io/ | Candidat — licence/version à contrôler |
| 063 | D10 | Inji | Justificatifs numériques | https://www.mosip.io/inji | Partiellement vérifié — Fonction confirmée; licence par module |
| 064 | D10 | OpenCRVS | État civil numérique | https://www.opencrvs.org/ | Candidat — licence/version à contrôler |
| 065 | D10 | ACA-Py | Identité décentralisée | https://aca-py.org/ | Partiellement vérifié — Projet OpenWallet Foundation confirmé |
| 066 | D10 | Credo | Identité et wallet | https://openwallet.foundation/projects/credo/ | Partiellement vérifié — Projet OpenWallet Foundation confirmé |
| 067 | D10 | AnonCreds | Justificatifs vérifiables | https://github.com/anoncreds | Candidat — licence/version à contrôler |
| 068 | D10 | FreeIPA | IAM | https://www.freeipa.org/ | Candidat — licence/version à contrôler |
| 069 | D10 | OpenLDAP | Annuaire | https://www.openldap.org/ | Candidat — licence/version à contrôler |
| 070 | D10,D13 | Tesseract OCR | OCR | https://github.com/tesseract-ocr/tesseract | Candidat — licence/version à contrôler |
| 071 | D10,D13 | PaddleOCR | OCR | https://github.com/PaddlePaddle/PaddleOCR | Candidat — licence/version à contrôler |
| 072 | D11 | Hyperswitch | Orchestration multiprestataires | https://github.com/juspay/hyperswitch | Partiellement vérifié — Apache-2.0 pour dépôt principal |
| 073 | D06,D11 | Apache APISIX | API Gateway | https://apisix.apache.org/ | Candidat — licence/version à contrôler |
| 074 | D06,D11 | Kong Gateway | API Gateway; distinguer editions | https://github.com/Kong/kong | Candidat — licence/version à contrôler |
| 075 | D11 | KrakenD CE | API Gateway | https://github.com/krakend/krakend-ce | Candidat — licence/version à contrôler |
| 076 | D11 | Traefik Proxy | Reverse proxy | https://github.com/traefik/traefik | Candidat — licence/version à contrôler |
| 077 | D11 | Temporal | Workflows | https://github.com/temporalio/temporal | Candidat — licence/version à contrôler |
| 078 | D12 | Kill Bill | Facturation et abonnements | https://github.com/killbill/killbill | Candidat — licence/version à contrôler |
| 079 | D12 | Lago | Facturation à l'usage; édition à qualifier | https://github.com/getlago/lago | Candidat — licence/version à contrôler |
| 080 | D12 | Invoice Ninja | Facturation; ne pas présumer licence OSI | https://github.com/invoiceninja/invoiceninja | Candidat — licence/version à contrôler |
| 081 | D12 | Dolibarr | ERP et CRM | https://github.com/Dolibarr/dolibarr | Candidat — licence/version à contrôler |
| 082 | D13 | QuantLib | Finance quantitative | https://www.quantlib.org/ | Partiellement vérifié — Fonction open source confirmée |
| 083 | D13 | Open Source Risk Engine | Valorisation et risques de marché | https://github.com/OpenSourceRisk/Engine | Partiellement vérifié — Fonction confirmée |
| 084 | D13 | OpenGamma Strata | Analyse du risque | https://github.com/OpenGamma/Strata | Partiellement vérifié — Fonction confirmée |
| 085 | D09,D13 | QuickFIX | Messaging FIX | https://github.com/quickfix/quickfix | Candidat — licence/version à contrôler |
| 086 | D09,D13 | QuickFIX/J | FIX Java | https://github.com/quickfix-j/quickfixj | Candidat — licence/version à contrôler |
| 087 | D09,D13 | QuickFIX/n | FIX .NET | https://github.com/connamara/quickfixn | Candidat — licence/version à contrôler |
| 088 | D13 | LEAN | Trading algorithmique | https://github.com/QuantConnect/Lean | Candidat — licence/version à contrôler |
| 089 | D13 | OpenBB | Analyse financière; édition et données à qualifier | https://github.com/OpenBB-finance/OpenBB | Candidat — licence/version à contrôler |
| 090 | D13 | Riskfolio-Lib | Optimisation portefeuille | https://github.com/dcajasn/Riskfolio-Lib | Candidat — licence/version à contrôler |
| 091 | D13 | PyPortfolioOpt | Optimisation portefeuille | https://github.com/robertmartin8/PyPortfolioOpt | Candidat — licence/version à contrôler |
| 092 | D02,D13 | openIMIS | Assurance santé et protection sociale | https://openimis.org/ | Candidat — licence/version à contrôler |
| 093 | D13 | openIDL | Échange de données assurance | https://openidl.org/ | Candidat — licence/version à contrôler |
| 094 | D13 | lifelib | Actuariat | https://lifelib.io/ | Candidat — licence/version à contrôler |
| 095 | D13 | chainladder-python | Provisionnement actuariel | https://github.com/casact/chainladder-python | Candidat — licence/version à contrôler |
| 096 | D14 | SoftHSM | Magasin crypto logiciel PKCS#11, test seulement | https://github.com/softhsm/SoftHSMv2 | Partiellement vérifié — Fonction confirmée; aucun HSM paiement homologué |
| 097 | D14 | OpenBao | Secrets | https://github.com/openbao/openbao | Candidat — licence/version à contrôler |
| 098 | D14 | OpenStack Barbican | Clés cryptographiques | https://docs.openstack.org/barbican/latest/ | Candidat — licence/version à contrôler |
| 099 | D14 | OpenSSL | Cryptographie | https://github.com/openssl/openssl | Candidat — licence/version à contrôler |
| 100 | D14 | Bouncy Castle | Cryptographie Java/.NET | https://www.bouncycastle.org/ | Candidat — licence/version à contrôler |
| 101 | D14 | Botan | Cryptographie | https://github.com/randombit/botan | Candidat — licence/version à contrôler |
| 102 | D14 | libsodium | Cryptographie | https://github.com/jedisct1/libsodium | Candidat — licence/version à contrôler |
| 103 | D14 | Open Quantum Safe | Cryptographie post-quantique | https://openquantumsafe.org/ | Candidat — licence/version à contrôler |
| 104 | D14 | EJBCA Community | PKI | https://github.com/Keyfactor/ejbca-ce | Candidat — licence/version à contrôler |
| 105 | D14 | step-ca | Autorité de certification | https://github.com/smallstep/certificates | Candidat — licence/version à contrôler |
| 106 | D14 | cert-manager | Certificats | https://github.com/cert-manager/cert-manager | Candidat — licence/version à contrôler |
| 107 | D14 | SOPS | Secrets chiffrés | https://github.com/getsops/sops | Candidat — licence/version à contrôler |
| 108 | D04,D08 | Hyperledger Fabric | Registre distribué permissionné | https://github.com/hyperledger/fabric | Candidat — licence/version à contrôler |
| 109 | D04,D08 | Besu | Client Ethereum | https://www.lfdecentralizedtrust.org/projects | Partiellement vérifié — Apache-2.0 déclarée par LFDT; dépôt actuel à confirmer |
| 110 | D04,D08 | Hyperledger Iroha | Registre distribué | https://github.com/hyperledger-iroha/iroha | Candidat — licence/version à contrôler |
| 111 | D04,D08 | Cacti | Interopérabilité DLT | https://github.com/hyperledger-cacti/cacti | Candidat — licence/version à contrôler |
| 112 | D04,D08 | FireFly | Orchestration Web3 | https://github.com/hyperledger/firefly | Candidat — licence/version à contrôler |
| 113 | D08 | Soroban SDK | Contrats Stellar | https://github.com/stellar/rs-soroban-sdk | Candidat — licence/version à contrôler |
| 114 | D08 | Go Ethereum | Client Ethereum | https://github.com/ethereum/go-ethereum | Candidat — licence/version à contrôler |
| 115 | D08 | OpenZeppelin Contracts | Contrats intelligents | https://github.com/OpenZeppelin/openzeppelin-contracts | Candidat — licence/version à contrôler |
| 116 | D08 | Web3j | Intégration Java Ethereum | https://github.com/LFDT-web3j/web3j | Candidat — licence/version à contrôler |
| 117 | D13 | Apache Kafka | Streaming | https://kafka.apache.org/ | Candidat — licence/version à contrôler |
| 118 | D13 | Apache Pulsar | Streaming | https://pulsar.apache.org/ | Candidat — licence/version à contrôler |
| 119 | D13 | NATS | Messaging | https://nats.io/ | Candidat — licence/version à contrôler |
| 120 | D13 | RabbitMQ | Messaging | https://www.rabbitmq.com/ | Candidat — licence/version à contrôler |
| 121 | D13 | Apache Flink | Calcul streaming | https://flink.apache.org/ | Candidat — licence/version à contrôler |
| 122 | D13 | Kafka Streams | Traitement streaming; module Kafka | https://kafka.apache.org/documentation/streams/ | Candidat — licence/version à contrôler |
| 123 | D13 | Apache NiFi | Intégration des données | https://nifi.apache.org/ | Candidat — licence/version à contrôler |
| 124 | D13 | Debezium | CDC | https://debezium.io/ | Candidat — licence/version à contrôler |
| 125 | D13 | Meltano | Intégration des données | https://meltano.com/ | Candidat — licence/version à contrôler |
| 126 | D13 | Apache Airflow | Orchestration | https://airflow.apache.org/ | Candidat — licence/version à contrôler |
| 127 | D13 | Dagster | Orchestration | https://github.com/dagster-io/dagster | Candidat — licence/version à contrôler |
| 128 | D13 | Kestra | Orchestration; éditions à distinguer | https://github.com/kestra-io/kestra | Candidat — licence/version à contrôler |
| 129 | D13 | dbt Core | Transformation | https://github.com/dbt-labs/dbt-core | Candidat — licence/version à contrôler |
| 130 | D13 | Apache Spark | Calcul distribué | https://spark.apache.org/ | Candidat — licence/version à contrôler |
| 131 | D13 | Apache Hadoop | Big Data | https://hadoop.apache.org/ | Candidat — licence/version à contrôler |
| 132 | D13 | Apache Iceberg | Tables analytiques | https://iceberg.apache.org/ | Candidat — licence/version à contrôler |
| 133 | D13 | Apache Hudi | Lakehouse | https://hudi.apache.org/ | Candidat — licence/version à contrôler |
| 134 | D13 | Delta Lake | Lakehouse | https://delta.io/ | Candidat — licence/version à contrôler |
| 135 | D13 | ClickHouse | Base analytique | https://github.com/ClickHouse/ClickHouse | Candidat — licence/version à contrôler |
| 136 | D13 | Apache Druid | Analyse temps réel | https://druid.apache.org/ | Candidat — licence/version à contrôler |
| 137 | D13 | Apache Pinot | Analyse temps réel | https://pinot.apache.org/ | Candidat — licence/version à contrôler |
| 138 | D13 | Trino | Requêtage | https://trino.io/ | Candidat — licence/version à contrôler |
| 139 | D13 | DuckDB | Analyse locale | https://duckdb.org/ | Candidat — licence/version à contrôler |
| 140 | D13 | OpenMetadata | Catalogue | https://github.com/open-metadata/OpenMetadata | Candidat — licence/version à contrôler |
| 141 | D13 | DataHub | Catalogue | https://github.com/datahub-project/datahub | Candidat — licence/version à contrôler |
| 142 | D13 | Apache Atlas | Gouvernance données | https://atlas.apache.org/ | Candidat — licence/version à contrôler |
| 143 | D13 | Great Expectations | Qualité | https://github.com/great-expectations/great_expectations | Candidat — licence/version à contrôler |
| 144 | D13 | Soda Core | Qualité | https://github.com/sodadata/soda-core | Candidat — licence/version à contrôler |
| 145 | D13 | Apache Superset | BI | https://superset.apache.org/ | Candidat — licence/version à contrôler |
| 146 | D13 | Metabase Community | BI | https://github.com/metabase/metabase | Candidat — licence/version à contrôler |
| 147 | D13,D14 | OpenSearch | Recherche et logs | https://opensearch.org/ | Candidat — licence/version à contrôler |
| 148 | D13 | PyTorch | ML | https://pytorch.org/ | Candidat — licence/version à contrôler |
| 149 | D13 | TensorFlow | ML | https://www.tensorflow.org/ | Candidat — licence/version à contrôler |
| 150 | D13 | MLflow | MLOps | https://mlflow.org/ | Candidat — licence/version à contrôler |
| 151 | D13 | Kubeflow | MLOps | https://www.kubeflow.org/ | Candidat — licence/version à contrôler |
| 152 | D13 | KServe | Serving ML | https://kserve.github.io/website/ | Candidat — licence/version à contrôler |
| 153 | D13 | vLLM | Inférence LLM | https://github.com/vllm-project/vllm | Candidat — licence/version à contrôler |
| 154 | D13 | llama.cpp | Inférence LLM | https://github.com/ggml-org/llama.cpp | Candidat — licence/version à contrôler |
| 155 | D13 | Ollama | Exécution locale LLM; licences modèles séparées | https://github.com/ollama/ollama | Candidat — licence/version à contrôler |
| 156 | D13 | Docling | Extraction documentaire | https://github.com/docling-project/docling | Candidat — licence/version à contrôler |
| 157 | D13 | Qdrant | Base vectorielle | https://github.com/qdrant/qdrant | Candidat — licence/version à contrôler |
| 158 | D13 | Milvus | Base vectorielle | https://milvus.io/ | Candidat — licence/version à contrôler |
| 159 | D13 | pgvector | Recherche vectorielle PostgreSQL | https://github.com/pgvector/pgvector | Candidat — licence/version à contrôler |
| 160 | D13 | AI Fairness 360 | Équité ML | https://github.com/Trusted-AI/AIF360 | Candidat — licence/version à contrôler |
| 161 | D13 | Fairlearn | Équité ML | https://fairlearn.org/ | Candidat — licence/version à contrôler |
| 162 | D13 | SHAP | Explicabilité ML | https://github.com/shap/shap | Candidat — licence/version à contrôler |
| 163 | D14 | OpenStack | Cloud IaaS | https://www.openstack.org/ | Candidat — licence/version à contrôler |
| 164 | D14 | Apache CloudStack | Cloud IaaS | https://cloudstack.apache.org/ | Candidat — licence/version à contrôler |
| 165 | D14 | KVM | Virtualisation | https://www.linux-kvm.org/ | Candidat — licence/version à contrôler |
| 166 | D14 | Proxmox VE | Virtualisation | https://www.proxmox.com/en/proxmox-virtual-environment | Candidat — licence/version à contrôler |
| 167 | D14 | Kubernetes | Orchestration conteneurs | https://kubernetes.io/ | Candidat — licence/version à contrôler |
| 168 | D14 | OKD | Plateforme Kubernetes | https://www.okd.io/ | Candidat — licence/version à contrôler |
| 169 | D14 | K3s | Kubernetes léger | https://k3s.io/ | Candidat — licence/version à contrôler |
| 170 | D14 | containerd | Runtime | https://containerd.io/ | Candidat — licence/version à contrôler |
| 171 | D14 | Podman | Gestion conteneurs | https://podman.io/ | Candidat — licence/version à contrôler |
| 172 | D14 | Ceph | Stockage | https://ceph.io/ | Candidat — licence/version à contrôler |
| 173 | D14 | Rook | Stockage Kubernetes | https://rook.io/ | Candidat — licence/version à contrôler |
| 174 | D14 | Longhorn | Stockage Kubernetes | https://longhorn.io/ | Candidat — licence/version à contrôler |
| 175 | D14 | Cilium | Réseau Kubernetes | https://cilium.io/ | Candidat — licence/version à contrôler |
| 176 | D14 | Calico | Réseau et politiques | https://github.com/projectcalico/calico | Candidat — licence/version à contrôler |
| 177 | D14 | Open vSwitch | Réseau virtuel | https://www.openvswitch.org/ | Candidat — licence/version à contrôler |
| 178 | D14 | OpenTofu | IaC | https://opentofu.org/ | Candidat — licence/version à contrôler |
| 179 | D14 | Ansible | Automatisation | https://github.com/ansible/ansible | Candidat — licence/version à contrôler |
| 180 | D14 | Semaphore UI | Automatisation | https://github.com/semaphoreui/semaphore | Candidat — licence/version à contrôler |
| 181 | D14 | Argo CD | GitOps | https://argo-cd.readthedocs.io/ | Candidat — licence/version à contrôler |
| 182 | D14 | Flux CD | GitOps | https://fluxcd.io/ | Candidat — licence/version à contrôler |
| 183 | D14 | PostgreSQL | Base relationnelle | https://www.postgresql.org/ | Candidat — licence/version à contrôler |
| 184 | D14 | MariaDB | Base relationnelle | https://mariadb.org/ | Candidat — licence/version à contrôler |
| 185 | D14 | Valkey | Cache | https://valkey.io/ | Candidat — licence/version à contrôler |
| 186 | D14 | Patroni | HA PostgreSQL | https://github.com/patroni/patroni | Candidat — licence/version à contrôler |
| 187 | D14 | pgBackRest | Sauvegarde PostgreSQL | https://pgbackrest.org/ | Candidat — licence/version à contrôler |
| 188 | D14 | Velero | Sauvegarde Kubernetes | https://velero.io/ | Candidat — licence/version à contrôler |
| 189 | D14 | Restic | Sauvegarde | https://restic.net/ | Candidat — licence/version à contrôler |
| 190 | D14 | Kopia | Sauvegarde | https://kopia.io/ | Candidat — licence/version à contrôler |
| 191 | D14 | Istio | Service mesh | https://istio.io/ | Candidat — licence/version à contrôler |
| 192 | D14 | Linkerd | Service mesh | https://linkerd.io/ | Candidat — licence/version à contrôler |
| 193 | D14 | OpenTelemetry | Télémétrie | https://opentelemetry.io/ | Candidat — licence/version à contrôler |
| 194 | D14 | Prometheus | Métriques | https://prometheus.io/ | Candidat — licence/version à contrôler |
| 195 | D14 | VictoriaMetrics Community | Métriques | https://github.com/VictoriaMetrics/VictoriaMetrics | Candidat — licence/version à contrôler |
| 196 | D14 | Grafana OSS | Tableaux de bord | https://github.com/grafana/grafana | Candidat — licence/version à contrôler |
| 197 | D14 | Grafana Loki | Logs | https://github.com/grafana/loki | Candidat — licence/version à contrôler |
| 198 | D14 | Fluent Bit | Collecte logs | https://fluentbit.io/ | Candidat — licence/version à contrôler |
| 199 | D14 | Jaeger | Traces | https://www.jaegertracing.io/ | Candidat — licence/version à contrôler |
| 200 | D14 | Grafana Tempo | Traces | https://github.com/grafana/tempo | Candidat — licence/version à contrôler |
| 201 | D14 | Alertmanager | Alertes | https://github.com/prometheus/alertmanager | Candidat — licence/version à contrôler |
| 202 | D03,D14 | Wireshark | Analyse protocolaire de lab | https://www.wireshark.org/ | Candidat — licence/version à contrôler |
| 203 | D03,D14 | JMeter | Charge | https://jmeter.apache.org/ | Candidat — licence/version à contrôler |
| 204 | D03,D14 | k6 | Charge | https://github.com/grafana/k6 | Candidat — licence/version à contrôler |
| 205 | D14 | Locust | Charge | https://locust.io/ | Candidat — licence/version à contrôler |
| 206 | D14 | Gatling Community | Charge | https://github.com/gatling/gatling | Candidat — licence/version à contrôler |
| 207 | D14 | Chaos Mesh | Chaos engineering | https://chaos-mesh.org/ | Candidat — licence/version à contrôler |
| 208 | D14 | LitmusChaos | Chaos engineering | https://litmuschaos.io/ | Candidat — licence/version à contrôler |
| 209 | D14 | Zabbix | Supervision | https://www.zabbix.com/ | Candidat — licence/version à contrôler |
| 210 | D14 | Icinga | Supervision | https://icinga.com/ | Candidat — licence/version à contrôler |
| 211 | D14 | Bruno | Tests API | https://github.com/usebruno/bruno | Candidat — licence/version à contrôler |
| 212 | D14 | REST Assured | Tests API | https://rest-assured.io/ | Candidat — licence/version à contrôler |
| 213 | D14 | Karate | Tests API; licence version à vérifier | https://github.com/karatelabs/karate | Candidat — licence/version à contrôler |
| 214 | D14 | WireMock | Simulation API | https://wiremock.org/ | Candidat — licence/version à contrôler |
| 215 | D14 | MockServer | Simulation API | https://www.mock-server.com/ | Candidat — licence/version à contrôler |
| 216 | D14 | Wazuh | SIEM | https://wazuh.com/ | Candidat — licence/version à contrôler |
| 217 | D14 | OpenSearch Security | Sécurité OpenSearch | https://github.com/opensearch-project/security | Candidat — licence/version à contrôler |
| 218 | D14 | Suricata | Sécurité réseau | https://suricata.io/ | Candidat — licence/version à contrôler |
| 219 | D14 | Zeek | Analyse réseau | https://zeek.org/ | Candidat — licence/version à contrôler |
| 220 | D14 | MISP | Threat intelligence | https://www.misp-project.org/ | Candidat — licence/version à contrôler |
| 221 | D14 | OpenCTI | Threat intelligence | https://github.com/OpenCTI-Platform/opencti | Candidat — licence/version à contrôler |
| 222 | D14 | Velociraptor | DFIR | https://github.com/Velocidex/velociraptor | Candidat — licence/version à contrôler |
| 223 | D14 | DFIR-IRIS | Incidents | https://github.com/dfir-iris/iris-web | Candidat — licence/version à contrôler |
| 224 | D14 | Falco | Sécurité runtime | https://falco.org/ | Candidat — licence/version à contrôler |
| 225 | D14 | Tetragon | Sécurité runtime | https://tetragon.io/ | Candidat — licence/version à contrôler |
| 226 | D14 | Trivy | Vulnérabilités | https://github.com/aquasecurity/trivy | Candidat — licence/version à contrôler |
| 227 | D14 | Grype | Vulnérabilités | https://github.com/anchore/grype | Candidat — licence/version à contrôler |
| 228 | D14 | Syft | SBOM | https://github.com/anchore/syft | Candidat — licence/version à contrôler |
| 229 | D14 | Dependency-Track | SBOM | https://dependencytrack.org/ | Candidat — licence/version à contrôler |
| 230 | D14 | Sigstore | Signature | https://www.sigstore.dev/ | Candidat — licence/version à contrôler |
| 231 | D14 | Cosign | Signature; composant Sigstore | https://github.com/sigstore/cosign | Candidat — licence/version à contrôler |
| 232 | D14 | in-toto | Supply chain | https://in-toto.io/ | Candidat — licence/version à contrôler |
| 233 | D14 | OpenSSF Scorecard | Supply chain | https://github.com/ossf/scorecard | Candidat — licence/version à contrôler |
| 234 | D10,D14 | Open Policy Agent | Policy as code | https://www.openpolicyagent.org/ | Candidat — licence/version à contrôler |
| 235 | D14 | Kyverno | Policy as code | https://kyverno.io/ | Candidat — licence/version à contrôler |
| 236 | D14 | OpenSCAP | Contrôles sécurité | https://www.open-scap.org/ | Candidat — licence/version à contrôler |
| 237 | D14 | Prowler | Contrôles cloud | https://github.com/prowler-cloud/prowler | Candidat — licence/version à contrôler |
| 238 | D10,D14 | OSCAL Compass | Conformité automatisée; écosystème | https://github.com/oscal-compass | Candidat — licence/version à contrôler |
| 239 | D10,D14 | Compliance Trestle | Conformité automatisée | https://github.com/oscal-compass/compliance-trestle | Candidat — licence/version à contrôler |
| 240 | D10,D14 | CISO Assistant Community | GRC; édition à qualifier | https://github.com/intuitem/ciso-assistant-community | Candidat — licence/version à contrôler |
| 241 | D14 | Semgrep Community Edition | Analyse code; vérifier éditions et règles | https://github.com/semgrep/semgrep | Candidat — licence/version à contrôler |
| 242 | D14 | FINOS CALM | Architecture as code; spécification et outils | https://github.com/finos/architecture-as-code | Candidat — licence/version à contrôler |
| 243 | D13 | FINOS Legend | Modélisation données | https://github.com/finos/legend | Candidat — licence/version à contrôler |
| 244 | D11 | FINOS Fluxnova | Automatisation processus | https://www.finos.org/projects | Candidat — licence/version à contrôler |
| 245 | D09,D13 | FINOS Common Domain Model | Modèles financiers | https://github.com/finos/common-domain-model | Candidat — licence/version à contrôler |
| 246 | D13 | FINOS Morphir | Modélisation logique métier | https://github.com/finos/morphir | Candidat — licence/version à contrôler |
| 247 | D13 | FINOS Perspective | Visualisation | https://github.com/finos/perspective | Candidat — licence/version à contrôler |
| 248 | D14 | FINOS Waltz | Cartographie SI | https://github.com/finos/waltz | Candidat — licence/version à contrôler |
| 249 | D13 | FINOS TraderX | Application de référence | https://github.com/finos/traderX | Candidat — licence/version à contrôler |
| 250 | D13 | FINOS Workspace | Environnement financier; identité dépôt et licence à confirmer | https://www.finos.org/projects | Candidat — licence/version à contrôler |

## Standards, spécifications, fondations et infrastructures — hors compteur logiciel

- FINOS : https://www.finos.org/projects ; FDC3 (standard et implémentations à distinguer) https://fdc3.finos.org/ ; Common Cloud Controls https://ccc.finos.org/. CALM et CDM contiennent des spécifications et outils distincts.
- ISO 8583, ISO 20022 (https://www.iso20022.org/), ISO 7816, ISO 14443 : normes, non logiciels ; droits de reproduction et profils locaux distincts.
- EMV Contact, Contactless, 3-D Secure, Payment Tokenisation, QR Code : https://www.emvco.com/ ; PCI DSS, PTS, PIN, P2PE, MPoC : https://www.pcisecuritystandards.org/.
- FIX https://www.fixtrading.org/ ; FpML https://www.fpml.org/ ; FDX https://financialdataexchange.org/ ; FAPI/OIDC/OpenID4VC https://openid.net/ ; OAuth 2.0 https://oauth.net/ ; PKCS#11 https://www.oasis-open.org/ ; GSMA Mobile Money API https://www.gsma.com/ ; W3C Verifiable Credentials https://www.w3.org/TR/vc-data-model/.
- Fondations : Apache https://apache.org/ ; Mojaloop https://mojaloop.io/ ; Mifos https://mifos.org/ ; LF Decentralized Trust https://www.lfdecentralizedtrust.org/projects ; OpenWallet https://openwallet.foundation/projects/ ; Interledger https://interledger.org/ ; Stellar https://stellar.org/ ; OpenSSF https://openssf.org/ ; CNCF https://landscape.cncf.io/ ; OpenInfra https://openinfra.dev/ ; DPGA https://digitalpublicgoods.net/.
- Radar régional : BCEAO, BEAC, COBAC, GIM-UEMOA, GIMAC, AfricaNenda, PAPSS, PI-SPI. Ne pas déduire que ces institutions/infrastructures sont des logiciels libres ni que les projets ci-dessus y sont intégrés.
- Éditions/licences à qualifier : Marble (https://github.com/checkmarble/marble), Invoice Ninja, Lago, Kong, OpenBB et autres offres à composants ou éditions différenciés ; ne pas les déclarer OSI sans preuve. Données OpenSanctions et données de marché : droits distincts du code.

## Lacunes spécifiques monétique (D03 / D04)

CMS, issuing, acquiring, TMS, terminaux EMV, SoftPOS/MPoC, GAB/ATM, personnalisation cartes, gestion cycle de vie, EMV 3DS, tokenisation des données cartes, litiges/chargebacks, HSM PIN : rechercher des implémentations ouvertes et leurs limites. Aucune solution complète certifiée identifiée ici. Les outils EMV sont réservés aux jeux de données et dispositifs fictifs autorisés. SoftHSM ne remplace pas un HSM de paiement homologué.

## Priorités OSEF (proposition)

jPOS, Moov ISO8583, Mojaloop, Fineract, Hyperswitch, TigerBeetle, Formance Ledger, Tazama, Jube, Mifos Payment Hub EE, Prowide ISO 20022, Rune XSD Importer, Open Bank Project, MOSIP/Inji, OpenSanctions Yente, CALM, Fabric, Stellar, SoftHSM, OpenTelemetry.

Réutiliser les issues existantes : #1 (cartographie), #12 (découverte), #41 (ISO8583), #42 (meetup ISO8583), #62 (régression Mojaloop). Ne pas ouvrir automatiquement de nouveaux Labs, Meetups ou offres. Toute technique -> WATCH -> LAB -> contribution upstream -> MEETUP -> ADVISE/BUILD/OPERATE, avec relecture et preuves ; aucun tarif modifié.

## Fiche de qualification détaillée (à compléter par technologie)

- ID, nom, domaine(s) et dépôt officiel ; tag/SHA et date UTC de consultation.
- Licence exacte SPDX et fichier LICENSE ; édition/module, dépendances, données et modèles ; classification OSI/open core/source-available/standard.
- Fonctions documentées, architecture, limites et alternatives ; maintenance, gouvernance, communauté, sécurité.
- Usage régional envisagé, contraintes BCEAO/BEAC/PCI à vérifier ; aucune homologation implicite.
- Lab existant ou proposition motivée, fixtures entièrement fictives, tests nominal/dégradé et critères d'acceptation.
- Guide contributeur et opportunité upstream vérifiée (URL, état, date, assignation), preuves, reviewer indépendant.
- Statut : candidat / partiellement vérifié / vérifié / exclu ; décision ADVISE/BUILD/OPERATE après revue.

## Ce qui n'est pas encore démontré

- L'exhaustivité des solutions par domaine et l'absence de doublons.
- La compatibilité d'un projet avec les schémas interbancaires UEMOA.
- La conformité réglementaire, PCI DSS ou la sécurité opérationnelle.
- La disponibilité actuelle d'issues débutants et l'accueil des contributions.
- Les performances et la pertinence pour la production.

## Prochaine recherche

Prioriser une fiche vérifiable pour **jPOS**, **Moov ISO8583**, **Mojaloop**, **Mifos** et **Hyperswitch** puis augmenter progressivement la couverture des 14 domaines. Documenter chaque vérification dans evidence.md.
