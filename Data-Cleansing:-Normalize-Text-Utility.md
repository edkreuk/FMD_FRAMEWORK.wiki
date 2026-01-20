## Built‑in Helper: normalize_text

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
