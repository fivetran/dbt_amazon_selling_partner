# dbt_amazon_selling_partner v0.8.0

[PR #27](https://github.com/fivetran/dbt_amazon_selling_partner/pull/27) includes the following updates:

## Schema/Data Change
**3 total changes • 1 possible breaking change**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | --- | --- | ----- |
| amazon_selling_partner__item_inventory<br>stg_amazon_selling_partner__fba_inventory_summary<br>(Breaking) | Removed field/model | `fullfillable_quantity` and `inblound_shipped_quantity` |  | These misspelled columns were deprecated in v0.5.0. Use `fulfillable_quantity` and `inbound_shipped_quantity` instead. |
| amazon_selling_partner__order_items | Changed field/model | Catalog items join on `asin` only. An order item whose ASIN is listed in more than one marketplace appears once per marketplace. | Catalog items join on `asin` and the order's `marketplace_id`. Each order item appears once, with the catalog details for its order's marketplace. | Row counts and summed amounts can decrease for ASINs listed in more than one marketplace. For details, see [issue #22](https://github.com/fivetran/dbt_amazon_selling_partner/issues/22). |
| amazon_selling_partner__item_inventory | Changed field/model | FBA inventory summaries join on `asin` only. An item listed in more than one marketplace gets the inventory of every marketplace. | FBA inventory summaries join on `asin` and `marketplace_id` (`granularity_id`). Each item gets the inventory for its own marketplace. | Row counts and inventory quantities can decrease for ASINs listed in more than one marketplace. |

## Contributors
- [@porkedchop](https://github.com/porkedchop) ([PR #23](https://github.com/fivetran/dbt_amazon_selling_partner/pull/23))

# dbt_amazon_selling_partner v0.7.0

[PR #26](https://github.com/fivetran/dbt_amazon_selling_partner/pull/26) includes the following updates:

## Feature Update
- **Breaking change**: Raises the minimum dbt version to 1.10.0.
- Adds `dbt_utils.unique_combination_of_columns` tests to staging and end models. If a test fails, please [open an issue](https://github.com/fivetran/dbt_amazon_selling_partner/issues/new/choose).

# dbt_amazon_selling_partner v0.6.0

[PR #20](https://github.com/fivetran/dbt_amazon_selling_partner/pull/20) includes the following updates:

## Schema/Data Change
**1 total change • 1 possible breaking change**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | ----| --- | ----- |
| `amazon_selling_partner__item_inventory`<br> `stg_amazon_selling_partner__item_dimension`<br>**Possible Breaking Change** | Data Change | `int` | `float` | The `item_height_value`, `item_length_value`, `item_weight_value`, `item_width_value`, `package_height_value`, `package_length_value`, `package_weight_value`, and `package_width_value` fields now carry decimal precision. Review any downstream logic that assumes these fields are integers. |


# dbt_amazon_selling_partner v0.5.1

[PR #19](https://github.com/fivetran/dbt_amazon_selling_partner/pull/19) includes the following updates:

## Feature Updates
- Adds DuckDB as a supported destination.


# dbt_amazon_selling_partner v0.5.0

[PR #16](https://github.com/fivetran/dbt_amazon_selling_partner/pull/16) includes the following updates:

## Under the Hood
- Migrates the `union_connections`, `apply_source_relation`, and `partition_by_source_relation` macros to the `dbt_fivetran_utils` package.
- Adds the `fivetran_using_source_casing` variable for case-sensitive destination support. When enabled, downstream transformations respect source casing to ensure consistent results. See the [Additional Configurations](https://github.com/fivetran/dbt_amazon_selling_partner/#source-casing-for-case-sensitive-destinations) section of the README for details.

# dbt_amazon_selling_partner v0.4.1

[PR #12](https://github.com/fivetran/dbt_amazon_selling_partner/pull/12) includes the following updates:

## Schema/Data Change
**4 total changes • 2 possible breaking changes**

| Data Model(s) | Change type | Old | New | Notes |
| ------------- | ----------- | ----| --- | ----- |
| `amazon_selling_partner__item_inventory`<br>`stg_amazon_selling_partner__fba_inventory_summary` | New Column | | `inbound_shipped_quantity` | Fixes the spelling of the `inblound_shipped_quantity` column. |
| `amazon_selling_partner__item_inventory`<br>`stg_amazon_selling_partner__fba_inventory_summary` | Deprecated Column | `inblound_shipped_quantity` | | The typo column `inblound_shipped_quantity` will be retained until March 2026 for backwards compatibility, after which it will be officially sunset in favor of `inbound_shipped_quantity`. |
| `amazon_selling_partner__item_inventory`<br>`stg_amazon_selling_partner__fba_inventory_summary` | New Column | | `fulfillable_quantity` | Fixes the spelling of the `fullfillable_quantity` column. |
| `amazon_selling_partner__item_inventory`<br>`stg_amazon_selling_partner__fba_inventory_summary` | Deprecated Column | `fullfillable_quantity` | | The typo column `fullfillable_quantity` will be retained until March 2026 for backwards compatibility, after which it will be officially sunset in favor of `fulfillable_quantity`. |

## Under the Hood
- Removes unused seed files.
- Creates consistency validation test for `amazon_selling_partner__item_inventory`.
- Adds `identifier` variables for seed files.

# dbt_amazon_selling_partner v0.4.0

[PR #11](https://github.com/fivetran/dbt_amazon_selling_partner/pull/11) includes the following updates:

## Documentation
- Updates README with standardized Fivetran formatting.

## Under the Hood
- In the `quickstart.yml` file:
  - Adds `table_variables` for relevant sources to prevent missing sources from blocking downstream Quickstart models.
  - Adds `supported_vars` for Quickstart UI customization.

# dbt_amazon_selling_partner v0.3.0
[PR #10](https://github.com/fivetran/dbt_amazon_selling_partner/pull/10) includes the following updates:

## Features
- Increases the required dbt version upper limit to v3.0.0.

# dbt_amazon_selling_partner v0.2.2
[PR #9](https://github.com/fivetran/dbt_amazon_selling_partner/pull/9) includes the following updates:

## Under the Hood
- Added `_fivetran_deleted` filter to `stg_amazon_selling_partner__item_relationship` model to exclude soft-deleted records and improve data quality, corresponding with the same update being added to the [upstream connector.](https://fivetran.com/docs/connectors/applications/amazon-selling-partner/changelog#september2025)

# dbt_amazon_selling_partner v0.2.1
[PR #8](https://github.com/fivetran/dbt_amazon_selling_partner/pull/8) includes the following updates:

## Bug Fixes
- Explicitly casts `asin` field types as strings to avoid downstream data type errors in cases where `asin` values are entirely numeric (such as ISBN numbers for books) and are interpreted in as integers. The affected staging `stg_amazon_selling_partner__*` models are:
  - `fba_inventory_summary`
  - `item_classification_sales_rank`
  - `item_dimension`
  - `item_display_group_sales_rank`
  - `item_identifier`
  - `item_image`
  - `item_product_type`
  - `item_relationship` (`child_asin` and `parent_asin` fields)
  - `item_summary`
  - `order_item`

# dbt_amazon_selling_partner v0.2.0
[PR #6](https://github.com/fivetran/dbt_amazon_selling_partner/pull/6) includes the following updates:

### dbt Fusion Compatibility Updates
- Updated package to maintain compatibility with dbt-core versions both before and after v1.10.6, which introduced a breaking change to multi-argument test syntax (e.g., `unique_combination_of_columns`).
- Temporarily removed unsupported tests to avoid errors and ensure smoother upgrades across different dbt-core versions. These tests will be reintroduced once a safe migration path is available.
  - Removed all `dbt_utils.unique_combination_of_columns` tests.
  - Moved `loaded_at_field: _fivetran_synced` under the `config:` block in `src_amazon_selling_partner.yml`.

### Under the Hood 
- Updated conditions in `.github/workflows/auto-release.yml`.
- Added `.github/workflows/generate-docs.yml`.

# dbt_amazon_selling_partner v0.1.1

[PR #3](https://github.com/fivetran/dbt_amazon_selling_partner/pull/3) includes the following updates:

## Bug Fixes
- Handles `ORDER_ITEM` `*_amount` fields and `ORDERS.order_total_amount` coming in as strings. Cleans them (removes non-numeric-compatible characters) and safely converts them to numeric fields to avoid downstream data type errors. The affected end models and fields are:
  - In the `amazon_selling_partner__orders` end model:
    - `order_total_amount`
    - `total_item_price_amount`
    - `total_item_tax_amount`
    - `total_shipping_discount_amount`
    - `total_shipping_discount_tax_amount`
    - `total_shipping_price_amount`
    - `total_shipping_tax_amount`
    - `total_promotion_discount_amount`
    - `total_promotion_discount_tax_amount`
  - In the `amazon_selling_partner__order_item` end model:
    - `order_total_amount`
    - `item_price_amount`
    - `item_tax_amount`
    - `shipping_discount_amount`
    - `shipping_discount_tax_amount`
    - `shipping_price_amount`
    - `shipping_tax_amount`
    - `promotion_discount_amount`
    - `promotion_discount_tax_amount`

## Under the Hood
- Added the `convert_string_to_numeric` [macro](https://github.com/fivetran/dbt_amazon_selling_partner/tree/main/macros/convert_string_to_numeric.sql) to support the above bug fix.
- Added consistency data validation tests for the `amazon_selling_partner__orders` and `amazon_selling_partner__order_items` end models.

# dbt_amazon_selling_partner v0.1.0
This is the initial release of the Amazon Selling Partner dbt package!

## What does this dbt package do?

This package models Amazon Selling Partner data from [Fivetran's connector](https://fivetran.com/docs/applications/amazon-selling-partner). It uses data in the format described by [this ERD](https://fivetran.com/docs/applications/amazon-selling-partner#schemainformation), specifically the **ORDERS**, **CATALOG**, and **FBA** Seller Central modules.

> This package is currently not compatible with any [Vendor Central modules](https://fivetran.com/docs/connectors/applications/amazon-selling-partner#vendormodules). If you would like to see Vendor Central compatibility (or the use of any other [Seller Central modules](https://fivetran.com/docs/connectors/applications/amazon-selling-partner#sellermodules)), please open up a Feature Request.

The main focus of the package is to transform core Seller Central object tables into analytics-ready models, including:
  - Materializes [Amazon Selling Partner staging tables](https://fivetran.github.io/dbt_amazon_selling_partner/#!/overview/amazon_selling_partner_source/models/?g_v=1) which leverage data in the format described by the **ORDERS**, **CATALOG**, and **FBA** Seller Central modules from [this ERD](https://fivetran.com/docs/applications/amazon-selling-partner/#schemainformation). These staging tables clean, test, and prepare your Amazon Selling Partner data from [Fivetran's connector](https://fivetran.com/docs/applications/amazon-selling-partner) for analysis by doing the following:
  - Names columns for consistency across all packages and for easier analysis
      - Primary keys are renamed from `_fivetran_id` to `<table name>_id`.
      - Foreign key names explicitly map onto their related tables (ie `owner_id` -> `owner_user_id`).
      - Datetime fields are renamed to `<event happened>_at`.
  - Adds column-level testing where applicable. For example, all primary keys are tested for uniqueness and non-null values.
  - Generates a comprehensive data dictionary of your Amazon Selling Partner data through the [dbt docs site](https://fivetran.github.io/dbt_amazon_selling_partner/).
  - Enables you to better analyze your Amazon Seller data by enriching the orders, order items, and listed items with catalog information and sales and current inventory aggregates.

> This package does not apply freshness tests to source data due to the variability of survey cadences.

The following table provides a detailed list of all models materialized within this package by default. 
> TIP: See more details about these models in the package's [dbt docs site](https://fivetran.github.io/dbt_amazon_selling_partner/#!/overview/amazon_selling_partner).

| **model**                 | **description**                                                                                                    |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| [amazon_selling_partner__orders](https://fivetran.github.io/dbt_amazon_selling_partner/#!/model/model.amazon_selling_partner.amazon_selling_partner__orders)  | Table of orders placed in Amazon, enhanced with payment method information and order item aggregates.    |
| [amazon_selling_partner__order_items](https://fivetran.github.io/dbt_amazon_selling_partner/#!/model/model.amazon_selling_partner.amazon_selling_partner__order_items)  | Table of single line items of Amazon orders, enhanced with order and catalog item information.   |
| [amazon_selling_partner__item_inventory](https://fivetran.github.io/dbt_amazon_selling_partner/#!/model/model.amazon_selling_partner.amazon_selling_partner__item_inventory)  | Table containing current inventory levels pertaining to individual Amazon catalog items, enhanced with all product descriptors and identifiers, listing metadata, item dimensions, and sales ranks.   |
