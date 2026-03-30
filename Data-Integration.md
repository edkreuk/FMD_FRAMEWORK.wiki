## Custom Notebooks

The Fabric Metadata-Driven Framework (FMD) enables you to define custom data integration logic using Notebooks. Create Notebooks that perform transformations, aggregations, or data manipulations within your data pipelines.

The deployment process includes a template Notebook called **NB_FMD_CUSTOM_NOTEBOOK_TEMPLATE**. Use this template as a starting point to implement your custom data integration logic.

### Configure the Notebook in Fabric Database

Before you begin, ensure you've created a connection in the FMD Framework.

### Add connection metadata

In the **integration.Connection** table, add:

| Column | Value |
|--------|-------|
| `ConnectionGuid` | `00000000-0000-0000-0000-000000000001` |
| `Name` | `CON_FMD_NOTEBOOK` |
| `Type` | `NOTEBOOK` |

### Add datasource metadata

In the **integration.Datasource** table, add:

| Column | Value |
|--------|-------|
| `ConnectionId` | Connection ID from above |
| `Name` | `CUSTOM_NOTEBOOK` |
| `Namespace` | `NB` |
| `Type` | `NOTEBOOK` |
| `Description` | `Custom Notebook` |

> [!NOTE]
> These settings are typically created during deployment.

### Register the Notebook

Add your custom Notebook to the FMD Framework by inserting a record into **integration.LandingzoneEntity**, or use the stored procedure below to automatically create related Bronze and Silver entity metadata:

## Adding a new entity

```sql
DECLARE @RC int
DECLARE @DataSourceId int
DECLARE @WorkspaceGuid uniqueidentifier
DECLARE @SourceSchema nvarchar(100)
DECLARE @SourceName nvarchar(200)
DECLARE @TargetSchema nvarchar(100)
DECLARE @TargetName nvarchar(200)
DECLARE @SourceCustomSelect nvarchar(4000)
DECLARE @FileName nvarchar(200)
DECLARE @FilePath nvarchar(100)
DECLARE @FileType nvarchar(20)
DECLARE @IsIncremental bit
DECLARE @IsIncrementalColumn nvarchar(50)
DECLARE @CustomNotebookName varchar(200)
DECLARE @PrimaryKeys nvarchar(200)

-- TODO: Set parameter values here.

EXECUTE @RC = [integration].[sp_UpsertLandingzoneBronzeSilver] 
   @DataSourceId
  ,@WorkspaceGuid
  ,@SourceSchema
  ,@SourceName
  ,@TargetSchema
  ,@TargetName
  ,@SourceCustomSelect
  ,@FileName
  ,@FilePath
  ,@FileType
  ,@IsIncremental
  ,@IsIncrementalColumn
  ,@CustomNotebookName
  ,@PrimaryKeys
GO

```
### Example of adding a xlxs file


```sql
DECLARE @RC int
DECLARE @DataSourceId int
DECLARE @WorkspaceGuid uniqueidentifier
DECLARE @SourceSchema nvarchar(100)
DECLARE @SourceName nvarchar(200)
DECLARE @SourceCustomSelect nvarchar(4000)
DECLARE @FileName nvarchar(200)
DECLARE @FilePath nvarchar(100)
DECLARE @FileType nvarchar(20)
DECLARE @IsIncremental bit
DECLARE @IsIncrementalColumn nvarchar(50)
DECLARE @CustomNotebookName varchar(200)
DECLARE @PrimaryKeys nvarchar(200)

-- TODO: Set parameter values here.

EXECUTE @RC = [integration].[sp_UpsertLandingzoneBronzeSilver] 
   13                                           --Datasource id
  ,'40e27fdc-775a-4ee2-84d5-48893c92d7cc'       --WorkspaceGuid of the DataWorkspace
  ,'demo'                                       --Folder of the sourcefile
  ,'SalesOrders.xlsx'                           --Name of the File
  ,'demo'                                       --Tableschema
  ,'SalesOrders'                                --TableName
  ,''                                           --Custom select
  ,'SalesOrders'                                --Name of the File
  ,'FMD'                                        --Folder of the destination
  ,'xlsx'                                       --SourceFileType
  ,0                                            --Incremental
  ,''                                           --Incremental Column
  ,''                                           --Name of the CustomNotebook                    
  ,'SalesOrderLine'                                        --PrimaryKeys
GO

```


More to come in future releases!