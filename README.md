# rbf-interoperable-data-model

Definizione del modello dati semantico per l'interoperabilità tra i diversi sistemi in ambito di flessibilità energetica per il progetto MASE RIBIFLEX.

Il repository contiene il metamodello del dominio Flessibilità, scritto in [LinkML](https://linkml.io), e i casi d'uso che lo esercitano. Il modello descrive le entità scambiate fra BSP (Balancing Service Provider), DSO e piattaforme di mercato locale: risorse flessibili e loro aggregazione in UVA, grandezze e serie temporali, abilitazione delle risorse, ciclo di mercato (competizione, bid, esito d'asta, ordine, offerta, istruzione di dispacciamento) e consuntivazione. La continuità semantica con SAREF / SAREF4ENER è dichiarata tramite `class_uri` e mapping.

## Contenuto del repository

| Percorso | Contenuto |
|---|---|
| `schema/flexibility_schema.linkml.yaml` | Schema di dominio (v5.5.1): prefissi, subset di persistenza, tipi, slot globali, 22 enum e 80 classi. |
| `schema/flexibility_dataset.linkml.yaml` | Contenitore di serializzazione `FlexibilityGraph`: importa lo schema di dominio e aggiunge la classe radice con una lista per tipo concreto, così che una configurazione sia un unico documento YAML validabile e convertibile in RDF. |
| `docs/schema-documentation.md` | Documentazione dello schema: struttura del file, i cinque livelli del modello, e guida alla scrittura di una configurazione YAML. |
| `use_cases/uc_01/` | Caso d'uso UC-01, controllo di potenza delle EVCS da parte del BSP su OCPP e CIR-RO: scheda, istanze YAML e resa RDF. Vedi il [README del caso d'uso](use_cases/uc_01/README.md). |
| `LICENSE` | Licenza del repository. |

## Avvio rapido

Requisiti: Python 3 e il pacchetto `linkml` (sviluppato e verificato con la versione 1.11.1).

```bash
pip install linkml
```

Validazione di una configurazione. Il comando va lanciato dalla cartella `schema/`, perché `linkml-convert` risolve gli `imports` relativi rispetto alla directory corrente.

```bash
cd schema
linkml-validate -s flexibility_dataset.linkml.yaml -C FlexibilityGraph \
    ../use_cases/uc_01/uc_01_instance_graph.yaml
```

Conversione in Turtle:

```bash
cd schema
linkml-convert -s flexibility_dataset.linkml.yaml -C FlexibilityGraph -t ttl \
    -o ../use_cases/uc_01/uc_01_instance_graph.ttl \
    ../use_cases/uc_01/uc_01_instance_graph.yaml
```

Per la struttura dello schema e per scrivere una nuova configurazione si parte da [`docs/schema-documentation.md`](docs/schema-documentation.md).

## Versionamento dello schema

La versione dello schema è l'annotazione `version` della classe astratta `SchemaMetadata` in `flexibility_schema.linkml.yaml` (oggi `5.5.1`). Ogni modifica allo schema deve aggiornarla; le istanze dei casi d'uso dichiarano nel commento di testa la versione contro cui sono state scritte.
