<!-- Thompson Axiomata LLC — Brent Alexander Thompson -->
# PV-Collada Ontology: architecture

Designed by **Brent Alexander Thompson**, expert ontologist and founder of **[Thompson Axiomata LLC](https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=pvcollada-onto)**. Figures below render on GitHub.

## 1. Class layers

Every class descends from `PVColladaEntity` through one of three layer roots. Enumerations (`*Type`, `*Shape`, `*Material`) hang off the same root and are omitted here.

```mermaid
classDiagram
  direction LR
  PVColladaEntity <|-- PVComponent
  PVColladaEntity <|-- CircuitInstance
  PVColladaEntity <|-- PhysicalAsset
  PVComponent <|-- Module
  PVComponent <|-- Inverter
  PVComponent <|-- MPPTUnit
  PVComponent <|-- Cable
  PVComponent <|-- Optimizer
  PVComponent <|-- Transformer
  PVComponent <|-- DCCombiner
  PVComponent <|-- ACCombiner
  CircuitInstance <|-- InverterInstance
  CircuitInstance <|-- MPPTInput
  CircuitInstance <|-- String
  CircuitInstance <|-- ModuleArray
  CircuitInstance <|-- ModuleLayout
  CircuitInstance <|-- CableTo
  PhysicalAsset <|-- Project
  PhysicalAsset <|-- Rack
  PhysicalAsset <|-- Table
  PhysicalAsset <|-- Post
  PhysicalAsset <|-- Terrain
  Rack <|-- FixedTiltRack
  Rack <|-- TrackerRack
```

## 2. Circuit to physical bridge

Object properties walk from an inverter down to a single module position, then `referencesRack` crosses into the physical layer. This is the join that makes georeferenced digital twins possible.

```mermaid
flowchart LR
  subgraph Product library
    Inverter
    Module
    Cable
  end
  subgraph Circuit topology
    InverterInstance -->|hasMPPTInput| MPPTInput
    MPPTInput -->|hasString| String
    String -->|hasModuleArray| ModuleArray
    ModuleArray -->|hasModuleLayout| ModuleLayout
    CableTo
  end
  subgraph Physical layout
    Rack
  end
  InverterInstance -.->|referencesInverterProduct| Inverter
  CableTo -.->|referencesCableProduct| Cable
  ModuleLayout ==>|referencesRack| Rack
  Rack -.->|referencesModule| Module
```

## 3. Alignment

```mermaid
flowchart LR
  pvcModule[pvc:Module] -->|subClassOf| mdsPV[mds:PhotovoltaicModule]
  pvcInverter[pvc:Inverter] -->|subClassOf| mdsInv[mds:Inverter]
  pvcRack[pvc:Rack] -->|subClassOf| mdsRack[mds:Racking]
  pvcProject[pvc:Project] -->|subClassOf| mdsSite[mds:PhotovoltaicSite]
  pvcCell[pvc:CellArchitecture] -.->|skos:closeMatch| mdsCell[mds:CellTechnology]
  units[datatype properties] -.->|qudt:applicableUnit| qudt[QUDT units]
```

## 4. Build and publish pipeline

```mermaid
flowchart LR
  ttl[ontology/pvcollada_onto.ttl] -->|push to main| ci[GitHub Actions]
  ci --> widoco[WIDOCO + OOPS!]
  widoco --> docs[docs/ on GitHub Pages]
  ttl --> shacl[shapes/ SHACL validation]
  ttl --> sparql[Oxigraph SPARQL + queries/cq01-cq10]
  ttl --> mcp[mcp/server.py tools]
  w3id[w3id.org/pvcollada/] -->|Accept: text/turtle| ttl
  w3id -->|browser| docs
```

| Stage | Artifact | Purpose |
|---|---|---|
| Model | `ontology/pvcollada_onto.ttl` | OWL 2 DL source of truth |
| Validate | `shapes/pvcollada_shape.ttl` | SHACL constraints on instance data |
| Prove | `queries/cq01`–`cq10` | Competency questions the model must answer |
| Publish | `docs/`, `w3id/.htaccess` | Human docs and permanent IRIs |
| Use | `mcp/server.py` | Ground LLM extraction against the vocabulary |

---

Need an ontology built to this standard? [Talk to Brent Alexander Thompson](https://thompsonaxiomata.com/contact?service=Ontology+Development&utm_source=github&utm_medium=readme&utm_campaign=pvcollada-onto) at Thompson Axiomata LLC.
