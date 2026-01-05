The framework implements the Medallion Architecture using Lakehouses:

| Layer | Description |
|----------|-------------|
| **Data Landing Zone:** | Stores raw, unstructured, and structured data with incremental loads and no enforced schema. |
| **Bronze layer:** | Deduplicates and structures data, applying schema for consistency. |
| **Silver layer:** | Maintains historical, validated data with enforced quality rules. |
| **Gold layer:** | Stores curated, business-ready data for analytics, including dimensions and facts tables. |

![FMD Lakehouse Overview](https://github.com/edkreuk/FMD_FRAMEWORK/blob/main/Images/FMD_LAKEHOUSE_OVERVIEW.png)