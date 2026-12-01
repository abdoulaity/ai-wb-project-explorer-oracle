# **ARCHITECTURE**

## **1. HIGH LEVEL SYSTEM ARCHITECTURE**

```mermaid
flowchart LR

    API[REST API - <br/>World Bank Docs & Reports]

    subgraph LOC["<b>LOCALLY - Dev.</b>"]
        direction LR
        PY[Python Script]
        SQLD[Oracle SQL Developer]
        COM[Oracle SQLcl]
        ART[Artifacts/*.txt]
        PY --> |<b>Pushes</b>| SQLD
        SQLD --> |<b>Runs</b>| COM
        COM ---> |<b>SPOOL File Export</b>| ART
    end

    subgraph OCI["<b>OCI - ORACLE CLOUD INFRASTRUCTURE</b>"]
        direction LR
        ADB[(Oracle Autonomous AI Database 26ai)] --> VEC[AI Vector Search -<br/>VECTOR Column + HNSW Index]
        VEC --> RAG[In-Database RAG -<br/>Chunks + Vectors]
        RAG --> AGENT[Select AI Agent -<br/>DBMS_CLOUD_AI_AGENT]
        TOOLS[Custom PL/SQL & SQL Tools]
        ADB --> TOOLS
        AGENT -.-> TOOLS
    end

    API -->|<b>Data Ingestion</b>| PY
    PY -->|<b>JSON Format</b>| OCI
    LOC --> |<b>One-Way TLS Connection to DB</b>| ADB
    
    classDef oracleRed fill:#C74634,stroke:#312D2A,stroke-width:2px,color:#fff
    classDef oracleGold fill:#F1B434,stroke:#312D2A,stroke-width:2px,color:#312D2A,font-weight:bold
    classDef oracleTeal fill:#2C5967,stroke:#312D2A,stroke-width:2px,color:#fff
    classDef box fill:#F5F4F2,stroke:#312D2A,stroke-width:3px,color:#312D2A

    class VEC,RAG,AGENT,TOOLS oracleRed
    class ADB oracleGold
    class API,PY,SQLD,COM,ART oracleTeal
    class OCI,LOC box

    linkStyle default stroke:#312D2A,stroke-width:2px
```

```mermaid
flowchart LR

    PY[Python Script] --> |<b>Data Ingestion</b>| API[REST API - <br/>World Bank Docs & Reports]
    API -->|<b>JSON Format</b>| SQLD[Oracle SQL Developer] 
    SQLD --> |<b>One-Way TLS Connection to DB</b>| ADB
    SQLD --> |<b>Runs</b>| COM[Oracle SQLcl]
    COM --> |<b>SPOOL File Export</b>| ART[Artifacts/*.txt]
    
    subgraph OCI["<b>OCI - ORACLE CLOUD INFRASTRUCTURE</b>"]
        direction LR
        ADB[(Oracle Autonomous AI Database 26ai)] --> VEC[AI Vector Search -<br/>VECTOR Column + HNSW Index]
        VEC --> RAG[In-Database RAG -<br/>Chunks + Vectors]
        RAG --> AGENT[Select AI Agent -<br/>DBMS_CLOUD_AI_AGENT]
        TOOLS[Custom PL/SQL & SQL Tools]
        ADB --> TOOLS
        AGENT -.-> TOOLS
    end
    
    classDef oracleRed fill:#C74634,stroke:#312D2A,stroke-width:2px,color:#fff
    classDef oracleGold fill:#F1B434,stroke:#312D2A,stroke-width:2px,color:#312D2A,font-weight:bold
    classDef oracleTeal fill:#2C5967,stroke:#312D2A,stroke-width:2px,color:#fff
    classDef box fill:#F5F4F2,stroke:#312D2A,stroke-width:3px,color:#312D2A

    class VEC,RAG,AGENT,TOOLS oracleRed
    class ADB oracleGold
    class API,PY,SQLD,COM,ART oracleTeal
    class OCI,LOC box

    linkStyle default stroke:#312D2A,stroke-width:2px
```

## **2. ORACLE CLOUD INFRASTRUCRURE (OCI) CHOICES**

| Decision | Alternative Considered | Why I Chose This Approach |
| :--- | :--- | :--- |
| **REST API - World Bank Docs & Reports** | | |
| **OCI - Always Free** | | |
| **Oracle Autonomous AI Database 26ai** | Local Docker (`oracle-free`) or Oracle FreeSQL | Cloud-native packages (`DBMS_CLOUD_AI_AGENT`, `DBMS_CLOUD_AI`, and the built-in MCP Server) only exist in OCI Autonomous Database—local containers only support basic vector search. |
| **AI Vector Search - VECTOR Column + HNSW Index** | | |
| **In-Database RAG - Chunks + Vector** | External Python orchestration (e.g., LangChain) | Eliminates ETL overhead, keeps embeddings and relational data governed in one place, and aligns with Oracle's native zero-copy AI architecture. |
| **Select AI Agent - DBMS_CLOUD_AI_AGENT** | | |
| **Custom `PL/SQL` and `/SQL` Tools** | | |
| **Locally** | | |
| **Oracle SQLcl** | | |
| **SPOOL** | Running `.sql` files via Python driver | Allows developers to read and execute pure `.sql` scripts directly inside VS Code while natively generating reproducible text artifacts (`artifacts/*.txt`). |
| **One-Way TLS Connection String** | Mutual TLS (`Wallet.zip` download) | Removes the need to download, unzip, and manage local wallet files or `TNS_ADMIN` paths, reducing database setup for cloners to a single `.env` string. |
| **Artifacts** | Requiring live setup to see any output | Lets recruiters inspect real agent reasoning logs on GitHub in seconds, while static seed data lets cloners test the pipeline even without external API keys. |

## **3. DATA FOUNDATION**
Data source (World Bank Documents API and the fields used)
Lifecycle model (the eight stages, docab, stage_no, isr_seq)
Relational data model (tables, keys, the deliberate stage_no denormalization)

## **4. DATA INGESTION**
Scope (one sentence on which documents are pulled and the filter parameters)
Python layer (dataclasses mirroring the schema, then bulk load with MERGE and text_hash)
Text preparation (fetching from txturl and cleaning per document type)

## **5. EMBEDDING AND INDEXING**
Chunking (section-based, with metadata carried on each chunk)
Embeddings and vector storage (model, dimension, VECTOR column, distance metric)
Vector indexing (HNSW vs IVF, and the choice made)

## **6. RAG APPLICATION**
Retrieval design (filtered vector search by project, hybrid search if used)
RAG flow (retrieval, prompt, generation, citations)
Agentic layer (tools and routing of questions to document types)

## **7. EVALUATION**
What is measured (retrieval quality and answer quality)
Method (a small ground-truth question set, kept thin for now)
Current results and next steps