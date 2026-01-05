### Workspace architecture

The recommended workspace structure ensures clear separation of responsibilities and access control.

| Workspace Type              | Purpose                                      | Examples                        |
|-----------------------------|----------------------------------------------|----------------------------------|
| Data              | Manage and store data                        | Data Landing Zone, Bronze, Silver|
| Code              | Develop and manage code artifacts            | Data Pipelines, Notebooks, Spark Environment, Variable Library |
| Orchestration & logging     | Orchestrate and monitor data operations      | Fabric SQL Database, Auditing, Logging       |

> [!NOTE]
> For organizations with a Gold Layer, create a separate workspace for reports to restrict access appropriately.

![FMD Workspace Overview](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_WORKSPACE_OVERVIEW.png)