# Project Settings

After clonnig the repository, you need to set up environment and databricks connection.

## Environment Settings
Create and activate prepared environment.
```
conda env create -f environment.yml -p .venv
conda activate $PWD/.venv
```

Install all required packages.
```
pip install -r requirements.txt
```

Set environment variable DBT_DATABRICKS_TOKEN, that is required to connect databricks.
```
conda env config vars set DBT_DATABRICKS_TOKEN=<your_token>
```

## Databricks Connection
In file `models/schema.yml` set databricks database in which all required SAP tables are prepared.

<img src="images/schema_settings_c.png" alt="schema.yml settings" width="75%">


In file `profiles.yml` set your databricks and destination catalog and schema.

<img src="images/profiles_settings_c.png" alt="profiles.yml settings" width="75%">

