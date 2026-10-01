This tool configures multiple database hints to the environment configurations of the current logged in Portal. Use this tool when your ArcGIS Server connects to multiple Enterprise Geodatabases that use the same username, so GaiaBuilder needs additional instructions on which database a workspaceconnectionstring should be restored to.

The diagram below shows an example DTAP setup with a DEV, TEST, ACC and PROD ArcGIS Server, where each stage connects to two Enterprise Geodatabases (`main_db` and `asset_db`) using the same service account. Because the username is identical on every database, GaiaBuilder cannot tell the connections apart by username alone and needs a unique hint per database, per environment. Each Enterprise Geodatabase is registered under its own Database Key (`main_db` and `asset_db` in this example), and within that key a hint is configured for every environment:

```mermaid
flowchart LR
    classDef keyMain fill:#DCEEFF,stroke:#2b6cb0,stroke-width:1px
    classDef keyLog fill:#FFF1DC,stroke:#c05621,stroke-width:1px
    classDef server fill:#f5f5f5,stroke:#888,stroke-width:1px

    subgraph DEV["DEV"]
        direction TB
        SRV_DEV["ArcGIS Server"]:::server
        DB_DEV_MAIN[("main_db_dev<br/>Key: main_db<br/>Hint: main_db_dev")]:::keyMain
        DB_DEV_LOG[("asset_db_dev<br/>Key: asset_db<br/>Hint: asset_db_dev")]:::keyLog
        SRV_DEV --> DB_DEV_MAIN
        SRV_DEV --> DB_DEV_LOG
    end

    subgraph TEST["TEST"]
        direction TB
        SRV_TEST["ArcGIS Server"]:::server
        DB_TEST_MAIN[("main_db_test<br/>Key: main_db<br/>Hint: main_db_test")]:::keyMain
        DB_TEST_LOG[("asset_db_test<br/>Key: asset_db<br/>Hint: asset_db_test")]:::keyLog
        SRV_TEST --> DB_TEST_MAIN
        SRV_TEST --> DB_TEST_LOG
    end

    subgraph ACC["ACC"]
        direction TB
        SRV_ACC["ArcGIS Server"]:::server
        DB_ACC_MAIN[("main_db_acc<br/>Key: main_db<br/>Hint: main_db_acc")]:::keyMain
        DB_ACC_LOG[("asset_db_acc<br/>Key: asset_db<br/>Hint: asset_db_acc")]:::keyLog
        SRV_ACC --> DB_ACC_MAIN
        SRV_ACC --> DB_ACC_LOG
    end

    subgraph PROD["PROD"]
        direction TB
        SRV_PROD["ArcGIS Server"]:::server
        DB_PROD_MAIN[("main_db_prod<br/>Key: main_db<br/>Hint: main_db_prod")]:::keyMain
        DB_PROD_LOG[("asset_db_prod<br/>Key: asset_db<br/>Hint: asset_db_prod")]:::keyLog
        SRV_PROD --> DB_PROD_MAIN
        SRV_PROD --> DB_PROD_LOG
    end

    DEV ~~~ TEST ~~~ ACC ~~~ PROD
```

In this example you would run the Add Database Options tool twice: once with Database Key `main_db` and a mapping of DEV/TEST/ACC/PROD to `main_db_dev`/`main_db_test`/`main_db_acc`/`main_db_prod`, and once with Database Key `asset_db` and a mapping of DEV/TEST/ACC/PROD to `asset_db_dev`/`asset_db_test`/`asset_db_acc`/`asset_db_prod`.

This tool can only be run after you've run [Add Environment Tool](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Add-Environment) from GaiaBuilder Content Publishing Toolbox

1. Select the ArcGIS Enterprise or ArcGIS Online Portal and Sign in to this Portal with Administative Privilege
2. Open the Geoprocessing Pane
3. Open the GaiaBuilder Map Publishing Toolbox

![images/PublishServertoolbox.png](images/PublishServertoolbox.png)

4. Open the Add Database Options to the GaiaBuilder EnvironmentRegistry tool
    - Database Key: enter a unique key for this database. Use a different Database Key for each Enterprise Geodatabase you want to register hints for
    - Database Mapping: for each environment, select the environment from the dropdown and enter (part of) the database name or connectionstring in the Hint field (this text should be unique for each databaseconnectionstring registered to your ArcGIS Enterprise)
    - Click the dropdown arrow next to Environment to add another row, or click the x in front of a row to remove it
    - Repeat the Database Mapping rows for every environment registered in the current Portal

![images/Add-databasehint-options.png](images/Add-databasehint-options.png)

5. Click Run to add the database hint options to the environment registry
6. Repeat step 4 and 5 for each Database Key, and for each (upstream) ArcGIS Enterprise Environment

The database hint options configured with this tool are used by the Import Mapservice to JSON wizard, which tries to automatically pick the right Database Key for a Mapservice and writes the matching hint to the database configuration. When a Mapservice connects to more than one database within the same service, the wizard cannot automatically determine which hint applies to which layer or table. In that case you have to provide a tailored datasource JSON file that describes, on a layer/table basis, which hint to use.
