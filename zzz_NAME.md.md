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

```mermaid
flowchart TD

  subgraph Knowledge[KONSTRUKT WIEDZY LOKALNEJ]
    A((Wiedza praktyczna)):::node
    A2((Kompetencje środowiskowe)):::node
    A3((Umiejętności wysokiej autonomii)):::node
  end

  subgraph Pressures[CIŚNIENIA SELEKCYJNE]
    B((Asymetria ekonomiczna)):::node
    C((Centralizacja narzędzi)):::node
    D((Ograniczenie czasu wolnego)):::node
    E((Zastępowanie doświadczenia usługą)):::node
    F((Zanik kontaktu z naturą)):::node
  end

  subgraph Entropy[ENTROPIA MEMETYCZNA]
    G((Rozmycie przekazu)):::nodeWarning
    H((Fragmentacja tradycji)):::nodeWarning
    I((Utrata kodów praktycznych)):::nodeWarning
    J((Dziedziczenie błędów)):::nodeWarning
  end

  subgraph Decay[DEGENERACJA]
    K((Redukcja pokoleniowa)):::nodeCritical
    L((Odcięcie od zastosowania)):::nodeCritical
    M((Zanik kompetencji)):::nodeCritical
  end

  subgraph SelfReinforcing[SILNE SPRZĘŻENIE]
    N((Mem "nie potrzebuję tego")):::nodeFB
    O((Mem "to przestarzałe")):::nodeFB
    P((Mem "ktoś zrobi to za mnie")):::nodeFB
  end

  %% FLOW
  A --> G --> K --> M
  A2 --> H --> M
  A3 --> I --> M

  B --> G
  B --> H
  C --> G
  C --> L --> M
  D --> F --> H --> M
  E --> L
  F --> I

  M --> N --> G
  M --> O --> H
  M --> P --> L

  %% Styles
  classDef node fill:#cceaff,stroke:#0077b3,stroke-width:1.5px,color:#000;
  classDef nodeWarning fill:#fff0e6,stroke:#cc5200,stroke-width:1.5px,color:#000;
  classDef nodeCritical fill:#ffd6d6,stroke:#b30000,stroke-width:2px,color:#000;
  classDef nodeFB fill:#e6ffe6,stroke:#009900,stroke-width:1.5px,color:#000;

```