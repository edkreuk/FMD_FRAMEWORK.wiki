
# Pipeline logging in the FMD Framework

The Fabric Metadata-Driven Framework (FMD) provides built-in logging for pipeline execution. Each pipeline logs a record when it starts, ends, or fails. Logging data is stored in the `audit.PipelineExecution` table.
![FMD_Logging](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images//Images/FMD_Logging.png)

# CopyActivty logging in the FMD Framework

The Fabric Metadata-Driven Framework (FMD) provides built-in logging for copy activity execution. Each Copy activity logs a record when it starts, ends, or fails. Logging data is stored in the `audit.CopyActivityExecution` table.

# Notebook logging in the FMD Framework

The Fabric Metadata-Driven Framework (FMD) provides built-in logging for Notebook execution. Each notebook logs a record when it starts or ends. Logging data is stored in the `audit.NotebookExecution` table.



> [!NOTE]
> A semantic model for audit and logging reports is not yet available. You can use the raw data in the `audit.PipelineExecution`, `audit.NotebookExecution` and `audit.CopyActivityExecution` table to build custom monitoring and logging solutions.

