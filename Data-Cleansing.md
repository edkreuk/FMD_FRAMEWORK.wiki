

_Part of the Fabric Metadata‑Driven (FMD) Framework_

Data Cleansing in the FMD Framework ensures that all ingested and transformed data follows consistent, high‑quality standards before it proceeds through the Medallion architecture (Landing → Bronze → Silver → Gold).
The framework enables cleansing through metadata‑driven rules, ensuring transformations are configurable, reusable, and centrally governed without needing to rewrite code for each data entity.

## Why Data Cleansing Matters
Data arriving from source systems often includes:

Irregular spacing or casing
Null or empty values
Inconsistent data types
Special characters
Unstandardized date formats
Structural anomalies (e.g., duplicate rows)

These issues prevent efficient downstream processing such as deduplication, matching, historical tracking, and analytics. Metadata‑driven cleansing ensures the framework applies fixes automatically and consistently.

## How Cleansing Works in the FMD Framework
Cleansing rules are defined in configuration tables inside the Fabric SQL Database metadata model, specifically on the Bronze and Silver layer entity definitions.

## Available Cleansing Functions
The FMD Framework supports a rich library of cleansing functions. Below is a non‑exhaustive list of common functions that can be configured in metadata.

### Built‑in Helpers
##  [Normalize text Utility](https://github.com/edkreuk/FMD_FRAMEWORK/wiki/Data-Cleansing:-Normalize-Text-Utility)
##  [Column Split Utility](https://github.com/edkreuk/FMD_FRAMEWORK/wiki/Data-Cleansing:-Column-Split-Utility)
##  [Null Filling Utility](https://github.com/edkreuk/FMD_FRAMEWORK/wiki/Data-Cleansing:-Null%E2%80%91Filling-Utility)
##  [Datetime Parsing Utility ](https://github.com/edkreuk/FMD_FRAMEWORK/wiki/Data-Cleansing:-Datetime-Parsing-Utility)

***

## Adding Cleansing Rules Through Metadata (Stored Procedure)

To ensure that cleansing definitions stay consistent across environments, rules are inserted via stored procedures, not direct SQL INSERT statements.
The FMD Framework provides:

sp_UpsertBronzeCleansingRule
sp_UpsertSilverCleansingRule

### Example: Adding a Cleansing Rule for a Silver Entity
```sql

DECLARE @RC int
DECLARE @SilverLayerEntityId int
DECLARE @CleansingRules nvarchar(max)

-- Example: Set the EntityId for the Silver table
SET @SilverLayerEntityId = 24;

-- Add one or more rules in JSON array form
SET @CleansingRules = N'[
  {
    "function": "normalize_text",
    "columns": "CustomerName",
    "parameters": { "case": "upper" }
  }
]';

EXECUTE @RC = [integration].[sp_UpsertSilverCleansingRule] 
       @SilverLayerEntityId,
       @CleansingRules;

```

***
### Best Practices
* Always use the stored procedures
  * This ensures metadata dependencies (logging, validation, ordering) are maintained correctly.
* Keep rules minimal and modular
  * One rule = one transformation.
  * Don’t overload a single rule with multiple changes.
* Order matters
  * If you normalize text before splitting, the split is cleaner.
  * If you fill nulls before parsing dates, you may block valid parsing.
* Validate rule behavior in Bronze before enabling in Silver
  * This reduces downstream reprocessing.

## Notes

Idempotent: Reapplying with the same args doesn’t change results further.
Whitespace Class: \s{2,} collapses tabs/newlines too. For spaces only, use " {2,}".
Locale: lower/upper/initcap are Unicode‑aware but not locale‑specific; add custom logic if you require locale‑sensitive casing (e.g., Turkish).
Performance: For very wide tables, consider building a single select with transformed expressions to avoid many withColumn operations.

## Cleansing in Notebook Execution
During pipeline execution:

Metadata tables determine which cleansing rules apply per entity.
Notebooks (e.g., Bronze & Silver processing notebooks) dynamically read and apply cleansing logic.
Utility code for consistent handling is provided in shared FMD notebooks.

This approach ensures zero‑code cleansing updates — modify metadata, not notebooks.

## Configuration Model (Where Cleansing Lives)
Cleansing configurations are typically stored in:

[integration].BronzeLayerEntity — normalization, PK rules, cleansing logic
[integration].SilverLayerEntity — downstream validation & structural consistency

***

# Custom Data cleansing examples 

This article provides sample metadata-driven JSON configurations for common data cleansing operations in the Fabric Metadata-Driven Framework (FMD). Use these examples to define cleansing steps in your data pipelines.

Custom functions can be added in `NB_FMD_CUSTOM_DQ_CLEANSING`. This Notebook will be deployed after the first run PL_LOAD_ALL.
Each function should use the following structure:

> [!NOTE]
> This notebook will be created after the first initial run and will not be overwritten if you run the deployment again

```python
def <function_name>(df, columns, args):
    # Access custom parameters
    print(args['<custom parameter name>'])

    # Apply logic to each column
    for column in columns:
        df = df.<custom logic>

    return df  # Always return the DataFrame
```
