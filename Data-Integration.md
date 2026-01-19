
# Data Integration 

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

EXECUTE @RC = [integration].[sp_UpsertLandingzoneBronzeSilver] 
    @DataSourceId
  ,@WorkspaceGuid
  ,@SourceSchema
  ,@SourceName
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

More to come in future releases!

# Data Processing

## Configure and load bulk data

This article describes how to configure and load demo data into the Fabric Metadata-Driven Framework (FMD) using the `PL_TOOLING_POST_ASQL_TO_FMD` pipeline.

### Overview

The `PL_TOOLING_POST_ASQL_TO_FMD` pipeline assists in inserting metadata from one of your SQL connections into the metadata-driven database. Before running the pipeline, ensure that a SQL connection is created and registered in the framework.

![PL_TOOLING_POST_ASQL_TO_FMD](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/PL_TOOLING_POST_ASQL_TO_FMD.png)

### Required parameters

Set the following parameters when running the pipeline:

| Parameter name         | Description                                   | Example                                         |
|------------------------|-----------------------------------------------|-------------------------------------------------|
| `ConnectionGuid`       | GUID of the SQL connection                    | `cf673e6a-13f6-4ebb-9cbb-4ba4ab390818`          |
| `Data_WorkspaceGuid`   | Workspace GUID where the Lakehouse is deployed| `pf7647b15-7df1-4db5-99cb-90eee61737a4`         |
| `DatasourceName`       | Name of the database                          | `WideWorldImporters`                            |
| `DatasourceNamespace`  | Prefix for tables or files                    | `wwi`                                           |
| `DatasourceType`       | Type depending on your connection             | `ASQL_01`                                       |
| `Tables`               | List of schema.tables to include (comma-separated)   | (''Warehouse.StockItems'',''Warehouse.PackageTypes'',''Purchasing.PurchaseOrders'' ,''Purchasing.PurchaseOrderLines'' ,''Sales.vCustomers'',''Sales.CustomerCategories'',''Sales.Orders'' ,''Sales.OrderLines'' ,''Sales.Invoices'' ,''Sales.InvoiceLines'' ,''Sales.BuyingGroups'' ,''Sales.CustomerCategories'') |

> [!TIP]
> Ensure all parameter values match your environment and connection details.

## Load Demo data csv file

When load_demo_data = True, you have to upload a csv file (which is available in this repo). With this you can easily test if every pipeline and the full process is working

1. **Upload** `customer.csv` from demodata folder in this repo to the file section of `LH_DATA_LANDINGZONE` in the development environment.
2. **Create table:** Generate a table named `in_customer` from the uploaded file. If you use schema-enabled lakehouse, use `dbo.in_customer`.
3. **Run process:** Execute the process to validate deployment, by start the `PL_LOAD_ALL` pipeline in the `FMD_FRAMEWORK_CODE (D)` workspace.
Example of loading the file and creating the table:

![Load File to table](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_load_file_to_table.png)

Example of loading the file and creating the table with Lakehouse schema enabled:

![Load File to table](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_load_file_to_table_schema.png)


# Next steps

- After configuring the parameters, run the `PL_TOOLING_POST_ASQL_TO_FMD` pipeline to load bulk data and metadata into the FMD Framework.
- For more information on configuring connections and workspaces, see [FMD Framework Deployment Guide](./FMD_FRAMEWORK_DEPLOYMENT.md).
