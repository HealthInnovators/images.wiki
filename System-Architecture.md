graph TD
    subgraph "Presentation Layer"
        A[/"Client Application (Mobile)\nLightweight UI\nMultilingual Support (Hindi, Bengali, Telugu, English)"/]
    end

    subgraph "Application Logic Layer (Adaptive Multi-Agent Framework)"
        B[API Gateway]
        C{Complexity Checker Agent}
        D[Primary Care Agent]
        E[Consultation Orchestrator]
        F((Moderator Agent))

        G[Symptom Analyzer Agent]
        H[Triage Severity Agent]
        I[Medical Knowledge Agent]

        A -- "User Query (e.g., Bengali)" --> B
        B --> C
        C -- "Low Complexity" --> D
        C -- "Moderate/High Complexity" --> E
        E --> G
        E --> H
        E --> I

        G -- "Structured Symptoms" --> H
        H -- "Severity Assessment" --> I
        I -- "Knowledge Query" --> G

        G --> F
        H --> F
        I --> F
        D --> F
        F -- "Final, Safe Response" --> A
    end

    subgraph "Data & Knowledge Layer (Retrieval-Augmented Generation System)"
        J[Retrieval Mechanism]
        K[(Vector Database\nEmbeddings)]
        L[/Curated Multilingual Knowledge Base\nSources: MIRIAD, BioASQ, PubMedQA\nProcessed by IndicTrans2 & Human Experts/]

        L --> K
        J <--> K
        D --> J
        G --> J
        H --> J
        I --> J
        J --> D
        J --> G
        J --> H
        J --> I
    end

    subgraph "Foundation Layer (Elastic Inference & Core Model)"
        M[(Universal IndicBERT-based Model\nOne-Shot Multilingual Training)]
    end

    M -.-> C
    M -.-> D
    M -.-> G
    M -.-> H
    M -.-> I
    M -.-> F

    note over M
        Agents are instantiated as\nlightweight sub-models\nfrom the universal model\n(Elastic Inference)
    end

    %% Styling
    classDef PresentationLayer fill:#f9f9f9,stroke:#333,stroke-width:2px
    classDef agent fill:#e6f7ff,stroke:#005f87,stroke-width:2px
    classDef data fill:#fffbe6,stroke:#877b00,stroke-width:2px
    classDef foundation fill:#f0e6ff,stroke:#5d3a9b,stroke-width:2px
    classDef flow_control fill:#ffe6e6,stroke:#9b3a3a,stroke-width:2px

    class A,B PresentationLayer
    class C,D,E,F,G,H,I agent
    class J,K,L data
    class M foundation
    class E,F flow_control
