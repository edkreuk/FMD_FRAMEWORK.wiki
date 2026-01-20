## Built‑in Helper: Column Split Utility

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
```