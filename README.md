# From 23 Raw Tables to Star Schema — Power BI Data Modeling

Transformed a tangled 23-table reporting model (fractured yearly tables, overlapping header/detail links, and ambiguous relationships) into a structured **Power BI Star Schema** with standardized dimensions, role-playing geography, and Row-Level Security (RLS) while preserving metric accuracy.

- **After Modeling (`.pbix`):** [powerbi/enterprise_star_schema_model.pbix](powerbi/enterprise_star_schema_model.pbix)
- **Before Modeling (`.xlsx`):** [data/raw_23_tables_before_modeling.xlsx](data/raw_23_tables_before_modeling.xlsx)

## Before vs. After (Model View)

| Before (Raw Model) | After (Star Schema) |
| :---: | :---: |
| ![Before Model](docs/before_model.png) | ![After Star Schema](docs/after_star_schema.png) |

## Engine Room

- **Problem:** Raw tables (`ORDERS_2025`, `ORDERS_2026`, `CUST_MASTER`, `INVOICES`, `invoice_lines`, `order_line_items`, `Sheet1`, `campaign_skus`) created fan-out, duplicate/unclear paths, and slow reporting.
- **Approach:** Isolated staging queries, consolidated dimensions (`dim_customer`, `dim_product`, `dim_geo`, `dim_order_flag`), anchored facts at lowest grain (`fact_sales`, `fact_inventory`, `fact_order_process`), bridged campaigns via `fact_campaign`, and wired security through `security`.
- **Key Safeguards:** Surrogate keys, `USERELATIONSHIP` on role-playing dimensions, centralized DAX measures, and RLS validation.

## Impact & Limitations

- **Impact:** Clearer lineage, fewer relationship traps, and maintainable report-layer governance.
- **Limitations:** Source/case-study dataset without live warehouse automation; any remaining manual mappings or source glitches should move upstream before production rollout.
