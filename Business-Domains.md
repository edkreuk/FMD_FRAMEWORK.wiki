### Workspace architecture

The recommended workspace structure ensures clear separation of responsibilities and access control.

| Workspace Type              | Purpose                                      | Examples                        |
|-----------------------------|----------------------------------------------|----------------------------------|
| Data              | Manage and store data                        | Gold lakehouser|
| Code              | Develop and manage code artifacts            | Data Pipelines, Notebooks, Spark Environment, Variable Library |
| Semantic     | Semantic Models and Ontologies    | Semantic MOdels       |
| Reporting| Reports     | Reports       |

> [!NOTE]
> For organizations with a Gold Layer, create a separate workspace for reports to restrict access appropriately.

![FMD Workspace Overview](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_DOMAIN_OVERVIEW.png)