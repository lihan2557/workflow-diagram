```mermaid
graph TD
    %% Styles
    classDef main fill:#f2f2f2,stroke:#333,stroke-width:2px,rx:10,ry:10;
    classDef sub fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,rx:5,ry:5;

    %% Module 1
    subgraph M1 [Module 1: Data Acquisition]
        direction TB
        D1[Data Sources]
        Dlist[• Experimental Measurements<br/>• Simulation Calculations<br/>• Online Databases<br/>• Literature]
    end

    %% Module 2
    subgraph M2 [Module 2: Feature Engineering]
        direction TB
        F1[Data Processing]
        Flist[• Standardization<br/>• Denoising<br/>• Feature Extraction<br/>• Dimensionality Reduction]
    end

    %% Module 3
    subgraph M3 [Module 3: Learning Types]
        direction TB
        L1[Learning Paradigms]
        Llist[• Supervised Learning<br/>• Semi-supervised Learning<br/>• Unsupervised Learning<br/>• Reinforcement Learning]
    end

    %% Module 4
    subgraph M4 [Module 4: Model Application]
        direction TB
        A1[Model Optimization]
        Alist[• Cross-Validation<br/>• Ensemble Learning<br/>• Anomaly Detection]
    end

    M1 -->|Raw Data| M2
    M2 -->|Processed Features| M3
    M3 -->|Selected Learning Type| M4
    M4 -->|Reliable Outputs| Final([Final Model Application])

    class M1,M2,M3,M4 main;
    class D1,F1,L1,A1 sub;
    class Dlist,Flist,Llist,Alist sub;
```
