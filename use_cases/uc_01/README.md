# UC-01. Controllo di potenza delle EVCS da parte del BSP su OCPP e CIR-RO

Il caso d'uso mostra come il metamodello può rappresentare una limitazione di potenza su delle stazioni di ricarica, attuandola in modo agnostico al protocollo adottato a livello di connettore. Il DSO ordina una riduzione di 20 kW sull'unità `UVA-EXAMPLE-02` per la finestra 2026-09-17 18:00-19:00. Il BSP ripartisce l'ordine su due infrastrutture di ricarica:

| Risorsa | Canale | Taglia | Setpoint | Riduzione |
|---|---|---|---|---|
| `EVCS-EXAMPLE-A` | OCPP, comando per EVSE | 2 EVSE trifase da 22 kW, stazione 44 kW | 44,0 → 28,0 kW | 16 kW |
| `EVCS-EXAMPLE-B` | CIR-RO (CEI 0-21 Allegato X, CEI PAS 57-127), comando di stazione | 1 EVSE monofase da 7,4 kW, inviluppo [1,0; 6,0] kW | 6,0 → 2,0 kW | 4 kW |

Alle 18:41 il CIR perde la comunicazione con il RO e rientra in modalità autonoma: l'istruzione verso `EVCS-EXAMPLE-B` passa a `FAILED` e il BSP registra una `AvailabilityDeclaration` che riduce la capacità disponibile.

Le istanze sono scritte contro lo schema `schema/flexibility_schema.linkml.yaml` versione 7.0.0 (scritte contro la 5.5.1 e rivalidate senza modifiche: la 7.0.0 aggiunge solo elementi facoltativi). La struttura dello schema e le regole di scrittura delle configurazioni sono in [`docs/schema-documentation.md`](../../docs/schema-documentation.md).

## Contenuto della cartella

| File | Cosa rappresenta |
|---|---|
| `uc_01_controllo_potenza_EVCS_BSP_OCPP_CIR-RO.md` | Scheda del caso d'uso (struttura IEC 62559-2): descrizione, narrativa, indicatori, condizioni, diagrammi, attori, analisi passo-passo dello scenario S1 e della variante S1a, informazioni scambiate, corrispondenza fra classi del modello e messaggi OCPP / Data Object del CIR, istanze svolte in JSON-LD, piano di validazione, termini e rilievi aperti. |
| `uc_01_instance_graph.yaml` | Configurazione di riferimento, grafo di risorse. Topologia: Cabina Primaria Nord → Feeder 4 → `UVA-EXAMPLE-02` → due POD (`POD-EXAMPLE-A`, `POD-EXAMPLE-B`), ciascuno con colonnina, carico e fotovoltaico. |
| `uc_01_instance_actuation.yaml` | Lane di mercato per lo scenario: `FlexCompetition` → `FlexBallot` → `FlexBid` → `BidAward` → `FlexNomination` → `FlexRequest` → `FlexOffer` → due `FlexInstruction` (una per canale) → `AvailabilityDeclaration`, più le `Origin` di setpoint (`PLANNED`/`SET_POINT`) e di nomina e baseline. Si legge sovrapposto al file di grafo, che fornisce risorse, `Property` e abilitazioni referenziate per `id`. |
| `uc_01_instance_onto.ttl` | Resa ontologica in formato Turtle del grafo di configurazione (`linkml-convert`, `-t ttl`). |

## Come si leggono

1. Il file di grafo è la configurazione stabile: cosa esiste, come è collegato, cosa può fare a livello di flessibilità (`capabilities`) e cosa è misurato (`Property`/`Origin`).
2. Il file di attuazione aggiunge cosa succede in tempo reale nel caso d'uso, non ridefinisce le risorse, ma le raggiunge per `id`. Tutte le istanze sono relative al processo di richiesta ed attuazione di flessibilità.
3. La stessa `Property` `power_limit` di ciascuna colonnina ha due `Origin`: la serie `PLANNED` nel file di attuazione registra cosa è stato inviato, la serie `ACTUAL` nel file di grafo registra cosa è in vigore.
4. La caduta del canale RO non è una classe: il fatto tecnico è un campione sulla serie `control_mode_state`, la conseguenza di mercato è l'`AvailabilityDeclaration`.