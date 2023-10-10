Report templates for Power BI are prepared in folder pbi_templates. 

In Power BI Desktop open selected template. Each template needs just one table (ordertocash), which is the result of running dbt.

First you must provide the Server hostname and HTTP Path for your Databricks SQL Warehouse and location of ordertocash table.

<img src="images/databricks_connection_f.png" alt="Databricks connection" width="75%">

In next step provide credentials to authenticate with your Databricks SQL Warehouse.

Once all the data is loaded, the report is ready.

<img src="https://github.com/DataSentics/sap-order-to-cash/blob/main/img/order_details.png" alt="Order details" width="75%">
