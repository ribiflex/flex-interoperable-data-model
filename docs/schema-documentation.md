# Documentazione dello schema `flexibility_schema.linkml.yaml`

Questo documento descrive la struttura del metamodello del dominio Flessibilità e spiega come scrivere una configurazione YAML che lo istanzia, come esemplificato da `use_cases/uc_01/uc_01_instance_graph.yaml`. Le `description:` dello schema restano la fonte autoritativa per ogni classe e slot. Questo documento ne descrive la struttura d'insieme.

Versione di riferimento dello schema: 7.2.0 (annotazione `version` di `SchemaMetadata`).

## 1. File coinvolti

| File                                       | Ruolo                                                                                                                                                                                                                      |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `schema/flexibility_schema.linkml.yaml`  | Schema di dominio. Definisce prefissi, tipi, slot globali, enum e classi. Non ha una classe radice: ogni istanza è identificata da `id` e i riferimenti fra istanze sono per identificatore.                            |
| `schema/flexibility_dataset.linkml.yaml` | Contenitore di serializzazione. Importa lo schema di dominio e aggiunge la sola classe `FlexibilityGraph` (`tree_root: true`), con una lista per tipo concreto. È lo schema contro cui si validano le configurazioni. |

Lo schema descrive entità, relazioni e vincoli strutturali. I valori che compongono le serie temporali non sono istanze dello schema: sono indirizzati da `Origin.topic` e identificati da `Origin.series_key`.

## 2. Struttura del file dello schema

Il file segue l'ordine canonico di uno schema LinkML.

### 2.1 Intestazione

| Chiave             | Valore / uso                                                                                                                 |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
| `id`             | `https://ribiflex.eu/ns_flexibility/`, base URI dello schema.                                                              |
| `name`           | `flexibility-schema`.                                                                                                      |
| `description`    | Testo esteso con la regola fondante, i cinque livelli e le convenzioni. Da leggere per intero prima di modificare lo schema. |
| `prefixes`       | `linkml`, `flex` (namespace proprio), `brick`, `s4bldg`, `s4ener`, `saref`, `om`, `foaf`, `time`, `xsd`. |
| `default_prefix` | `flex`: ogni classe o slot senza `class_uri`/`slot_uri` esplicito ricade in `https://ribiflex.eu/ns_flexibility/`.   |
| `imports`        | `linkml:types` soltanto. Lo schema EMS non è importato: la continuità è dichiarata per mapping.                         |
| `default_range`  | `string`.                                                                                                                  |

### 2.2 `types`

Un solo tipo custom, `IsoDuration`: stringa con `uri: xsd:duration` e pattern ISO-8601 (`PT15M`, `PT2H`, `P1D`). È il range di tutte le durate (`temporal_resolution`, `response_time`, `min_modulation_duration`, `relevant_period`, ...). La forma `HH:MM:SS` non è ammessa.

### 2.3 `slots` globali

Ventisette slot dichiarati a livello di schema perché condivisi da più classi. Tutto il resto è dichiarato come `attributes:` dentro la classe che lo possiede. Gli slot globali si dividono in tre gruppi, riconoscibili dall'annotazione `kind`:

- descrittivi (`kind: field`): `id` (identificatore, obbligatorio), `name` (obbligatorio dove usato), `tags`, `external_id`;
- misure condivise (`kind: measure`, range `Property`): `voltage`, `current`, `active_power`, `active_energy`, `produced_active_energy`, `thermal_energy`, `cooling_energy`, `ambient_temperature`, ...;
- dati di targa condivisi (`kind: technical_data`, range scalare): `nominal_power`, `serial_number`, `provider`, `customer_type`, `served_area`, `area`, ...

### 2.4 `enums`

Ventidue enumerazioni. Quando esiste un individuo corrispondente in SAREF4ENER, il valore dichiara `meaning:` e in RDF viene reso con quell'URI. Negli altri casi resta una stringa. Le principali:

| Enum                               | Valori                                                                                                                                                                    | Dove si usa                                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `Uom`                            | `KILOWATT`, `KILOWATT_HOUR`, `PERCENT`, `NONE`, `EURO_PER_KILOWATT_HOUR`, ... (54 valori)                                                                       | `Property.uom`, `ProfileParameter.uom`                             |
| `OriginType`                     | `ACTUAL`, `FORECASTED`, `PLANNED`, `ESTIMATED`, `BASELINE`, `ACTUAL_15MINUTES`, `ACTUAL_1HOUR`, ...                                                         | `Origin.type`, la provenienza della serie                            |
| `SeriesUsage`                    | `EXPECTED`, `MINIMUM`, `MAXIMUM`, `AVERAGE`, `BASELINE`, `SET_POINT`, `UPFLEX`, `DOWNFLEX`, `CONSUMPTION`, `PRODUCTION`, `NOMINATED`, `DELIVERED` | `Origin.usage`, il ruolo di mercato della serie                      |
| `MeasurementAuthority`           | `BSP`, `DSO`, `TSO`, `METER_OPERATOR`                                                                                                                             | `Origin.authority`                                                   |
| `BaselineMethod`                 | `BSP_DECLARED`, `HISTORICAL_AVERAGE`, `DSO_DETERMINED`                                                                                                              | `Origin.baseline_method`, `MarketProfile.allowed_baseline_methods` |
| `NeedDirection`                  | `IMPORT`, `EXPORT`                                                                                                                                                    | direzione di modulazione e verso della domanda                         |
| `PowerType`                      | `ACTIVE`, `REACTIVE`, `APPARENT`                                                                                                                                    | `ModulationCapability`, `ParticipationThreshold`, `FlexRequest`  |
| `AggregateType`                  | `UVA`, `PV`, `EV`, `BESS`, `HEAT_PUMP`, `DEMAND_RESPONSE`, `MIXED`                                                                                          | `Aggregate.aggregate_type`                                           |
| `QualificationStatus`            | `DRAFT`, `PENDING_DSO_APPROVAL`, `QUALIFIED`, `REJECTED`                                                                                                          | `FlexInterface.qualification_status` (proiezione corrente)           |
| `EnrollmentStatus`               | `DRAFT`, `REQUESTED`, `PENDING_DSO_APPROVAL`, `QUALIFIED`, `SUSPENDED`, `REVOKED`, `EXPIRED`, `REJECTED`                                                  | `FlexEnrollment.enrollment_status` (record datato)                   |
| `MarketType`                     | `AVAILABILITY_AND_UTILISATION`, `UTILISATION_ONLY`                                                                                                                    | `MarketProfile`, `FlexCompetition`                                 |
| `BidStatus`                      | `DRAFT`, `SUBMITTED`, `ACCEPTED`, `PARTIALLY_ACCEPTED`, `REJECTED`                                                                                              | `FlexBid.status`                                                     |
| `AwardStage`                     | `PRELIMINARY`, `DEFINITIVE`                                                                                                                                           | `BidAward.stage`                                                     |
| `AvailabilityChangeCause`        | `ASSET_FAULT`, `MAINTENANCE`, `ELIGIBILITY_LOSS`, `CONSENT_REVOKED`, `GRID_CONSTRAINT`, `FORECAST_REVISION`, `OTHER`                                        | `AvailabilityDeclaration.cause`                                      |
| `InstructionStatus`              | `ISSUED`, `ACCEPTED`, `REJECTED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `FAILED`, `EXPIRED`                                                            | `FlexInstruction.status`                                             |
| `NominationStatus`               | `CALCULATED`, `SUBMITTED`, `CONFIRMED`, `FAILED`                                                                                                                  | `FlexNomination.status`                                              |
| `SettlementStage`                | `SIMULATED`, `PRELIMINARY`, `RECONCILED`                                                                                                                            | `SettlementDetermination.stage`                                      |
| `GridPerimeterType`              | `PRIMARY_SUBSTATION`, `SECONDARY_SUBSTATION`, `FEEDER`, `ZONE`                                                                                                    | `GridPerimeter.perimeter_type`                                       |
| `ControlGranularity`             | `STATION`, `EVSE`                                                                                                                                                     | `FlexEvcs.control_granularity`                                       |
| `SetpointUnit`                   | `KILOWATT`, `AMPERE`                                                                                                                                                  | `ModulationCapability.setpoint_unit`                                 |
| `ConnectorType`, `CurrentType` | `TYPE2`, `CCS2`, ... / `AC_1_PHASE`, `AC_3_PHASE`, `DC`                                                                                                         | `Evse`                                                               |

### 2.5 `classes`

Ottanta classi, di cui 50 concrete. Sono raggruppate nel file da commenti a banda (`# ====`) che seguono i cinque livelli del paragrafo 3. Ogni classe usa un insieme ricorrente di chiavi:

| Chiave                                                                                                | Significato nello schema                                                                                                                                                                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `abstract`                                                                                          | Interfacce e mixin: non istanziabili, non compaiono nel contenitore.                                                                                                                                                                                                                                       |
| `is_a` / `mixins`                                                                                 | Eredità singola e composizione. Le classi concrete elencano i mixin per esteso (es. `FlexUva: [Asset, Aggregate, FlexInterface]`) perché LinkML non propaga i mixin di un mixin.                                                                                                                       |
| `class_uri`                                                                                         | URI RDF della classe. Le classi con controparte SAREF la riusano (`Property` è `saref:Property`, `Origin` è `s4ener:TimeSeries`, `Asset` è `saref:Device`, `FlexRequest`, `FlexOffer`, `FlexInstruction` sono le omonime `s4ener:`); tutte le altre restano nello spazio `flex:`. |
| `exact_mappings`, `close_mappings`, `related_mappings`, `narrow_mappings`, `broad_mappings` | Allineamento a SAREF/SAREF4ENER senza condividere il `class_uri`.                                                                                                                                                                                                                                        |
| `slots`                                                                                             | Slot globali usati dalla classe.                                                                                                                                                                                                                                                                           |
| `attributes`                                                                                        | Slot propri della classe, con `range`, `required`, `multivalued`, `inlined_as_list`.                                                                                                                                                                                                               |
| `slot_usage`                                                                                        | Restrizioni locali su slot ereditati (es. `derived_from: required: true` sugli aggregati tipizzati).                                                                                                                                                                                                     |
| `unique_keys`                                                                                       | Vincoli di unicità (es. `Origin.series_key`, la coppia `Origin.topic`+`version`, `FlexInstruction.idempotency_key`).                                                                                                                                                                              |
| `annotations`                                                                                       | Metadati per i generatori di UI/GraphQL.                                                                                                                                                                                                                                                                   |

## 3. I cinque livelli del modello

### 3.1 Vocabolario di misura: `Property` e `Origin`

`Property` nomina la grandezza di un asset e ne fissa l'unità (`uom`). Non contiene valori né qualificatori. Un asset ha una sola `Property` per grandezza.

`Origin` è la serie. Contiene la chiave sul time-series DB (`topic`, `series_key`), il riferimento alla `Property` e i qualificatori di serie. Due classificatori ortogonali la descrivono: `type` (provenienza: misurato, previsto, pianificato, stimato, baseline; obbligatorio) e `usage` (ruolo di mercato: baseline, nominato, set-point, erogato, ...; solo per le serie che entrano nel ciclo di mercato). Altri qualificatori: `quantile`, `version`, `producer`, `authority`, `temporal_resolution`, `baseline_method`, `received_at`, `fit_for_settlement`, `valid_from`/`valid_to`. Una serie è immutabile: una nuova determinazione è una nuova `Origin` con `version` incrementata.

A una `Property` corrispondono N `Origin`. La stessa `power_limit` di una colonnina ha una serie `PLANNED`/`SET_POINT` (cosa è stato comandato) e una `ACTUAL`/`MAXIMUM` (cosa è in vigore).

### 3.2 Asset

`Asset` è l'interfaccia radice (astratta, `saref:Device`): `id`, `name`, `tags`, `creation_date` (obbligatoria), `code`, `version`, `additional_measures`, gerarchia fisica `parent`/`child`. Le interfacce di vettore energetico (`ElectricalAsset`, `ThermalAsset`, ...) e le interfacce di misura (`ElectricalBaseMeasures`, `ElectricalActiveMeasures`, ...) aggiungono dati di targa e slot di misura con range `Property`.

Gli asset di sola topologia o contesto conservano il nome semplice e non implementano `FlexInterface`: `Site`, `PDR`, `Zone`, `Transformer`, etc.

`GridPerimeter` è il perimetro di rete pubblicato dal DSO. È il soggetto dell'eleggibilità e della domanda di flessibilità attesa; la sua controparte fisica è un `ElectricalSubstation`, che è opzionale.

### 3.3 Flessibilità

Ogni tecnologia che può erogare flessibilità esiste una volta sola, si chiama `Flex*` e implementa `FlexInterface`. Non esistono coppie tipo semplice / tipo flex né un ripiego generico, quindi abilitare una nuova tecnologia significa aggiungere una classe `Flex*`.

`FlexInterface` è una classe astratta che dichiara:

- le misure stimate ed effettive della flessibilità (`baseline_power`, `estimated_upflex`, etc., tutte con range `Property`)
- la capacità di modulazione offerta dalla risorsa, vedi `ModulationCapability`
- vari collegamenti verso le classi che modellano la parte di mercato

`ModulationCapability` è l'inviluppo di modulazione per una coppia (`power_type`, `direction`)

- range operativi: `min_power`, `max_power`, `ramp_rate_kw_per_min`, etc.
- vocabolario di comando: `setpoint_unit`, `setpoint_step`, `min_command_interval`, `max_schedule_points`, `supports_suspension`.
  È attribuito alla risorsa (`resource`), perché l'ottimizzazione sia indipendente dal protocollo. Il connettore fisico non ne è il soggetto.

Le sei risorse che implementano l'interfaccia di flessibilità: `FlexPv`, `FlexPod`, `FlexHeatPump`, `FlexLoad`, `FlexBess`, `FlexEvcs`.

`Aggregate` che modella l'aggregazione generica di più risorse, la versione specializzata e più comune è `FlexUva`.

### 3.4 Abilitazione

Tutte le seguenti classi modellano relazioni multiple e che vanno auditate nel tempo, come l'abilitazione di risorse o l'aggregazione sotto un Uva.

Record bitemporali in sola aggiunta, tutti con mixin `RecordedFact`:

- `FlexEnrollment` (stato di abilitazione presso il DSO, `enabled_quantity_kw`, `perimeter`, `market_profile`)
- `EndUserConsent` (adesione dell'utente finale)
- `AggregateMembership` (appartenenza datata di una risorsa a un'unità)
- `AggregateInclusion` (inclusione fra unità)
- `MeteringInfrastructure` (idoneità della misura)
- `ExternalIdentifier` (corrispondenza con identificativi esterni).
- `MarketProfile` è la configurazione versionata del profilo di mercato, con `parameters` (`ProfileParameter`, coppie chiave/valore tipizzate) e `thresholds` (`ParticipationThreshold`, soglie minime per `power_type`/`direction`), entrambi inline.

### 3.5 Mercato

Asta: `FlexCompetition` (il prodotto pubblicato dal DSO su un `perimeter`) contiene i `FlexBallot` (gruppi di `FlexInterface` legati ad una certa quota di flessibilità offerta), che contengono inline i `FlexBid`, le offerte di nomina di flessibilità. `BidAward` è l'esito d'asta per una `FlexBid`; `AvailabilityDeclaration` è la variazione di disponibilità dichiarata dal BSP dopo il bid.

Dispacciamento:

- `FlexRequest`, ordine di fornitura del DSO, collegato all'esito d'asta tramite `award`
- `FlexOffer`, offerta di dispacciamento, `produced_by` la risorsa, `includes` una o più `Origin` di setpoint
- `FlexInstruction`, comando verso la risorsa che referenzia la serie temporale che attua la richiesta di flessibilità, tipicamente un setpoint

Nomina e consuntivazione: `FlexNomination` (potenza nominata come serie), `SettlementDetermination`, `SettledAmount`, `RedistributionShare`.

Catena completa: `FlexCompetition → FlexBallot → FlexBid → BidAward → FlexRequest → FlexOffer → FlexInstruction → Origin (SET_POINT)`. `FlexNomination` si affianca all'esito d'asta e la consuntivazione segue a valle.

## 4. Mixin astratti trasversali

| Mixin               | Slot                                                                                           | Chi lo usa                                                                                                           |
| ------------------- | ---------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `EffectivePeriod` | `effective_period_start`, `effective_period_end`                                           | `FlexRequest`, `FlexOffer` (mappati su `s4ener:hasEffectivePeriod`)                                            |
| `RecordedFact`    | `valid_from` (obbl.), `valid_to`, `recorded_at` (obbl.), `recorded_by`, `supersedes` | tutti i record di abilitazione, `BidAward`, `AvailabilityDeclaration`, `FlexNomination`, consuntivazione       |
| `MarketWindow`    | `window_start`, `window_end`                                                               | `FlexCompetition`, `FlexNomination`, `AvailabilityDeclaration`, `SettlementDetermination`, `SettledAmount` |
| `Priced`          | `availability_price_eur`, `utilisation_price_eur`                                          | `FlexCompetition`, `FlexBid`                                                                                     |

`RecordedFact` distingue il tempo di validità (`valid_from`/`valid_to`) dal tempo di registrazione (`recorded_at`). Una correzione non aggiorna il record, ma ne aggiunge uno nuovo con `supersedes` verso quello sostituito. Lo schema esprime questa semantica nella struttura dei record. La sola aggiunta è garantita dal componente di scrittura.

## 5. Come istanziare una configurazione YAML

### 5.1 Il contenitore `FlexibilityGraph`

Una configurazione è un unico documento YAML la cui radice è un'istanza di `FlexibilityGraph`. Ogni chiave di primo livello è una lista `inlined_as_list` di un tipo concreto. Ogni istanza è definita una sola volta, nella lista del proprio tipo; ogni altro riferimento a quell'istanza è il suo `id`.

Collezioni di asset, misura e flessibilità (livelli 1, 2 e 3):

| Chiave          | Tipo                     |
| --------------- | ------------------------ |
| `substations` | `ElectricalSubstation` |
| `perimeters`  | `GridPerimeter`        |
| `uvas`        | `FlexUva`              |
| `pods`        | `FlexPod`              |
| `pvs`         | `FlexPv`               |
| `evs`         | `FlexEvcs`             |
| `loads`       | `FlexLoad`             |
| `properties`  | `Property`             |
| `origins`     | `Origin`               |

Collezioni di abilitazione e mercato (livelli 4 e 5):

| Chiave                        | Tipo                                                      |
| ----------------------------- | --------------------------------------------------------- |
| `market_profiles`           | `MarketProfile`                                         |
| `enrollments`               | `FlexEnrollment`                                        |
| `consents`                  | `EndUserConsent`                                        |
| `memberships`               | `AggregateMembership`                                   |
| `inclusions`                | `AggregateInclusion`                                    |
| `meterings`                 | `MeteringInfrastructure`                                |
| `external_identifiers`      | `ExternalIdentifier`                                    |
| `competitions`              | `FlexCompetition` (con `ballots` e `bids` annidati) |
| `awards`                    | `BidAward`                                              |
| `availability_declarations` | `AvailabilityDeclaration`                               |
| `requests`                  | `FlexRequest`                                           |
| `offers`                    | `FlexOffer`                                             |
| `instructions`              | `FlexInstruction`                                       |
| `nominations`               | `FlexNomination`                                        |
| `settlements`               | `SettlementDetermination`                               |
| `settled_amounts`           | `SettledAmount`                                         |
| `redistribution_shares`     | `RedistributionShare`                                   |

Non esistono collezioni di primo livello per `FlexBess`, `FlexHeatPump`, gli aggregati tipizzati, `Evse`, `ModulationCapability`, `FlexBallot`, `FlexBid`, `ProfileParameter`, `ParticipationThreshold` né per gli asset di sola topologia diversi da `ElectricalSubstation`. `FlexBess`, `FlexHeatPump`, gli aggregati tipizzati e gli asset di topologia vanno aggiunti al contenitore se servono. Le altre classi sono sempre annidate nella classe che le possiede.

### 5.2 Riferimento per `id` o oggetto annidato

Regola: uno slot con `inlined_as_list: true` (o `inlined: true`) nello schema richiede l'oggetto completo; ogni altro slot con range di classe richiede l'`id`.

Annidati (oggetto completo):

- `capabilities` di ogni risorsa flessibile (`ModulationCapability`);
- `evses` di `FlexEvcs` (`Evse`);
- `parameters` e `thresholds` di `MarketProfile`;
- `ballots` di `FlexCompetition` e `bids` di `FlexBallot`.

Tutto il resto è per riferimento (solo `id`), incluse le misure (`session_power: flex:prop/...`), `property` di `Origin`, `origins` di `Property`, `aggregates`, `aggregated_in`, `parent`/`child`, `resource`, `award`, `relates_to_offer`, `time_series`, `includes`.

### 5.3 Convenzione degli identificatori

Gli `id` sono CURIE nel prefisso `flex:`; in RDF si espandono in `https://ribiflex.eu/ns_flexibility/...`. Convenzione osservata in UC-01:

| Prefisso di `id`                                                                                                                                                                                         | Classe                                                                                       |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `flex:asset/<CODICE>`                                                                                                                                                                                    | asset fisici (`ElectricalSubstation`, `FlexPod`, `FlexEvcs`, `FlexLoad`, `FlexPv`) |
| `flex:asset/<EVCS>/EVSE-<n>`                                                                                                                                                                             | `Evse`                                                                                     |
| `flex:node/<UVA>`                                                                                                                                                                                        | `FlexUva`                                                                                  |
| `flex:perimeter/<CP>[/<FEEDER>]`                                                                                                                                                                         | `GridPerimeter`                                                                            |
| `flex:cap/<RISORSA>/<POWER_TYPE>-<DIRECTION>`                                                                                                                                                            | `ModulationCapability`                                                                     |
| `flex:prop/<RISORSA>/<grandezza>`                                                                                                                                                                        | `Property`                                                                                 |
| `flex:origin/<RISORSA>/<grandezza>/<TYPE o etichetta>`                                                                                                                                                   | `Origin`                                                                                   |
| `flex:profile/...`, `flex:param/...`, `flex:threshold/...`                                                                                                                                           | `MarketProfile` e suoi figli                                                               |
| `flex:enrollment/...`, `flex:consent/...`, `flex:membership/<UVA>/<RISORSA>`                                                                                                                         | record di abilitazione                                                                       |
| `flex:competition/...`, `flex:ballot/...`, `flex:bid/...`, `flex:award/...`, `flex:request/...`, `flex:offer/...`, `flex:instruction/...`, `flex:nomination/...`, `flex:declaration/...` | classi di mercato                                                                            |

### 5.4 Campi obbligatori

| Classe                             | Obbligatori                                                            |
| ---------------------------------- | ---------------------------------------------------------------------- |
| ogni asset (`Asset`)             | `id`, `name`, `creation_date`                                    |
| `GridPerimeter`                  | `perimeter_type`                                                     |
| `Property`                       | `id`, `name`, `uom`                                              |
| `Origin`                         | `id`, `name`, `type`, `topic`, `series_key`, `property`    |
| `Aggregate` (quindi `FlexUva`) | `aggregate_type`                                                     |
| aggregati tipizzati                | `derived_from`                                                       |
| `ModulationCapability`           | `id`, `name`, `power_type`, `direction`                        |
| ogni `RecordedFact`              | `valid_from`, `recorded_at`                                        |
| `MarketProfile`                  | `id`, `name`, `version`, `valid_from`                          |
| `ProfileParameter`               | `key`, `value`, `market_profile`                                 |
| `ParticipationThreshold`         | `power_type`, `min_power`, `market_profile`                      |
| `FlexEnrollment`                 | `resource`, `enrollment_status`, `market_profile`, `perimeter` |
| `EndUserConsent`                 | `resource`, `end_user_ref`                                         |
| `AggregateMembership`            | `aggregate`, `resource`                                            |
| `AggregateInclusion`             | `container`, `included`                                            |
| `MeteringInfrastructure`         | `resource`, `settlement_conformant`                                |
| `ExternalIdentifier`             | `system`, `external_key`, `resource`                             |
| `FlexBallot`                     | `competition`                                                        |
| `FlexBid`                        | `offered_capacity`, `status`, `ballot`                           |
| `BidAward`                       | `bid`, `resource`, `stage`                                       |
| `AvailabilityDeclaration`        | `bid`, `resource`, `available_capacity_kw`, `cause`            |
| `FlexRequest`                    | `award`, `requested_power_kw`                                      |
| `FlexOffer`                      | `creation_time`, `produced_by`                                     |
| `FlexInstruction`                | `status`, `relates_to_offer`                                       |
| `FlexNomination`                 | `resource`, `market_profile`, `nominated_power`, `status`      |
| `SettlementDetermination`        | `resource`, `market_profile`, `stage`                            |
| `SettledAmount`                  | `resource`, `settled_amount_eur`                                   |
| `RedistributionShare`            | `settled_amount`, `beneficiary_resource`, `amount_eur`           |

`id` è obbligatorio per ogni classe.
Formati:

- i `datetime` vanno scritti con offset (`"2026-09-17T18:00:00+02:00"`) e tra virgolette
- le durate seguono il pattern di `IsoDuration` (`PT15M`)
- i valori di enum vanno scritti esattamente come in `permissible_values` (maiuscoli con underscore)

### 5.5 Esempio minimo, passo per passo

Una configurazione minima con una cabina primaria, un feeder, una UVA e una colonnina OCPP, con la grandezza `power_limit` e la sua serie di riscontro, più profilo di mercato, abilitazione e appartenenza. I valori sono tratti da UC-01.

```yaml
# 1. Cabina primaria e perimetri di rete
substations:
  - id: flex:asset/CP-NORD
    name: Cabina Primaria Nord
    creation_date: "2005-04-01T00:00:00+02:00"
    code: CP-NORD

perimeters:
  - id: flex:perimeter/CP-NORD
    name: Cabina Primaria Nord
    creation_date: "2005-04-01T00:00:00+02:00"
    perimeter_type: PRIMARY_SUBSTATION
    dso_name: E-Distribuzione
    substation: flex:asset/CP-NORD
  - id: flex:perimeter/CP-NORD/F4
    name: Cabina Primaria Nord - Feeder 4
    creation_date: "2005-04-01T00:00:00+02:00"
    perimeter_type: FEEDER
    dso_name: E-Distribuzione
    parent_perimeter: flex:perimeter/CP-NORD

# 2. L'unita' di aggregazione (proiezione corrente della composizione)
uvas:
  - id: flex:node/UVA-EXAMPLE-02
    name: UVA Esempio-02
    creation_date: "2026-02-10T00:00:00+01:00"
    aggregate_type: UVA
    qualification_status: QUALIFIED
    aggregates:
      - flex:asset/EVCS-EXAMPLE-A

# 3. La risorsa flessibile, con EVSE e inviluppo di modulazione annidati
evs:
  - id: flex:asset/EVCS-EXAMPLE-A
    name: Colonnina AC OCPP Magazzino Esempio
    creation_date: "2025-04-01T00:00:00+02:00"
    nominal_power: 44
    evse_count: 2
    control_granularity: EVSE
    qualification_status: QUALIFIED
    aggregated_in:
      - flex:node/UVA-EXAMPLE-02
    power_limit: flex:prop/EVCS-EXAMPLE-A/power_limit      # riferimento per id
    evses:
      - id: flex:asset/EVCS-EXAMPLE-A/EVSE-1
        name: EVSE 1 Magazzino Esempio
        creation_date: "2025-04-01T00:00:00+02:00"
        evse_number: 1
        current_type: AC_3_PHASE
        max_power: 22.0
    capabilities:
      - id: flex:cap/EVCS-EXAMPLE-A/ACTIVE-IMPORT
        name: Riduzione della potenza di ricarica per EVSE
        power_type: ACTIVE
        direction: IMPORT
        min_power: 8.4
        max_power: 44.0
        setpoint_unit: KILOWATT
        setpoint_step: 0.1
        min_command_interval: PT30S
        max_schedule_points: 24
        resource: flex:asset/EVCS-EXAMPLE-A

# 4. La grandezza e la sua serie
properties:
  - id: flex:prop/EVCS-EXAMPLE-A/power_limit
    name: Limite di potenza in vigore EVCS-EXAMPLE-A
    uom: KILOWATT
    origins:
      - flex:origin/EVCS-EXAMPLE-A/power_limit/ACTUAL

origins:
  - id: flex:origin/EVCS-EXAMPLE-A/power_limit/ACTUAL
    name: Limite di potenza applicato EVCS-EXAMPLE-A
    type: ACTUAL
    usage: MAXIMUM
    topic: ev/esempio-a/power_limit
    series_key: ev/esempio-a/power_limit#v1
    version: 1
    property: flex:prop/EVCS-EXAMPLE-A/power_limit
    source: ocpp-connector
    authority: BSP
    temporal_resolution: PT1M

# 5. Profilo di mercato, abilitazione e composizione autoritativa
market_profiles:
  - id: flex:profile/EDIS-2026-B
    name: Profilo E-Distribuzione 2026 - servizio locale di flessibilita'
    version: 1
    valid_from: "2026-01-01T00:00:00+01:00"
    market_type: AVAILABILITY_AND_UTILISATION
    relevant_period: PT15M
    thresholds:
      - id: flex:threshold/EDIS-2026-B/ACTIVE-IMPORT
        power_type: ACTIVE
        direction: IMPORT
        min_power: 50.0
        market_profile: flex:profile/EDIS-2026-B

enrollments:
  - id: flex:enrollment/EVCS-EXAMPLE-A/1
    resource: flex:asset/EVCS-EXAMPLE-A
    enrollment_status: QUALIFIED
    market_profile: flex:profile/EDIS-2026-B
    perimeter: flex:perimeter/CP-NORD/F4
    enabled_quantity_kw: 44.0
    valid_from: "2026-07-01T00:00:00+02:00"
    recorded_at: "2026-06-25T09:00:00+02:00"
    recorded_by: dso-gateway

memberships:
  - id: flex:membership/UVA-EXAMPLE-02/EVCS-EXAMPLE-A
    aggregate: flex:node/UVA-EXAMPLE-02
    resource: flex:asset/EVCS-EXAMPLE-A
    enabled_quantity_contribution: 44.0
    valid_from: "2026-07-01T00:00:00+02:00"
    recorded_at: "2026-06-25T09:25:00+02:00"
    recorded_by: bsp-m
```

Il ciclo di mercato si aggiunge nello stesso documento con le collezioni `competitions` (con `ballots` e `bids` annidati), `awards`, `nominations`, `requests`, `offers`, `instructions`, `availability_declarations`. Il file `use_cases/uc_01/uc_01_instance_actuation.yaml` ne è l'esempio, con le avvertenze riportate nel [README di UC-01](../use_cases/uc_01/README.md).

Per aggiungere una nuova risorsa dello stesso tipo basta accodarla alla lista giusta, dichiararne le `Property` e le `Origin`, registrarne `FlexEnrollment` e `AggregateMembership` e aggiungerla ad `aggregates` dell'unità. Per aggiungere una nuova tecnologia va prima creata la classe `Flex*` nello schema e la relativa lista nel contenitore.

## 6. Validazione e conversione

I comandi si lanciano dalla cartella `schema/`. `linkml-convert` risolve gli `imports` relativi rispetto alla directory corrente.

```bash
cd schema

# Validazione strutturale contro il contenitore
linkml-validate -s flexibility_dataset.linkml.yaml -C FlexibilityGraph \
    ../use_cases/uc_01/uc_01_instance_graph.yaml

# Conversione in Turtle
linkml-convert -s flexibility_dataset.linkml.yaml -C FlexibilityGraph -t ttl \
    -o ../use_cases/uc_01/uc_01_instance_graph.ttl \
    ../use_cases/uc_01/uc_01_instance_graph.yaml

# Documentazione HTML/Markdown generata dallo schema
gen-doc -d ../docs/generated flexibility_schema.linkml.yaml
```

`linkml-validate` verifica tipi, campi obbligatori, enum, pattern e forma del contenitore. Alcuni vincoli del dominio non sono esprimibili in LinkML e sono affidati a regole SHACL esterne, eseguite con `pyshacl`: la coerenza fra `type` e `usage` di `Origin`, il valore di `aggregate_type` fissato per ciascun aggregato tipizzato, l'unicità della tripla (`resource`, `power_type`, `direction`) su `ModulationCapability`.

Nel Turtle generato le istanze dichiarano il solo tipo foglia: l'appartenenza a `flex:FlexInterface` o `saref:Device` va derivata per inferenza RDFS caricando l'ontologia generata dallo schema.

## 7. Riferimenti

- LinkML: [https://linkml.io/linkml/](https://linkml.io/linkml/)
- SAREF core: [https://saref.etsi.org/core/](https://saref.etsi.org/core/)
- SAREF4ENER (ETSI TS 103 410-1): [https://saref.etsi.org/saref4ener/](https://saref.etsi.org/saref4ener/)
- Caso d'uso UC-01: [`use_cases/uc_01/README.md`](../use_cases/uc_01/README.md)
