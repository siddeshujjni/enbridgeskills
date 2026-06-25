# Shared Enbridge Conventions & Prerequisites

Read this before either connector runbook. It defines the Unity Catalog landing layout, secret handling, the mandatory private-networking patterns, governance hooks, and how to validate a pipeline. Both `oracle-cdc.md` and `sharepoint-m365.md` assume these conventions.

---

## 1. Unity Catalog landing conventions

Lakeflow Connect lands ingested data in Unity Catalog. Use a consistent, environment-prefixed layout so dev/test/prod are isolated and auditable.

**Catalog naming** — one ingestion catalog per environment:

| Environment | Catalog |
|-------------|---------|
| Development | `enbridge_ingest_dev` |
| Test        | `enbridge_ingest_test` |
| Production  | `enbridge_ingest_prod` |

**Schema naming** — one schema per source system, lower-snake-case:

- Oracle source: `<catalog>.oracle_<system>` (e.g. `enbridge_ingest_prod.oracle_erp`)
- SharePoint site: `<catalog>.sharepoint_<site>` (e.g. `enbridge_ingest_prod.sharepoint_engineering`)

**Tables** — let the connector create destination tables; do not pre-create them. For Oracle, source table names are preserved; for SharePoint, each drive maps to a table (see that runbook).

**UC Volumes for staging** — both connectors stage intermediate data in a UC managed volume. Create one volume per source schema:

```sql
CREATE CATALOG IF NOT EXISTS enbridge_ingest_prod;
CREATE SCHEMA  IF NOT EXISTS enbridge_ingest_prod.oracle_erp;
CREATE VOLUME  IF NOT EXISTS enbridge_ingest_prod.oracle_erp._staging
  COMMENT 'Lakeflow Connect staging — managed by ingestion pipeline';
```

> ⚠️ **Staging volumes are transient.** The Oracle gateway purges staged change data on a rolling window (~30 days). Treat the volume as throwaway buffer, never a system of record. Do not point downstream jobs at it.

Grant least-privilege access on the landing schema to the consuming team; keep `CREATE`/owner privileges with the ingestion service principal.

---

## 2. Secrets — never inline credentials

All source credentials (Oracle replication user password, SharePoint client secret) live in a **Databricks secret scope**. Never put credentials in pipeline JSON, DABs YAML, notebooks, or chat.

```bash
# One scope per source system
databricks secrets create-scope enbridge-oracle-erp
databricks secrets put-secret enbridge-oracle-erp password   # opens editor; paste secret

databricks secrets create-scope enbridge-sharepoint
databricks secrets put-secret enbridge-sharepoint client_secret
```

Reference secrets in UC connections and pipelines as `secret('<scope>','<key>')` (SQL) or `{{secrets/<scope>/<key>}}` (JSON/DABs). Grant `READ` on the scope only to the ingestion service principal:

```bash
databricks secrets put-acl enbridge-oracle-erp <ingest-service-principal> READ
```

---

## 3. Private networking (mandatory for Enbridge)

Enbridge runs **100% private — no public traffic**. Provision this before any pipeline runs.

### 3a. Network Connectivity Config (NCC)

An NCC gives serverless compute a stable, controllable egress identity and is the anchor for private endpoints and firewall allowlisting. Create one per region and bind it to the workspace.

```bash
# Create the NCC (account-level)
databricks account network-connectivity create-network-connectivity-configuration \
  --json '{"name": "enbridge-ncc-canadacentral", "region": "canadacentral"}'

# Bind the NCC to the Enbridge workspace
databricks account workspaces update <workspace-id> \
  --json '{"network_connectivity_config_id": "<ncc-id>"}'
```

After creation, read back the NCC's **stable egress IPs / private endpoint info** — you will need these for firewall allowlisting:

```bash
databricks account network-connectivity get-network-connectivity-configuration <ncc-id>
```

### 3b. Private endpoints vs. egress control — know which applies

- **Database / storage sources that support PrivateLink** (incl. on-prem Oracle reached through the customer-managed network): use **private endpoints** so traffic never touches the public internet. Add private endpoint rules to the NCC and approve them on the customer side.
- **Public SaaS endpoints that do NOT support PrivateLink** (Microsoft Graph for SharePoint/M365): there is no private link. The realistic private posture is **serverless egress control** — stable egress IPs from the NCC plus firewall allowlisting of only the required endpoints. This is egress control, **not** true private connectivity. It is documented loudly in `sharepoint-m365.md` and must be raised at Enbridge governance review.

### 3c. Customer-managed network

- **Oracle (on-prem):** reached over **ExpressRoute (Azure) / Direct Connect (AWS)** into Enbridge's customer-managed VNet/VPC. The Oracle ingestion **gateway runs on classic compute inside that private network**, so it can reach the database without public traffic.
- **Serverless ingestion pipelines:** route egress through the NCC. Ensure no pipeline is configured with public routing.

---

## 4. Governance hooks (Enbridge AI Skills Governance Framework)

Before go-live, register the connector with Enbridge's AI Skills Governance Framework:

- Record the **UC connection**, **destination catalog/schema**, **source system owner**, and **data classification** of ingested tables.
- Apply UC **tags** for classification and ownership on destination schemas/tables, e.g.:

  ```sql
  ALTER SCHEMA enbridge_ingest_prod.oracle_erp
    SET TAGS ('data_owner' = 'erp-platform', 'classification' = 'internal', 'governed_by' = 'ai-skills-framework');
  ```

- Confirm the network path (private endpoint vs. egress control) is captured in the governance record — the SharePoint egress-control caveat **must** be explicit.
- Ensure lineage is visible in UC so consumers can trace ingested tables to their source.

---

## 5. Validation & monitoring

After provisioning, verify the pipeline is healthy before handing off.

**Pipeline state and events:**

```bash
# List pipelines and find yours
databricks pipelines list-pipelines

# Inspect the latest update
databricks pipelines get <pipeline-id>

# Pull recent event-log entries (errors, flow progress, row metrics)
databricks pipelines list-pipeline-events <pipeline-id> --max-results 50
```

You can also query the pipeline **event log** directly in SQL (the event log is published to UC for serverless pipelines) to track flow progress, row counts, and failures over time.

**Destination row counts** — confirm data actually landed:

```sql
SELECT count(*) AS row_count, max(_metadata_processing_time) AS last_load
FROM enbridge_ingest_prod.oracle_erp.<table>;
```

**Health checklist before handoff:**

- [ ] Pipeline update completed `COMPLETED`/healthy (no `FAILED` events).
- [ ] Destination tables exist and row counts are non-zero (or expected for an empty source).
- [ ] Egress confirmed private (private endpoint approved, or NCC egress IPs allowlisted).
- [ ] Secrets resolve from scope (no inline credentials anywhere).
- [ ] Governance record created and UC tags applied.
- [ ] DABs bundle checked in so the deployment is reproducible.
