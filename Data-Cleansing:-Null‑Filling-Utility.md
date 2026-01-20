## Built‑in Helper: Null‑Filling Utility

```python

from pyspark.sql import DataFrame
from pyspark.sql.functions import col, lit, coalesce

def fill_nulls(df: DataFrame, columns, args):
    """
    Args:
      - defaults: dict[str, any]   -> per-column default values
      - default_string: str or None
      - default_numeric: int/float or None
      - default_date: date string in 'yyyy-MM-dd' or None
    """
    defaults = args.get('defaults', {}) or {}
    default_string = args.get('default_string', None)
    default_numeric = args.get('default_numeric', None)
    default_date = args.get('default_date', None)

    for c in columns:
        if c in defaults:
            df = df.withColumn(c, coalesce(col(c), lit(defaults[c])))
        else:
            dtype = [f.dataType for f in df.schema.fields if f.name == c]
            dtype = dtype[0] if dtype else None
            if dtype is None:
                continue

            if default_string is not None and dtype.simpleString().startswith('string'):
                df = df.withColumn(c, coalesce(col(c), lit(default_string)))
            elif default_numeric is not None and dtype.simpleString() in ('int', 'bigint', 'double', 'float', 'decimal'):
                df = df.withColumn(c, coalesce(col(c), lit(default_numeric)))
            elif default_date is not None and dtype.simpleString() in ('date',):
                df = df.withColumn(c, coalesce(col(c), lit(default_date)))
    return df
```
## How Defaults Are Applied
Priority order:

Column‑specific default (highest priority)
Global default based on data type
Leave column unchanged if no matching default exists

Type detection is based on Spark’s dtype.simpleString().

### Usage Examples
1) Per-column defaults:

```python

df2 = fill_nulls(
    df,
    columns=["city", "age", "salary"],
    args={
        "defaults": {
            "city": "Unknown",
            "age": 0
        }
    }
)

```

2) Global defaults for all string and numeric columns:
```python

df2 = fill_nulls(
    df,
    columns=["name", "country", "score", "height"],
    args={
        "default_string": "N/A",
        "default_numeric": -1
    }
)

```
3) Date default:
```python

df2 = fill_nulls(
    df,
    columns=["created_at", "updated_at"],
    args={"default_date": "1900-01-01"}
)

```
4) Combine per-column and type-level defaults:
```python

df2 = fill_nulls(
    df,
    columns=["name", "email", "rating"],
    args={
        "defaults": {"rating": 5},
        "default_string": "Unknown"
    }
)
# → rating uses its explicit default (5)
# → name/email use "Unknown"

```

### Edge Cases & Notes

Unknown column: If a column is missing, the function silently skips it.
Type mismatch: If you specify default_numeric for a string column, it is ignored.
Dates: Provide date defaults as 'yyyy-MM-dd'—Spark will cast automatically.
Use with schema enforcement: Ideal before Silver/Gold hydration to maintain stable schemas.
Combination with normalize_text: You can normalize first, then fill nulls for maximum consistency.