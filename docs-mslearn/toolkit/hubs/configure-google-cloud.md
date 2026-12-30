---
title: Integrate Google Cloud costs with FinOps hubs
description: Copy Google Cloud FOCUS cost data from BigQuery into FinOps hubs using Azure Data Factory and validate it in Azure Data Explorer.
author: flanakin
ms.author: micflan
ms.date: 12/30/2026
ms.topic: how-to
ms.service: finops
ms.subservice: finops-toolkit
ms.reviewer: micflan
#customer intent: As a FinOps practitioner, I want to integrate Google Cloud costs with FinOps hubs so that I can analyze multicloud costs.
---

# Integrate Google Cloud costs with FinOps hubs

This guide describes a manual pilot that copies Google Cloud billing data from BigQuery to FinOps hubs through Azure Data Factory. The pilot was validated with FinOps hubs v14 and Azure Data Explorer. It doesn't create an automatic collector or guarantee compatibility with every Google Cloud export or hub version.

The path uses the Google Cloud FOCUS export, which is in preview. Confirm its current availability and terms before use. Validate the installed hub version, schema, reporting requirements, network policies, and costs before deploying the integration.

```text
Google Cloud Billing FOCUS export
  -> BigQuery -> Data Factory -> Parquet staging
  -> FinOps hubs ingestion container -> Azure Data Explorer -> Power BI
```

The data factory connects directly to BigQuery. A Google Cloud Storage export isn't required for this approach.

## Prerequisites

- A FinOps hub with Azure Data Explorer, a Data Factory instance, access to the hub storage account, and a report that can query the hub.
- An approved Google Cloud billing account and project with the [FOCUS usage cost export](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-focus-setup) enabled. Record the project ID, dataset, table, location, billing account ID, currency, and available dates.
- Permission to configure Google Cloud IAM, Data Factory, Key Vault, and storage, and permission to query Azure Data Explorer. Agree on the pilot scope and obtain approval before modifying production resources or ingesting data.
- An approved staging container outside `ingestion`, an agreed retention period, and a data-residency and network plan. A private container restricts anonymous access; it doesn't by itself configure network isolation.
- Access to Google BigQuery and BigQuery Storage APIs and permission for Data Factory to reach the required endpoints. Validate routing, firewalls, private endpoints, and Key Vault access for the selected integration runtime. Don't enable public access solely to troubleshoot without approval.

Regional FOCUS exports begin on the date they're enabled. Google documents different backfill behavior for supported multi-region locations. See the [FOCUS export schema and limitations](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/focus-export). Query processing, Data Factory, storage, and Azure Data Explorer can incur charges.

## 1. Prepare Google Cloud access

1. In Google Cloud, select or create the approved service account for Data Factory.
2. Grant the minimum permissions required for the source and query project. In the pilot, these predefined roles were used:
   - **BigQuery Data Viewer** (`roles/bigquery.dataViewer`) on the source dataset.
   - **BigQuery Job User** (`roles/bigquery.jobUser`) on the project running query jobs.
   - **BigQuery Read Session User** (`roles/bigquery.readSessionUser`) on the project used for Storage Read API sessions.
3. Confirm the BigQuery and BigQuery Storage APIs are enabled and review permissions with the Google Cloud administrator. The project that runs jobs or creates read sessions can differ from the source project.
4. If service-account key authentication is approved, create a JSON key using Google Cloud's service-account key management. Treat it as a secret, follow the organization's rotation and recovery policy, and don't paste it into source control, messages, logs, or this guide.

For `bigquery.readsessions.create` permission errors, check the service-account identity and the project named in the error. The **BigQuery User** role alone shouldn't be assumed to provide every permission needed by the connector.

## 2. Configure Key Vault and Data Factory

1. Store the complete service-account JSON in a secret in an approved Azure Key Vault. Don't record the secret value in the pipeline or documentation.
2. Grant the Data Factory managed identity permission to read that secret. For a vault using Azure RBAC, **Key Vault Secrets User** is a typical read role; for access-policy mode, configure the corresponding secret permissions instead. Apply the vault's existing authorization model.
3. In Data Factory Studio, select **Manage** > **Linked services** > **New**, create an Azure Key Vault linked service, and test its connection.
4. Create a **Google BigQuery V2** linked service. Enter the query project ID, select **Service authentication**, and reference the Key Vault secret containing the JSON. Select the integration runtime required by the approved network and location design, then test the connection.
5. If residency requires a specific processing region, configure and validate an appropriate regional integration runtime and its connectivity. The pilot's AutoResolve runtime ran in Brazil South, but one observed execution doesn't establish the region for future runs.
6. Create a BigQuery dataset referencing the FOCUS table. Use a **Lookup** activity with a small aggregate query to validate actual reads, not just the linked service connection.
7. Review changes in **Publish all** before publishing. Debug runs can test unpublished changes; Git and live-mode persistence differ. Publishing doesn't itself run an unscheduled pipeline.

For connector properties and supported data types, see [Copy data from Google BigQuery V2](/azure/data-factory/connector-google-bigquery).

## 3. Establish a source baseline

In the BigQuery console, replace the placeholders and run this read-only query. Use an inclusive start and exclusive end in UTC. Include all charges for the agreed billing account, including records without a subaccount, unless the finance owner explicitly approves a different scope.

```sql
SELECT
  BillingCurrency,
  COUNT(*) AS RowCount,
  MIN(ChargePeriodStart) AS FirstCharge,
  MAX(ChargePeriodStart) AS LastCharge,
  SUM(BilledCost) AS BilledCost,
  SUM(EffectiveCost) AS EffectiveCost
FROM `PROJECT_ID.DATASET_ID.TABLE_ID`
WHERE BillingAccountId = 'BILLING_ACCOUNT_ID'
  AND ChargePeriodStart >= TIMESTAMP('2026-12-01 00:00:00+00')
  AND ChargePeriodStart < TIMESTAMP('2027-01-01 00:00:00+00')
GROUP BY BillingCurrency
```

Record the query time, filters, source table, row count, and totals by currency. The source can receive late charges or corrections, so a later query might not match the extracted data. For repeatable reconciliation, use an approved consistent snapshot or capture the baseline for the same source snapshot as the extraction. Agree on a numeric tolerance before comparing `NUMERIC` values with floating-point values.

## 4. Copy a pilot to staging

1. Create a private staging container, such as `gcp-staging`, with the storage owner's approval. Ensure the identity used by the storage linked service can write to it.
2. In Data Factory, create a pipeline with a **Copy data** activity. Select the BigQuery dataset as **Source**, choose **Query**, and use a detail-row query restricted to a small, approved UTC period. Don't use an aggregated query for the Parquet output.
3. Select **Azure Data Lake Storage Gen2** > **Parquet** as the sink. Choose the approved storage linked service, the staging container, and an empty directory such as `pilot/2026-12`. Leave the filename empty to let Data Factory generate it.
4. Run **Debug** and verify **rows read**, **rows copied**, errors, and the effective integration runtime. A `NotVerified` consistency result means the service didn't report a successful consistency verification; matching row counts alone don't validate values or content.
5. Select the exact new Parquet file, import its schema, and inspect sample data. Compare columns and types with the installed hub's `Costs_raw` ingestion mapping. The connector maps BigQuery `ARRAY` and `STRUCT` values to strings, so validate the resulting JSON, decimal precision, and timestamps.
6. Read the entire Parquet file using an approved tool, such as Power BI Desktop's Parquet connector. Group by `BillingCurrency`, count rows, and sum `BilledCost` and `EffectiveCost`. Compare with the matching BigQuery snapshot. A preview of a few rows isn't a complete reconciliation.

Use a new empty staging directory for each attempt, or select individual files explicitly. Don't aggregate multiple pilot files in the same folder unintentionally.

## 5. Normalize fields for the hub

The following example reflects the pilot's source schema. It produces JSON strings for `x_Credits`, `x_Project`, and `Tags`, and converts selected numeric columns to floating point for the v14 mapping. Test it against the actual Google schema before use. `FLOAT64` can lose decimal precision; validate the difference against the agreed financial tolerance.

The example combines resource tags, resource labels, and project labels. It prioritizes them in that order when keys repeat. Before using it, confirm that merging these fields is appropriate for the organization's allocation rules, including namespaces, inheritance, duplicate keys, and null values. Don't assume labels and tags have identical semantics.

```sql
WITH base AS (
  SELECT *,
    ARRAY(
      SELECT AS STRUCT Key, IFNULL(Value, '') AS Value
      FROM (
        SELECT 1 AS priority, Key, Value FROM UNNEST(x_Tags)
        UNION ALL
        SELECT 2, Key, Value FROM UNNEST(x_Labels)
        UNION ALL
        SELECT 3, Key, Value FROM UNNEST(x_ProjectLabels)
      )
      WHERE Key IS NOT NULL
      ORDER BY priority, Key, Value
    ) AS tag_pairs
  FROM `PROJECT_ID.DATASET_ID.TABLE_ID`
  WHERE BillingAccountId = 'BILLING_ACCOUNT_ID'
    AND ChargePeriodStart >= TIMESTAMP('2026-12-01 00:00:00+00')
    AND ChargePeriodStart < TIMESTAMP('2027-01-01 00:00:00+00')
)
SELECT
  * EXCEPT (tag_pairs) REPLACE (
    CAST(BilledCost AS FLOAT64) AS BilledCost,
    CAST(EffectiveCost AS FLOAT64) AS EffectiveCost,
    CAST(ContractedCost AS FLOAT64) AS ContractedCost,
    CAST(ListCost AS FLOAT64) AS ListCost,
    CAST(ContractedUnitPrice AS FLOAT64) AS ContractedUnitPrice,
    CAST(ListUnitPrice AS FLOAT64) AS ListUnitPrice,
    CAST(ConsumedQuantity AS FLOAT64) AS ConsumedQuantity,
    CAST(PricingQuantity AS FLOAT64) AS PricingQuantity,
    TO_JSON_STRING(x_Credits) AS x_Credits,
    TO_JSON_STRING(x_Project) AS x_Project
  ),
  TO_JSON_STRING(JSON_OBJECT(
    ARRAY(SELECT Key FROM UNNEST(tag_pairs) WITH OFFSET position ORDER BY position),
    ARRAY(SELECT Value FROM UNNEST(tag_pairs) WITH OFFSET position ORDER BY position)
  )) AS Tags
FROM base
```

For this schema, the hub mapping doesn't include all Google-specific fields. Missing fields such as `InvoiceIssuerName` and `ServiceCategory` might affect reporting. Don't invent values or declare an unverified FOCUS version. The hub may infer a source version from the available fields; inference isn't proof of the provider's declared version. Review the current mapping and transformations, and validate credits, commitment discounts, account-level charges, and financial metrics with the data owner.

Run the normalized query to a separate staging directory, then repeat the schema and full-file reconciliation checks. For an ongoing process, prefer an explicitly versioned projection or view over `SELECT *`, because Google can add or change export fields.

## 6. Publish the approved snapshot

Before writing to production, confirm authorization, the target path, the snapshot scope, and the absence of overlapping data. Query the hub's `Costs()` function and inspect storage, but recognize that an empty result under the current identity and filters doesn't prove that no overlapping data exists elsewhere.

1. Confirm the hub's `ingestion_ManifestAdded` trigger is started. Don't modify existing triggers without an approved change.
2. Choose a stable, unique folder for the UTC month and billing scope:

   ```text
   ingestion/Costs/YYYY/MM/gcp/BILLING_ACCOUNT_ID/
   ```

3. Copy only the validated Parquet file or files to that exact folder. Name each file `<ingestionId>__<originalFileName>.parquet`, using the same unique ingestion ID for all files in the run and distinct original filenames. Files must be under 2 GB each; exclude empty shards.
4. Verify the destination names and sizes and, where available, use an integrity check. Equal byte counts alone aren't a checksum.
5. After every Parquet file finishes uploading, create `manifest.json` **in the same folder** with the nonempty content `{}`. This storage event starts ingestion. Don't upload the manifest to a parent folder: the pipeline enumerates the immediate target folder, not its subfolders.
6. In Data Factory **Monitor**, check both `ingestion_ExecuteETL` and `ingestion_ETL_dataExplorer`. Investigate errors before retrying or uploading another manifest.

> [!IMPORTANT]
> A subsequent run for the same folder must contain the complete replacement dataset for that folder. Follow the [ingestion container contract](data-processing.md#about-the-ingestion-container) and remove prior Parquet files only as part of an approved, recoverable replacement procedure before uploading the new run. Mixing old and new ingestion IDs can cause data loss. Don't replace a monthly snapshot with a single day's data.

## 7. Validate Azure Data Explorer and Power BI

In Azure Data Explorer, select the **Hub** database and run the following read-only query with the same account and UTC window as the snapshot:

```kusto
Costs()
| where ChargePeriodStart >= datetime(2026-12-01)
    and ChargePeriodStart < datetime(2027-01-01)
| where BillingAccountId =~ 'BILLING_ACCOUNT_ID'
| summarize
    RowCount = count(),
    BilledCost = sum(BilledCost),
    EffectiveCost = sum(EffectiveCost),
    FirstCharge = min(ChargePeriodStart),
    LastCharge = max(ChargePeriodStart)
    by ProviderName, BillingCurrency
```

Compare row counts, dates, currency, and costs with the staging snapshot and source baseline. Record the tolerance and investigate missing dates, unmapped fields, and transformations before accepting the load. The pilot reconciled counts and totals after ingestion, but this doesn't validate every column or all reporting scenarios.

In Power BI, confirm that the report's semantic model points to the intended hub, includes Google Cloud, and is refreshed or uses an appropriate live connection. Filter by provider, billing account, currency, and equivalent time window where available. Don't filter to a single project when reconciling account-level charges. Confirm whether each visual uses billing period or charge period and `BilledCost` or `EffectiveCost`. A report designed only for Azure might need an approved model or filter change.

## 8. Plan recurring operations

The pilot doesn't configure a schedule. Before automation, agree on ownership, frequency, reconciliation, alerting, retry and recovery procedures, and a policy for late-arriving charges and prior-month corrections. Use a consistent snapshot per monthly scope, retain a recoverable copy, and validate replacement behavior in an approved test environment.

Monitor the credential lifecycle and least-privilege access, regional processing and network paths, BigQuery query charges, storage growth, Data Factory runs, and Azure Data Explorer ingestion. Review allocation and effective-cost semantics with finance before using the data for chargeback or savings metrics.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| `bigquery.readsessions.create` permission denied | Check the service account and project in the error, and grant the approved read-session permission at the appropriate project scope. |
| Key Vault secret can't be selected or read | Check the vault authorization model, the user's list permissions, the Data Factory identity's secret-read permissions, and network access. Don't expose the secret value. |
| Linked service or pipeline appears missing | Check the selected factory, Git branch, save state, and published changes. |
| `Files Not Found` in `ingestion_ExecuteETL` | Compare the failed run's `folderPath` with the exact Parquet and manifest folder. The manifest must be beside the data files, not in a parent folder. |
| Power BI doesn't show Google Cloud | Check the semantic model, provider filters, refresh state, account/project filters, and whether account-level charges are included. |

## Related content

- [How data is processed in FinOps hubs](data-processing.md)
- [Deploy FinOps hubs](deploy.md)
- [Google Cloud FOCUS export schema](https://cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/focus-export)
- [Google BigQuery V2 connector](/azure/data-factory/connector-google-bigquery)
