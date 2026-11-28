# **ARCHITECTURE**

## **1. HIGH LEVEL SYSTEM ARCHITECTURE**

```mermaid
flowchart LR
    subgraph OCI["<b>OCI - ORACLE CLOUD INFRASTRUCTURE</b>"]
        ADB[(Oracle Autonomous AI Database 26ai)] --> VEC[AI Vector Search -<br/>VECTOR Column + HNSW Index]
        VEC --> RAG[In-Database RAG -<br/>Chunks + Vectors]
        RAG --> AGENT[Select AI Agent -<br/>DBMS_CLOUD_AI_AGENT]
        TOOLS[Custom PL/SQL & SQL Tools] <--> AGENT
    end

    API[REST API - <br/>World Bank Docs & Reports] -->|<b>data_ingestion.py</b>| ADB
    AGENT -->|<b> SQLcl SPOOL</b>| ART[Artifacts/*.txt]

    classDef oracleRed fill:#C74634,stroke:#312D2A,stroke-width:2px,color:#fff
    classDef oracleGold fill:#F1B434,stroke:#312D2A,stroke-width:2px,color:#312D2A, font-weight:bold
    classDef oracleTeal fill:#2C5967,stroke:#312D2A,stroke-width:2px,color:#fff

    class VEC,RAG,AGENT,TOOLS oracleRed
    class ADB oracleGold
    class API,ART oracleTeal

    style OCI fill:#F5F4F2,stroke:#312D2A,stroke-width:3px,color:#312D2A
    linkStyle default stroke:#312D2A,stroke-width:2px
```


```mermaid
flowchart LR
    API[REST API - <br/>World Bank Docs & Reports] -->|ingest.py| ADB[(Oracle Autonomous AI Database 26ai)]
    subgraph OCI - ORACLE CLOUD INFRASTRUCTURE
        ADB --> VEC[AI Vector Search -<br/>VECTOR Column + HNSW Index]
        VEC --> RAG[In-Database RAG -<br/>Chunks + Vectors]
        RAG --> AGENT[Select AI Agent -<br/>DBMS_CLOUD_AI_AGENT]
        TOOLS[Custom PL/SQL & SQL Tools] <--> AGENT
    end
    AGENT -->|SQLcl SPOOL| ART[Artifacts/*.txt]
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
| **Python (`oracledb`) for Ingestion Only** | Pure PL/SQL HTTP calls (`UTL_HTTP`) | Python simplifies external REST API pagination, JSON parsing, and `.env` secret handling without needing complex database ACL network rules for third-party APIs. |
| **Oracle SQLcl + `SPOOL` for Execution** | Running `.sql` files via Python driver | Allows developers to read and execute pure `.sql` scripts directly inside VS Code while natively generating reproducible text artifacts (`artifacts/*.txt`). |
| **1-Way TLS Connection String** | Mutual TLS (`Wallet.zip` download) | Removes the need to download, unzip, and manage local wallet files or `TNS_ADMIN` paths, reducing database setup for cloners to a single `.env` string. |
| **Committed `artifacts/` + Static Seed SQL** | Requiring live setup to see any output | Lets recruiters inspect real agent reasoning logs on GitHub in seconds, while static seed data (`00_seed_sample_data.sql`) lets cloners test the pipeline even without external API keys. |

### **1-1. Platform and in-database AI approach (OCI Autonomous AI Database; SQL and PL/SQL instead of external orchestration)**

### **1-2. Connection and execution workflow (1-way TLS string, SQLcl with SPOOL)**
### **1-3.Reproducibility (committed artifacts/, static seed SQL)**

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