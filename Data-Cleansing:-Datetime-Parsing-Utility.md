## Built‑in Helper: Datetime Parsing Utility

```python

from pyspark.sql import DataFrame
from pyspark.sql.functions import (
    col, to_date, to_timestamp, coalesce
)

def parse_datetime(df: DataFrame, columns, args):
    """
    Args:
      - target_type: 'date'|'timestamp' (default: 'date')
      - formats: list[str] of formats, e.g. ['yyyy-MM-dd','dd/MM/yyyy','MM-dd-yyyy']
      - into: str or None  -> if provided and len(columns)==1, write into this column name
      - keep_original: bool (default: True)
    """
    target_type = args.get('target_type', 'date')
    formats = args.get('formats', ['yyyy-MM-dd'])
    into = args.get('into', None)
    keep_original = args.get('keep_original', True)

    for c in columns:
        parsed = None
        for fmt in formats:
            candidate = to_timestamp(col(c), fmt) if target_type == 'timestamp' else to_date(col(c), fmt)
            parsed = candidate if parsed is None else coalesce(parsed, candidate)

        out_col = into if (into and len(columns) == 1) else c
        df = df.withColumn(out_col, parsed)

        if into and not keep_original and out_col != c:
            df = df.drop(c)

    return df
```
### How It Works
For each column:

1. Try each format in formats one by one.
2. Convert using to_date or to_timestamp based on target_type.
3. Use coalesce to pick the first successfully parsed format.
4. Write output either:
*      back into the same column, or
*      into a new target (into) if provided and only one column is processed.
5. Optionally drop the original column.

This ensures flexible parsing of inconsistent date formats across data sources.
### Usage Examples
1) Parse multiple date formats into a Spark date:

```python

df2 = parse_datetime(
    df,
    columns=["order_date"],
    args={"formats": ["yyyy-MM-dd", "dd/MM/yyyy", "MM-dd-yyyy"]}
)

```

2) Parse into a new column:
```python

df2 = parse_datetime(
    df,
    columns=["created_at"],
    args={
        "formats": ["dd-MM-yyyy HH:mm:ss", "yyyy/MM/dd HH:mm"],
        "target_type": "timestamp",
        "into": "created_ts"
    }
)

```
3) Write to new column and drop original:
```python

df2 = parse_datetime(
    df,
    columns=["dt_raw"],
    args={
        "formats": ["dd/MM/yyyy"],
        "into": "dt",
        "keep_original": False
    }
)

```
4)Parse multiple columns at once:
```python

df2 = parse_datetime(
    df,
    columns=["start_date", "end_date"],
    args={"formats": ["MM/dd/yyyy", "yyyy-MM-dd"]}
)

```

## Edge Cases & Notes

* Format order matters: The function picks the first format that yields a non-null parse.
* Invalid inputs: If no format matches, the resulting column remains NULL.
* Mixed types: If string values include both dates and datetimes, use target_type='timestamp'.
* Time zone awareness: to_timestamp produces session‑timezone timestamps; adjust Spark config if needed.
* Regex formats not supported: Spark uses Java datetime patterns, not regex, for parsing.