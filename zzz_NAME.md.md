plik pomocniczy

```mermaid
flowchart TD

  subgraph CoreField[INTENCJA → PRZEPŁYW KORZYŚCI]
    A((Chciwość)):::nodeMain
    B((Krótkoterminowa maksymalizacja)):::node
    C((Dominacja jednego wymiaru)):::node
  end

  subgraph Mechanisms[MECHANIZMY SELEKCJI]
    D((Centralizacja zasobów)):::node
    E((Asymetria wiedzy)):::node
    F((Instrumentalizacja relacji)):::node
    G((Eliminacja samowystarczalności)):::node
  end

  subgraph MemDynamics[DYNAMIKA MEMETYCZNA]
    H((Wzmocnienie memów zależności)):::node
    I((Utrata lokalnej wiedzy)):::nodeWarning
    J((Degeneracja umiejętności)):::nodeWarning
    K((Utrata kulturowych kodów środowiskowych)):::nodeWarning
  end

  subgraph Emergent[SKUTKI EMERGENTNE]
    L((Zanik roślin użytkowych)):::nodeCritical
    M((Zanik umiejętności życiowych)):::nodeCritical
    N((Super-zależność od struktur centralnych)):::nodeCritical
  end

  subgraph Feedback[SILNE SPRZĘŻENIA ZWROTNE]
    O((System premiuje ignorancję)):::nodeFB
    P((Ignorancja wzmacnia zależność)):::nodeFB
  end


  %% FLOW
  A --> B --> C
  C --> D --> E --> H --> I --> M
  E --> F --> J
  J --> M
  I --> K --> L

  D --> G --> M
  M --> N

  N --> O --> P --> E

  %% Style
  classDef node fill:#b9e7ff,stroke:#006699,stroke-width:1.5px,color:#000;
  classDef nodeMain fill:#ffd48a,stroke:#c67a00,stroke-width:2.5px,color:#000;
  classDef nodeWarning fill:#ffe3e3,stroke:#b30000,stroke-width:1.5px,color:#000;
  classDef nodeCritical fill:#ffb3b3,stroke:#800000,stroke-width:2px,color:#000;
  classDef nodeFB fill:#d4ffd4,stroke:#008000,stroke-width:1.5px,color:#000;
```