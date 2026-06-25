---
name: enbridge-lakeflow-connect
description: Set up Databricks Lakeflow Connect ingestion at Enbridge for Oracle (database CDC) and SharePoint/Microsoft 365. Use when the user says "lakeflow connect", "set up ingestion", "ingest Oracle", "Oracle CDC", "ingestion gateway", "ingest SharePoint", "M365 ingestion", "Enbridge connector", or asks to build/provision a Lakeflow Connect pipeline for Oracle or SharePoint/M365. Executable runbook — provisions UC connections, gateways, and ingestion pipelines via Databricks CLI / SDK / DABs / SQL, with 100% private networking enforced.
user-invocable: true
---

# Enbridge Lakeflow Connect Setup

Executable runbook for provisioning **Databricks Lakeflow Connect** ingestion at Enbridge across two managed connectors:

1. **Oracle** — database change-data-capture (CDC) into Unity Catalog (ingestion gateway + ingestion pipeline).
2. **SharePoint / Microsoft 365** — document and list ingestion into Unity Catalog (Auto Loader + Microsoft Graph).

You are an AI agent (Genie Code / Databricks Assistant Agent Mode / Copilot). Follow the steps literally and run the commands. Prefer the Databricks CLI, SDK, Asset Bundles (DABs), and SQL so the result is reproducible and CI/CD-deployable.

> ## 🔒 HARD CONSTRAINT — Enbridge network is 100% private
> Every connection must default to **private networking, no public traffic**. Provision a Network Connectivity Config (NCC), private endpoints, and customer-managed network routing before any data flows. On-prem Oracle is reached over ExpressRoute / Direct Connect. SharePoint/M365 cannot use PrivateLink — read the loud caveat in `resources/sharepoint-m365.md` before proceeding. If you cannot confirm the private path, **stop and escalate** rather than falling back to public egress.

## Decision branch — pick the connector

Ask the user if not already specified:

> "Which Lakeflow Connect source are we setting up — **Oracle (database CDC)** or **SharePoint/M365**? (Or both?)"

- **Oracle (database CDC)** → read and follow `resources/oracle-cdc.md`.
- **SharePoint / M365** → read and follow `resources/sharepoint-m365.md`.

In all cases, read `resources/common.md` first — it holds the shared Enbridge conventions (Unity Catalog landing layout, secret scopes, private networking, governance, validation) that both runbooks build on.

## Prerequisites checklist (both connectors)

Confirm each item before provisioning. If any is missing, resolve it or escalate.

- [ ] **Authenticated CLI** — `databricks auth login` works against the target Enbridge workspace; `databricks current-user me` returns the expected identity.
- [ ] **Unity Catalog** enabled on the workspace; you have `CREATE CONNECTION`, `CREATE CATALOG`/`USE CATALOG`, and `CREATE SCHEMA` privileges (or a metastore admin to grant them).
- [ ] **Serverless** enabled (ingestion pipelines and SharePoint ingestion run serverless).
- [ ] **Private networking** — an NCC exists (or you will create one) and is bound to the workspace; for Oracle, the ExpressRoute/Direct Connect path to on-prem is in place. See `resources/common.md`.
- [ ] **Secret scope** for source credentials — never inline credentials. See `resources/common.md`.
- [ ] **Landing catalog/schema** naming agreed per Enbridge conventions in `resources/common.md`.
- [ ] **Governance** — the connector and destination tables are registered with Enbridge's AI Skills Governance Framework before go-live.

## Detailed runbooks (progressive disclosure)

| File | Read when |
|------|-----------|
| `resources/common.md` | Always — shared conventions, networking, secrets, governance, validation |
| `resources/oracle-cdc.md` | Setting up the Oracle database CDC connector |
| `resources/sharepoint-m365.md` | Setting up the SharePoint/M365 connector |

## End state

For either connector you should finish with: a UC **connection** object, the ingestion **pipeline(s)** running over a **private** path, destination tables landing in the agreed Unity Catalog schema, a DABs bundle checked in for CI/CD, and a validation query confirming row counts. Report the connection name, pipeline IDs, and destination tables back to the user.
