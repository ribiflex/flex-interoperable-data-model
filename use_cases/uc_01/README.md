# UC-01. Controllo di potenza delle EVCS da parte del BSP su OCPP e CIR-RO

Il caso d'uso mostra come una singola `FlexInstruction` del modello si realizza su due canali di comando diversi senza che l'emittente conosca il protocollo. Il DSO ordina una riduzione di 20 kW sull'unità `UVA-RUBIERA-02` per la finestra 2026-09-17 18:00-19:00. Il BSP ripartisce l'ordine su due infrastrutture di ricarica:

| Risorsa | Canale | Taglia | Setpoint | Riduzione |
|---|---|---|---|---|
| `EVCS-RUBIERA-A` | OCPP, comando per EVSE | 2 EVSE trifase da 22 kW, stazione 44 kW | 44,0 → 28,0 kW | 16 kW |
| `EVCS-RUBIERA-B` | CIR-RO (CEI 0-21 Allegato X, CEI PAS 57-127), comando di stazione | 1 EVSE monofase da 7,4 kW, inviluppo [1,0; 6,0] kW | 6,0 → 2,0 kW | 4 kW |

Alle 18:41 il CIR perde la comunicazione con il RO e rientra in modalità autonoma: l'istruzione verso `EVCS-RUBIERA-B` passa a `FAILED` e il BSP registra una `AvailabilityDeclaration` che riduce la capacità disponibile.

Le istanze sono scritte contro lo schema `schema/flexibility_schema.linkml.yaml` versione 5.5.1. La struttura dello schema e le regole di scrittura delle configurazioni sono in [`docs/schema-documentation.md`](../../docs/schema-documentation.md).

## Contenuto della cartella

| File | Cosa rappresenta |
|---|---|
| `uc_01_controllo_potenza_EVCS_BSP_OCPP_CIR-RO.md` | Scheda del caso d'uso (struttura IEC 62559-2): descrizione, narrativa, indicatori, condizioni, diagrammi, attori, analisi passo-passo dello scenario S1 e della variante S1a, informazioni scambiate, corrispondenza fra classi del modello e messaggi OCPP / Data Object del CIR, istanze svolte in JSON-LD, piano di validazione, termini e rilievi aperti. È il documento da leggere per primo. |
| `uc_01_instance_graph.yaml` | Configurazione di riferimento, lane di grafo. Topologia Cabina Primaria Reggio Emilia Nord → Feeder 4 → `UVA-RUBIERA-02` → due POD (`POD-RUBIERA-A`, `POD-RUBIERA-B`), ciascuno con colonnina, carico e fotovoltaico. Per ogni risorsa: dati di targa, `ModulationCapability`, EVSE, `Property` e `Origin` di misura e di riscontro. Chiude con `MarketProfile` `EDIS-2026-B`, `FlexEnrollment`, `EndUserConsent` e `AggregateMembership`. Non contiene il ciclo di mercato. |
| `uc_01_instance_actuation.yaml` | Lane di mercato per lo scenario: `FlexCompetition` → `FlexBallot` → `FlexBid` → `BidAward` → `FlexNomination` → `FlexRequest` → `FlexOffer` → due `FlexInstruction` (una per canale) → `AvailabilityDeclaration`, più le `Origin` di setpoint (`PLANNED`/`SET_POINT`) e di nomina e baseline. Si legge sovrapposto al file di grafo, che fornisce risorse, `Property` e abilitazioni referenziate per `id`. |
| `uc_01_instance_onto.ttl` | Resa RDF/Turtle della configurazione di grafo (`linkml-convert`, `-t ttl`). Le istanze dichiarano il solo tipo foglia; i valori di enum con `meaning:` sono resi come URI SAREF4ENER, gli altri come stringhe. |

## Come si leggono insieme

1. Il file di grafo è la configurazione stabile: cosa esiste, come è collegato, cosa può fare (`capabilities`) e cosa è misurato (`Property`/`Origin`).
2. Il file di attuazione aggiunge cosa succede nella finestra. Non ridefinisce le risorse: le raggiunge per `id`. La `FlexInstruction` non punta alla risorsa, porta `time_series` verso una `Origin` con `usage: SET_POINT`; la risorsa si raggiunge da `relates_to_offer` → `FlexOffer.produced_by` → `AggregateMembership`.
3. La stessa `Property` `power_limit` di ciascuna colonnina ha due `Origin`: la serie `PLANNED` nel file di attuazione registra cosa è stato inviato, la serie `ACTUAL` nel file di grafo registra cosa è in vigore.
4. La caduta del canale RO non è una classe: il fatto tecnico è un campione sulla serie `control_mode_state` (lane di grafo), la conseguenza di mercato è l'`AvailabilityDeclaration` (lane di mercato).

## Validazione

Dalla cartella `schema/`:

```bash
cd schema
linkml-validate -s flexibility_dataset.linkml.yaml -C FlexibilityGraph \
    ../use_cases/uc_01/uc_01_instance_graph.yaml
linkml-validate -s flexibility_dataset.linkml.yaml -C FlexibilityGraph \
    ../use_cases/uc_01/uc_01_instance_actuation.yaml
```

Esito con linkml 1.11.1 al 2026-09-18:

- `uc_01_instance_graph.yaml`: `No issues found`.
- `uc_01_instance_actuation.yaml`: due errori. Le chiavi di primo livello `ballots`, `bids` e `declarations` non sono collezioni di `FlexibilityGraph`, e `competitions[0].ballots[0]` è un `id` mentre lo schema richiede l'oggetto `FlexBallot` annidato (`inlined_as_list`). Per validare occorre annidare ballot e bid sotto `competitions` e rinominare `declarations` in `availability_declarations`. È il rilievo 1 della scheda (paragrafo 11).

Il piano di validazione completo, compresi i controlli SHACL e le verifiche di protocollo, è al paragrafo 9 della scheda.

## Incoerenze note

- Il commento di testa di `uc_01_instance_graph.yaml` e la resa `uc_01_instance_onto.ttl` riportano le taglie precedenti alla revisione 1.3 della scheda (EVCS-A con 2 EVSE da 6 kW, EVCS-B con 2 EVSE da 22 kW). Il corpo del file YAML e la scheda sono allineati alle taglie attuali riportate nella tabella in testa a questo README. Il Turtle va rigenerato dal YAML.
- Gli altri rilievi aperti (allineamento delle serie del CIR, copertura degli `EndUserConsent` sulle singole EVCS, `min_power` di `EVCS-RUBIERA-B`, coppie `type`/`usage` da ammettere nella regola SHACL) sono elencati nel paragrafo 11 della scheda.
