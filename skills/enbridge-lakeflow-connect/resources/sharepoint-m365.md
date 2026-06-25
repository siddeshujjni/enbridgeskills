# SharePoint / Microsoft 365 — Lakeflow Connect Runbook

End-to-end, runnable setup for ingesting a SharePoint/M365 site into Unity Catalog via Lakeflow Connect. Read `common.md` first for the shared conventions (UC landing layout, secrets, private networking, governance, validation).

---

> # 🚨 CRITICAL ENBRIDGE CAVEAT — READ BEFORE PROCEEDING
>
> **Microsoft Graph is a PUBLIC SaaS endpoint. It does NOT sit behind PrivateLink like a database.**
>
> Lakeflow Connect reaches SharePoint/M365 through the Microsoft Graph API over the public internet. There is **no private link** to SharePoint Online. You **cannot** make this connection truly private the way you can for on-prem Oracle.
>
> To honour Enbridge's 100%-private mandate, the realistic and supported pattern is **serverless egress control via NCC**:
> - Bind the workspace to an **NCC** so serverless compute has **stable/private egress IPs** (see `common.md` §3).
> - **Firewall-allowlist only the required Microsoft Graph endpoints** from those egress IPs.
>
> This is **egress control, NOT true private connectivity to SharePoint.** Traffic still leaves to a public Microsoft endpoint; you are constraining *which* IPs may egress and *where* they may go.
>
> **Document this explicitly for Enbridge governance review.** Do not let it be recorded as "private endpoint" / "PrivateLink". Get sign-off from the AI Skills Governance Framework owners before go-live.

---

## 1. Authentication — M2M OAuth scoped to a site

- Auth is **machine-to-machine (M2M) OAuth** (GA December 2025), **scoped to a single SharePoint SITE**.
- Required Microsoft Graph application permission: **`Sites.Selected`** (preferred — grants access to only the named site) or `Sites.Read.All` (broader, avoid if possible).
- **Do NOT use `Files.Read.All`** — it is the wrong permission model for this connector and over-grants.

### App registration (Microsoft Entra ID)

1. Register an application in Entra ID; record the **Application (client) ID** and **Directory (tenant) ID**.
2. Add a **client secret**; store it in the Databricks secret scope (`common.md` §2), never inline.
3. Under **API permissions → Microsoft Graph → Application permissions**, add **`Sites.Selected`**. Grant admin consent.
4. Grant the app access to the **specific site** (Sites.Selected requires explicit per-site grant), e.g. via Graph:
   `POST /sites/{site-id}/permissions` with `read` (or `write` if needed) for the app's `appId`.
5. Confirm a SharePoint/M365 admin has approved the app for the target site.

---

## 2. Ingestion model

- **Built on Auto Loader + the Microsoft Graph API.** The connector pages through Graph and ingests incrementally.
- **Respects Microsoft Graph rate limits / throttling** — for large sites, expect backoff; schedule accordingly and avoid overlapping runs.
- **Structured vs. unstructured:**
  - *Unstructured* — documents/files in document libraries (drives). Useful for downstream parsing / RAG.
  - *Structured* — SharePoint lists.
- **Mapping:** `site → schema`, `drive → table`.
- **File constraints:** files **< 100 MB** are ingested directly. **ZIP archives require a UDF** to expand/parse them after landing.

---

## 3. Private posture for Enbridge (recap)

There is no PrivateLink to Graph. Apply the egress-control pattern from the caveat above and `common.md` §3:

1. Workspace bound to NCC → stable egress IPs.
2. Read the NCC egress IPs:
   ```bash
   databricks account network-connectivity get-network-connectivity-configuration <ncc-id>
   ```
3. Allowlist only the required Microsoft Graph endpoints (e.g. `graph.microsoft.com` and the M365 auth/login endpoints) from those egress IPs at the Enbridge firewall/proxy.
4. Record this as **egress control** in the governance log — not private connectivity.

---

## 4. Runnable setup

> Replace placeholders with Enbridge values. Assumes `common.md` §1–§3 done (catalog, schema, staging volume, secret scope with `client_secret`, NCC bound) and the app registration in §1 above.

### Step 1 — Create the UC connection to SharePoint/M365

```bash
databricks connections create --json '{
  "name": "enbridge_sharepoint_engineering",
  "connection_type": "SHAREPOINT",
  "options": {
    "tenant_id": "<entra-tenant-id>",
    "client_id": "<app-client-id>",
    "client_secret": "{{secrets/enbridge-sharepoint/client_secret}}",
    "site_url": "https://<tenant>.sharepoint.com/sites/<site>"
  }
}'
```

Validate the connection resolves credentials and can see the site:

```bash
databricks connections get enbridge_sharepoint_engineering
```

### Step 2 — Create the serverless ingestion pipeline

```bash
databricks pipelines create --json '{
  "name": "enbridge_sharepoint_engineering_ingest",
  "serverless": true,
  "ingestion_definition": {
    "connection_name": "enbridge_sharepoint_engineering",
    "objects": [
      { "report": {
          "source_url": "https://<tenant>.sharepoint.com/sites/<site>",
          "destination_catalog": "enbridge_ingest_prod",
          "destination_schema":  "sharepoint_engineering"
      }}
    ]
  }
}'
```

(`site → schema`; the connector lands each drive as a table under that schema.)

### Step 3 — Schedule

```bash
databricks pipelines update --pipeline-id <pipeline-id> --json '{
  "name": "enbridge_sharepoint_engineering_ingest",
  "serverless": true,
  "continuous": false,
  "trigger": { "cron": { "quartz_cron_schedule": "0 0 */4 * * ?", "timezone_id": "America/Edmonton" } }
}'
```

Schedule conservatively (every 4h in the example) to stay within Graph rate limits.

### Step 4 — Run and validate

```bash
databricks pipelines start-update <pipeline-id>
databricks pipelines list-pipeline-events <pipeline-id> --max-results 50
```

```sql
-- Confirm a drive landed as a table
SHOW TABLES IN enbridge_ingest_prod.sharepoint_engineering;
SELECT count(*) FROM enbridge_ingest_prod.sharepoint_engineering.<drive_table>;
```

### Step 5 — ZIP handling (if needed)

Files ≥ 100 MB are skipped, and ZIP archives are not auto-expanded. For ZIPs, land the archive then expand/parse with a UDF in a downstream job before exposing to consumers.

Then run the validation/governance checklist in `common.md` §4–§5 — and confirm the egress-control caveat is recorded.

---

## 5. DABs deployment (CI/CD)

Check this `databricks.yml` into the repo. The UC connection and secret are created out-of-band (Step 1 and `common.md` §2); the bundle manages the pipeline.

```yaml
# databricks.yml
bundle:
  name: enbridge-sharepoint-engineering-ingest

variables:
  ingest_catalog:
    default: enbridge_ingest_prod
  ingest_schema:
    default: sharepoint_engineering
  connection_name:
    default: enbridge_sharepoint_engineering
  site_url:
    default: https://<tenant>.sharepoint.com/sites/<site>

resources:
  pipelines:
    sharepoint_ingest:
      name: enbridge_sharepoint_engineering_ingest
      serverless: true
      trigger:
        cron:
          quartz_cron_schedule: "0 0 */4 * * ?"
          timezone_id: America/Edmonton
      ingestion_definition:
        connection_name: ${var.connection_name}
        objects:
          - report:
              source_url: ${var.site_url}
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

> Before prod deploy: confirm the workspace is NCC-bound, the Graph egress IPs are allowlisted, and the egress-control caveat is signed off by governance.
