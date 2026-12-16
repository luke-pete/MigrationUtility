# Open Manta → OpenLineage Migration Script

Spring Boot command-line tool that converts an IBM Manta Data Lineage **Open Manta** ZIP export
into **OpenLineage** JSON event files, together with a migration report and altered Open Manta
CSVs containing the entries that could not be migrated.

## Early Access Disclaimer

This migration utility is provided by IBM as an early access release, intended solely for customers to evaluate its functionality. It is not generally available (GA) software and does not carry the non-functional guarantees associated with IBM-provided GA offerings, including support commitments, performance, availability, security hardening, or backward compatibility. It is provided "as is," without warranty of any kind, and should not be used in production environments. Features and behavior may change or be withdrawn without notice.

## Requirements

- Java 25
- Maven

## Build

```
mvn clean package
```

## Usage

The tool runs in one of three modes, selected with `--mode`:

```
java -jar migration.jar --migration.input.file=<path-to-zip> --mode=<preprocess|migrate|import>
```

Running without `--mode` prints the usage text.

### Options

| Option | Description | Default |
|---|---|---|
| `--migration.input.file` | Path to the Open Manta ZIP export | – (required) |
| `--migration.config.dir` | Directory with the configuration CSV files | `./config` |
| `--migration.output.dir` | Directory for generated output files | `./output` |
| `--dry-run` | `import` only: read-only checks, nothing is changed on the instance | off |
| `--migration.wxdi.url` | `import` only: base URL of the watsonx.data intelligence **API** (https), for example `https://api.dataplatform.cloud.ibm.com` (Dallas). Not the address of the web UI; see [`import`](#3-import-work-in-progress) | – (required for `import`) |
| `--migration.wxdi.project-id` | `import` only: ID (GUID) of the project in which the metadata import is created | – (required for `import`) |
| `--migration.wxdi.iam-url` | `import` only: IBM IAM URL (for SaaS) | `https://iam.cloud.ibm.com` |
| `--migration.wxdi.deployment-type` | `import` only: `saas` (IBM Cloud) or `cpd` (Cloud Pak for Data) | `saas` |
| `--migration.wxdi.truststore-path` | `import` only: optional path to SSL truststore file for custom/internal CA | – |
| `--migration.wxdi.truststore-password` | `import` only: optional password for the SSL truststore | – |
| `--migration.wxdi.connect-timeout-seconds` / `--migration.wxdi.read-timeout-seconds` | `import` only: HTTP timeouts | `10` / `60` |
| `--migration.wxdi.poll-interval-seconds` / `--migration.wxdi.project-import-max-polls` / `--migration.wxdi.job-run-max-polls` | `import` only: how long to wait for the import of the events ZIP into the project and for the run of the job of the metadata import (number of checks, seconds between them) | `10` / `40` / `60` |

### 1. `preprocess`

Scans the ZIP and writes draft configuration files to `migration.config.dir`:

| File | Content |
|---|---|
| `resource-to-dsd-mapping.csv` | One row per Resource + top-level node found in the ZIP. `openLineageNamespacePrefix`, `host` and `port` must be filled in by the user. |
| `node-type-mapping.csv` | Pre-defined node type roles plus a blank row for each unknown node type found in the ZIP. |
| `qualified-name-segment-mapping.csv` | Qualified-name segment roles derived from the Manta metamodel. |

Review and complete these files before running `migrate`.

## Configuration Files Reference

The migration relies on three CSV configuration files in `--migration.config.dir`. Below is the detailed column specification for each file.

---

### `resource-to-dsd-mapping.csv`

Maps an Open Manta system (Resource + top-level server node) to its OpenLineage namespace and Data Source Definition (DSD) target coordinates.

| Column | Status | Description & Instructions |
|---|---|---|
| `resourceType` | **Mandatory** (Pre-filled) | Open Manta resource type (e.g., `Oracle`, `PostgreSQL`, `DataStage`, `File`). |
| `resourceName` | Optional (Pre-filled) | Resource name as defined in the Open Manta export. If left blank, the row applies to every resource of the given `resourceType` that has no row with its own `resourceName`. |
| `server` | **Mandatory** (Pre-filled) | Name of the root/server node representing the connection instance. |
| `openLineageNamespacePrefix` | **Mandatory** (Fill by user) | OpenLineage namespace URI for assets under this resource (e.g., `oracle://`, `file://`). |
| `host` | **Mandatory** (Fill by user) | Hostname or IP address of the target data source or server (e.g., `dbserver01.corp.local`). |
| `port` | **Mandatory** (Fill by user) | Network port of the data source (1–65535, e.g., `1521`, `5432`, `8080`). |
| `dataSourceType` | Optional (Fill by user) | Name of the data source type of the DSD that `import` creates, for example `db2cloud` or `postgresql`. Blank means `openlineage`. Not pre-filled; see the [list of types](#data-source-types) below. |
| `dataSourceDefinitionName` | Optional (User) | Explicit DSD name in the catalog. If left blank, the name is derived as `<resourceName>_<host>_<port>` (`resourceType` is used when `resourceName` is blank). |
| `physicalCollection` | Optional (User) | Database name or physical collection qualifier for multi-tenant data sources. Part of the DSD identity when filled; required for data source types whose identity includes it (for example `db2cloud`, `oracle`, `snowflake`; see the [list of types](#data-source-types)). |

> **Action required after preprocessing:** Fill in `openLineageNamespacePrefix`, `host`, and `port` for all rows. Entries without a valid mapping are skipped during migration and reported in altered CSVs.

#### Data source types

`dataSourceType` has to be the `name` of a data source type of the instance (first column below); leave it blank
for `openlineage`. The tool cannot list the types without a connection, so this is a snapshot: the 143 types
returned by `GET /v2/datasource_types` of the IBM Cloud (Dallas) instance on 2026-11-30. Other instances and later
versions may differ. A name that the instance does not know makes the row `FAILED`, and the log lists the types
that the instance knows. Preprocessing does not pre-fill the column; choose the type yourself.

The last column says whether the physical collection (`physicalCollection` in the CSV) is part of the identity of
a DSD of that type: *required* (the row is `FAILED` when it is blank), *optional* (for example `openlineage`,
where it defaults to `openlineage`) or *not part of the identity* (the value is not needed for this type).

| `dataSourceType` | Label | Kind | `physicalCollection` |
|---|---|---|---|
| `alation` | Alation Data Catalog | generic | not part of the identity |
| `amazonathena` | Amazon Athena | database | not part of the identity |
| `amazons3` | Amazon S3 | file | optional |
| `apachekafka` | Apache Kafka | generic | not part of the identity |
| `awsglue` | AWS Glue Data Catalog | generic | required |
| `azureblobstorage` | Microsoft Azure Blob Storage | file | optional |
| `azuredatalake` | Microsoft Azure Data Lake Storage | file | not part of the identity |
| `azurefilestorage` | Microsoft Azure File Storage | file | required |
| `azuresql` | Microsoft Azure SQL Database | database | optional |
| `azuresynapse` | Microsoft Azure Synapse Analytics | database | required |
| `bigquery` | Google BigQuery | database | required |
| `bigsql` | IBM Db2 Big SQL | database | required |
| `bluemixcloudobjectstorage` | IBM Cloud Object Storage | file | optional |
| `box` | Box | file | not part of the identity |
| `cassandra` | Apache Cassandra | database | optional |
| `cassandra-datastage` | Apache Cassandra for DataStage | generic | required |
| `clickhouse` | ClickHouse | database | required |
| `cloudant` | IBM Cloudant | file | optional |
| `cloudobjectstorage` | IBM Cloud Object Storage (infrastructure) | file | optional |
| `cobol` | COBOL | generic | not part of the identity |
| `cognos-analytics` | IBM Cognos Analytics | file | required |
| `cognos-query-service` | IBM WXBI Query Service | file | not part of the identity |
| `collibra` | Collibra | generic | not part of the identity |
| `confluent-flink` | Apache Flink® cluster |  | not part of the identity |
| `confluent-kafka` | Confluent Kafka | generic | not part of the identity |
| `cosmos` | Microsoft Azure Cosmos DB | file | not part of the identity |
| `couchbase` | Couchbase | generic | not part of the identity |
| `custom-noop` | Custom No-op | generic | not part of the identity |
| `dashdb` | IBM Db2 Warehouse | database | required |
| `databricks` | Microsoft Azure Databricks | database | optional |
| `databricks-aws` | AWS Databricks | database | optional |
| `databricks-deltalake` | Databricks Delta Lake | generic | not part of the identity |
| `databricks-gcp` | GCP Databricks | database | optional |
| `databricks-volumes` | Databricks Volumes | file | not part of the identity |
| `datastax` | DataStax Enterprise | database | optional |
| `datastax-astradb` | Datastax Astra DB | database | optional |
| `datastax-hcd` | Datastax HCD | database | optional |
| `db2` | IBM Db2 | database | required |
| `db2-amazon` | Amazon RDS for IBM Db2 | database | required |
| `db2cloud` | IBM Db2 on Cloud | database | required |
| `db2-datastage` | IBM Db2 for DataStage | database | required |
| `db2iseries` | IBM Db2 for i | database | required |
| `db2zos` | IBM Db2 for z/OS | database | required |
| `denodo` | Denodo | database | required |
| `derby` | Apache Derby | database | required |
| `documentum` | Documentum D2 | file | required |
| `dremio` | Dremio | database | not part of the identity |
| `dropbox` | Dropbox | file | not part of the identity |
| `dv` | IBM Data Virtualization | database | required |
| `dvm` | IBM Data Virtualization Manager for z/OS | database | not part of the identity |
| `dynamics365` | Microsoft Dynamics 365 | database | not part of the identity |
| `dynamodb` | Amazon DynamoDB | database | not part of the identity |
| `elasticsearch` | Elasticsearch | file | not part of the identity |
| `erstudio` | ER Studio | generic | required |
| `erwin` | Erwin | generic | required |
| `fabricwarehouse` | Microsoft Azure Fabric Warehouse | database | required |
| `ftp` | FTP | file | not part of the identity |
| `generics3` | Generic S3 | file | optional |
| `github` | GitHub | database | not part of the identity |
| `googlecloudstorage` | Google Cloud Storage | file | required |
| `googlepubsub` | Google Cloud Pub/Sub | file | required |
| `greenplum` | Greenplum | database | optional |
| `hdfs-apache` | Apache HDFS | file | not part of the identity |
| `hive` | Apache Hive | database | optional |
| `http` | HTTP | file | not part of the identity |
| `ibm-cloud` | IBM Cloud | generic | not part of the identity |
| `ibm-datastage-cp4d` | IBM DataStage for Cloud Pak for Data | generic | optional |
| `ibm-infosphere-datastage` | IBM InfoSphere DataStage | generic | not part of the identity |
| `ibm-software-hub` | IBM Software Hub | generic | not part of the identity |
| `iceberg-metastore` | Iceberg metastore | file | not part of the identity |
| `impala` | Apache Impala | database | optional |
| `informatica-powercenter` | Informatica PowerCenter | generic | required |
| `informix` | IBM Informix | database | optional |
| `jcl` | Job Control Language (JCL) | generic | not part of the identity |
| `jdbc` | JDBC | database | not part of the identity |
| `jms` | JMS | database | not part of the identity |
| `kinetica` | Kinetica | database | not part of the identity |
| `lakehouse` | IBM watsonx.data Presto | generic | required |
| `looker` | Google Looker | file | not part of the identity |
| `mariadb` | MariaDB | database | optional |
| `match360` | IBM Master Data Management | generic | optional |
| `microstrategy` | MicroStrategy | generic | not part of the identity |
| `milvus` | Milvus | generic | optional |
| `milvuswxd` | IBM watsonx.data Milvus | generic | optional |
| `mongodb` | MongoDB | database | optional |
| `mongodb-ibmcloud` | IBM Cloud Databases for MongoDB | database | optional |
| `mqtt` | MQTT Broker | file | not part of the identity |
| `mysql` | MySQL | database | optional |
| `mysql-amazon` | Amazon RDS for MySQL | database | optional |
| `mysql-aurora` | Amazon Aurora for MySQL | database | optional |
| `mysql-ibmcloud` | IBM Cloud Databases for MySQL | database | optional |
| `netezza` | IBM Netezza Performance Server | database | optional |
| `netezza-datastage` | IBM Netezza Performance Server for DataStage | database | required |
| `odata` | OData | generic | not part of the identity |
| `odbc-datastage` | ODBC | database | required |
| `onedrive` | Microsoft OneDrive | file | not part of the identity |
| `openlineage` | OpenLineage | generic | optional |
| `opensearch` | OpenSearch | file | not part of the identity |
| `opensearch-ibmcloud` | OpenSearch IBM Cloud | file | not part of the identity |
| `oracle` | Oracle | database | required |
| `oracle-amazon` | Amazon RDS for Oracle | database | required |
| `oracle-datastage` | Oracle Database for DataStage | generic | required |
| `postgresql` | PostgreSQL | database | optional |
| `postgresql-alloydb` | AlloyDB for PostgreSQL | database | required |
| `postgresql-amazon` | Amazon RDS for PostgreSQL | database | required |
| `postgresql-aurora` | Amazon Aurora for PostgreSQL | database | required |
| `postgresql-azure` | Azure PostgreSQL | database | required |
| `postgresql-ibmcloud` | IBM Cloud Databases for PostgreSQL | database | required |
| `powerbi-azure` | Microsoft Power BI (Azure) | generic | required |
| `powerbi-local` | Microsoft Power BI Report Server | generic | required |
| `power-designer` | PowerDesigner | generic | required |
| `presto` | Presto | database | not part of the identity |
| `pulsar` | Pulsar | file | not part of the identity |
| `qliksense-enterprise-local` | Qlik Sense | generic | not part of the identity |
| `rabbit-mq` | Rabbit MQ | generic | not part of the identity |
| `redshift` | Amazon Redshift | database | optional |
| `salesforce` | Salesforce.com | database | not part of the identity |
| `salesforce-datastage` | Salesforce API for DataStage | generic | optional |
| `sapbusinessobjects` | SAP BusinessObjects | generic | optional |
| `saphana` | SAP HANA | database | required |
| `sapodata` | SAP OData | generic | not part of the identity |
| `sas` | Statistical Analysis System (SAS) | generic | not part of the identity |
| `sharepoint` | Microsoft SharePoint | database | required |
| `sharepoint-file` | Microsoft SharePoint Files | file | required |
| `singlestore` | SingleStoreDB | database | optional |
| `snowflake` | Snowflake | database | required |
| `snowpipe` | Snowpipe | generic | not part of the identity |
| `sparksql` | Apache Spark SQL | file | not part of the identity |
| `splunk` | Splunk | generic | not part of the identity |
| `sqlserver` | Microsoft SQL Server | database | optional |
| `sqlserver-reporting-services` | Microsoft SQL Server Reporting Services | generic | not part of the identity |
| `sybase` | SAP ASE | database | optional |
| `sybaseiq` | SAP IQ | database | required |
| `tableau` | Tableau | file | not part of the identity |
| `talend` | Talend Data | generic | required |
| `teradata` | Teradata | database | optional |
| `teradata-datastage` | Teradata database for DataStage | database | not part of the identity |
| `tm1odata` | IBM Planning Analytics | generic | not part of the identity |
| `trino` | Trino | database | not part of the identity |
| `vertica` | Vertica | database | required |
| `webclient` | Web Client | file | not part of the identity |
| `webspheremq-datastage` | IBM MQ | database | optional |
| `wxd-spark` | IBM watsonx.data Spark | file | required |

---

### `node-type-mapping.csv`

Defines semantic roles for Open Manta node types. Standard node types built into Manta's metamodel are recognized automatically. Unmapped or custom node types discovered in the export are generated here as blank rows for user classification.

| Column | Status | Description & Instructions |
|---|---|---|
| `nodeType` | **Mandatory** (Pre-filled) | Open Manta node type string (e.g., `DataStage Parallel Job`, `Custom Stored Procedure`). |
| `openLineageRole` | **Mandatory** (Fill by user) | Semantic role in OpenLineage. Supported roles:<br/>• `DATASET` – Table, view, file, or data entity.<br/>• `JOB` – Top-level pipeline, workflow, or ETL package.<br/>• `TASK` – Sub-job, stage, or executable unit within a Job.<br/>• `COLUMN` – Column-like element (column, field, value, or a port/link/variable flow of a job). Whether it is a dataset column or a job column is decided by its nearest `DATASET`, `JOB` or `TASK` ancestor, not by the role itself.<br/>• `NAME_PREFIX` – Container node that is not a dataset, job or column itself (e.g. Server, Database, Schema, Folder). It only provides the path above the dataset/job; see [how it maps to `segmentRole`](#how-the-two-role-columns-relate).<br/>• `IGNORED` – Excluded from OpenLineage migration. |
| `resourceType` | Optional (User) | Scopes this rule to a specific resource technology (e.g., `DataStage`). Leave blank to apply globally across all resources. |

> **Action required after preprocessing:** Assign an `openLineageRole` to any newly discovered or custom node types.

#### Choosing the right `openLineageRole`

The correct role always depends on what the graph of the given technology looks like, so there is no universal answer. Pre-defined and metamodel-derived roles are a good starting point, but they are only a heuristic. Review them (especially for custom or technology-specific node types) against the actual export: look at where each node type sits in the hierarchy and which edges lead to and from it.

**Target shape.** Every branch of the node hierarchy should have one of these shapes:

```text
Dataset branch:  NAME_PREFIX* → DATASET → COLUMN*
Job branch:      NAME_PREFIX* → JOB → [TASK] → COLUMN*
```

- Containers (`NAME_PREFIX`) can be nested to any depth.
- A branch has exactly one `JOB` (the lowest container that is still an executable unit) and at most one `TASK` level below it.
- Everything that is not part of one of these shapes should be `IGNORED`.

**How to decide for a node type.** Go through the questions in this order and stop at the first "yes":

| Question | Role |
|---|---|
| Is it a column-like element: a field of a dataset (column, field, value), or an input/output port, link, variable or column flow *inside* a job/task? | `COLUMN` |
| Is it an executable step *inside* another executable node, with its own inputs and outputs (stage, transformation, SSIS data flow task)? | `TASK` |
| Is it an executable unit that reads and writes data (stored procedure, script, ETL job or package, mapping), i.e. does it have data-flow edges to dataset columns, either directly or through its inner nodes? | `JOB` |
| Does it store data that other nodes read or write (table, view, file, collection, API endpoint)? | `DATASET` |
| Does it only group other nodes and have a name that identifies the place where they live (server, database, schema, folder, project, directory)? | `NAME_PREFIX` |
| Is it technical detail without lineage value (structure items, array items, helper nodes)? | `IGNORED` |

**Rules of thumb**

- **`DATASET` vs `JOB`.** A dataset *holds* data, a job *moves or changes* it. A node whose children are plain columns that other nodes read or write is a dataset. A node whose inner nodes (flows, ports) connect columns of *other* nodes is a job.
- **Use `TASK` only when the job has distinct steps.** If a job is a single unit (e.g. a stored procedure), classify it as `JOB` and do not add a `TASK` level. If it is a container of steps (e.g. an ETL package with stages), classify the container as `JOB` and the steps as `TASK`. One event is generated for each task, with the job as its parent.
- **Columns under a job/task are optional but recommended.** Without them the tool cannot tell which input column feeds which output column, so every input column of the job/task is linked to every output column. With them you get precise column-level lineage, including transformation type and masking attributes.
- **`NAME_PREFIX` vs `IGNORED`.** `NAME_PREFIX` keeps the node's name in the qualified name of everything below it (and, via `qualified-name-segment-mapping.csv`, in the dataset/job name). Use it for any container you want to see in the name. Use `IGNORED` only for leaves you do not need. Do not use `IGNORED` for a container, because jobs below an `IGNORED` node are not found by the job generator.
- **Datasets and jobs are not searched below each other.** Only the direct children of a `DATASET` are read, and only as `COLUMN`. A `JOB` is not searched for nested jobs, and a `TASK` is only recognized as a direct child of its `JOB`.
- **A `COLUMN` with no `DATASET`, `JOB` or `TASK` ancestor is a dataset column.**
- **The same node type name can mean different things in different technologies.** Fill the `resourceType` column to scope a role to a single technology; a row with a blank `resourceType` applies globally.
- **You can override pre-defined roles.** A row in this file always wins over the built-in default, e.g. when a `Table` of your technology is really a container.
- **Unknown node types are treated as `IGNORED`** (with a warning) until you classify them. Their lineage is not migrated.

> **After changing roles:** `segmentRole` in `qualified-name-segment-mapping.csv` is pre-filled from the roles at the time of preprocessing and is not recomputed by `migrate`. If you change the role of a node that contributes to the name, adjust its `segmentRole` too. See [how the two role columns relate](#how-the-two-role-columns-relate).

---

### `qualified-name-segment-mapping.csv`

Defines how individual hierarchy segments (levels) in an Open Manta qualified name path map to OpenLineage namespaces, dataset name parts, and columns. Pre-generated during preprocessing from the Manta metamodel. Roles are resolved by node type, not by depth, so recursive node types (e.g. `Directory`) work at any nesting level.

| Column | Status | Description & Instructions |
|---|---|---|
| `resourceType` | **Mandatory** (Pre-filled) | Technology name identifying the resource (e.g., `Oracle`, `PostgreSQL`). |
| `segmentNodeType` | **Mandatory** (Pre-filled) | Node type at this hierarchy level (e.g., `Server`, `Database`, `Schema`, `Table`, `Column`). |
| `segmentRole` | **Mandatory** (Pre-filled) | How this segment is used when building the OpenLineage identifier:<br/>• `NAMESPACE` – Represented by the namespace (`openLineageNamespacePrefix` + `host:port` from `resource-to-dsd-mapping.csv`), so it is **left out of the name**.<br/>• `NAME_PART` – **Included in the dataset/job name**, in hierarchy order, joined by `.` (or `/` for `file://`), e.g. `HR.EMPLOYEES`. Applies to the dataset/job itself as well as to its containers.<br/>• `COLUMN` – Maps to column-level attributes in schema/lineage facets; not part of the name.<br/>• `IGNORED` – Omitted from the identifier. |

> **Action required after preprocessing:** Review segment roles if your naming convention requires custom name composition.

#### How the two role columns relate

`openLineageRole` (in `node-type-mapping.csv`) classifies *what a node is*. `segmentRole` (in `qualified-name-segment-mapping.csv`) says *how its name is used in the identifier*. They are separate settings with separate value sets, which is why they use different names – `NAME_PREFIX` is a node classification, `NAME_PART` is a segment role.

During preprocessing, `segmentRole` is pre-filled from `openLineageRole`:

| `openLineageRole` (node-type-mapping) | `segmentRole` (segment mapping) |
|---|---|
| `NAME_PREFIX` | `NAMESPACE` for the top-level node of the resource (e.g. Database for Oracle), otherwise `NAME_PART` |
| `DATASET`, `JOB`, `TASK` | `NAME_PART` |
| `COLUMN` | `COLUMN` |
| `IGNORED` | `IGNORED` |

Example (Oracle): `Server` → `NAMESPACE`, `Schema` → `NAME_PART`, `Table` → `NAME_PART`, `Column` → `COLUMN` gives namespace `oracle://dbserver01:1521` and dataset name `HR.EMPLOYEES`.

Node types of ColumnFlow-like flows (e.g. `ColumnFlow`, `ResultSetColumn`) get `COLUMN`. They are not part of the name, so dataset and job names are not affected.

---

### 2. `migrate`

Reads the ZIP together with the completed configuration files and writes to `migration.output.dir`:

- `dataset_*.json`, `job_*.json` – OpenLineage events (one file per event)
- `migration-report.json` – summary, conversion statistics, event breakdown, issue counts per severity
- altered Open Manta CSVs – only the rows that were not migrated, with an added `Issues` column

If any configuration file is missing, or contains a blank mandatory field, the tool logs the
problems and exits with a non-zero exit code without producing any events.

Entries whose Resource has no row in `resource-to-dsd-mapping.csv` are not migrated and are
reported in the altered CSVs.

### 3. `import`

Sets up objects in a watsonx.data intelligence **SaaS** instance (IBM Cloud) or **Cloud Pak for Data** (`cpd`).
`preprocess` and `migrate` need no connection settings.

Implemented so far:

| Step | What it does |
|---|---|
| Data source definitions (`DSD`) | Creates one data source definition (DSD) per endpoint of `resource-to-dsd-mapping.csv`, or reuses an existing one. |
| Technology templates (`TECHNOLOGY`) | Creates the technology templates that describe the hierarchy of the names, per namespace prefix, or reuses existing ones. |
| Namespace mappings (`NAMESPACE_MAPPING`) | Maps every namespace of the events (prefix + host and port) to its technology template and its DSD, or reuses existing mappings. |
| Metadata import (`METADATA_IMPORT`) | Zips the events of `migrate`, imports the ZIP into the project, creates a **new** metadata import with its job, runs the job and waits for the run to finish. |

The mode reads the same input ZIP (`--migration.input.file`) and the same configuration directory
(`--migration.config.dir`) as `migrate`, so run `preprocess` and complete the CSV files first.

#### What you need

- **Credentials.**
  - **SaaS (`--migration.wxdi.deployment-type=saas`):** An IBM Cloud API key of a user who may create and read data source definitions and technology templates in the account (technology templates need the permission *Manage data lineage*). It is read **only** from the environment variable `MIGRATION_WXDI_API_KEY`.
  - **Cloud Pak for Data (`--migration.wxdi.deployment-type=cpd`):** Username and password of a user with appropriate permissions. They are read **only** from the environment variables `MIGRATION_WXDI_USERNAME` and `MIGRATION_WXDI_PASSWORD`.
  - Credentials and bearer tokens are never logged and never written to the report or command-line options.
- **`--migration.wxdi.url`.**
  - **SaaS:** The base URL of the **API**, not of the web UI. For the Dallas region it is `https://api.dataplatform.cloud.ibm.com`.
  - **Cloud Pak for Data:** The base URL of your Cloud Pak for Data cluster (for example `https://cpd-wkc.apps.<cluster>/`).
  - The URL must be `https`, with a host and without credentials.
- **`--migration.wxdi.project-id`.** The ID (GUID) of the project. Find it in the project: **Manage** tab →
  **General** page → *Details* section.
- **`--migration.wxdi.iam-url`.** (SaaS only) Only needed when it differs from the default `https://iam.cloud.ibm.com`.
- **TLS and Truststore (`--migration.wxdi.truststore-path`).** When connecting to a Cloud Pak for Data instance with an internal or custom CA, provide the truststore path (and optionally `--migration.wxdi.truststore-password`). Certificate validation is always enforced.

#### Data source definitions

For every row of `resource-to-dsd-mapping.csv` the tool makes sure that a DSD exists:

- Rows are grouped by `host` + `port` (+ `physicalCollection` when filled); one DSD per group. The host is
  compared case-insensitively.
- The data source type is `dataSourceType` from the CSV, or `openlineage` when blank. A type that the instance
  does not know makes the endpoint `FAILED` (the known types are written to the log).
- An existing DSD with the same endpoint is found and reused, it is never modified (`ALREADY_EXISTS`). A missing
  one is created (`CREATED`).
- `CONFLICT`: rows of one endpoint differ in `dataSourceType` or `dataSourceDefinitionName` (fix the CSV), or a
  DSD with this endpoint exists with another data source type. Nothing is created for that endpoint.
- `FAILED`: `port` is not an integer from 1 to 65535, the type needs a `physicalCollection` that is blank, the
  type is unknown, or the call to the instance failed (for example `403` when the API key owner lacks a
  permission).

#### Technology templates

A technology template tells the product how the name of a dataset or job is split into levels (for example
`Database > Schema > Table`). The tool creates them per distinct `openLineageNamespacePrefix` of
`resource-to-dsd-mapping.csv`:

- **Two kinds per prefix, same technology name.** One template for datasets (branch
  `Open Manta Migration - Datasets`) and, when the input has jobs under the prefix, one for jobs (branch
  `Open Manta Migration - Jobs`). The technology name is the `resourceType` of the first row of the prefix. The
  branches belong to this tool, so the predefined templates of the product are never touched. The `object` in the
  report is `<technology name> / <branch name>`.
- **Layers** come from the node hierarchy of the input ZIP, not from the CSV files: the levels that make up the
  name of a dataset or job (the node types whose role in `qualified-name-segment-mapping.csv` is `NAME_PART`, in
  the order of the hierarchy), for example `Database > Schema > Table`. A node type that repeats directly after
  itself (`Directory`) is one recursive layer. A `TASK` is never a layer: the job template ends at the job. Table
  and View on the same level give `Table`. The number of layers is not limited by the tool; no layers at all is
  `FAILED`.
- **Group** is derived: `etl` for the job template, `file` when the prefix is `file://`, otherwise `db`.
- An existing template with the same technology name and branch is found and reused when its layers are the same
  (`ALREADY_EXISTS`), it is never modified. With other layers it is a `CONFLICT`; the message shows both layer
  lists. Change or delete that template in the product, or fix the CSV files, and run again.
- **Warnings** are appended to the message of the result (the run goes on). A prefix that is shared by several
  resource types (the layers come from the first one) is reported at both templates of the prefix. Nodes of one kind
  with different hierarchies (the first one is used) are reported only at the template of that kind: the dataset
  hierarchies at the `Datasets` template, the job hierarchies at the `Jobs` template.

#### Namespace mappings

A namespace mapping tells the product which technology template and which data source definition to use for the
datasets or jobs of a namespace. The tool maps **the whole namespace of the events**, which is the namespace prefix
plus host and port (for example `db2://db.example:50000`), so a mapping matches exactly one endpoint. The mappings
of the product itself (for example for `db2://`, `oracle://`, `file://`) match a prefix, so they are not in the way
and are never touched.

- Per namespace a `dataset` mapping to the dataset template and, when the prefix has a job template, a `job` mapping
  to the job template. Both have the matching mode `exact` and point to the DSD of the host and port. The `object`
  in the report is `<dataset|job> <namespace>`, for example `dataset db2://db.example:50000`.
- An existing mapping with the same namespace, kind and matching mode is found. When it points to the same template
  and the same DSD it is reused (`ALREADY_EXISTS`). When it points to **another template or DSD** it is a
  `CONFLICT`, the message names both, and it is never changed.
- A mapping whose technology template or DSD failed or is in `CONFLICT` is `SKIPPED`; the cause is in the
  `TECHNOLOGY` or `DSD` results. Rows of one namespace that differ in `physicalCollection` have no single DSD, which
  is a `CONFLICT`.
- The temporary namespace `inmemory://` of the events is not mapped and the report does not mention it: it is not in
  `resource-to-dsd-mapping.csv`, and the product imports its datasets as generic assets without a technology, while
  the lineage between the jobs is kept.

#### Metadata import

The last step hands the events to the product. It needs the output of `migrate` in `--migration.output.dir`, so run
`migrate` with the same directory first. The events are found by their content, not by their file names: every
`*.json` file of the directory (subdirectories are not searched) is opened, and a JSON object with an `eventTime` and
a `schemaURL` is taken as an OpenLineage event. Other JSON files, such as the reports of the tool, are left out and
named in the log. A file that is not valid JSON stops the step (the `ZIP` result is `FAILED`), because it may be an event
that was cut short and leaving it out would lose lineage without a trace.

- The events are zipped, the ZIP is wrapped into the export format of a project and imported into the project of
  `--migration.wxdi.project-id` (the product's project import). The tool then waits until the import is completed
  (up to `migration.wxdi.project-import-max-polls` checks, `migration.wxdi.poll-interval-seconds` apart; 40 and 10
  by default) and looks up the data asset that it created.
- A **new** metadata import with its job is created on **every run**; an earlier one is never reused or changed. It
  reads the events as technology and scanner `OpenLineage` (the instance matches the spelling exactly) and runs the
  two phases of a lineage scan, `ingest_of_external_inputs` and `processing_of_all_inputs`; without the phases the
  job ends at once without reading any event.
  The names carry the time of the run (UTC) and the transaction ID of the log, so an import in the product can be
  traced to the log of its run: the metadata import is called `Open Manta Migration @ <yyyy-MM-dd HH:mm:ss>
  (<transaction ID>)`, for example `Open Manta Migration @ 2026-12-02 10:15:30 (3f2a...)`, and its job has the
  suffix ` job` (a space and `job`). The ZIP with the events is a data asset that the tool looks up by name, so its
  name keeps to the characters of a file name: `open_manta_migration_<yyyyMMdd-HHmmss>_<transaction ID>.zip`. The
  `object` of a result is `<kind> <name>`, as for the namespace mappings: `zip file <zip name>`,
  `data asset <zip name>` (the ZIP as the data asset of the project), `metadata import <name of the metadata import>`
  and `metadata import job run <name of the metadata import>`. A dry run and a skipped step report the
  `metadata import` object only.
- The step runs only when no earlier result is `FAILED` or `CONFLICT`; otherwise it is `SKIPPED`, because the events
  would be imported with the wrong structure.
- The job is **run by the tool**: it starts a run and checks it until it has finished (up to
  `migration.wxdi.job-run-max-polls` checks, `migration.wxdi.poll-interval-seconds` apart; 60 and 10 by default).
  The tool waits actively, so it ends only when the run has ended (or the checks are used up). The report is written
  at the end, so the address of the run in the web UI is logged as soon as the run has started
  (`Follow the run at https://<host of the UI>/gov/metadata-imports/jobs/runs?job_id=...&jobrun_id=...&project_id=...`);
  open it to follow the progress. The same sentence ends the message of the `metadata import job run` result. The host of the UI is
  the host of `--migration.wxdi.url` without the leading `api.`; when the URL does not start with `api.`, the
  address is left out.
  The `metadata import job run` result is `CREATED` only when the run is `Completed` and has processed every input (event file) that
  it found. A run that is `Canceled`, is `CompletedWithWarnings`, found no input at all or could not process some
  inputs is a **partial import** and is `FAILED`; the message has the counters of the instance (`<n> of <m> input(s)
  processed, <k> failed`). When the run `Failed`, the message carries the `code` and `message` of the errors of the
  run (cleaned to one line and shortened) and the names of the failed steps. When the run does not finish within the
  checks the result is `FAILED` too, but the run goes on in the instance; look at it in the project. The tool does not
  delete anything it created, also not after a failure.
- The API key owner needs the permission to import assets into the project and to create metadata imports in it.
  The project import runs in the background and needs the project's *task credentials*; without them the import
  fails with `500 Failed to get task credential access token.` A project *Admin* adds them (see *Managing task
  credentials* in the watsonx documentation); then run `import` again. When the instance refuses the import, the
  report carries the `code` and `message` that it gave (for example `403 Forbidden` from the storage of the project).

#### Dry run

`--dry-run` makes read-only calls only. A DSD, template or mapping that does not exist is reported as `CREATED` with
the message "Would create ...", nothing is created. A mapping needs the id of its template and of its DSD, so when
either would only be created by a real run, the mapping is `NOT_EVALUATED`. The metadata import is always
`NOT_EVALUATED` in a dry run: nothing is packed, uploaded, created or run. Run the dry run first.

#### Report and exit code

`import-report.json` is written to `--migration.output.dir` (default `./output`): `summary` (`importDate`, `dryRun`
and `countsByStatus` with all six statuses) and `results` with one entry per object (`step`, `object`, `status`,
`message`). For a DSD the `object` is `host:port[/physicalCollection]`. The report never contains the API key, a
token or the body of a response. The exit code is non-zero when a step ends `FAILED` or `CONFLICT`, or when a
setting is missing. Every request carries the header `X-Global-Transaction-Id` with a random ID that is logged at the
start of the run, so the calls of one run can be found on the server side.

```bash
# Linux / macOS
export MIGRATION_WXDI_API_KEY=...        # your IBM Cloud API key

# 1. Check what would happen (nothing is changed)
java -jar migration.jar --mode=import --dry-run \
  --migration.input.file=export.zip \
  --migration.wxdi.url=https://api.dataplatform.cloud.ibm.com \
  --migration.wxdi.project-id=<project-id>

# 2. Run it for real (the objects of the first three steps are reused when you repeat it; a metadata import is created
#    again every time)
java -jar migration.jar --mode=import \
  --migration.input.file=export.zip \
  --migration.wxdi.url=https://api.dataplatform.cloud.ibm.com \
  --migration.wxdi.project-id=<project-id>
```

```powershell
# Windows PowerShell
$env:MIGRATION_WXDI_API_KEY = "<your IBM Cloud API key>"

# 1. Check what would happen (nothing is changed)
java -jar migration.jar --mode=import --dry-run `
  --migration.input.file=export.zip `
  --migration.wxdi.url=https://api.dataplatform.cloud.ibm.com `
  --migration.wxdi.project-id=<project-id>

# 2. Run it for real
java -jar migration.jar --mode=import `
  --migration.input.file=export.zip `
  --migration.wxdi.url=https://api.dataplatform.cloud.ibm.com `
  --migration.wxdi.project-id=<project-id>
```

## Examples

### 1. Default directories (`./config` and `./output`)

```bash
# 1. Generate configuration CSV drafts
java -jar migration.jar --migration.input.file=export.zip --mode=preprocess

# 2. Review and fill in mandatory fields in ./config/*.csv

# 3. Run migration to generate OpenLineage events
java -jar migration.jar --migration.input.file=export.zip --mode=migrate
```

### 2. Custom configuration and output directories

```bash
# Preprocess with custom paths
java -jar migration.jar \
  --migration.input.file=/data/manta-export.zip \
  --mode=preprocess \
  --migration.config.dir=/data/my-config \
  --migration.output.dir=/data/my-output

# Edit CSV files in /data/my-config/*.csv

# Migrate with custom paths
java -jar migration.jar \
  --migration.input.file=/data/manta-export.zip \
  --mode=migrate \
  --migration.config.dir=/data/my-config \
  --migration.output.dir=/data/my-output
```

### 3. Import into watsonx.data intelligence (Dallas, SaaS)

```bash
# 1. Generate and complete the configuration CSV files (see example 1 or 2)

# 2. Provide the API key through the environment only
export MIGRATION_WXDI_API_KEY=...

# 3. Dry run, then the real run; review ./output/import-report.json after each
java -jar migration.jar --mode=import --dry-run \
  --migration.input.file=export.zip \
  --migration.config.dir=/data/my-config \
  --migration.output.dir=/data/my-output \
  --migration.wxdi.url=https://api.dataplatform.cloud.ibm.com \
  --migration.wxdi.project-id=3f9c0a52-1d44-4b7e-9a1c-0e2d5b6c7a88

java -jar migration.jar --mode=import \
  --migration.input.file=export.zip \
  --migration.config.dir=/data/my-config \
  --migration.output.dir=/data/my-output \
  --migration.wxdi.url=https://api.dataplatform.cloud.ibm.com \
  --migration.wxdi.project-id=3f9c0a52-1d44-4b7e-9a1c-0e2d5b6c7a88
```

Excerpt of `import-report.json` (a repeated run: the first three kinds of objects already exist, a new metadata import
is created and run):

```json
{
  "summary": {
    "importDate": "2026-12-02T10:52:14+01:00",
    "dryRun": false,
    "countsByStatus": {
      "CREATED": 4,
      "ALREADY_EXISTS": 3,
      "CONFLICT": 0,
      "SKIPPED": 0,
      "FAILED": 0,
      "NOT_EVALUATED": 0
    }
  },
  "results": [
    { "step": "DSD", "object": "dbserver01.corp.local:1521", "status": "ALREADY_EXISTS", "message": "Existing DSD reused." },
    { "step": "TECHNOLOGY", "object": "CorpDb / Open Manta Migration - Datasets", "status": "ALREADY_EXISTS", "message": "Existing template reused." },
    { "step": "NAMESPACE_MAPPING", "object": "dataset corpdb://dbserver01.corp.local:1521", "status": "ALREADY_EXISTS", "message": "Existing mapping reused." },
    { "step": "METADATA_IMPORT", "object": "zip file open_manta_migration_20261202-095214_3f2a....zip", "status": "CREATED", "message": "Packed 2 event file(s) into open_manta_migration_20261202-095214_3f2a....zip (2113 bytes)." },
    { "step": "METADATA_IMPORT", "object": "data asset open_manta_migration_20261202-095214_3f2a....zip", "status": "CREATED", "message": "Imported open_manta_migration_20261202-095214_3f2a....zip into the project as the data asset 7b1c...." },
    { "step": "METADATA_IMPORT", "object": "metadata import Open Manta Migration @ 2026-12-02 09:52:14 (3f2a...)", "status": "CREATED", "message": "Created the metadata import Open Manta Migration @ 2026-12-02 09:52:14 (3f2a...) (id 5d0e...) with the job 91ac...." },
    { "step": "METADATA_IMPORT", "object": "metadata import job run Open Manta Migration @ 2026-12-02 09:52:14 (3f2a...)", "status": "CREATED", "message": "The job run 4c8e... completed (2 of 2 input(s) processed, 0 failed). Follow the run at https://eu-de.dataplatform.cloud.ibm.com/gov/metadata-imports/jobs/runs?job_id=91ac...&jobrun_id=4c8e...&project_id=0ff8..." }
  ]
}
```

### 4. Import into Cloud Pak for Data (`cpd`)

```bash
# 1. Provide credentials through environment variables only
export MIGRATION_WXDI_USERNAME=admin
export MIGRATION_WXDI_PASSWORD=...

# 2. Run import targeting Cloud Pak for Data
java -jar migration.jar --mode=import \
  --migration.input.file=export.zip \
  --migration.config.dir=/data/my-config \
  --migration.output.dir=/data/my-output \
  --migration.wxdi.deployment-type=cpd \
  --migration.wxdi.url=https://cpd-wkc.apps.mycluster.example \
  --migration.wxdi.project-id=3f9c0a52-1d44-4b7e-9a1c-0e2d5b6c7a88 \
  --migration.wxdi.truststore-path=/etc/ssl/certs/custom-ca-truststore.p12
```

### 5. Displaying Usage / Help

Running the application without `--mode` displays the CLI usage help:

```bash
java -jar migration.jar
```
