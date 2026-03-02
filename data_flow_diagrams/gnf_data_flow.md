# GNF Data Flow Diagrams

## 1. Complete Data Lifecycle

```mermaid
flowchart TD
    subgraph Site ["Clinical Site"]
        PT[Participant]
        WS[Wearable Sensor]
        EDGE[Edge Device]
    end

    subgraph Processing ["gnf-core-foundry"]
        PP[Preprocessor]
        FE[FeatureExtractor]
        DS[(DataStore AES-256)]
    end

    subgraph Analysis
        SA[StabilityAnalyzer ICC]
        CA[ClinicalCorrelation Spearman]
        AR[AdaptiveResolution Engine]
    end

    subgraph Governance
        AL[Audit Log]
        IRB[IRB / Ethics Board]
    end

    subgraph Outputs
        MS[Milestone Dashboard]
        PUB[Publication]
        GRANT[Grant Report]
    end

    PT -->|consent| IRB
    PT -->|tasks| WS
    WS -->|BLE| EDGE
    EDGE -->|QC pass| PP
    PP --> FE
    FE --> DS
    DS --> SA & CA & AR
    SA & CA & AR --> MS
    MS --> GRANT & PUB
    DS --> AL --> IRB
```

---

## 2. Edge-to-Cloud Sync (LMIC)

```mermaid
sequenceDiagram
    participant Sensor
    participant Edge as Edge Device
    participant SQLite as Local DB
    participant Sync as SyncManager
    participant Cloud as GNF Cloud

    Sensor->>Edge: BLE stream
    Edge->>Edge: process_window()
    Edge->>SQLite: store result
    Note over SQLite: Accumulates offline

    alt WiFi/3G available
        Sync->>SQLite: read pending batch
        Sync->>Cloud: POST compressed batch
        Cloud->>Sync: ACK
        Sync->>SQLite: mark synced
    else Offline
        Note over Sync,Cloud: Retry with backoff
    end
```

---

## 3. Privacy Data Flow

```mermaid
flowchart LR
    subgraph Raw ["Contains PII/PHI (locked storage)"]
        ICF[Signed Consent]
        LL[Master Linkage List]
    end

    subgraph DeID ["De-identified (research systems)"]
        PID[Participant Code]
        SIG[Sensor Data]
        FEAT[Feature Matrix]
        SCORE[Clinical Scores]
    end

    subgraph Shared ["Shareable (public archive)"]
        ARCH[(Data Archive)]
    end

    ICF -->|locked| LL
    LL -->|mapping| PID
    PID --> SIG & SCORE
    SIG --> FEAT
    FEAT --> ARCH
    SCORE --> ARCH

    style Raw fill:#ffcccc,stroke:#cc0000
    style DeID fill:#fff9cc,stroke:#ccaa00
    style Shared fill:#ccffcc,stroke:#007700
```

---

## 4. Milestone Evaluation Flow

```mermaid
flowchart TD
    DATA[(GNF DataStore)]
    SA[ICC Analysis]
    CA[Clinical Correlation]
    AR[Adaptive Benchmark]

    M1{M1: ICC >= 0.75 for 10/13 features}
    M2{M2: r > 0.5 with FMA-UE for 5+ features}
    M3{M3: Adaptive saves >= 40% energy}

    DATA --> SA --> M1
    DATA --> CA --> M2
    DATA --> AR --> M3

    M1 -->|Yes| P1[Proceed to R33 Aim 1]
    M1 -->|No| F1[Revise feature set]
    M2 -->|Yes| P2[Submit R33 Aim 2]
    M2 -->|No| F2[Expand feature set]
    M3 -->|Yes| P3[IP claim defensible]
    M3 -->|No| F3[Recalibrate model]
```
