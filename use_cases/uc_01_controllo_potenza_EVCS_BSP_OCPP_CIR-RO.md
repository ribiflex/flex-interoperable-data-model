# UC-02. Controllo di potenza delle infrastrutture di ricarica da parte del BSP su OCPP e CIR-RO

Scheda di caso d'uso, struttura IEC 62559-2. Formalizzata sul metamodello
`flexibility_schema.linkml.yaml` e sulla configurazione di riferimento `example.yaml` (v5.5.1), con
resa RDF secondo `example.ttl`. Le istanze del paragrafo 8 sono raccolte in `example_uc02.yaml`, che
ridimensiona le due infrastrutture di ricarica rispetto a `example.yaml`.

---

## 1. Descrizione del caso d'uso

### 1.1 Nome

| Campo | Valore |
|---|---|
| Identificativo | `UC-02` |
| Area e dominio | Dispacciamento di flessibilità, livello di distribuzione, ricarica di veicoli elettrici |
| Nome | Controllo di potenza delle EVCS da parte del BSP su OCPP e CIR-RO (V1G) |
| Configurazione di riferimento | `example.yaml` più `example_uc02.yaml`, unità `flex:node/UVA-RUBIERA-02` |
| Risorse attuate | `flex:asset/EVCS-RUBIERA-A`, OCPP, 2 EVSE trifase da 22 kW, stazione 44 kW, setpoint ammesso in [8,4; 44,0]. `flex:asset/EVCS-RUBIERA-B`, CIR-RO, 1 EVSE monofase da 7,4 kW, setpoint ammesso in [1,0; 6,0] |

### 1.2 Gestione delle versioni

| Versione | Data | Autore | Modifica |
|---|---|---|---|
| 0.1 | 2026-09-11 | gruppo LA3.4 | Prima formalizzazione |
| 1.0 | 2026-09-17 | gruppo LA3.4 | Riscrittura sull'istanza `example.yaml`. Allineamento di `FlexInstruction` agli slot effettivi. Correzione del canale CIR-RO |
| 1.1 | 2026-09-17 | gruppo LA3.4 | Ottimizzazione trattata come scatola nera. Sintesi delle realizzazioni di protocollo. Istanze in JSON-LD e file YAML separato |
| 1.2 | 2026-09-17 | gruppo LA3.4 | Ridimensionamento degli asset. Ordine unico da 20 kW. Sola variante del distacco del CIR |
| 1.3 | 2026-09-17 | gruppo LA3.4 | Inviluppo di modulazione di `EVCS-RUBIERA-B` portato a [1,0; 6,0] kW. Correzione della lettura di `min_power` e `max_power`, che delimitano il setpoint e non la quota di riduzione. Modifiche recepite in `example.yaml` |

### 1.3 Ambito e obiettivi

Il DSO emette un ordine di fornitura a valle di un esito d'asta sull'unità `UVA-RUBIERA-02`.
BSP-Mercato registra l'ordine, verifica ammissibilità ed eleggibilità e restituisce l'offerta.
BSP-Intelligente produce una serie di setpoint per risorsa e una `FlexInstruction` che la porta. La
scheda dettaglia le due istruzioni dirette alle infrastrutture di ricarica e le loro realizzazioni
di protocollo per la limitazione di potenza. Si ferma prima della determinazione di consuntivazione.

Obiettivi:
1. Una `FlexInstruction` si realizza su entrambi i protocolli senza che l'emittente conosca il
   protocollo.
2. L'esito di entrambi i canali atterra su `status` e `rejection_reason`, con i quattro codici
   `Cause` della CEI PAS 57-127 rappresentati.
3. Il vocabolario di `ModulationCapability` è sufficiente a emettere comandi validi su entrambi i
   canali e su granularità di comando diverse.

### 1.4 Narrativa

Il DSO ordina una riduzione di 20 kW sull'UVA per la finestra 2026-09-17 18:00-19:00.
BSP-Intelligente attribuisce 16 kW alla colonnina OCPP e 4 kW alla colonnina attestata dal CIR, ed
emette una `FlexInstruction` per risorsa. Sulla colonnina OCPP l'istruzione diventa due profili di
ricarica, uno per EVSE, che portano la stazione da 44 kW a 28 kW. Sulla colonnina attestata dal CIR
l'istruzione diventa un comando di modulazione della potenza massima, che porta la stazione da
6 kW a 2 kW. Entrambe le risorse riscontrano il comando e restituiscono telemetria. Alle 18:41 il
CIR perde la comunicazione con il RO e rientra in modalità autonoma.

### 1.5 Indicatori di prestazione

| Indicatore | Definizione | Obiettivo |
|---|---|---|
| Copertura dei campi | Slot di `FlexInstruction` che trovano realizzazione su entrambi i canali | 100 % |
| Copertura dell'esito | Codici `Cause` rappresentati su `status` e `rejection_reason` | 0, 1, 2 e 3 |
| Convergenza della telemetria | Ritorni OCPP e ritorni inoltrati dal CIR nella stessa forma `Origin` | una forma, due provenienze |
| Idempotenza | Rinvii del medesimo comando rilevati per `idempotency_key` | 100 % |
| Granularità | Comando per EVSE su un canale e comando di stazione sull'altro, dalla stessa forma di istruzione | entrambe |
| Validazione | `example_uc02.yaml` sotto `linkml-validate` e `pyshacl` | nessun errore |

### 1.6 Condizioni del caso d'uso

Ipotesi:
- La disponibilità è aggiudicata e nominata secondo UC-01. UC-02 legge la `FlexNomination` come
  inviluppo impegnato per la finestra.
- Entrambe le EVCS hanno un `FlexEnrollment` con `enrollment_status: QUALIFIED` sul profilo
  `flex:profile/EDIS-2026-B`, con `enabled_quantity_kw` pari a 44,0 kW e a 6,0 kW.
- Entrambe le EVCS hanno un `AggregateMembership` valido su `UVA-RUBIERA-02`.
- L'adesione dell'utente finale è registrata sui due POD. Il rilievo 5 riporta la questione della
  copertura sulle singole EVCS.
- Ciascuna EVCS espone una `ModulationCapability` su `(ACTIVE, IMPORT)` con
  `setpoint_unit: KILOWATT`, `setpoint_step: 0.1` e `min_command_interval: PT30S`.

Prerequisiti:
- Il connettore OCPP opera come CSMS ed i profili di ricarica
  arrivano alla stazione solo dal CSMS.
- Il CIR è in modalità asservita, con `LD_CIR/LLN0.Loc.stVal` a true.
- Lo stato dell'infrastruttura ammette comandi. Secondo la CEI PAS 57-127 (7.3.3),
  `LD_CIR/CSIDESE1.Beh.stVal` vale 0 quando almeno un veicolo è connesso.
- Nessuna delle due risorse è in funzionamento di sottofrequenza. Secondo la CEI 0-21 Allegato X
  (X.5.3), il servizio in sottofrequenza è prioritario sui comandi per servizi ancillari.

### 1.7 Classificazione

| Attributo | Valore |
|---|---|
| Livello di dettaglio | Dettagliato, caso d'uso primario |
| Natura | Tecnica, attuazione su dispositivo |
| Generico o regionale | Regionale per il canale CIR-RO. Generico per il canale OCPP |
| Priorità | Alta |
| Parole chiave | V1G, OCPP, CIR, RO, CEI PAS 57-127, `FlexInstruction`, modulazione di potenza |

### 1.8 Note generali

Lo schema assegna a `FlexInstruction` il `class_uri` `s4ener:FlexibilityInstruction`, con
`narrow_mappings` verso le istruzioni S2 tipizzate per tipo di controllo. Nel modello il tipo di
controllo resta implicito nella serie portata da `time_series`.

`s4ener:FlexRequest` è riservato all'ordine di fornitura del DSO e `s4ener:FlexOffer` all'offerta di
dispacciamento. Le classi della corsia di asta conservano URI nello spazio `flex:`. In SAREF4ENER i
tre termini vivono al livello EMS-dispositivo. Qui vivono al livello BSP-RO.

---

## 2. Diagrammi del caso d'uso

Gli oggetti di istruzione e di telemetria stanno sul livello informazione SGAM. Gli scambi OCPP e
CEI PAS 57-127 sono il livello comunicazione. L'ordine di dispacciamento è il processo di livello
business.

```mermaid
sequenceDiagram
    autonumber
    participant DSO
    participant BM as BSP-Mercato
    participant BI as BSP-Intelligente
    participant OC as Connettore OCPP (CSMS)
    participant A as EVCS-RUBIERA-A
    participant RO as RO
    participant CIR as CIR di POD-RUBIERA-B
    participant B as EVCS-RUBIERA-B

    DSO->>BM: FlexRequest (riduzione 20 kW su UVA-RUBIERA-02)
    BM->>BI: Ordine ammesso, finestra impegnata
    BI->>BI: Ottimizzazione (scatola nera): 16 kW su A, 4 kW su B
    BI->>BI: Serie di setpoint per risorsa, una FlexInstruction per serie
    BM-->>DSO: FlexOffer (inviluppo fattibile)
    par Variante A, colonnina OCPP
        OC->>A: SetChargingProfile evseId 1, limite 14000 W
        OC->>A: SetChargingProfile evseId 2, limite 14000 W
        A-->>OC: SetChargingProfileResponse Accepted
        A-->>OC: TransactionEvent Updated e MeterValues
    and Variante B, colonnina CIR-RO
        RO->>CIR: CSIDWMX2.WLimPctSpt.ctlVal, 2000 W fino a Tmax
        CIR->>B: Potenza massima della CSI al CSC
        CIR-->>RO: Acknowledge con Ack true e Cause 0
        CIR-->>RO: DS_C_Meas ogni 20 s
    end
    Note over RO,CIR: 18:41 la comunicazione con il RO cade.<br/>Loc.stVal passa a false, il CIR torna autonomo.
```

---

## 3. Dettagli tecnici

### 3.1 Attori

| Attore | Tipo | Ruolo |
|---|---|---|
| DSO | Organizzazione e sistema | Emette l'ordine di fornitura a valle dell'esito d'asta. Riceve l'offerta. Fornisce le misure di consuntivazione al POD |
| BSP-Mercato | Sistema | Riceve la `FlexRequest`, verifica ammissibilità ed eleggibilità, restituisce la `FlexOffer` |
| BSP-Intelligente | Sistema | Produce le serie di setpoint e le `FlexInstruction`. Sceglie il canale in base a `control_granularity` |
| Connettore OCPP | Sistema, interno alla piattaforma | Traduce l'istruzione in profili di ricarica, mantiene la corrispondenza fra identificativi, ingerisce `MeterValues` e `TransactionEvent` |
| EVCS-RUBIERA-A | Dispositivo OCPP | Applica il profilo ai propri due EVSE. Restituisce stato e misure di sessione |
| RO | Sistema, attore distinto | Consuma l'istruzione per le risorse attestate da CIR, emette il comando, restituisce riscontro e telemetria |
| CIR | Controllore | Attua il comando in modalità asservita rispettando il vincolo della potenza disponibile. Rientra in modalità autonoma alla caduta della comunicazione |
| CSC | Controllore di impianto di ricarica | Riceve dal CIR la potenza massima della CSI e la applica all'EVSE |
| EVCS-RUBIERA-B | Dispositivo, CSI | Infrastruttura governata dal CIR, con un EVSE monofase da 7,4 kW |
| M1 | Misuratore intelligente 2G | Sorgente delle grandezze al punto di consegna, inoltrate al CIR tramite Chain 2 |
| Utente finale | Persona | Titolare dell'adesione. Può sospendere la partecipazione dall'interfaccia del CIR, e `CSIDAGC1.Flmod.stVal` lo riporta al RO |

### 3.2 Riferimenti

| Rif. | Documento |
|---|---|
| R1 | `flexibility_schema_linkml.yaml` |
| R2 | `example.yaml`, `example_uc02.yaml` |
| R3 | `example.ttl` |
| R4 | CEI 0-21 Allegato X, revisione CEI CT316 del 08-05-2026 |
| R5 | CEI PAS 57-127:2025-10, Sezione 7 |
| R6 | OCPP 1.6 e 2.0.1 |
| R7 | SAREF4ENER, ETSI TS 103 410-1 v2.1.1 |
| R8 | `OCPP_Logical_Blocks.md`, `OCPP_Advanced_Use_Cases.md`, `OCPP_Workflows_Guide.md`, `csms_example.py` |
| R9 | IEC 62559-2, SGAM |
| R10 | UC-01 |

---

## 4. Analisi passo-passo

### 4.1 Quadro degli scenari

| # | Scenario | Attore primario | Evento scatenante |
|---|---|---|---|
| S1 | Limitazione di potenza su entrambe le EVCS | BSP-Intelligente | Ordine di riduzione da 20 kW sulla finestra 18:00-19:00 |
| S1a | Caduta della comunicazione con il RO durante la finestra | CIR | Rientro in modalità autonoma alle 18:41 |

### 4.2 Passi dello scenario S1

Precondizioni:
* Nomina `CONFIRMED` per la finestra.
* EVCS abilitate e membri dell'unità.
* `LD_CIR/LLN0.Loc.stVal` a true.
* Stazione OCPP connessa con versione dichiarata.

Postcondizioni:
* Ciascuna EVCS applica il proprio limite.
* La piattaforma detiene una serie di setpoint e una serie di riscontro per risorsa.
* Ogni transizione di modalità che incide sull'obbligo è un campione sulla serie dello stato di controllo.

| Passo | Attività | Servizio | Produttore e destinatario | Informazione | Canale |
|---|---|---|---|---|---|
| 1 | Emissione dell'ordine sull'esito d'asta | CREATE | DSO verso BSP-Mercato | `FlexRequest` | mercato |
| 2 | Verifica di ammissibilità ed eleggibilità alla data dell'ordine | EXECUTE | BSP-Mercato | `admissible`, `eligible_at_request` | interno |
| 3 | Ottimizzazione e produzione delle serie di setpoint | EXECUTE | BSP-Intelligente | `Origin` con `usage: SET_POINT` | interno |
| 4 | Emissione di una `FlexInstruction` per serie | CREATE | BSP-Intelligente verso connettore OCPP e RO | `FlexInstruction` | interno |
| 5 | Restituzione dell'inviluppo fattibile | REPORT | BSP-Mercato verso DSO | `FlexOffer` | mercato |
| A1 | Traduzione in profili di ricarica e invio, uno per EVSE | EXECUTE | Connettore OCPP verso EVCS-RUBIERA-A | `SetChargingProfileRequest` | OCPP |
| A2 | Esito del profilo e misure di sessione | REPORT | EVCS-RUBIERA-A verso connettore OCPP | `SetChargingProfileResponse`, `TransactionEvent`, `MeterValues` | OCPP |
| B1 | Traduzione in comando di modulazione e invio | EXECUTE | RO verso CIR | `CSIDWMX2.WLimPctSpt.ctlVal` | CEI PAS 57-127 |
| B2 | Riscontro con codice di causa | REPORT | CIR verso RO | ADU di Acknowledge | CEI PAS 57-127 |
| B3 | Potenza massima della CSI al controllore di impianto | EXECUTE | CIR verso CSC | valore di potenza massima | CIR-CSC |
| B4 | Misure cicliche e stati | REPORT | CIR verso RO | `DS_C_Meas`, `DS_S_States` | CEI PAS 57-127 |
| 6 | Aggiornamento dello stato dell'istruzione | UPDATE | Connettore OCPP e RO verso piattaforma | `status`, `acknowledged_at` | interno |
| 7 | Atterraggio dei ritorni sulle serie di riscontro | UPDATE | Connettore OCPP e RO verso piattaforma | `Origin` con `type: ACTUAL` | serie temporali |

Il passo 3 è una scatola nera per questa scheda. Il suo contratto di uscita è verificabile: la serie
di setpoint di ciascuna risorsa ha risoluzione compatibile con `max_schedule_points`, valori entro
`[min_power, max_power]` dell'inviluppo, passo multiplo di `setpoint_step` e distanza fra emissioni
successive non inferiore a `min_command_interval`.

Gli slot `min_power` e `max_power` di `ModulationCapability` delimitano il setpoint ammesso sulla
risorsa. Il pavimento è la potenza più bassa a cui la risorsa può essere tenuta, fissata dalla
segnalazione di pilota IEC 61851 che non scende sotto i 6 A. Sotto quella soglia la risorsa si
sospende, e per questo `supports_suspension` è un flag separato.

Un ordine si scompone su due assi. Sul primo, `FlexOffer.includes` raccoglie una serie di setpoint
per ciascuna risorsa attuata, e ogni serie riceve la propria `FlexInstruction`. Sul secondo, ogni
serie porta da 1 a `max_schedule_points` valori nel tempo. La quantità richiesta al passo 1 è quindi
un solo numero, e quello che arriva ai dispositivi è un insieme di setpoint.

| Risorsa | Assorbimento | Setpoint | Riduzione | Per EVSE | Inviluppo |
|---|---|---|---|---|---|
| EVCS-RUBIERA-A | 44,0 kW | 28,0 kW | 16,0 kW | 14,0 kW | [8,4; 44,0] |
| EVCS-RUBIERA-B | 6,0 kW | 2,0 kW | 4,0 kW | 2,0 kW | [1,0; 6,0] |
| Totale | 50,0 kW | 30,0 kW | 20,0 kW | | |

Entrambi i setpoint cadono dentro il proprio inviluppo e sono multipli di `setpoint_step` 0,1 kW. Su
`EVCS-RUBIERA-A` il limite per EVSE resta sopra il pavimento fisico di 4157 W, che vale 6 A trifase.
Su `EVCS-RUBIERA-B` il setpoint di 2,0 kW resta sopra il pavimento fisico di 1380 W a 6 A monofase e
sopra il valore minimo di 1,50 kW che la CEI 0-21 Allegato X (X.7.1.1.2) cita per il comando. Il
pavimento dichiarato di 1,0 kW è quindi più basso della soglia comandabile: il rilievo 7 riporta la
conseguenza.

### 4.3 Variante S1a, caduta della comunicazione con il RO

Secondo la CEI 0-21 Allegato X (X.5), in caso di fallimento della comunicazione il CIR ritorna in
modalità autonoma. Il fatto osservabile è un campione su `LD_CIR/LLN0.Loc.stVal` a false, che
atterra sulla grandezza `control_mode_state` di `EVCS-RUBIERA-B`. Il vincolo da 2,0 kW cessa di
applicarsi e la colonnina torna a modulare sui dati del misuratore al punto di consegna.

L'istruzione in volo passa a `status: FAILED`, con `rejection_reason` che cita la serie. La
conseguenza di mercato è un `AvailabilityDeclaration` con `cause: ASSET_FAULT` e
`affected_resources` che nomina la risorsa. Il modello non introduce classi nuove per questo caso.
Il fatto tecnico resta nella corsia di grafo. La conseguenza di mercato sta nella corsia di mercato.

L'istruzione verso `EVCS-RUBIERA-A` non è toccata. La riduzione erogata scende da 20 kW a 16 kW
dalle 18:41. Sull'ora la fornitura vale 16,0 kWh da A più 4,0 × 41/60 = 2,733 kWh da B, per un
totale di 18,733 kWh contro i 20,000 kWh attesi. Lo scarto è 1,267 kWh, pari al 6,33 %, dentro il
`settlement_tolerance_percent` di 10 fissato dal profilo.

---

## 5. Informazioni scambiate

| Oggetto | Descrizione | Portato dal modello |
|---|---|---|
| Ordine di fornitura | Quantitativo ordinato dal DSO sull'unità per la finestra | `FlexRequest`, appeso a `BidAward` |
| Offerta di dispacciamento | Inviluppo fattibile restituito al DSO | `FlexOffer`, con `produced_by` sull'unità |
| Serie di setpoint | Profilo di potenza per risorsa | `Origin` con `usage: SET_POINT` |
| Istruzione | Comando verso la risorsa, con emissione, scadenza, chiave di idempotenza ed esito | `FlexInstruction` |
| Profilo di ricarica | Profilo OCPP che fissa il limite sulla finestra | realizzazione di `FlexInstruction` |
| Esito del profilo | `SetChargingProfileResponse` | `status`, `rejection_reason` |
| Comando di modulazione | ADU della CEI PAS 57-127 | realizzazione di `FlexInstruction` |
| Riscontro del comando | ADU di Acknowledge con `Ack` e `Cause` | `status`, `rejection_reason`, `acknowledged_at` |
| Misure di sessione OCPP | `MeterValues`, `TransactionEvent` | `Origin` con `type: ACTUAL` |
| Misure e stati del CIR | `DS_C_Meas`, `DS_S_Meas`, `DS_S_States` | `Origin` sulle grandezze di `FlexEvcs` |
| Misura al punto di consegna | Grandezza al POD, autorità DSO | `Origin` con `fit_for_settlement: true` |
| Variazione di disponibilità | Conseguenza di mercato di una indisponibilità | `AvailabilityDeclaration` |

---

## 6. Corrispondenza fra entità e classi

### 6.1 Livello di oggetto

| Classe del modello | Ancoraggio SAREF4ENER | OCPP | CEI PAS 57-127 |
|---|---|---|---|
| `FlexRequest` | `s4ener:FlexRequest` | assente | assente |
| `FlexOffer` | `s4ener:FlexOffer` | assente | assente |
| `FlexInstruction` | `s4ener:FlexibilityInstruction` | `SetChargingProfile` | `CSIDWMX1`, `CSIDWMX2`, `CSIDESE1`, `CSIDESE2` |
| `Origin` | `s4ener:TimeSeries`, `s4ener:PowerPlan` per il setpoint | `MeterValues`, `TransactionEvent` | `DS_C_Meas`, `DS_S_Meas`, `DS_S_States` |
| `Property` | `saref:Property` | `measurand` di `SampledValue` | Data Object IEC 61850 |
| `FlexEvcs` | `s4ener:EnergyConsumer`, `s4ener:Device` | `ChargingStation` | CSI sotto un CIR |
| `Evse` | come sopra | `EVSE`, per `evseId` | non esposto al RO |
| `ModulationCapability` | `s4ener:PowerRange` | `SmartChargingCtrlr` | vincoli di X.5.2 e X.7.1.1.2 |
| `AvailabilityDeclaration` | assente | assente | assente |

Secondo la CEI 0-21 Allegato X (X.4), è previsto un solo CIR per ciascun punto di interconnessione
con la rete. Il CIR attesta quindi `POD-RUBIERA-B` e la risorsa di flessibilità resta
`EVCS-RUBIERA-B`. La modulazione si applica alla stazione. La contabilizzazione si applica al POD,
dove la serie idonea alla consuntivazione porta `authority: DSO`.

### 6.2 Slot di `FlexInstruction`

| Slot | Ancoraggio SAREF4ENER | OCPP | CEI PAS 57-127 |
|---|---|---|---|
| `recipient` | `s4ener:hasRecipient` | identità del CSMS | identità del RO e del CIR |
| `relates_to_offer` | `s4ener:relatesToOffer` | assente | assente |
| `time_series` | `s4ener:includes`, `s4ener:PowerPlan` | `chargingSchedulePeriod` | `MaximumPower` più `Tmax` o `Duration` |
| `issued_at` | `s4ener:hasCreationTime` | istante della chiamata | `Timetag` del comando |
| `execution_time` | `s4ener:hasExecutionTime` | `validFrom` | inizio implicito nel `Timetag` |
| `expires_at` | assente | `validTo` | `Tmax`, oppure `Timetag + Duration` |
| `acknowledged_at` | assente | istante della risposta | `Timetag` dell'Acknowledge |
| `idempotency_key` | assente | corrispondenza verso `chargingProfile.id` | `UUID`, invariato fra comando e riscontro |
| `status` | `s4ener:hasInstructionStatus` | `Accepted` o `Rejected` | `Ack` con `Cause` |
| `rejection_reason` | assente | motivo restituito dalla stazione | `Cause` 1, 2 o 3 |
| `abnormal_condition` | `s4ener:abnormalCondition` | assente | `CIRQFVR1.UnHzStr.stVal` |

Tatt non è uno slot dell'istruzione. È `ModulationCapability.min_command_interval` sulla risorsa,
con valore `PT30S` su entrambe le EVCS. La CEI 0-21 Allegato X (X.5) lo dichiara parametrizzabile
fra 1 e 60 secondi con default 30 secondi. La collocazione sulla risorsa consente di rispettare il
vincolo prima di emettere.

La chiave di idempotenza si comporta in modo diverso sui due canali. Sul canale CIR-RO l'`UUID` del
comando è la chiave, perché la CEI PAS 57-127 (7.3.5) prescrive che l'Acknowledge conservi l'`UUID`
originale. Sul canale OCPP l'identificativo di profilo è un intero con visibilità limitata alla
stazione, quindi la chiave resta quella di modello e il connettore registra la corrispondenza in un
`ExternalIdentifier`.

### 6.3 Data Object del CIR e grandezze di `FlexEvcs`

| Data Object | Definizione | Grandezza | Unità |
|---|---|---|---|
| `CSIMMXU1.TotW.mag` | Potenza attiva istantanea prelevata dalla CSI | `session_power` | KILOWATT |
| `M1DWMX1.WMaxSpt.setMag` | Potenza disponibile al punto di consegna | `available_power` | KILOWATT |
| `M1DWMX1.Ttli.operTimeout` | Tempo residuo prima del distacco del limitatore | `control_timeout` | SECOND |
| `CSIDESE1.Beh.stVal` | Stato dell'infrastruttura di ricarica | `operational_state` | NONE |
| `LLN0.Loc.stVal` | CIR asservito o locale | `control_mode_state` | NONE |
| `CSIDAGC1.Beh.stVal` | Modulazione di potenza attiva o disattiva | `modulation_state` | NONE |
| `CSIDAGC1.Flmod.stVal` | Disponibilità di flessibilità della CSI | `flexibility_availability_state` | NONE |
| `LPHD.PhyHealth.stVal` | Anomalia del CIR | `anomaly_state` | NONE |
| `CIRLTMS1.TmSynErr.stVal` | Anomalia di sincronizzazione | `time_sync_state` | NONE |
| `CIRQFVR1.UnHzStr.stVal` | Stato di funzionamento in sottofrequenza | `underfrequency_state` | NONE |
| `CSIDWMX2.WLimPctSpt.ctlVal` | Comando di modulazione, tipo 2 | riscontro su `power_limit` | KILOWATT |
| `CSIDESE2.ClcStr.ctlVal` | Comando di sospensione, tipo 2 | riscontro su `standby_state` | NONE |

I nomi completi portano il prefisso `LD_CIR/`. Il campo `Invalidity` vale 0 per dato valido, 1 per
invalido e 2 per discutibile. Il campo `ErrorCode` segue la Quality type definition della
IEC 61850-7-3. Il connettore usa i due campi, insieme a `time_sync_state`, per valorizzare
`Origin.fit_for_settlement`.

Il canale OCPP copre un sottoinsieme diverso. `session_power` e `delivered_session_energy` arrivano
dai `MeterValues` e dai `TransactionEvent`. Lo stato operativo arriva da `StatusNotification`.
`available_power` e `control_timeout` non hanno controparte OCPP, perché nascono dalla lettura del
misuratore 2G al punto di consegna.

### 6.4 Resa RDF

`example.ttl` fissa `flex:` su `https://example.org/flexibility/`, `s4ener:` su
`https://saref.etsi.org/saref4ener/` e `saref:` su `https://saref.etsi.org/core/`. Le istanze
dichiarano il solo tipo foglia, quindi l'appartenenza a `flex:FlexInterface` e a `saref:Device` va
derivata per inferenza RDFS e la verifica SHACL richiede il grafo di ontologia come grafo di
estensione.

I valori di enumerazione sono resi come stringhe, salvo dove lo schema dichiara un `meaning:`. La
serie di setpoint porta quindi `flex:usage s4ener:SetPoint` e `flex:type "PLANNED"`. Gli oggetti di
dispacciamento atterrano direttamente nello spazio dei nomi SAREF4ENER, perché i loro `class_uri`
sono `s4ener:FlexRequest`, `s4ener:FlexOffer` e `s4ener:FlexibilityInstruction`.

---

## 8. Istanze (esempio svolto)

L'ordine chiede 20 kW sulla finestra 2026-09-17 18:00-19:00. L'ottimizzatore attribuisce 16 kW a `EVCS-RUBIERA-A` e 4 kW a
`EVCS-RUBIERA-B`. Gli identificativi seguono le convenzioni di `example.yaml`. La divisione fra i
file è questa: `example.yaml` porta la corsia di grafo, con topologia, inviluppi e serie di
riscontro, e `example_uc02.yaml` porta la corsia di mercato e le serie di setpoint.

### 8.1 Ordine, offerta e istruzioni (JSON-LD)

```json
{
  "@context": {
    "flex": "https://example.org/flexibility/",
    "s4ener": "https://saref.etsi.org/saref4ener/"
  },
  "@graph": [
    {
      "@id": "flex:request/EDIS-2026-38/UVA-RUBIERA-02/1",
      "@type": "s4ener:FlexRequest",
      "flex:external_id": "EDIS-ORD-2026-0917-01",
      "flex:award": "flex:award/EDIS-2026-38/UVA-RUBIERA-02/DEFINITIVE",
      "flex:requested_power_kw": 20.0,
      "flex:need_direction": "IMPORT",
      "flex:power_type": "ACTIVE",
      "flex:effective_period_start": "2026-09-17T18:00:00+02:00",
      "flex:effective_period_end": "2026-09-17T19:00:00+02:00",
      "flex:received_at": "2026-09-17T17:42:00+02:00",
      "flex:acknowledged_at": "2026-09-17T17:42:06+02:00",
      "flex:admissible": true,
      "flex:eligibility_verified_at": "2026-09-17T17:42:04+02:00",
      "flex:eligible_at_request": true
    },
    {
      "@id": "flex:offer/EDIS-2026-38/UVA-RUBIERA-02/1",
      "@type": "s4ener:FlexOffer",
      "flex:creation_time": "2026-09-17T17:45:30+02:00",
      "flex:recipient": "edis-flex-platform",
      "flex:produced_by": "flex:node/UVA-RUBIERA-02",
      "flex:relates_to_request": "flex:request/EDIS-2026-38/UVA-RUBIERA-02/1",
      "flex:includes": [
        "flex:origin/EVCS-RUBIERA-A/power_limit/PLANNED",
        "flex:origin/EVCS-RUBIERA-B/power_limit/PLANNED"
      ],
      "flex:effective_period_start": "2026-09-17T18:00:00+02:00",
      "flex:effective_period_end": "2026-09-17T19:00:00+02:00"
    },
    {
      "@id": "flex:instruction/W38/EVCS-RUBIERA-A/1",
      "@type": "s4ener:FlexibilityInstruction",
      "flex:external_id": "BSP-I-2026-0917-A1",
      "flex:relates_to_offer": "flex:offer/EDIS-2026-38/UVA-RUBIERA-02/1",
      "flex:recipient": "ocpp-connector",
      "flex:time_series": "flex:origin/EVCS-RUBIERA-A/power_limit/PLANNED",
      "flex:issued_at": "2026-09-17T17:46:00+02:00",
      "flex:execution_time": "2026-09-17T18:00:00+02:00",
      "flex:expires_at": "2026-09-17T19:00:00+02:00",
      "flex:idempotency_key": "7c1f0a9e-3b52-4d60-9a11-0f2c5d8e4401",
      "flex:status": "COMPLETED",
      "flex:acknowledged_at": "2026-09-17T17:46:01+02:00",
      "flex:abnormal_condition": false
    },
    {
      "@id": "flex:instruction/W38/EVCS-RUBIERA-B/1",
      "@type": "s4ener:FlexibilityInstruction",
      "flex:external_id": "BSP-I-2026-0917-B1",
      "flex:relates_to_offer": "flex:offer/EDIS-2026-38/UVA-RUBIERA-02/1",
      "flex:recipient": "ro-maps",
      "flex:time_series": "flex:origin/EVCS-RUBIERA-B/power_limit/PLANNED",
      "flex:issued_at": "2026-09-17T17:46:00+02:00",
      "flex:execution_time": "2026-09-17T18:00:00+02:00",
      "flex:expires_at": "2026-09-17T19:00:00+02:00",
      "flex:idempotency_key": "b3f1c2a4-6d2e-4a11-9f0c-2a7d5e91c001",
      "flex:status": "FAILED",
      "flex:acknowledged_at": "2026-09-17T17:46:02+02:00",
      "flex:rejection_reason": "Attuazione interrotta alle 18:41: il CIR e' rientrato in modalita' autonoma per caduta del canale verso il RO. Serie di riferimento ev/rubiera-b/control_mode_state#v1.",
      "flex:abnormal_condition": false
    }
  ]
}
```

L'istruzione non porta uno slot verso la risorsa. Il percorso passa da `relates_to_offer` e da
`FlexOffer.produced_by`, e la grandezza comandata è identificata dalla serie in `time_series`.

### 8.2 Serie di setpoint (JSON-LD)

```json
{
  "@context": {
    "flex": "https://example.org/flexibility/",
    "s4ener": "https://saref.etsi.org/saref4ener/"
  },
  "@graph": [
    {
      "@id": "flex:origin/EVCS-RUBIERA-A/power_limit/PLANNED",
      "@type": "s4ener:TimeSeries",
      "flex:name": "Setpoint di limite di potenza EVCS-RUBIERA-A",
      "flex:type": "PLANNED",
      "flex:usage": { "@id": "s4ener:SetPoint" },
      "flex:property": "flex:prop/EVCS-RUBIERA-A/power_limit",
      "flex:topic": "ev/rubiera-a/power_limit/setpoint",
      "flex:series_key": "ev/rubiera-a/power_limit/setpoint#v1",
      "flex:source": "bsp-intelligente",
      "flex:producer": "flex-optimiser",
      "flex:authority": "BSP",
      "flex:temporal_resolution": "PT15M",
      "flex:version": 1,
      "flex:valid_from": "2026-09-17T18:00:00+02:00",
      "flex:valid_to": "2026-09-17T19:00:00+02:00"
    },
    {
      "@id": "flex:origin/EVCS-RUBIERA-B/power_limit/PLANNED",
      "@type": "s4ener:TimeSeries",
      "flex:name": "Setpoint di limite di potenza EVCS-RUBIERA-B",
      "flex:type": "PLANNED",
      "flex:usage": { "@id": "s4ener:SetPoint" },
      "flex:property": "flex:prop/EVCS-RUBIERA-B/power_limit",
      "flex:topic": "ev/rubiera-b/power_limit/setpoint",
      "flex:series_key": "ev/rubiera-b/power_limit/setpoint#v1",
      "flex:source": "bsp-intelligente",
      "flex:producer": "flex-optimiser",
      "flex:authority": "BSP",
      "flex:temporal_resolution": "PT1H",
      "flex:version": 1,
      "flex:valid_from": "2026-09-17T18:00:00+02:00",
      "flex:valid_to": "2026-09-17T19:00:00+02:00"
    }
  ]
}
```

La risoluzione temporale discende da `max_schedule_points`. `EVCS-RUBIERA-A` dichiara 24 punti
ammessi, quindi la serie porta quattro punti quartorari a 28,0 kW. `EVCS-RUBIERA-B` dichiara 1 punto
ammesso, quindi la serie porta un solo valore di 2,0 kW sull'intera ora. I campioni risiedono sul
database delle serie temporali, indirizzati da `Origin.topic`.

### 8.3 Realizzazione OCPP per `EVCS-RUBIERA-A`

La stazione dichiara `control_granularity: EVSE`. Una istruzione di modello produce due messaggi di
protocollo, uno per EVSE, con il tetto di stazione ripartito in parti uguali.

```json
[2, "9d1c4f2a", "SetChargingProfile", {
  "evseId": 1,
  "chargingProfile": {
    "id": 380101,
    "stackLevel": 1,
    "chargingProfilePurpose": "TxProfile",
    "chargingProfileKind": "Absolute",
    "validFrom": "2026-09-17T18:00:00+02:00",
    "validTo": "2026-09-17T19:00:00+02:00",
    "transactionId": "TX-RUB-A-0917-01",
    "chargingSchedule": [
      {
        "id": 1,
        "chargingRateUnit": "W",
        "chargingSchedulePeriod": [
          { "startPeriod": 0, "limit": 14000 }
        ]
      }
    ]
  }
}]
```

Il secondo messaggio è identico, con `evseId: 2`, `id: 380102` e il proprio `transactionId`. La
risorsa dichiara `setpoint_unit: KILOWATT` e `chargingRateUnit` ammette W oppure A, quindi il
connettore converte. La realizzazione alternativa impone il tetto di 28000 W all'intera stazione con
`evseId: 0` e finalità `ChargingStationExternalConstraints`, disponibile su OCPP 2.0 e successivi.

La risposta della stazione è `SetChargingProfileResponse` con `status` `Accepted` oppure `Rejected`.

### 8.4 Realizzazione CEI PAS 57-127 per `EVCS-RUBIERA-B`

Secondo la CEI PAS 57-127 (7.1), i messaggi applicativi sono codificati in JSON secondo la
IETF RFC 8259 e racchiusi in sezioni CDATA XML, una per Application Data Unit, su XMPP. Secondo la
stessa specifica (7.3.4), per i comandi l'oggetto JSON dell'ADU coincide con il Data Object
rappresentato.

Comando di modulazione della potenza massima, tipo 2, con termine a istante fissato.

```json
{
  "LD_CIR/CSIDWMX2.WLimPctSpt.ctlVal": {
    "UUID": "b3f1c2a4-6d2e-4a11-9f0c-2a7d5e91c001",
    "Timetag": 1789659960,
    "MaximumPower": 2000,
    "Tmax": 1789664400
  }
}
```

Riscontro positivo emesso dal CIR.

```json
{
  "LD_CIR/CSIDWMX2.WLimPctSpt.ctlVal": {
    "UUID": "b3f1c2a4-6d2e-4a11-9f0c-2a7d5e91c001",
    "Timetag": 1789659962,
    "MaximumPower": 2000,
    "Tmax": 1789664400
  },
  "Ack": true,
  "Cause": 0
}
```

`MaximumPower` è in W secondo la tabella della Sezione 7.3.4. La CEI 0-21 Allegato X (X.7.1.1.2)
esprime lo stesso comando in kW. `Timetag` e `Tmax` sono secondi UTC dal 1970-01-01 e corrispondono
alle 17:46 e alle 19:00 del 17 settembre 2026 nel fuso italiano. Un rifiuto porta `Ack: false` e un
`Cause` fra 1, 2 e 3.

### 8.5 Telemetria di ritorno

Misure cicliche dal CIR, ogni 20 secondi secondo la CEI PAS 57-127 (7.3.1). L'ADU va trasmessa per
intero a ogni invio.

```json
{
  "LD_CIR/LLN0.DS_C_Meas": {
    "UUID": "e1b7a0c5-4d92-4f33-8a10-55c9b7e21d04",
    "Timetag": 1789662000,
    "Data": {
      "LD_CIR/CSIMMXU1.TotW.mag": {
        "ValueN": 1950, "Invalidity": 0, "ErrorCode": 0, "Timetag": 1789662000
      },
      "LD_CIR/M1MMXU1.TotW.mag": {
        "ValueN": 186400, "Invalidity": 0, "ErrorCode": 0, "Timetag": 1789662000
      },
      "LD_CIR/M1DWMX1.WMaxSpt.setMag": {
        "ValueN": 550000, "Invalidity": 0, "ErrorCode": 0, "Timetag": 1789662000
      }
    }
  }
}
```

La colonnina assorbe 1,95 kW contro un tetto di 2,0 kW. Il punto di consegna preleva 186,4 kW contro
una potenza disponibile di 550 kW.

Il ritorno OCPP porta le stesse grandezze della colonnina attraverso `MeterValues` e
`TransactionEvent`. Le due telemetrie atterrano su serie con la stessa forma `Origin`. I
qualificatori distinguono la provenienza: `source` vale `ocpp-csms` per `EVCS-RUBIERA-A` e
`cir-connector` per `EVCS-RUBIERA-B`, `temporal_resolution` vale `PT1M` sul canale OCPP e `PT20S`
sul canale CIR-RO. Entrambe portano `authority: BSP`.

La serie idonea alla consuntivazione è distinta. È
`flex:origin/POD-RUBIERA-B/active_power/ACTUAL_15MINUTES`, con `source: dso-metering-feed`,
`authority: DSO` e risoluzione `PT15M`, agganciata al POD.

### 8.6 Caduta della comunicazione con il RO

Stato trasmesso dal CIR nell'ADU degli stati.

```json
{
  "LD_CIR/LLN0.DS_S_States": {
    "UUID": "4f82b1d0-7c36-4e19-9a52-118b6d0e3a77",
    "Timetag": 1789663260,
    "Data": {
      "LD_CIR/LLN0.Loc.stVal": {
        "ValueB": false, "Invalidity": 0, "Timetag": 1789663260
      }
    }
  }
}
```

Conseguenza di mercato registrata dal BSP.

```json
{
  "@context": { "flex": "https://example.org/flexibility/" },
  "@id": "flex:declaration/UVA-RUBIERA-02/W38/1",
  "@type": "flex:AvailabilityDeclaration",
  "flex:bid": "flex:bid/EDIS-2026-38/UVA-RUBIERA-02/1",
  "flex:award": "flex:award/EDIS-2026-38/UVA-RUBIERA-02/DEFINITIVE",
  "flex:resource": "flex:node/UVA-RUBIERA-02",
  "flex:available_capacity_kw": 174.0,
  "flex:cause": "ASSET_FAULT",
  "flex:affected_resources": ["flex:asset/EVCS-RUBIERA-B"],
  "flex:window_start": "2026-09-17T18:00:00+02:00",
  "flex:window_end": "2026-09-17T19:00:00+02:00",
  "flex:notified_to_dso_at": "2026-09-17T18:44:00+02:00",
  "flex:notes": "Alle 18:41 il CIR di POD-RUBIERA-B e' rientrato in modalita' autonoma per caduta del canale verso il RO. Serie di riferimento: ev/rubiera-b/control_mode_state#v1.",
  "flex:valid_from": "2026-09-17T18:41:00+02:00",
  "flex:recorded_at": "2026-09-17T18:43:00+02:00",
  "flex:recorded_by": "ro-maps"
}
```

---

## 9. Piano di validazione

1. Caricare `example_uc02.yaml` insieme a `example.yaml`, sostituendo le voci omonime, ed eseguire
   `linkml-validate` sul contenitore di serializzazione. Convertire in Turtle con `linkml-convert`.
   Eseguire `pyshacl` con il grafo di ontologia come grafo di estensione e inferenza RDFS.
2. Accertare che `series_key` sia unico, che la coppia `(topic, version)` sia unica e che
   `idempotency_key` sia unico sulle istruzioni.
3. Accertare che la regola SHACL su `type` e `usage` ammetta `(PLANNED, SET_POINT)` per le serie di
   setpoint e `(ACTUAL, MAXIMUM)` per le serie di riscontro.
4. Accertare che i messaggi di 8.3 siano `SetChargingProfile` validi, che limite e validità
   corrispondano alla serie di setpoint, e che `GetCompositeSchedule` restituisca 14000 W su
   entrambi gli EVSE.
5. Accertare che i comandi di 8.4 rispettino le tabelle della Sezione 7.3.4, che l'Acknowledge
   ripeta il comando con `Timetag` aggiornato e `UUID` invariato, e che i quattro valori di `Cause`
   abbiano una controparte su `status` e `rejection_reason`.
6. Emettere due comandi consecutivi a distanza inferiore a `min_command_interval` e accertare il
   comportamento del CIR. Il rilievo 3 descrive le due condotte ammesse dai due documenti.
7. Accertare che il ritorno OCPP e quello inoltrato dal CIR producano serie con la stessa forma e
   provenienza distinta.
8. Interrompere il canale CIR-RO durante la finestra e accertare il campione su
   `control_mode_state`, il passaggio a `FAILED` e la scrittura dell'`AvailabilityDeclaration`.
9. Emettere un setpoint sotto `min_power` su ciascuna risorsa e accertare che il contratto di uscita
   dell'ottimizzatore lo respinga prima dell'emissione.
10. Serializzare le istanze di risorsa ed eseguire i casi di prova del JRC Code of Conduct sulle
    istanze di dispositivo.

---

## 10. Termini e definizioni

| Termine | Definizione |
|---|---|
| V1G | Ricarica monodirezionale con modulazione della potenza di carica e sospensione, senza immissione |
| CIR | Controllore di Infrastruttura di Ricarica, l'apparato definito dalla CEI 0-21 Allegato X |
| RO | Remote Operator, il soggetto esterno abilitato alla comunicazione con il CIR |
| CSI | Charging Station Infrastructure, l'insieme delle stazioni governate dal CIR |
| CSC | Charging Station Controller, il controllore che ripartisce la potenza fra gli EVSE |
| EVSE | Electrical Vehicle Supply Equipment, la parte fissa della stazione collegata alla rete |
| Modalità asservita | Il CIR modula sui comandi del RO, rispettando il vincolo della potenza disponibile |
| Modalità autonoma | Il CIR modula sui dati del misuratore al punto di consegna e su parametri preimpostati |
| Tatt | Intervallo minimo fra comandi consecutivi, fra 1 e 60 secondi, default 30 secondi |
| Chain 2 | Il canale che porta al CIR le grandezze del misuratore intelligente 2G |
| ADU | Application Data Unit, l'oggetto JSON che raggruppa i Data Object scambiati fra CIR e RO |
| Data Object | Oggetto informativo IEC 61850, nominato come `LDName/LNName.DataObjectName.DataAttributeName` |
| CIR Base | Apparato che scambia dati con il RO senza certificazione CEI PAS 57-127, ammesso in via transitoria |

---

## 11. Rilievi e punti aperti

1. I nomi delle collezioni di primo livello usati in `example_uc02.yaml` per la corsia di mercato
   vanno confermati su `flexibility_dataset.linkml.yaml`, che non è fra i documenti disponibili.

2. In `example.yaml` la serie `flex:origin/EVCS-RUBIERA-B/session_power/ACTUAL_15MINUTES` porta
   `source: ems-gateway` e `temporal_resolution: PT1M`. Secondo la CEI PAS 57-127 (7.3.1), le misure
   cicliche del CIR arrivano ogni 20 secondi. La serie di `standby_state` della stessa risorsa porta
   già `source: cir-connector` e `PT20S`. Allineare sorgente, tipo e risoluzione.

3. La CEI 0-21 Allegato X (X.5.2, nota) prescrive che i comandi che pervengono a intervalli
   inferiori a Tatt siano trattenuti e trasferiti allo scadere dell'intervallo. La CEI PAS 57-127
   (7.3.5) prevede il rifiuto con `Cause: 1` per lo stesso caso. Il connettore del BSP rispetta
   `min_command_interval` prima di emettere, così l'esito non dipende da quale condotta il CIR
   implementa. Segnalare la divergenza ai gruppi di lavoro.

4. La tabella della Sezione 7.3.4 riporta il campo della potenza come `Maximum Power`. La resa in
   8.4 usa `MaximumPower`. La grafia esatta va confermata sugli esempi dell'Allegato C della
   CEI PAS 57-127, che non è fra i documenti disponibili.

5. In `example.yaml` gli `EndUserConsent` esistono sui due POD. Le EVCS non hanno un record proprio.
   La partecipazione richiede abilitazione e adesione entrambe valide. Decidere se l'adesione al POD
   copre le risorse a valle e registrare la decisione nel profilo di mercato.

6. Le due coppie `(PLANNED, SET_POINT)` e `(ACTUAL, MAXIMUM)` vanno ammesse dalla regola SHACL su
   provenienza e ruolo della serie prima di eseguire il piano di validazione.

7. La capacità di `EVCS-RUBIERA-B` dichiara `min_power: 1.0`, sotto il pavimento fisico di 1380 W a
   6 A monofase e sotto il valore minimo di 1,50 kW che la CEI 0-21 Allegato X (X.7.1.1.2) cita per
   il comando di potenza massima. L'intervallo dichiarabile è quindi più ampio di quello
   comandabile. Due modi per chiuderla: portare `min_power` a 1,5 e allineare la dichiarazione al
   comando, oppure tenere 1,0 e fissare a 1,5 kW un vincolo di emissione nel connettore. La seconda
   conserva il dato di targa dichiarato dal costruttore del CIR.

8. La capacità di modulazione di `EVCS-RUBIERA-B` dichiara `response_time: PT20S`. La CEI 0-21
   Allegato X (X.5.2) prescrive al CIR un tempo di reazione tarabile con default 1 secondo. Le due
   grandezze misurano cose diverse. Il tempo di risposta copre la catena fino alla variazione di
   assorbimento del veicolo. Il tempo di reazione copre la sola elaborazione del CIR. Documentare la
   distinzione nella descrizione dello slot.

9. Il legame fra `idempotency_key` e `chargingProfile.id` va registrato come `ExternalIdentifier`,
   con `system` pari all'identità del CSMS. Senza questo record la riconciliazione di un riscontro
   tardivo non è ricostruibile.

10. La scheda sceglie la realizzazione per EVSE su `EVCS-RUBIERA-A`. La realizzazione con
    `evseId: 0` resta disponibile su OCPP 2.0 e successivi. Fissare la scelta per installazione,
    perché le due producono schedule compositi diversi in presenza di profili dell'operatore.

11. La CEI 0-21 Allegato X (X.5.2) ammette il ripristino automatico allo scadere del periodo
    programmato e il ripristino a fronte di un nuovo comando che sovrascrive il set-point. Sul
    modello il primo caso porta l'istruzione a `COMPLETED` allo scadere di `expires_at`, il secondo
    richiede una seconda `FlexInstruction`. Lo stato `EXPIRED` copre il caso del comando scaduto
    senza essere stato applicato. Fissare la condotta per risorsa.

12. La CEI 0-21 Allegato X ammette in via transitoria la dichiarazione di conformità di un apparato
    che scambi dati con il RO senza certificazione secondo la CEI PAS 57-127, con impegno ad
    aggiornare la certificazione entro un anno dalla pubblicazione della revisione 2026. Annotare la
    condizione dove la scheda afferma la conformità del dispositivo.
