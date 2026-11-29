## Part 4 — Production Monitoring, Audit Logging & Failure Recovery

### Objective
Enhance the Microsoft Fabric incremental processing pipeline with execution auditing, data-quality validation, exception handling, automated failure notifications and recovery capabilities.

### Architecture
**Fabric Pipeline → Parameterised PySpark Notebook → Validation → Delta MERGE → Audit Logging**

**Failure path:** Notebook Failure → Office 365 Email Notification → Fail Activity

### Implementation
- **Audit Delta Table:** Created `audit_pipeline_runs` to capture pipeline Run IDs, dataset names, processing status, record counts, timestamps, watermarks and error messages.
- **Parameterised Notebook:** Developed `nb_atlas_04_audited_processor` with runtime parameters for dataset, source path and pipeline Run ID.
- **Data Validation:** Implemented checks for missing columns, null business keys, null timestamps and duplicate order IDs.
- **Exception Handling:** Used Python `try/except/finally` to capture errors, persist audit records and propagate failures.
- **Watermark Management:** Updates the watermark only after successful Delta MERGE processing.
- **Automated Alerts:** Configured Office 365 Email to notify users when notebook processing fails.
- **Failure Propagation:** Added a Fail activity to preserve the overall pipeline's Failed status after sending notifications.

### Testing & Validation
- Verified successful `NoChanges` executions with audit records.
- Simulated a missing source folder (`batch_999`) to trigger `PATH_NOT_FOUND`.
- Confirmed that failures were recorded in the Delta audit table with error details.
- Corrected the source path and successfully reran the pipeline without duplicating Silver records.
- Verified automated email delivery and explicit pipeline failure status.

### Engineering Takeaways
1. Audit logging provides traceability across pipeline executions.
2. Exception handling must preserve the original failure status after logging.
3. Idempotent MERGE logic supports safe reprocessing and recovery.
4. Automated alerts improve operational visibility.
5. Separating setup, processing and orchestration logic improves maintainability.

### Current Limitations & Future Improvements
- Automate incremental batch discovery and scheduling.
- Extend generic processing to additional datasets beyond orders.
- Add late-arriving data handling and more comprehensive schema validation.
- Implement automated retries and audit-record deduplication.
- Strengthen alert-delivery failure handling and operational monitoring.

### Outcome
Completed a four-stage Microsoft Fabric portfolio project demonstrating dynamic ingestion, metadata-driven orchestration, incremental Delta Lake processing and production-style operational controls.
