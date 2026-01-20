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


## * [Built‑in Helper: normalize_text](https://github.com/edkreuk/FMD_FRAMEWORK/wiki/Data-Cleansing:-normalize_text)
### Built‑in Helper: Column Split


**Example:**

```json
[
    {"function": "to_upper", "columns": "TransactionTypeName"},
    {"function": "custom_function_with_params", "columns": "TransactionTypeName;LastEditedBy", "parameters": {"param1": "abc", "param2": "123"}}
]
```


## Notes & Best Practices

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

# Data cleansing examples 

This article provides sample metadata-driven JSON configurations for common data cleansing operations in the Fabric Metadata-Driven Framework (FMD). Use these examples to define cleansing steps in your data pipelines.

Custom functions can be added in `NB_FMD_DQ_CLEANSING`. Each function should use the following structure:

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

## Remove duplicates

Removes duplicate records based on the specified column.

```json
[
    {
        "function": "remove_duplicates",
        "columns": "TransactionID"
    }
]
```

## Trim whitespace

Removes leading and trailing whitespace from the specified column.

```json
[
    {
        "function": "trim_whitespace",
        "columns": "CustomerName"
    }
]
```

## Replace null values

Replaces null values in the specified column with a defined replacement value.

```json
[
    {
        "function": "replace_nulls",
        "columns": "TransactionAmount",
        "parameters": {
            "replacement_value": "0"
        }
    }
]
```

## Standardize date formats

Converts date values in the specified column to a standard format.

```json
[
    {
        "function": "standardize_date_format",
        "columns": "TransactionDate",
        "parameters": {
            "format": "YYYY-MM-DD"
        }
    }
]
```

## Convert data types

Converts the data type of the specified column.

```json
[
    {
        "function": "convert_data_type",
        "columns": "TransactionAmount",
        "parameters": {
            "data_type": "float"
        }
    }
]
```

## Remove special characters

Removes special characters from the specified column.

```json
[
    {
        "function": "remove_special_characters",
        "columns": "CustomerName"
    }