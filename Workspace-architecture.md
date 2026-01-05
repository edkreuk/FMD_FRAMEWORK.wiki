### Workspace architecture
Metadata-driven orchestration using [ELT Framework](https://github.com/bennyaustin/elt-framework) <sup>[2](https://github.com/bennyaustin/fabric-accelerator/wiki/03-Metadata%E2%80%90driven-Orchestration)</sup> 
The recommended workspace structure ensures clear separation of responsibilities and access control.

| Workspace Type              | Purpose                                      | Examples                        |
|-----------------------------|----------------------------------------------|----------------------------------|
| Data              | Manage and store data                        | Data Landing Zone, Bronze, Silver|
| Code              | Develop and manage code artifacts            | Data Pipelines, Notebooks, Spark Environment, Variable Library |
| Gold              | Manage and store data                        | Gold and Semantic Model          |
| Reporting         | Create reports for end users                 | Reports                           |
| Orchestration & logging     | Orchestrate and monitor data operations      | Fabric SQL Database, Auditing, Logging       |

> [!NOTE]
> For organizations with a Gold Layer, create a separate workspace for reports to restrict access appropriately.

![FMD Workspace Overview](./Images/FMD_WORKSPACE_OVERVIEW.png)