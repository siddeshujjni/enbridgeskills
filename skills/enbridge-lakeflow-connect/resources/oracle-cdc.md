# Oracle (Database CDC) — Lakeflow Connect Runbook

End-to-end, runnable setup for ingesting an Oracle database into Unity Catalog via Lakeflow Connect change-data-capture. Read `common.md` first for the shared conventions (UC landing layout, secrets, private networking, governance, validation).

---

## 1. Architecture

Lakeflow Connect for Oracle uses **two** pipelines with a strict 1:1 relationship:

```
On-prem Oracle ──(ExpressRoute / Direct Connect, private)──▶  Ingestion GATEWAY
                                                              (CLASSIC compute, CONTINUOUS)
                                                              reads redo via LogMiner, stages to UC volume
                                                                        │
                                                                        ▼
                                                              Ingestion PIPELINE
                                                              (SERVERLESS, SCHEDULED)
                                                              applies CDC → UC destination tables
```

- **Ingestion gateway** — runs on **classic compute**, **continuously**. It connects to Oracle, reads change data through LogMiner, and stages it into a UC volume. It must sit **inside Enbridge's customer-managed private network** so it can reach on-prem Oracle without public traffic.
- **Ingestion pipeline** — runs **serverless**, on a **schedule**. It reads the staged change data and applies it to the destination Unity Catalog tables.
- **1 gateway ↔ 1 pipeline.** Do not point multiple pipelines at one gateway or vice versa.

---

## 2. Oracle-side prerequisites

Have the Oracle DBA confirm/enable the following before provisioning:

1. **ARCHIVELOG mode** is enabled.
2. **Supplemental logging** is on — at minimum **PRIMARY KEY** columns (all-column supplemental logging if downstream needs full before-images):

   ```sql
   -- minimum
   ALTER DATABASE ADD SUPPLEMENTAL LOG DATA (PRIMARY KEY) COLUMNS;
   ```

3. **CDC via LogMiner** — the gateway resumes from the last committed **SCN** (system change number). It reads from archived redo logs.

   > ⚠️ **Do not delete unread archived redo logs.** If logs are purged before the gateway reads them, CDC breaks and requires a re-snapshot. Coordinate redo-log retention with the DBA to comfortably exceed the gateway's read latency.

4. **Replication user & grants:**
   - **Non-CDB (single-tenant):** create a dedicated replication user with grants to run LogMiner and read the source tables and metadata.
   - **Multitenant (CDB/PDB):** connect using the **CDB root service name** and create a **`C##`-prefixed common user** (e.g. `C##DBX_REPL`) with the correct common grants across the container. LogMiner operates at the CDB root.

5. **Networking:** the database listener is reachable from inside Enbridge's private network only (no public IP).

---

## 3. Limits & unsupported (check before scoping)

- **~500 tables per ingestion pipeline.** Split very large sources across multiple gateway+pipeline pairs.
- **Unsupported column types:** XML, JSON, Spatial. Exclude these columns/tables or transform downstream.
- **Unsupported deployments:** Oracle **RAC** and **Autonomous Database** are not supported.
- **No DDL replication yet** — source schema changes (e.g. added columns) are not automatically propagated; plan a re-sync when the source schema changes.
- **Staging volume purge** — staged data is purged on a ~30-day rolling window (see `common.md`).

---

## 4. Private connectivity (mandatory)

- On-prem Oracle is reached over **ExpressRoute (Azure) / Direct Connect (AWS)** into Enbridge's customer-managed VNet/VPC.
- The **gateway runs on classic compute inside that private network**, giving it a private route to the Oracle listener.
- The **serverless ingestion pipeline** egresses through the **NCC** (see `common.md` §3). Confirm no public routing is configured.
- If the database is exposed via a private endpoint, add the private-endpoint rule to the NCC and have it approved on the Enbridge side.

---

## 5. Runnable setup

> Replace placeholders (`<...>`) with Enbridge values. These steps assume `common.md` §1–§3 are done (catalog, schema, staging volume, secret scope, NCC).

### Step 1 — Create the UC connection to Oracle

SQL:

```sql
CREATE CONNECTION IF NOT EXISTS enbridge_oracle_erp
TYPE oracle
OPTIONS (
  host    '<oracle-host-private-fqdn>',
  port    '1521',
  -- CDB root service name for multitenant; service name for single-tenant
  service_name '<cdb-root-or-service-name>',
  user    'C##DBX_REPL',
  password secret('enbridge-oracle-erp','password')
);
```

Or via CLI:

```bash
databricks connections create --json '{
  "name": "enbridge_oracle_erp",
  "connection_type": "ORACLE",
  "options": {
    "host": "<oracle-host-private-fqdn>",
    "port": "1521",
    "service_name": "<cdb-root-or-service-name>",
    "user": "C##DBX_REPL",
    "password": "{{secrets/enbridge-oracle-erp/password}}"
  }
}'
```

### Step 2 — Create the ingestion gateway (classic, continuous)

```bash
databricks pipelines create --json '{
  "name": "enbridge_oracle_erp_gateway",
  "gateway_definition": {
    "connection_name": "enbridge_oracle_erp",
    "gateway_storage_catalog": "enbridge_ingest_prod",
    "gateway_storage_schema": "oracle_erp",
    "gateway_storage_name": "_staging"
  }
}'
```

Capture the returned `pipeline_id` — this is the **gateway id** used below.

### Step 3 — Create the ingestion pipeline (serverless, scheduled)

```bash
databricks pipelines create --json '{
  "name": "enbridge_oracle_erp_ingest",
  "serverless": true,
  "ingestion_definition": {
    "ingestion_gateway_id": "<gateway-pipeline-id>",
    "objects": [
      { "table": {
          "source_schema": "ERP",
          "source_table":  "CUSTOMERS",
          "destination_catalog": "enbridge_ingest_prod",
          "destination_schema":  "oracle_erp"
      }},
      { "schema": {
          "source_schema": "ERP",
          "destination_catalog": "enbridge_ingest_prod",
          "destination_schema":  "oracle_erp"
      }}
    ]
  }
}'
```

Use a `schema` object to ingest a whole schema, or list individual `table` objects for selective ingestion (mind the ~500-table limit).

### Step 4 — Schedule the ingestion pipeline

```bash
databricks pipelines update --pipeline-id <ingest-pipeline-id> --json '{
  "name": "enbridge_oracle_erp_ingest",
  "serverless": true,
  "continuous": false,
  "trigger": { "cron": { "quartz_cron_schedule": "0 0 * * * ?", "timezone_id": "America/Edmonton" } }
}'
```

(The gateway runs continuously; the ingestion pipeline runs on this schedule — hourly in the example.)

### Step 5 — Run and validate

```bash
# Start the gateway (continuous) and trigger the ingestion pipeline
databricks pipelines start-update <gateway-pipeline-id>
databricks pipelines start-update <ingest-pipeline-id>

# Watch events
databricks pipelines list-pipeline-events <ingest-pipeline-id> --max-results 50
```

```sql
-- Confirm data landed
SELECT count(*) FROM enbridge_ingest_prod.oracle_erp.customers;
```

Then run the validation/governance checklist in `common.md` §4–§5.

---

## 6. DABs deployment (CI/CD)

Check this `databricks.yml` into the repo so the gateway + pipeline are reproducible. Secrets and the UC connection are created out-of-band (Steps 1, and `common.md` §2); the bundle manages the pipelines.

```yaml
# databricks.yml
bundle:
  name: enbridge-oracle-erp-ingest

variables:
  ingest_catalog:
    default: enbridge_ingest_prod
  ingest_schema:
    default: oracle_erp
  connection_name:
    default: enbridge_oracle_erp

resources:
  pipelines:
    oracle_gateway:
      name: enbridge_oracle_erp_gateway
      gateway_definition:
        connection_name: ${var.connection_name}
        gateway_storage_catalog: ${var.ingest_catalog}
        gateway_storage_schema: ${var.ingest_schema}
        gateway_storage_name: _staging

    oracle_ingest:
      name: enbridge_oracle_erp_ingest
      serverless: true
      trigger:
        cron:
          quartz_cron_schedule: "0 0 * * * ?"
          timezone_id: America/Edmonton
      ingestion_definition:
        ingestion_gateway_id: ${resources.pipelines.oracle_gateway.id}
        objects:
          - schema:
              source_schema: ERP
              destination_catalog: ${var.ingest_catalog}
              destination_schema: ${var.ingest_schema}

targets:
  dev:
    mode: development
    variables:
      ingest_catalog: enbridge_ingest_dev
  prod:
    mode: production
    variables:
      ingest_catalog: enbridge_ingest_prod
```

Deploy:

```bash
databricks bundle validate -t prod
databricks bundle deploy -t prod
```

> Confirm the workspace targeted by the bundle is NCC-bound and the gateway compute resolves inside Enbridge's private network before deploying to prod.
