plik pomocniczy

```mermaid
flowchart TD

%% ===============================
%% LAYER 1 — MOTIVATIONAL ATTRACTOR FIELD
%% ===============================

  subgraph L1[MOTYWACYJNE POLE ATTRAKTOROWE]
    A1((Chciwość)):::main 
    A2((Krótkoterminowa maksymalizacja)):::node
    A3((Dominacja jednego wymiaru korzyści)):::node

    A4((Atraktor zależności)):::field
    A5((Atraktor autonomii)):::field

    A1 --> A2
    A2 --> A3
    A3 --> A4
    A5 --> A3
  end


%% ===============================
%% LAYER 2 — MEMETIC ENTROPY DYNAMICS
%% ===============================

  subgraph L2[ENTROPIA MEMETYCZNA I ZANIK KULTUROWY]
    B1((Rozmycie przekazu)):::warning
    B2((Fragmentacja tradycji)):::warning
    B3((Utrata kodów praktycznych)):::warning
    B4((Dziedziczenie błędów)):::warning

    B5((Zanik kompetencji)):::critical
    B6((Pseudo-wiedza)):::critical

    A4 --> B1
    A4 --> B2
    B1 --> B5
    B2 --> B5
    B3 --> B5
    B4 --> B6
    B6 --> A4
  end


%% ===============================
%% LAYER 3 — ENERGY/INFORMATION FLOW FIELD
%% ===============================

  subgraph L3[POLE PRZEPŁYWU ENERGII I INFORMACJI]
    C1((Potencjał środowiskowy)):::src
    C2((Doświadczenie bezpośrednie)):::src
    C3((Wiedza lokalna)):::src

    C4((Kompresja)):::proc
    C5((Agregacja)):::proc
    C6((Filtracja intencjonalna)):::proc
    C7((Filtracja strukturalna)):::proc

    C8((Informacja użyteczna)) :::info
    C9((Informacja osłabiona)) :::info
    C10((Informacja zniekształcona)):::warning

    C1 --> C4 --> C8
    C2 --> C5 --> C8
    C3 --> C7 --> C8

    C8 --> A5
    A5 --> C8

    C8 --> A4
    A4 --> C9

    C9 --> C6
    C6 --> C10

    C9 --> B5
    C10 --> B6
  end


%% ===============================
%% LAYER 4 — MORPHOGENIC PARTICLE/FIELD LAYER
%% ===============================

  subgraph L4[MORFOGENIKA — STRUKTURY I ATRAKTORY GEOMETRYCZNE]
    D1((Flip-forces)):::morph
    D2((Multi-mass flavors)):::morph
    D3((Equilibrium shells)):::morph
    D4((Magic numbers n=19, 65, 137...)):::morph
    D5((Stable manifolds)):::morph
    D6((Strange attractors)):::warning
    D7((Probability dragons)):::critical

    C8 --> D1
    C8 --> D2

    D1 --> D3
    D2 --> D3
    D3 --> D4
    D4 --> D5
    D5 --> D6
    D6 --> D7

    D7 --> A4
    D5 --> A5
  end


%% ===============================
%% LAYER 5 — CA + n-PARTICLE EMERGENT GRID
%% ===============================

  subgraph L5[WARSTWA SYMULACYJNA — GRID CA + N-PARTICLE]
    E1((Grid CA — lokalne reguły)):::sim
    E2((N-particle interactions)):::sim
    E3((Coupled-grid behaviour)):::sim
    E4((Emergent maps)):::sim
    E5((Meta-katalog struktur)):::sim

    D1 --> E2
    D2 --> E2
    D3 --> E2

    E2 --> E3
    E3 --> E4
    E4 --> E5

    E5 --> B3
    E5 --> C7
  end


%% ===============================
%% LAYER 6 — EXTERNAL ACTOR / INTENTIONAL MODULATION
%% ===============================

  subgraph L6[CZYNNIK ZEWNĘTRZNY — INTENCJA / MANIPULACJA]
    X1((Interwencja celowa)):::actor
    X2((Profilowanie przekazu)):::actor
    X3((Modulacja pola selekcyjnego)):::actor

    X1 -.-> C6
    X2 -.-> B1
    X3 -.-> A4
  end


%% ===============================
%% STYLES
%% ===============================

  classDef main fill:#ffd48a,stroke:#c67a00,stroke-width:2.5px,color:#000;
  classDef field fill:#fff7d6,stroke:#b38f00,stroke-width:2px,color:#000;
  classDef src fill:#c9f1ff,stroke:#0088cc,stroke-width:1.5px,color:#000;
  classDef proc fill:#e7ffe6,stroke:#00a650,stroke-width:1.5px,color:#000;
  classDef info fill:#e6e6ff,stroke:#6666ff,stroke-width:1.5px,color:#000;
  classDef warning fill:#ffe9db,stroke:#cc5200,stroke-width:1.5px,color:#000;
  classDef critical fill:#ffd6d6,stroke:#b30000,stroke-width:2px,color:#000;
  classDef morph fill:#d8e6ff,stroke:#3355dd,stroke-width:2px,color:#000;
  classDef sim fill:#e0ffe0,stroke:#009900,stroke-width:2px,color:#000;
  classDef actor fill:#f3d1ff,stroke:#7a0099,stroke-width:2px,color:#000;

```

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
    N(("nie_potrzebuję_tego")):::nodeFB
    O(("to_przestarzałe")):::nodeFB
    P(("ktoś_zrobi_to_za_mnie")):::nodeFB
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

```mermaid
flowchart LR

  %% SOURCE
  subgraph Source[ŹRÓDŁO ENERGII/INFORMACJI]
    A1((Potencjał środowiskowy)):::src
    A2((Doświadczenie bezpośrednie)):::src
    A3((Wiedza lokalna)):::src
  end

  %% PROCESSING
  subgraph Transform[PRZETWARZANIE]
    B1((Kompresja)):::proc
    B2((Agregacja)):::proc
    B3((Filtracja intencjonalna)):::proc
    B4((Filtracja strukturalna)):::proc
  end

  %% FIELD
  subgraph Field[POLE SELEKCYJNE]
    C1((Atraktor zależności)):::field
    C2((Atraktor autonomii)):::field
  end

  %% FLOW
  subgraph Flow[PRZEPŁYW]
    D1((Informacja użyteczna)):::field
    D2((Informacja osłabiona)):::field
    D3((Informacja zniekształcona)):::warning
  end

  %% DECAY
  subgraph Decay[SKUTKI]
    E1((Zanik wiedzy)):::critical
    E2((Pseudo-wiedza)):::critical
    E3((Zależność systemowa)):::critical
  end

  %% ACTOR
  subgraph Actor[CZYNNIK ZEWNĘTRZNY]
    X((Interwencja celowa)):::actor
  end

  %% NATURAL FLOW
  A1 --> B1 --> D1
  A2 --> B2 --> D1
  A3 --> B4 --> D1

  %% AUTONOMY LOOP
  D1 --> C2
  C2 --> D1

  %% DEPENDENCY LOOP
  D1 --> C1
  C1 --> D2

  %% DEGRADATION FLOW
  D2 --> B3
  B3 --> D3
  D3 --> E2

  D2 --> E1
  E1 --> C1

  E2 --> C1
  C1 --> E3
  E3 --> C1

  %% EXTERNAL INTERVENTION
  X -. wzmacnia .-> B3
  X -. kieruje polem .-> C1

  %% AUTONOMY SUPPORT
  C2 --> B2
  C2 --> A3

  %% STYLES
  classDef src fill:#c9f1ff,stroke:#0088cc,stroke-width:1.5px,color:#000;
  classDef proc fill:#e7ffe6,stroke:#00a650,stroke-width:1.5px,color:#000;
  classDef field fill:#fff7d6,stroke:#b38f00,stroke-width:2px,color:#000;
  classDef info fill:#e6e6ff,stroke:#6666ff,stroke-width:1.5px,color:#000;
  classDef warning fill:#ffe9db,stroke:#cc5200,stroke-width:1.5px,color:#000;
  classDef critical fill:#ffd6d6,stroke:#b30000,stroke-width:2px,color:#000;
  classDef actor fill:#f3d1ff,stroke:#7a0099,stroke-width:2px,color:#000;


```