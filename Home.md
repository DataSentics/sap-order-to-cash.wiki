This project provides predefined data analytics content for selected SAP financial insights. Includes:
* Billing and pricing
* Order details
* Order fulfillment
* Order status
* Sales performance

Using dbt, it transforms all the necessary SAP tables into the ordertocash table, which is used to create reports in Microsoft Power BI. Dbt is connected to Databricks where all source and target tables are stored.

The current repository contains a dbt project and templates for creating reports in Power BI. Ingesting SAP tables into Databricks isn't part of the project.

## How to run
1. Clone repository
```
git clone https://github.com/DataSentics/sap-order-to-cash.git
```
2. Set environment and databricks connection. Detailed guide is described in [separate chapter](Project-settings.md?raw=0).
3. Run project
```
dbt run
```
4. Now you should have ordertocash table in your Databricks. For creating reports follow [these] (Reports-\(Power-BI\).md) instructions.
