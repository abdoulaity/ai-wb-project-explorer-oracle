# **ARCHITECTURE**

## **1. HIGH LEVEL SYSTEM ARCHITECTURE**

```mermaid
flowchart LR

    PY[Python Script] --> |<b>Data Ingestion</b>| API[/REST API - <br/>World Bank Docs & Reports\]
    API -->|<b>JSON Format</b>| SQLD[Oracle SQL Developer Extension] 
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
    classDef oracleTeal fill:#2C5967,stroke:#312D2A,stroke-width:2px,color:#fff
    classDef oracleGold fill:#F1B434,stroke:#312D2A,stroke-width:2px,color:#312D2A,font-weight:bold
    classDef box fill:#F5F4F2,stroke:#312D2A,stroke-width:3px,color:#312D2A

    class VEC,RAG,AGENT,TOOLS oracleRed
    class PY,SQLD,COM,ART oracleTeal
    class API,ADB oracleGold
    class OCI box

    linkStyle default stroke:#312D2A,stroke-width:2px
```
## **2. SYSTEM ARCHITECTURE CHOICES**

| DECISION | WHAT IT IS | WHY I CHOSE THIS APPROACH | ALTERNATIVE CONSIDERED |
| :--- | :--- | :--- | :--- |
| **Python Script** | A script that pulls documents from the API and loads them into Oracle with `python-oracledb`. | Simplifies REST API pagination, JSON parsing, and `.env` secret handling without complex database ACL network rules for third-party APIs. | Pure PL/SQL HTTP calls (`UTL_HTTP`) |
| **REST API - World Bank Docs & Reports** | The World Bank's public API returning document metadata and links to the full text. | Exposes project IDs, document types, dates, and `txturl` links, so documents can be filtered and fetched by project lifecycle stage. | Scraping the website or downloading documents manually |
| **Oracle SQL Developer Extension on VS code** | A VS Code extension to write, run, and browse SQL against the database. | Lets me edit and run SQL without leaving VS Code, next to the Python code and the Git workflow. | Oracle SQL Developer desktop app, SQL Developer Web in the OCI console, or third-parties like Jetbrains  |
| **One-Way TLS Connection String** | A secure connection where only the database proves its identity, using one string and no wallet. | Removes the need to download, unzip, and manage local wallet files or `TNS_ADMIN` paths, reducing database setup for cloners to a single `.env` string. | Mutual TLS (`Wallet.zip` download) |
| **OCI - Oracle Cloud Infrastructure** | Oracle's cloud, hosting the free database that the project runs on. | Provides an Always Free tier and is the only place where the in-database agent features are available. | Running everything locally or on another cloud |
| **Oracle Autonomous AI Database 26ai** | A managed Oracle database with built-in vector search and AI features. | Cloud-native packages (`DBMS_CLOUD_AI_AGENT`, `DBMS_CLOUD_AI`, and the built-in MCP Server) only exist in OCI Autonomous Database. In fact, local containers only support basic vector search. | Local Docker (`oracle-free`) or Oracle FreeSQL |
| **AI Vector Search - VECTOR Column + HNSW Index** | A native column type for embeddings, searched by similarity, with an index that speeds up the search. | Enables meaning-based search in SQL, combined with relational filters such as project ID, and keeps it fast as data grows. | Exact search with no index, an IVF index, or an external vector database |
| **In-Database RAG - Chunks + Vector** | Document chunks and their embeddings stored and retrieved inside Oracle. | Eliminates ETL constrainss, keeps embeddings and relational data governed in one place, and aligns with Oracle's native zero-copy AI architecture (nothing is moved outside of the Oracle DB). |  or external Python orchestrations like LangChain |
| **Select AI Agent - DBMS_CLOUD_AI_AGENT** | Oracle's in-database agent framework, where an LLM decides which tools to call. | Runs agents natively in SQL and PL/SQL, next to the data, with no separate agent infrastructure to deploy. | External agent frameworks (Langchain's **`create_agent`**, Claude Agent SDK etc.) or Oracle AI Database Private Agent Factory |
| **Custom `PL/SQL` and `/SQL` Tools** | Functions I write that the agent can call, such as a project's lifecycle timeline. | It returns exact, structured answers from the relational tables, complementing the RAG search over document text. | Relying on RAG alone, or letting the model generate free-form SQL |
| **Oracle SQLcl** | A command-line client that connects to the database and runs `.sql` scripts. | Runs scripts directly from the VS Code terminal and supports `SPOOL` to capture output. | SQL*Plus or the SQL Developer graphical interface |
| **SPOOL** | A SQLcl command that saves a script's output to a text file. | Allows developers to read and execute pure `.sql` scripts directly inside VS Code while natively generating reproducible text artifacts (`artifacts/*.txt`). | Running `.sql` files via Python driver |
| **Artifacts** | The committed output files from SQL runs, plus static seed SQL. | Lets cloners inspect real agent reasoning logs on GitHub in seconds, while static seed data lets them test the pipeline even without external API keys. | Requiring live setup to see any output |

## **3. DATA FOUNDATION**

**Data Source**: The project uses the **World Bank Documents & Reports API**, which returns **metadata** for each document and **links** to its full text. The main fields are the **document** and **project identifiers** (**`id`, `projectid`, `projn`**), the **document type** and **date** (**`docty`, `docdt`**), the geography (**`count`, `countrycode`, `admreg`**), the **descriptive text** (**`display_title`, `abstracts`**), and the **links** (**`url`, `pdfurl`, `txturl`**). The **`txturl` link** is what feeds the text pipeline.

**Lifecycle Model**: Each project is described by **eight document stages**, from the **Project Information Document (PID)** to the **Project Performance Assessment Report (PPAR)**. Three derived fields make that order usable in queries: **`docab`** holds a short code for the **document type**, **`stage_no`** places it from **1 to 8** in the lifecycle, and **`isr_seq`** orders the many **Implementation Status** and **Results Reports** a single project may produce.

**Relational Data Model**: To be completed once the data model is finalized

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