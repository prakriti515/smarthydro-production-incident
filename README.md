# SmartHydro Production Incident Investigation & Resolution

**Case Study:** ChromaDB Retrieval Failure Affecting Calculation Queries
**Environment:** Production
**Focus Areas:** Linux, Docker, Django, Celery, ChromaDB, Vector Search, Troubleshooting, Incident Management

---

## 1. Overview

This case study documents the investigation and remediation of a production incident affecting calculation-related queries in the SmartHydro ChatNHS application.

The chatbot continued handling ordinary questions, but calculation-related requests repeatedly failed during document retrieval.

The investigation identified a ChromaDB retrieval failure associated with a metadata-filtered query:

`contains_equation = True`

The backend reported:

`chromadb.errors.InternalError: Error executing plan: Internal error: Error finding id`

The incident required investigation across the application retrieval pipeline, ChromaDB storage, embedding configuration, and background processing architecture.

The final remediation disabled the problematic equation metadata filter, restored the ChromaDB collection from a backup, reduced Celery worker concurrency, introduced process-local query locking, and corrected a separate embedding initialization issue.

**Outcome:** Calculation-related chatbot functionality resumed, and the application was reported to be working properly following remediation.

## 2. Production Architecture

The relevant production components included:

- **Django / Daphne:** Handles incoming chatbot requests.
- **Query Router:** Determines the retrieval strategy.
- **Query Rewriter:** Prepares queries and metadata filters.
- **Hybrid Search:** Coordinates retrieval operations.
- **Dense Search:** Performs vector similarity retrieval.
- **ChromaDB:** Stores document embeddings and metadata.
- **Celery:** Processes documents asynchronously.
- **Persistent Docker Volume:** Shared by the backend and Celery containers for ChromaDB storage.

Both the backend and Celery containers accessed the same persistent ChromaDB storage.

### Architecture diagram

See [`diagrams/production-architecture.mmd`](diagrams/production-architecture.mmd).

## 3. Incident Symptoms and Impact

The incident affected calculation-related chatbot functionality rather than the entire chatbot service.

### Observed symptoms

- Ordinary non-calculation questions continued working.
- Calculation-related questions repeatedly failed.
- Some calculation responses displayed incorrect or incomplete mathematical rendering.
- A calculation response displayed an annual gross energy generation figure of 419.2 GWh instead of the expected 420.48 GWh.
- Follow-up calculation requests returned a generic application error.

The user-facing error was:

`It's not you, it's us. We encountered a hiccup while processing your request.`

### Example calculation validation

For a 100 MW plant operating at a 48% capacity factor:

Annual gross energy generation:

100 × 0.48 × 8,760 = 420,480 MWh
420.48 × 0.98 × 0.93 ≈ 383.2 GWh/year

Applying 2% auxiliary consumption followed by 7% transmission loss:

`420.48 Ã— 0.98 Ã— 0.93 â‰ˆ 383.2 GWh/year`

These calculations provided reference values for validating the expected chatbot output.

The mathematical rendering issue and numerical discrepancy were observed during the incident; the investigation did not establish that both originated from the same underlying failure.

## 4. Technical Investigation

### 4.1 Tracing the backend exception

The primary backend exception was:

```text
chromadb.errors.InternalError:
Error executing plan: Internal error: Error finding id
```

The failure was traced through the following retrieval path:

```text
retrieve_documents()
    |
adaptive_search()
    |
hybrid_search()
    |
dense_search()
    |
similarity_search_with_score()
    |
Chroma Collection.query()
```

The failure occurred during ChromaDB retrieval.

### 4.2 Investigating metadata filtering

The calculation-related retrieval path applied the following metadata filter:

```python
{"contains_equation": True}
```

Investigation identified 32 corrupted ChromaDB index entries.

The affected retrieval path and the presence of these entries were important findings. However, the precise mechanism that originally caused the index corruption was not conclusively established.

### 4.3 ChromaDB backup investigation

A clean backup from August 31, 2026, was selected:

```text
SmartHydro_2026-08-31_02-00.tar.gz
```

The restored collection contained 1,661 records.

An isolated similarity search without the equation metadata filter returned three results.

The exact filtered-query validation on the isolated backup was not successfully completed, so this test was not treated as proof that the filtered retrieval path was healthy.

After restoring the backup in production, the same filtered retrieval error returned.

This demonstrated that restoring the backup alone was insufficient to resolve the incident.

### 4.4 Investigating shared storage and background processing

The investigation examined how ChromaDB was accessed by the backend and Celery.

Findings included:

- Django/Daphne handled retrieval requests.
- Celery tasks invoked `document_processor.py`.
- Document processing inserted chunks into the `chatnhs_documents` collection.
- Both containers mounted the same persistent ChromaDB directory.
- Historical Celery worker concurrency was configured to two.

This architecture exposed a shared-storage access and concurrency risk.

However, concurrent writes were not proven to be the original cause of the corrupted index entries.

### 4.5 Investigating embedding configuration

A separate embedding configuration mismatch was discovered.

The read-only vector store initialization used:

```python
_build_vector_store(None)
```

This could initialize embeddings using the default configuration rather than the configured embedding model.

The application collection was configured for 768-dimensional embeddings, while the default embedding configuration produced 384-dimensional vectors.

This was identified as a separate configuration issue and corrected during remediation.

## 5. Troubleshooting Timeline

The investigation involved multiple diagnostic and recovery attempts.

| Investigation | Finding |
|---|---|
| Deployment regression investigation | A recent code change was suspected; reverting it did not resolve the ChromaDB exception |
| HNSW index quarantine | The error persisted |
| Backup restoration | Restoring the August 31 backup alone did not resolve the filtered-query failure |
| Collection comparison | The isolated and production copies differed in their `contains_equation=True` records |
| Cache investigation | `cache_semantic.py` used Django/Redis caching rather than writing to `chatnhs_documents` |
| Celery investigation | Stopping Celery did not independently resolve the issue |
| Query locking | Adding a process-local lock alone did not resolve the issue |
| Embedding inspection | A separate 384-versus-768 dimension configuration mismatch was identified |

The investigation avoided treating individual failed recovery attempts as proof of a root cause.

## 6. Remediation

The final remediation involved several changes.

### 6.1 Disabled the problematic equation metadata filter

In `query_router.py` and `query_rewriter.py`, the calculation-related retrieval path was changed to return an empty metadata filter instead of:

```python
{"contains_equation": True}
```

The revised behavior was:

```python
{}
```

This bypassed the problematic filtered retrieval path.

It was the primary workaround associated with restoring calculation-related query functionality.

**Important:** This did not repair the corrupted index entries. It avoided the problematic metadata-filtered query path.

### 6.2 Reduced Celery worker concurrency

The Celery worker concurrency setting was reduced:

```python
worker_concurrency = 1
```

This reduced concurrent background processing activity.

It was introduced as an additional safeguard, not as a proven correction for the original index corruption.

### 6.3 Added process-local ChromaDB query locking

A threading lock was introduced around vector similarity search operations in `hybrid_search.py`.

```python
_chroma_lock = threading.Lock()
```

The similarity search operation was executed within the lock.

This provides process-local synchronization only. It does not coordinate access across separate processes or containers.

The lock was retained as an additional safeguard, although it did not independently resolve the incident.

### 6.4 Corrected read-only embedding initialization

In `embeddings.py`, the read-only vector store initialization was changed from:

```python
_build_vector_store(None)
```

to:

```python
_build_vector_store(get_embeddings())
```

This ensured that the configured embedding implementation was used instead of relying on the default initialization behavior.

### 6.5 Restored the ChromaDB backup

The clean August 31 backup was restored as part of the recovery process.

The final collection contained 1,661 records.

The restored collection and the metadata-filter workaround formed part of the final recovery approach.

## 7. Validation and Outcome

Following remediation:

- Calculation-related chatbot requests resumed working.
- Ordinary non-calculation functionality continued to work.
- The application was reported to be operating properly.
- The problematic equation metadata filter was no longer used in the affected retrieval path.
- Celery concurrency was reduced.
- Process-local query locking was retained.
- Read-only embedding initialization used the configured embedding model.

No quantitative uptime improvement, long-term stability measurement, or performance benchmark is claimed in this case study.

## 8. Engineering Lessons Learned

### Understand the complete retrieval pipeline

A user-facing chatbot failure may originate deep inside the retrieval infrastructure.

Tracing the request from the application layer through query routing, hybrid search, dense retrieval, and ChromaDB helped isolate the failing operation.

### Separate symptoms from root cause

Finding corrupted index entries did not establish exactly how they became corrupted.

A production investigation should distinguish:

- Observed symptoms
- Confirmed technical findings
- Possible contributing risks
- Proven root causes
- Workarounds and permanent corrective actions

### Shared storage requires careful concurrency design

When multiple application components access the same persistent database, concurrency behavior and storage access patterns must be understood.

A process-local lock should not be mistaken for distributed synchronization.

### Backup restoration is not always sufficient

Restoring a backup did not independently resolve this incident.

Recovery must validate the actual failing operation, not simply confirm that the database starts and returns unfiltered results.

### Embedding configuration must remain consistent

Vector databases depend on compatible embedding dimensions and model configurations.

Embedding initialization should be explicit and consistent across ingestion and retrieval paths.

### Validate business-level functionality

Infrastructure recovery is not complete merely because containers are running or database queries return results.

The application must also be tested against the functionality that users originally reported as failing.

## 9. Conclusion

This incident demonstrated the complexity of troubleshooting a production application that depends on multiple interconnected components.

The investigation required examining application logic, metadata filtering, vector retrieval, persistent storage, background processing, and embedding configuration.

The final recovery combined a targeted retrieval-path workaround with additional operational safeguards and a separate configuration correction.

The most important lesson was to establish what the evidence actually proves, isolate the failing component, and validate recovery against the original user-facing problem.

## 10. Incident Evidence

The following screenshots document the production incident and post-remediation validation.

### 10.1 Initial Calculation Response Issue

The chatbot displayed an incorrect annual energy figure and failed to render the mathematical formula correctly.

![Initial calculation response issue](evidence/incident/01-calculation-response-rendering-issue.png)

### 10.2 Calculation Query Failure

Repeated calculation-related requests returned a generic application error.

![Calculation query failure](evidence/incident/02-calculation-query-error.jpeg)

### 10.3 Post-Remediation Validation

Following the retrieval-path changes, a calculation-related query was successfully processed.

![Post-fix calculation validation](evidence/remediation/03-post-fix-calculation-validation.png)

## 11. Technical Diagrams

The repository includes the following Mermaid source diagrams:

- [Production Architecture](diagrams/production-architecture.mmd)
- [Incident Failure Flow](diagrams/incident-failure-flow.mmd)
- [Recovery Flow](diagrams/recovery-flow.mmd)
---

## Technologies and Engineering Areas

- Linux
- Docker and Docker Compose
- Python
- Django / Daphne
- Celery
- ChromaDB
- Vector Search and Embeddings
- Application Troubleshooting
- Production Incident Investigation
- Backup and Recovery
- Concurrency and Shared Storage

## Repository Structure

```text
smarthydro-production-incident/
|-- README.md
|-- diagrams/
|   |-- production-architecture.mmd
|   |-- incident-failure-flow.mmd
|   `-- recovery-flow.mmd
`-- evidence/
    |-- incident/
    |-- investigation/
    `-- remediation/
```
*This case study documents a real production troubleshooting and recovery exercise. Sensitive production configuration, credentials, and application data are intentionally excluded.*
