Supported Source Metadata Setup
The FMD Framework models all sources in the same way:

Connection → How FMD connects to a system
Datasource → What logical system or domain is exposed through that connection

All metadata is registered using:

[integration].[sp_UpsertConnection]
[integration].[sp_UpsertDataSource]

## Azure Data Lake Gen2
Use this for external ADLS Gen2 accounts (not OneLake‑native storage).
Connection metadata
Represents the storage account.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

set @ConnectionGuid='aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee'   **Guid of the Connection**
set @Name='CON_FMD_ASQL_XXXXX'                               **Name of the Connection**
set @Type='SQL'                                              **Type of the Connection**

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a logical dataset or domain inside the lake.
```sql
DECLARE @RC int
DECLARE @ConnectionId int
DECLARE @DataSourceId int
DECLARE @Name nvarchar(100)
DECLARE @Namespace varchar(10)
DECLARE @Type varchar(30)
DECLARE @Description nvarchar(200)
DECLARE @IsActive bit

set @ConnectionId=xxx										**ID of the Connection(see above)**
set @DataSourceId=0											**ID of the Datasource, set on 0 for new entry**
set @Name='ADLS_NAME'										**Name of the container for the Files**
set @Namespace='adls'									    **Name of the file llocation in the DataLandingZone**
set @Type='ASQL_01'											**Guid of the Datasource**	
set @Description='ADLS Description'							**Description of the Datasource**


EXECUTE @RC = [integration].[sp_UpsertDataSource] 
   @ConnectionId
  ,@DataSourceId
  ,@Name
  ,@Namespace
  ,@Type
  ,@Description
  ,1
```
## SQL Server (on-premises or cloud)
Use this for SQL Server connections.
Connection metadata
Represents the storage account.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

set @ConnectionGuid='aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee'   -- Guid of the Connection
set @Name='CON_FMD_ASQL_XXXXX'                               -- Name of the Connection
set @Type='SQL'                                              -- Type of the Connection

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a schema or database.
```sql
DECLARE @RC int
DECLARE @ConnectionId int
DECLARE @DataSourceId int
DECLARE @Name nvarchar(100)
DECLARE @Namespace varchar(10)
DECLARE @Type varchar(30)
DECLARE @Description nvarchar(200)
DECLARE @IsActive bit

set @ConnectionId=xxx										-- ID of the Connection(see above)
set @DataSourceId=0											-- ID of the Datasource, set on 0 for new entry
set @Name='ASQL_DATABASE_NAME'								-- Name of the database
set @Namespace='Database_abbrevation'						-- Name of the file location in the DataLandingZone
set @Type='ASQL_01'											**Type of the Datasource (ASQL_01 or ASQL_02)*
set @Description='ASQL_01 Description'						-- Description of the Datasource


EXECUTE @RC = [integration].[sp_UpsertDataSource] 
   @ConnectionId
  ,@DataSourceId
  ,@Name
  ,@Namespace
  ,@Type
  ,@Description
  ,1
```

## SFTP / FTP
Use this for file‑based ingestion from SFTP or FTP endpoints.
Connection metadata
Represents the SFTP / FTP endpoint.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

SET @ConnectionGuid = 'aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee'   -- Guid of the Connection
SET @Name = 'CON_FMD_SFTP_PARTNER'                             -- Name of the Connection
SET @Type = 'SFTP'                                             -- Type of the Connection

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a logical partner feed or file domain.
```sql
DECLARE @RC int
DECLARE @ConnectionId int
DECLARE @DataSourceId int
DECLARE @Name nvarchar(100)
DECLARE @Namespace varchar(10)
DECLARE @Type varchar(30)
DECLARE @Description nvarchar(200)

SET @ConnectionId = xxx                                        -- ID of the Connection
SET @DataSourceId = 0                                          -- 0 for new entry
SET @Name = 'PARTNER_FILES'                                    -- Logical name
SET @Namespace = 'partner'                                     -- Folder in DataLandingZone
SET @Type = 'SFTP_01'                                          -- Type of the Datasource
SET @Description = 'Inbound SFTP files from partner'

EXEC [integration].[sp_UpsertDataSource]
   @ConnectionId,
   @DataSourceId,
   @Name,
   @Namespace,
   @Type,
   @Description,
   1
```

## Azure Data Factory
Use this when ingestion is orchestrated through Azure Data Factory instead of Fabric pipelines.
Connection metadata
Represents an Azure Data Factory instance.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

SET @ConnectionGuid = 'bbbbbbbb-cccc-dddd-eeee-ffffffffffff'
SET @Name = 'CON_FMD_ADF_CONTOSO'
SET @Type = 'ADF'

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a logical ingestion flow managed by ADF.
```sql
SET @ConnectionId = xxx
SET @DataSourceId = 0
SET @Name = 'ADF_CONTOSO'
SET @Namespace = 'contoso'
SET @Type = 'ADF_01'
SET @Description = 'Azure Data Factory ingestion – Contoso'

EXEC [integration].[sp_UpsertDataSource]
   @ConnectionId,
   @DataSourceId,
   @Name,
   @Namespace,
   @Type,
   @Description,
   1
```
## OneLake Tables and Files
Use this for native Fabric / OneLake storage, such as Lakehouses or Warehouses.
Connection metadata
Represents Fabric OneLake.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

SET @ConnectionGuid = 'cccccccc-dddd-eeee-ffff-aaaaaaaaaaaa'
SET @Name = 'CON_FMD_ONELAKE'
SET @Type = 'ONELAKE'

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a Lakehouse, Warehouse, or logical OneLake domain.
```sql
SET @ConnectionId = xxx
SET @DataSourceId = 0
SET @Name = 'SALES_LAKEHOUSE'
SET @Namespace = 'sales'
SET @Type = 'ONELAKE_01'
SET @Description = 'Fabric OneLake – Sales domain'

EXEC [integration].[sp_UpsertDataSource]
   @ConnectionId,
   @DataSourceId,
   @Name,
   @Namespace,
   @Type,
   @Description,
   1
```
## Oracle (via On‑Premises Data Gateway)
Use this for Oracle databases accessed through an On‑Premises Data Gateway.
Connection metadata
Represents the Oracle system behind the gateway.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

SET @ConnectionGuid = 'eeeeeeee-ffff-aaaa-bbbb-cccccccccccc'
SET @Name = 'CON_FMD_ORACLE_FINANCE'
SET @Type = 'ORACLE'

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a schema or database.
```sql
SET @ConnectionId = xxx
SET @DataSourceId = 0
SET @Name = 'FINANCE_DB'
SET @Namespace = 'finance'
SET @Type = 'ORACLE_01'
SET @Description = 'Oracle Finance database (via gateway)'

EXEC [integration].[sp_UpsertDataSource]
   @ConnectionId,
   @DataSourceId,
   @Name,
   @Namespace,
   @Type,
   @Description,
   1
```
## Azure SQL Managed Instance
Use this for Azure SQL Managed Instance databases.
Connection metadata
Represents the Managed Instance.
```sql
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)

SET @ConnectionGuid = 'ffffffff-aaaa-bbbb-cccc-dddddddddddd'
SET @Name = 'CON_FMD_ASQLMI_CONTOSO'
SET @Type = 'ASQLMI'

EXEC [integration].[sp_UpsertConnection]
   @ConnectionGuid,
   @Name,
   @Type,
   1
```
Datasource metadata
Represents a database hosted on the Managed Instance.
```sql
SET @ConnectionId = xxx
SET @DataSourceId = 0
SET @Name = 'OPERATIONS_DB'
SET @Namespace = 'ops'
SET @Type = 'ASQLMI_01'
SET @Description = 'Azure SQL Managed Instance – Operations database'

EXEC [integration].[sp_UpsertDataSource]
   @ConnectionId,
   @DataSourceId,
   @Name,
   @Namespace,
   @Type,
   @Description,
   1
```
<html>
<body>
<!--StartFragment--><html contenteditable="false"><head><style>
a {
    text-decoration: none;
    color: #464feb;
}
tr th, tr td {
    border: 1px solid #e6e6e6;
}
tr th {
    background-color: #f5f5f5;
}
</style></head><tbody contenteditable="false"><tr><td style="vertical-align:top"><div style="font-family:'Segoe UI';font-size:14px;font-style:normal;font-weight:400;line-height:20px"><h2>FMD Connection &amp; Datasource Type Overview</h2>





























































































<div class="___i31lg00 f10pi13n f14t3ns0 f1nbblvp fat0sn4 f1ov4xf1 fekwl8i f1lmfglv f1oz7aqm f1abmfm4 f1w619qj f16h0jq8">
Source System | Connection.Type | Datasource.Type | Datasource Represents | Typical Usage | Notes
-- | -- | -- | -- | -- | --
SQL | ASQL_01 | Full load database or schema | Initial loads, small datasets | Truncate & load pattern
  |   | ASQL_02 | Delta‑enabled database or schema | Incremental ingestion | Watermark / delta logic
ASQLMI | ASQLMI_01 | Database on Managed Instance | PaaS SQL workloads | Similar behavior to SQL Server
ORACLE | ORACLE_01 | Oracle schema or database | Enterprise Oracle estates | Requires On‑Prem Data Gateway
ADLS | ADLS_01 | File‑based landing zone | Raw / landing ingestion | External to OneLake
  |   | ADLS_02 | Structured file ingestion | Curated file datasets | Partitioned files
SFTP | SFTP_01 | Partner or external file feed | File drops & exchanges | Credentials handled outside FMD
ADF | ADF_01 | ADF‑orchestrated ingestion flow | Hybrid / legacy orchestration | FMD controls metadata only
ONELAKE | ONELAKE_01 | Lakehouse / Warehouse / files | Native Fabric ingestion | Uses workspace identity


</div></div></td></tr><tr></tr></tbody></html><!--EndFragment-->
</body>
</html>

