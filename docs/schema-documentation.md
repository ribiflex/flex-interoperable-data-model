# Documentazione dello schema `flexibility_schema.linkml.yaml`

Questo documento descrive la struttura del metamodello del dominio Flessibilità e spiega come scrivere una configurazione YAML che lo istanzia, sul modello di `use_cases/uc_01/uc_01_instance_graph.yaml`. Non sostituisce le `description:` dello schema, che restano la fonte autoritativa per ogni classe e slot: ne dà la mappa.

Versione di riferimento dello schema: 5.5.1 (annotazione `version` di `SchemaMetadata`).

## 1. File coinvolti

| File | Ruolo |
|---|---|
| `schema/flexibility_schema.linkml.yaml` | Schema di dominio. Definisce prefissi, subset, tipi, slot globali, enum e classi. Non ha una classe radice: ogni istanza è identificata da `id` e i riferimenti fra istanze sono per identificatore. |
| `schema/flexibility_dataset.linkml.yaml` | Contenitore di serializzazione. Importa lo schema di dominio e aggiunge la sola classe `FlexibilityGraph` (`tree_root: true`), con una lista per tipo concreto. È lo schema contro cui si validano le configurazioni. |

Lo schema è uno, i backend sono tre. I subset dichiarati in `subsets:` nominano le lane di persistenza:

- `graph_lane`, grafo (Dgraph/GraphQL): anagrafica asset, `Property`, `Origin`, aggregazione, `FlexInterface`, `ModulationCapability`, `GridPerimeter`.
- `market_lane`, DB relazionale: mercato, abilitazione, accountability, cioè tutto ciò che genera obbligazioni e deve restare ricostruibile.
- `timeseries_lane`, time-series DB esterno: non ospita classi dello schema. I valori campionati sono indirizzati da `Origin.topic` e identificati da `Origin.series_key`.

Ogni classe dichiara `in_subset:` per la lane di appartenenza. Nessun generatore LinkML applica `in_subset`: è una dichiarazione consumata da strumenti esterni al repository (lo schema cita `scripts/lanes.py`, `graphqlgen.py`, `sqltablegen`, non inclusi qui). Analogamente le regole SHACL di conformità al JRC Code of Conduct e di lift verso SAREF4ENER, citate come `flexibility_coc.shacl.ttl`, non fanno parte di questo repository.

## 2. Struttura del file dello schema

Il file segue l'ordine canonico di uno schema LinkML.

### 2.1 Intestazione

| Chiave | Valore / uso |
|---|---|
| `id` | `https://example.org/flexibility`, base URI dello schema. |
| `name` | `flexibility-schema`. |
| `description` | Testo esteso con la regola fondante, i cinque livelli, le due lane e le convenzioni. Da leggere per intero prima di modificare lo schema. |
| `prefixes` | `linkml`, `flex` (namespace proprio), `brainwatt` (schema EMS di provenienza), `brick`, `s4bldg`, `s4ener`, `saref`, `om`, `foaf`, `time`, `xsd`. |
| `default_prefix` | `flex`: ogni classe o slot senza `class_uri`/`slot_uri` esplicito atterra in `https://example.org/flexibility/`. |
| `imports` | `linkml:types` soltanto. Lo schema EMS non è importato: la continuità è dichiarata per mapping. |
| `default_range` | `string`. |

### 2.2 `subsets`

Le tre lane di persistenza descritte nel paragrafo 1.

### 2.3 `types`

Un solo tipo custom, `IsoDuration`: stringa con `uri: xsd:duration` e pattern ISO-8601 (`PT15M`, `PT2H`, `P1D`). È il range di tutte le durate (`temporal_resolution`, `response_time`, `min_modulation_duration`, `relevant_period`, ...). La forma `HH:MM:SS` non è ammessa.

### 2.4 `slots` globali

Ventisette slot dichiarati a livello di schema perché condivisi da più classi. Tutto il resto è dichiarato come `attributes:` dentro la classe che lo possiede. Gli slot globali si dividono in tre gruppi, riconoscibili dall'annotazione `kind`:

- descrittivi (`kind: field`): `id` (identificatore, obbligatorio), `name` (obbligatorio dove usato), `tags`, `external_id`;
- misure condivise (`kind: measure`, range `Property`): `voltage`, `current`, `active_power`, `active_energy`, `produced_active_energy`, `thermal_energy`, `cooling_energy`, `ambient_temperature`, ...;
- dati di targa condivisi (`kind: technical_data`, range scalare): `nominal_power`, `serial_number`, `provider`, `customer_type`, `served_area`, `area`, ...

### 2.5 `enums`

Ventidue enumerazioni. Dove esiste un individuo corrispondente in SAREF4ENER, il valore porta `meaning:` e in RDF viene reso con quell'URI; altrimenti resta una stringa. Le principali:

| Enum | Valori | Dove si usa |
|---|---|---|
| `Uom` | `KILOWATT`, `KILOWATT_HOUR`, `PERCENT`, `NONE`, `EURO_PER_KILOWATT_HOUR`, ... (54 valori) | `Property.uom`, `ProfileParameter.uom` |
| `OriginType` | `ACTUAL`, `FORECASTED`, `PLANNED`, `ESTIMATED`, `BASELINE`, `ACTUAL_15MINUTES`, `ACTUAL_1HOUR`, ... | `Origin.type`, la provenienza della serie |
| `SeriesUsage` | `EXPECTED`, `MINIMUM`, `MAXIMUM`, `AVERAGE`, `BASELINE`, `SET_POINT`, `UPFLEX`, `DOWNFLEX`, `CONSUMPTION`, `PRODUCTION`, `NOMINATED`, `DELIVERED` | `Origin.usage`, il ruolo di mercato della serie |
| `MeasurementAuthority` | `BSP`, `DSO`, `TSO`, `METER_OPERATOR` | `Origin.authority` |
| `BaselineMethod` | `BSP_DECLARED`, `HISTORICAL_AVERAGE`, `DSO_DETERMINED` | `Origin.baseline_method`, `MarketProfile.allowed_baseline_methods` |
| `NeedDirection` | `IMPORT`, `EXPORT` | direzione di modulazione e verso della domanda |
| `PowerType` | `ACTIVE`, `REACTIVE`, `APPARENT` | `ModulationCapability`, `ParticipationThreshold`, `FlexRequest` |
| `AggregateType` | `UVA`, `PV`, `EV`, `BESS`, `HEAT_PUMP`, `DEMAND_RESPONSE`, `MIXED` | `Aggregate.aggregate_type` |
| `QualificationStatus` | `DRAFT`, `PENDING_DSO_APPROVAL`, `QUALIFIED`, `REJECTED` | `FlexInterface.qualification_status` (proiezione corrente) |
| `EnrollmentStatus` | `DRAFT`, `REQUESTED`, `PENDING_DSO_APPROVAL`, `QUALIFIED`, `SUSPENDED`, `REVOKED`, `EXPIRED`, `REJECTED` | `FlexEnrollment.enrollment_status` (record datato) |
| `MarketType` | `AVAILABILITY_AND_UTILISATION`, `UTILISATION_ONLY` | `MarketProfile`, `FlexCompetition` |
| `BidStatus` | `DRAFT`, `SUBMITTED`, `ACCEPTED`, `PARTIALLY_ACCEPTED`, `REJECTED` | `FlexBid.status` |
| `AwardStage` | `PRELIMINARY`, `DEFINITIVE` | `BidAward.stage` |
| `AvailabilityChangeCause` | `ASSET_FAULT`, `MAINTENANCE`, `ELIGIBILITY_LOSS`, `CONSENT_REVOKED`, `GRID_CONSTRAINT`, `FORECAST_REVISION`, `OTHER` | `AvailabilityDeclaration.cause` |
| `InstructionStatus` | `ISSUED`, `ACCEPTED`, `REJECTED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, `FAILED`, `EXPIRED` | `FlexInstruction.status` |
| `NominationStatus` | `CALCULATED`, `SUBMITTED`, `CONFIRMED`, `FAILED` | `FlexNomination.status` |
| `SettlementStage` | `SIMULATED`, `PRELIMINARY`, `RECONCILED` | `SettlementDetermination.stage` |
| `GridPerimeterType` | `PRIMARY_SUBSTATION`, `SECONDARY_SUBSTATION`, `FEEDER`, `ZONE` | `GridPerimeter.perimeter_type` |
| `ControlGranularity` | `STATION`, `EVSE` | `FlexEvcs.control_granularity` |
| `SetpointUnit` | `KILOWATT`, `AMPERE` | `ModulationCapability.setpoint_unit` |
| `ConnectorType`, `CurrentType` | `TYPE2`, `CCS2`, ... / `AC_1_PHASE`, `AC_3_PHASE`, `DC` | `Evse` |

### 2.6 `classes`

Ottanta classi, di cui 50 concrete. Sono raggruppate nel file da commenti a banda (`# ====`) che seguono i cinque livelli del paragrafo 3. Ogni classe usa un insieme ricorrente di chiavi:

| Chiave | Significato nello schema |
|---|---|
| `in_subset` | Lane di persistenza. |
| `abstract` | Interfacce e mixin: non istanziabili, non compaiono nel contenitore. |
| `is_a` / `mixins` | Eredità singola e composizione. Le classi concrete elencano i mixin per esteso (es. `FlexUva: [Asset, Aggregate, FlexInterface]`) perché LinkML non propaga i mixin di un mixin. |
| `class_uri` | URI RDF della classe. Le classi con controparte SAREF la riusano (`Property` è `saref:Property`, `Origin` è `s4ener:TimeSeries`, `Asset` è `saref:Device`, `FlexRequest`, `FlexOffer`, `FlexInstruction` sono le omonime `s4ener:`); tutte le altre restano nello spazio `flex:`. |
| `exact_mappings`, `close_mappings`, `related_mappings`, `narrow_mappings`, `broad_mappings` | Allineamento a SAREF/SAREF4ENER e allo schema EMS (`brainwatt:`) senza condividere il `class_uri`. |
| `slots` | Slot globali usati dalla classe. |
| `attributes` | Slot propri della classe, con `range`, `required`, `multivalued`, `inlined_as_list`. |
| `slot_usage` | Restrizioni locali su slot ereditati (es. `derived_from: required: true` sugli aggregati tipizzati). |
| `unique_keys` | Vincoli di unicità (es. `Origin.series_key`, la coppia `Origin.topic`+`version`, `FlexInstruction.idempotency_key`). |
| `annotations` | Metadati per i generatori di UI/GraphQL: `kind` (`asset`, `field`, `measure`, `technical_data`, `relation`), `title`, `icon`, `section`/`subsection`, `uom`, `has_inverse`, `direction`, `search_by`. L'insieme di chiavi è chiuso: le citazioni di standard vanno in `description:` o nei commenti, mai nelle annotations. |

## 3. I cinque livelli del modello

### 3.1 Vocabolario di misura: `Property` e `Origin`

`Property` nomina la grandezza di un asset e ne fissa l'unità (`uom`). Non porta valori né qualificatori. Un asset ha una sola `Property` per grandezza.

`Origin` è la serie. Porta la chiave sul time-series DB (`topic`, `series_key`), il riferimento alla `Property` e i qualificatori di serie. Due classificatori ortogonali: `type` (provenienza: misurato, previsto, pianificato, stimato, baseline; obbligatorio) e `usage` (ruolo di mercato: baseline, nominato, set-point, erogato, ...; solo per le serie che entrano nel ciclo di mercato). Altri qualificatori: `quantile`, `version`, `producer`, `authority`, `temporal_resolution`, `baseline_method`, `received_at`, `fit_for_settlement`, `valid_from`/`valid_to`. Una serie è immutabile: una nuova determinazione è una nuova `Origin` con `version` incrementata.

Una `Property`, N `Origin`: la stessa `power_limit` di una colonnina ha una serie `PLANNED`/`SET_POINT` (cosa è stato comandato) e una `ACTUAL`/`MAXIMUM` (cosa è in vigore).

### 3.2 Asset

`Asset` è l'interfaccia radice (astratta, `saref:Device`): `id`, `name`, `tags`, `creation_date` (obbligatoria), `code`, `additional_measures`, gerarchia fisica `parent`/`child`. Le interfacce di vettore energetico (`ElectricalAsset`, `ThermalAsset`, `CoolingAsset`, `GasAsset`, `ISO50001Asset`) e le interfacce di misura (`ElectricalBaseMeasures`, `ElectricalActiveMeasures`, `ImportedExportedElectricalActiveMeasures`, `AirMeasures`, `GasMeasures`, `ThermalMeasures`, ...) aggiungono dati di targa e slot di misura con range `Property`.

Gli asset di sola topologia o contesto conservano il nome semplice e non implementano `FlexInterface`: `Site`, `PDR`, `Zone`, `Transformer`, `Machinery`, `FunctionalDestination`, `ElectricalSubstation`, `HeatPlant`, `SteamBoiler`, `AHUPlant`, `AHU`, `CompressedAirPlant`, `Compressor`, `MultipurposePump`.

`GridPerimeter` è il perimetro di rete pubblicato dal DSO (`perimeter_type`, `dso_name`, `parent_perimeter`, `substation`, `flexibility_demand`). È il soggetto dell'eleggibilità e della domanda di flessibilità attesa; la sua controparte fisica è un `ElectricalSubstation`.

### 3.3 Flessibilità

Regola fondante: **un tipo per tecnologia**. Ogni tecnologia che può erogare flessibilità esiste una volta sola, si chiama `Flex*` e implementa `FlexInterface`. Non esistono coppie tipo semplice / tipo flex né un ripiego generico. Abilitare una nuova tecnologia significa aggiungere una classe `Flex*`.

`FlexInterface` (astratta) porta le misure stimate e effettive della flessibilità (`baseline_power`, `estimated_upflex`, `actual_upflex`, `estimated_downflex`, `actual_downflex`, `estimated_flex_energy`, `delivered_flex_energy`, `realized_active_power`, tutte con range `Property`), `need_direction`, `qualification_status` (proiezione corrente, non autoritativa), `capabilities` (lista inline di `ModulationCapability`), `aggregated_in` e gli inversi verso i record di abilitazione e di mercato (`enrollments`, `consents`, `memberships`, `ballots`, `offers`, `nominations`, `metering_records`, `identity_bindings`). È anche il punto d'ingresso polimorfico della lane di mercato: `FlexBallot.flex_assets`, `FlexBid.resource`, `BidAward.resource`, `FlexOffer.produced_by` e `Aggregate.aggregates` hanno tutti questo range.

`ModulationCapability` è l'inviluppo di modulazione per una coppia (`power_type`, `direction`): `min_power`, `max_power`, `ramp_rate_kw_per_min`, `response_time`, `recovery_period`, `min_modulation_duration`, `max_modulation_duration`, e il vocabolario di comando `setpoint_unit`, `setpoint_step`, `min_command_interval`, `max_schedule_points`, `supports_suspension`. Sta sulla risorsa, non sul connettore, perché l'ottimizzazione sia indipendente dal protocollo.

Le sei risorse: `FlexPv`, `FlexPod`, `FlexHeatPump`, `FlexLoad`, `FlexBess`, `FlexEvcs`. `FlexEvcs` è la stazione di ricarica, unica classe della ricarica che implementa `FlexInterface`; `Evse` (non flessibile) ne documenta la decomposizione fisica tramite `FlexEvcs.evses`, indipendentemente da `control_granularity`.

Gli aggregati: `Aggregate` (astratta, `aggregate_type`, `aggregates`, `derived_from`/`derived_aggregates`) e le concrete `FlexUva` (aggregato generico, l'UVA) e i tipizzati `FlexPvAggregate`, `FlexEvAggregate`, `FlexBessAggregate`, che esistono solo per derivazione (`derived_from` obbligatorio). `Aggregate.aggregates` è la proiezione corrente; la composizione autoritativa e datata sta in `AggregateMembership`.

### 3.4 Abilitazione

Record bitemporali in sola aggiunta, tutti con mixin `RecordedFact`: `FlexEnrollment` (stato di abilitazione presso il DSO, `enabled_quantity_kw`, `perimeter`, `market_profile`), `EndUserConsent` (adesione dell'utente finale), `AggregateMembership` (appartenenza datata di una risorsa a un'unità), `AggregateInclusion` (inclusione fra unità), `MeteringInfrastructure` (idoneità della misura), `ExternalIdentifier` (corrispondenza con identificativi esterni).

`MarketProfile` è la configurazione versionata del profilo di mercato, con `parameters` (`ProfileParameter`, coppie chiave/valore tipizzate) e `thresholds` (`ParticipationThreshold`, soglie minime per `power_type`/`direction`), entrambi inline.

### 3.5 Mercato

Corsia di asta: `FlexCompetition` (il prodotto pubblicato dal DSO su un `perimeter`) contiene inline i `FlexBallot` (sessioni di raccolta), che contengono inline i `FlexBid`. `BidAward` è l'esito d'asta per bid e stadio; `AvailabilityDeclaration` è la variazione di disponibilità dichiarata dal BSP dopo il bid.

Corsia di dispacciamento: `FlexRequest` (ordine di fornitura del DSO, pende dall'`award` e non punta alla risorsa), `FlexOffer` (offerta di dispacciamento, `produced_by` la risorsa, `includes` una o più `Origin` di setpoint), `FlexInstruction` (comando verso la risorsa: `relates_to_offer`, `time_series`, `recipient`, `issued_at`, `execution_time`, `expires_at`, `idempotency_key`, `status`, `rejection_reason`, `acknowledged_at`, `abnormal_condition`).

Nomina e consuntivazione: `FlexNomination` (potenza nominata come serie), `SettlementDetermination`, `SettledAmount`, `RedistributionShare`.

Catena completa: `FlexCompetition → FlexBallot → FlexBid → BidAward → FlexRequest → FlexOffer → FlexInstruction → Origin (SET_POINT)`, con `FlexNomination` a lato dell'esito e la consuntivazione a valle.

## 4. Mixin astratti trasversali

| Mixin | Slot | Chi lo usa |
|---|---|---|
| `EffectivePeriod` | `effective_period_start`, `effective_period_end` | `FlexRequest`, `FlexOffer` (mappati su `s4ener:hasEffectivePeriod`) |
| `RecordedFact` | `valid_from` (obbl.), `valid_to`, `recorded_at` (obbl.), `recorded_by`, `supersedes` | tutti i record di abilitazione, `BidAward`, `AvailabilityDeclaration`, `FlexNomination`, consuntivazione |
| `MarketWindow` | `window_start`, `window_end` | `FlexCompetition`, `FlexNomination`, `AvailabilityDeclaration`, `SettlementDetermination`, `SettledAmount` |
| `Priced` | `availability_price_eur`, `utilisation_price_eur` | `FlexCompetition`, `FlexBid` |

`RecordedFact` distingue il tempo di validità (`valid_from`/`valid_to`) dal tempo di registrazione (`recorded_at`). Una correzione non aggiorna il record: ne aggiunge uno nuovo con `supersedes` verso quello sostituito. L'append-only è garantito dal componente di scrittura, non dallo schema.

## 5. Come istanziare una configurazione YAML

### 5.1 Il contenitore `FlexibilityGraph`

Una configurazione è un unico documento YAML la cui radice è un'istanza di `FlexibilityGraph`. Ogni chiave di primo livello è una lista `inlined_as_list` di un tipo concreto. Ogni istanza è definita una sola volta, nella lista del proprio tipo; ogni altro riferimento a quell'istanza è il suo `id`.

Collezioni della lane di grafo:

| Chiave | Tipo |
|---|---|
| `substations` | `ElectricalSubstation` |
| `perimeters` | `GridPerimeter` |
| `uvas` | `FlexUva` |
| `pods` | `FlexPod` |
| `pvs` | `FlexPv` |
| `evs` | `FlexEvcs` |
| `loads` | `FlexLoad` |
| `properties` | `Property` |
| `origins` | `Origin` |

Collezioni della lane di mercato:

| Chiave | Tipo |
|---|---|
| `market_profiles` | `MarketProfile` |
| `enrollments` | `FlexEnrollment` |
| `consents` | `EndUserConsent` |
| `memberships` | `AggregateMembership` |
| `inclusions` | `AggregateInclusion` |
| `meterings` | `MeteringInfrastructure` |
| `external_identifiers` | `ExternalIdentifier` |
| `competitions` | `FlexCompetition` (con `ballots` e `bids` annidati) |
| `awards` | `BidAward` |
| `availability_declarations` | `AvailabilityDeclaration` |
| `requests` | `FlexRequest` |
| `offers` | `FlexOffer` |
| `instructions` | `FlexInstruction` |
| `nominations` | `FlexNomination` |
| `settlements` | `SettlementDetermination` |
| `settled_amounts` | `SettledAmount` |
| `redistribution_shares` | `RedistributionShare` |

Non esistono collezioni di primo livello per `FlexBess`, `FlexHeatPump`, gli aggregati tipizzati, `Evse`, `ModulationCapability`, `FlexBallot`, `FlexBid`, `ProfileParameter`, `ParticipationThreshold` né per gli asset di sola topologia diversi da `ElectricalSubstation`: i primi vanno aggiunti al contenitore se servono, gli altri sono sempre annidati nella classe che li possiede.

### 5.2 Riferimento per `id` o oggetto annidato

Regola: uno slot con `inlined_as_list: true` (o `inlined: true`) nello schema richiede l'oggetto completo; ogni altro slot con range di classe richiede l'`id`.

Annidati (oggetto completo):

- `capabilities` di ogni risorsa flessibile (`ModulationCapability`);
- `evses` di `FlexEvcs` (`Evse`);
- `parameters` e `thresholds` di `MarketProfile`;
- `ballots` di `FlexCompetition` e `bids` di `FlexBallot`.

Per riferimento (solo `id`): tutto il resto, incluse le misure (`session_power: flex:prop/...`), `property` di `Origin`, `origins` di `Property`, `aggregates`, `aggregated_in`, `parent`/`child`, `resource`, `award`, `relates_to_offer`, `time_series`, `includes`.

### 5.3 Convenzione degli identificatori

Gli `id` sono CURIE nel prefisso `flex:`; in RDF si espandono in `https://example.org/flexibility/...`. Convenzione osservata in UC-01:

| Prefisso di `id` | Classe |
|---|---|
| `flex:asset/<CODICE>` | asset fisici (`ElectricalSubstation`, `FlexPod`, `FlexEvcs`, `FlexLoad`, `FlexPv`) |
| `flex:asset/<EVCS>/EVSE-<n>` | `Evse` |
| `flex:node/<UVA>` | `FlexUva` |
| `flex:perimeter/<CP>[/<FEEDER>]` | `GridPerimeter` |
| `flex:cap/<RISORSA>/<POWER_TYPE>-<DIRECTION>` | `ModulationCapability` |
| `flex:prop/<RISORSA>/<grandezza>` | `Property` |
| `flex:origin/<RISORSA>/<grandezza>/<TYPE o etichetta>` | `Origin` |
| `flex:profile/...`, `flex:param/...`, `flex:threshold/...` | `MarketProfile` e suoi figli |
| `flex:enrollment/...`, `flex:consent/...`, `flex:membership/<UVA>/<RISORSA>` | record di abilitazione |
| `flex:competition/...`, `flex:ballot/...`, `flex:bid/...`, `flex:award/...`, `flex:request/...`, `flex:offer/...`, `flex:instruction/...`, `flex:nomination/...`, `flex:declaration/...` | lane di mercato |

### 5.4 Campi obbligatori da conoscere

| Classe | Obbligatori |
|---|---|
| ogni asset (`Asset`) | `id`, `name`, `creation_date` |
| `Property` | `id`, `name`, `uom` |
| `Origin` | `id`, `name`, `type`, `topic`, `series_key`, `property` |
| `Aggregate` (quindi `FlexUva`) | `aggregate_type` |
| aggregati tipizzati | `derived_from` |
| `ModulationCapability` | `id`, `name`, `power_type`, `direction` |
| ogni `RecordedFact` | `valid_from`, `recorded_at` |
| `FlexInstruction` | `status`, `relates_to_offer` |

Formati: i `datetime` vanno scritti con offset (`"2026-09-17T18:00:00+02:00"`) e tra virgolette; le durate seguono il pattern di `IsoDuration` (`PT15M`); i valori di enum vanno scritti esattamente come in `permissible_values` (maiuscoli con underscore).

### 5.5 Esempio minimo, passo per passo

Una configurazione minima con una cabina primaria, un feeder, una UVA e una colonnina OCPP, con la grandezza `power_limit` e la sua serie di riscontro, più profilo di mercato, abilitazione e appartenenza. I valori sono tratti da UC-01.

```yaml
# 1. Cabina primaria e perimetri di rete
substations:
  - id: flex:asset/CP-REGGIO-NORD
    name: Cabina Primaria Reggio Emilia Nord
    creation_date: "2005-04-01T00:00:00+02:00"
    code: CP-REGGIO-NORD

perimeters:
  - id: flex:perimeter/CP-REGGIO-NORD
    name: Cabina Primaria Reggio Emilia Nord
    creation_date: "2005-04-01T00:00:00+02:00"
    perimeter_type: PRIMARY_SUBSTATION
    dso_name: E-Distribuzione
    substation: flex:asset/CP-REGGIO-NORD
  - id: flex:perimeter/CP-REGGIO-NORD/F4
    name: Cabina Primaria Reggio Emilia Nord - Feeder 4
    creation_date: "2005-04-01T00:00:00+02:00"
    perimeter_type: FEEDER
    dso_name: E-Distribuzione
    parent_perimeter: flex:perimeter/CP-REGGIO-NORD

# 2. L'unita' di aggregazione (proiezione corrente della composizione)
uvas:
  - id: flex:node/UVA-RUBIERA-02
    name: UVA Rubiera-02
    creation_date: "2026-02-10T00:00:00+01:00"
    aggregate_type: UVA
    qualification_status: QUALIFIED
    aggregates:
      - flex:asset/EVCS-RUBIERA-A

# 3. La risorsa flessibile, con EVSE e inviluppo di modulazione annidati
evs:
  - id: flex:asset/EVCS-RUBIERA-A
    name: Colonnina AC OCPP Magazzino Rubiera
    creation_date: "2025-04-01T00:00:00+02:00"
    nominal_power: 44
    evse_count: 2
    control_granularity: EVSE
    qualification_status: QUALIFIED
    aggregated_in:
      - flex:node/UVA-RUBIERA-02
    power_limit: flex:prop/EVCS-RUBIERA-A/power_limit      # riferimento per id
    evses:
      - id: flex:asset/EVCS-RUBIERA-A/EVSE-1
        name: EVSE 1 Magazzino Rubiera
        creation_date: "2025-04-01T00:00:00+02:00"
        evse_number: 1
        current_type: AC_3_PHASE
        max_power: 22.0
    capabilities:
      - id: flex:cap/EVCS-RUBIERA-A/ACTIVE-IMPORT
        name: Riduzione della potenza di ricarica per EVSE
        power_type: ACTIVE
        direction: IMPORT
        min_power: 8.4
        max_power: 44.0
        setpoint_unit: KILOWATT
        setpoint_step: 0.1
        min_command_interval: PT30S
        max_schedule_points: 24
        resource: flex:asset/EVCS-RUBIERA-A

# 4. La grandezza e la sua serie
properties:
  - id: flex:prop/EVCS-RUBIERA-A/power_limit
    name: Limite di potenza in vigore EVCS-RUBIERA-A
    uom: KILOWATT
    origins:
      - flex:origin/EVCS-RUBIERA-A/power_limit/ACTUAL

origins:
  - id: flex:origin/EVCS-RUBIERA-A/power_limit/ACTUAL
    name: Limite di potenza applicato EVCS-RUBIERA-A
    type: ACTUAL
    usage: MAXIMUM
    topic: ev/rubiera-a/power_limit
    series_key: ev/rubiera-a/power_limit#v1
    version: 1
    property: flex:prop/EVCS-RUBIERA-A/power_limit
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
  - id: flex:enrollment/EVCS-RUBIERA-A/1
    resource: flex:asset/EVCS-RUBIERA-A
    enrollment_status: QUALIFIED
    market_profile: flex:profile/EDIS-2026-B
    perimeter: flex:perimeter/CP-REGGIO-NORD/F4
    enabled_quantity_kw: 44.0
    valid_from: "2026-07-01T00:00:00+02:00"
    recorded_at: "2026-06-25T09:00:00+02:00"
    recorded_by: dso-gateway

memberships:
  - id: flex:membership/UVA-RUBIERA-02/EVCS-RUBIERA-A
    aggregate: flex:node/UVA-RUBIERA-02
    resource: flex:asset/EVCS-RUBIERA-A
    enabled_quantity_contribution: 44.0
    valid_from: "2026-07-01T00:00:00+02:00"
    recorded_at: "2026-06-25T09:25:00+02:00"
    recorded_by: bsp-m
```

Il ciclo di mercato si aggiunge nello stesso documento con le collezioni `competitions` (con `ballots` e `bids` annidati), `awards`, `nominations`, `requests`, `offers`, `instructions`, `availability_declarations`. Il file `use_cases/uc_01/uc_01_instance_actuation.yaml` ne è l'esempio, con le avvertenze riportate nel [README di UC-01](../use_cases/uc_01/README.md).

Per aggiungere una nuova risorsa dello stesso tipo basta accodarla alla lista giusta, dichiararne le `Property` e le `Origin`, registrarne `FlexEnrollment` e `AggregateMembership` e aggiungerla ad `aggregates` dell'unità. Per aggiungere una nuova tecnologia va prima creata la classe `Flex*` nello schema e la relativa lista nel contenitore.

## 6. Validazione e conversione

I comandi si lanciano dalla cartella `schema/`, perché `linkml-convert` risolve gli `imports` relativi rispetto alla directory corrente e non a quella dello schema.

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

`linkml-validate` verifica tipi, campi obbligatori, enum, pattern e forma del contenitore. Non verifica i vincoli espressi solo in SHACL (coerenza `type`/`usage` di `Origin`, `aggregate_type` fissato sugli aggregati, unicità di `(resource, power_type, direction)` su `ModulationCapability`), che richiedono il file di regole esterno e `pyshacl`.

Nel Turtle emesso le istanze dichiarano il solo tipo foglia: l'appartenenza a `flex:FlexInterface` o `saref:Device` va derivata per inferenza RDFS caricando l'ontologia generata dallo schema.

## 7. Riferimenti

- LinkML: <https://linkml.io/linkml/>
- SAREF core: <https://saref.etsi.org/core/>
- SAREF4ENER (ETSI TS 103 410-1): <https://saref.etsi.org/saref4ener/>
- Caso d'uso UC-01: [`use_cases/uc_01/README.md`](../use_cases/uc_01/README.md)
