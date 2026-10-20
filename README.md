# rbf-interoperable-data-model

Definizione del modello dati semantico per l'interoperabilità tra i diversi sistemi in ambito di flessibilità energetica per il progetto MASE RIBIFLEX.

Questo repository contiene il metamodello del dominio di flessibilità energetica, scritto in [LinkML](https://linkml.io), e come si integra con i casi d'uso relativi. Il modello descrive le entità scambiate fra BSP (Balancing Service Provider), DSO e piattaforme di mercato locale: risorse flessibili e loro aggregazione in UVA, grandezze e serie temporali, abilitazione delle risorse, ciclo di mercato (competizione, bid, esito d'asta, ordine, offerta, istruzione di dispacciamento) e consuntivazione. La continuità semantica con gli standard europei (SAREF/SAREF4ENER) è dichiarata tramite `class_uri` e mapping.

## Contenuto del repository

| Percorso | Contenuto |
|---|---|
| `schema/flexibility_schema.linkml.yaml` | Metamodello di dominio (v7.0.0). **File generato**: copia con namespace RIBIFLEX dello schema generico di `ems-onto-schema`, prodotta da `scripts/derive.py --project ribiflex`. Non si modifica a mano. |
| `schema/flexibility_dataset.linkml.yaml` | Contenitore di serializzazione `FlexibilityGraph`: importa il metamodello ed aggiunge la classe radice con una lista per tipo concreto, così che una configurazione sia un unico documento YAML validabile e convertibile in RDF. |
| `docs/schema-documentation.md` | Documentazione dello schema: struttura del file, i cinque livelli del modello, e guida alla scrittura di una configurazione YAML. |
| `use_cases/uc_01/` | Caso d'uso UC-01, controllo di potenza delle EVCS da parte del BSP su OCPP e CIR-RO: scheda, istanze YAML e traduzione ontologica in formato Turtle. Vedi il [README del caso d'uso](use_cases/uc_01/README.md). |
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

## Origine dello schema e rigenerazione

I due file in `schema/` sono derivati dallo schema **generico** mantenuto nel repository `ems-onto-schema` (`linkml/flexibility_schema.linkml.yaml`), un sovrainsieme che contiene ogni asset modellato per i progetti che lo adottano; ogni classe dichiara in `annotations: introduced_by:` il progetto che l'ha introdotta. La derivazione sostituisce solo `id`, `title`, il prefisso `flex:` (`https://ribiflex.eu/ns_flexibility/`) e aggiunge `derived_for: ribiflex` a `SchemaMetadata`; il resto è identico, commenti compresi.

Una modifica al modello si fa nello schema generico e si propaga con:

```bash
# dalla radice di ems-onto-schema (clone affiancato a questo repository)
python scripts/derive.py --project ribiflex
```

Il comando riscrive `schema/` e costruisce in locale gli artefatti (`out/`: Turtle dell'esempio, SHACL, GraphQL della graph lane, DDL della market lane, OWL, `derive_manifest.json`). `out/` è gitignored: gli artefatti si rigenerano, non si versionano.

## Versionamento dello schema

La versione dello schema è l'annotazione `version` della classe astratta `SchemaMetadata` in `flexibility_schema.linkml.yaml` (oggi `7.0.0`) e si allinea nello schema generico; il commit di `ems-onto-schema` da cui la copia è stata derivata è nel banner in testa ai file. Le istanze dei casi d'uso dichiarano nel commento di testa la versione contro cui sono state scritte.