The FMD Framework supports integration with the following sources:

- SQL Server (on-premises or cloud)
- Azure Data Lake Gen2
- SFTP / FTP
- Azure Data Factory
- Onelake tables and files
- Custom Notebooks
- Oracle (only with On Premises Data Gateway)
- Azure SQL Managed Instance

More data sources will be supported in future releases. 

## SQL Server (on-premises or cloud)

### Add connection metadata 

In the **integration.Connection** table, add:
DECLARE @RC int
DECLARE @ConnectionGuid uniqueidentifier
DECLARE @Name nvarchar(200)
DECLARE @Type nvarchar(50)
DECLARE @IsActive bit

set @ConnectionGuid='11a8e5fe-fbca-4822-9ba4-9162cf56e6dd'   **Guid of the Connection**
set @Name='CON_FMD_CONTOSO'                                  **Name of the Connection**
set @Type='SQL'                                              **Type of the Connection**

EXECUTE @RC = [integration].[sp_UpsertConnection] 
   @ConnectionGuid
  ,@Name
  ,@Type
,1

### Add datasource metadata

In the **integration.Datasource** table, add:
EXECUTE @RC = [integration].[sp_UpsertDataSource] 
   @ConnectionId
  ,@DataSourceId
  ,@Name
  ,@Namespace
  ,@Type
  ,@Description
  ,1

| Column | Value |
|--------|-------|
| `ConnectionId` | Connection ID from above |
| `Name` | `CUSTOM_NOTEBOOK` |
| `Namespace` | `NB` |
| `Type` | `NOTEBOOK` |
| `Description` | `Custom Notebook` |