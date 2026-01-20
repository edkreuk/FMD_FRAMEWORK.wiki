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
```python
def normalize_text(df: DataFrame, columns, args):
    """
    Args (all optional in args dict):
      - case: one of {'lower','upper','title', None}  (default: None)
      - collapse_spaces: bool (default: True)
      - empty_as_null: bool (default: True)
    """
    case = args.get('case', None)
    collapse_spaces = args.get('collapse_spaces', True)
    empty_as_null = args.get('empty_as_null', True)

    for c in columns:
        expr = trim(col(c))
        if collapse_spaces:
            # Replace 2+ spaces (any whitespace) with a single space
            expr = regexp_replace(expr, r"\s{2,}", " ")
        if case == 'lower':
            expr = lower(expr)
        elif case == 'upper':
            expr = upper(expr)
        elif case == 'title':
            expr = initcap(expr)

        if empty_as_null:
            expr = when(length(expr) == 0, lit(None)).otherwise(expr)

        df = df.withColumn(c, expr)
    return df

```
### Parameters

columns — iterable of column names to normalize
args — optional dict:

case: 'lower' | 'upper' | 'title' | None (default None)
collapse_spaces: bool (default True)
empty_as_null: bool (default True)

### Usage Examples
1) Defaults (trim + collapse spaces + empty→NULL):

```python

df_norm = normalize_text(
    df,
    columns=["name", "title", "notes"],
    args={}  # use defaults
)

```

2) Lowercase everything; keep empty strings (don’t set to NULL):
```python

df_norm = normalize_text(
    df,
    columns=["title"],
    args={"case": "lower", "empty_as_null": False}
)

```
3) Title case names; preserve inner double spaces (no collapsing):
```python

df_norm = normalize_text(
    df,
    columns=["name"],
    args={"case": "title", "collapse_spaces": False}
)
```

### Built‑in Helper: Column Split

```python

def split(df: DataFrame, columns, args):
    """
    Args:
      - delimiter: string delimiter or regex (default: ',')
      - max_splits: int (default: -1 -> unlimited)
      - into: list[str] of target column names; length determines how many parts to keep
               If not provided, will generate names: f"{col}_1", f"{col}_2", ...
      - regex: bool (default: False). If True, 'delimiter' is treated as regex in docs (Spark uses regex by default).
      - keep_original: bool (default: True)
      - trim_parts: bool (default: True)  -> applies trim to each resulting part
    """
    print(args)  # keep your debugging print if you like
    delimiter   = args.get('delimiter', ',')
    max_splits  = int(args.get('max_splits', -1))
    into_names  = args.get('into', None)
    keep_orig   = args.get('keep_original', True)
    trim_parts  = args.get('trim_parts', True)

    for c in columns:
        # Build target names
        if into_names is None:
            # If max_splits is -1 (unlimited), default to 3 parts; adjust as needed
            n_parts = len(into_names) if into_names else (max_splits + 1 if max_splits > 0 else 3)
            targets = [f"{c}_{i+1}" for i in range(n_parts)]
        else:
            targets = into_names

        arr_col = f_split(col(c), delimiter, max_splits) if max_splits >= 0 else f_split(col(c), delimiter)

        # Write each part to its column
        for i, t in enumerate(targets):
            part = arr_col.getItem(i)
            if trim_parts:
                part = trim(part)
            df = df.withColumn(t, part)

        if not keep_orig:
            df = df.drop(c)
    return df
```
### Usage Examples
1) Basic CSV split, keep original, write 3 parts (default):

```python

df = spark.createDataFrame(
    [("Seattle, WA, USA",), ("Paris, Île-de-France, FR",), ("Tokyo,,JP",)],
    ["location"]
)

df2 = split(
    df,
    columns=["location"],
    args={}  # delimiter=",", max_splits=-1 -> default to 3 targets
)
# Produces: location_1, location_2, location_3  (trimmed)

```

2) Define target names explicitly and drop original:
```python

df2 = split(
    df,
    columns=["location"],
    args={
      "into": ["city", "state", "country"],
      "keep_original": False
    }
)

```
3) Limit the number of splits (first delimiter only):
```python

df2 = split(
    df,
    columns=["location"],
    args={"max_splits": 1}  # yields 2 parts
)
# Creates: location_1 (before first comma), location_2 (rest)

```
4)Use a regex delimiter and preserve internal spaces:
```python

df = spark.createDataFrame([("A|B|C|D",)], ["codes"])
df2 = split(
    df,
    columns=["codes"],
    args={"delimiter": r"\|", "into": ["c1", "c2", "c3", "c4"], "trim_parts": False}
)
``

```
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