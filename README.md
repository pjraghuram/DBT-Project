# dbt on Databricks: retail sales warehouse

A dbt project that builds a layered (bronze → silver → gold) warehouse on **Databricks** from a retail star schema: sales and returns facts, with customer, product, store and date dimensions.

I built it to learn dbt's core features: sources, layered models, data tests, custom macros, seeds and Jinja.

> **Status:** the bronze layer is done. The silver and gold layers are set up in `dbt_project.yml` but don't have models yet.

## What's in it

| Folder | What it holds |
|---|---|
| `models/source/sources.yml` | The six raw tables in `learning_source`: `fact_sales`, `fact_returns`, `dim_customer`, `dim_product`, `dim_store`, `dim_date` |
| `models/bronze/` | One model per source table. Each is materialized as a table in the `bronze` schema, except `bronze_sales` and `bronze_date`, which are views |
| `models/bronze/properties.yml` | Data tests: `sales_id` is unique and not null, `store_sk` is not null, sales amounts are never negative, and store names and countries come from a known list (these last two only warn) |
| `tests/` | A singular test (`non_negative_test.sql`) and a reusable generic test (`generic/generic_non_negative_test.sql`) |
| `macros/` | `generate_schema_name` writes each layer to its own schema (`bronze`, not `<target>_bronze`). `multiply` is a small example macro |
| `seeds/lookup.csv` | A small lookup table, loaded into the `bronze` schema |
| `analyses/` | Jinja practice: variables, loops, conditionals, and calling a macro |

## Running it

You need Python 3.13+, [uv](https://docs.astral.sh/uv/) and a Databricks SQL warehouse.

```sh
uv sync                    # installs dbt-core and dbt-databricks
cd dbt_project_1
dbt debug                  # checks the connection
dbt seed                   # loads seeds/lookup.csv
dbt run                    # builds the models
dbt test                   # runs the data tests
```

dbt reads the connection from a `dbt_project_1` profile in `~/.dbt/profiles.yml`. That file is gitignored, so you'll need to create your own. Run `dbt init` and point it at your Databricks host, HTTP path and token.

## Next

- Silver models: clean and type the bronze tables, and join each fact table to its dimensions
- Gold models: business aggregates such as sales by store, product and month
- Snapshots to track changes to customers and products over time (slowly changing dimensions)
