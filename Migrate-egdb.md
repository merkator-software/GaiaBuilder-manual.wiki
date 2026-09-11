# Migrate the GaiaBuilder tables to the Enterprise Geodatabase
With ArcGIS Pro 3.3 or later you can publish a standalone table from the Enterprise Geodatabase as a service. This can be used to store the data of the GaiaBuilder Item Registry and the GaiaBuilder Environment Registry in the Enterprise Geodatabase instead of in the Datastore

## Prerequisites
- ArcGIS Pro 3.3 or higher
- A Enterprise Geodatabase with user / schema where the new tables can be created
- Publishing privilige in ArcGIS Enterprise

## Compatibility
The documentation below has been created with PostgreSQL. This procedure is known to work with Oracle and SQLServer. GaiaBuilder supports either lowercase or uppercase columnnames, but no mixed cased column names.

## Migrate the GaiaBuilder Item Registry
1. Open ArcGIS Pro and navigate to the SDE connection where the GaiaBuilder Item Registry will be stored

2. Right click the connection -> New -> Table

3. In the Create Table Wizard, specify the name and alias

![images/MigrateItemCreateTable1.png](images/MigrateItemCreateTable1.png)
4. Specify the fields:
    - name : text(255)
    - sourceitemid : text(32)
    - targetitemid : text(32)
    - targetenvironment : text(32)
    - copynumber : short
    - url : text(1000)
    - sourceurl : text(1000)

![images/MigrateItemCreateTable2.png](images/MigrateItemCreateTable2.png)

5. Accept the default settings for Storage

![images/MigrateItemCreateTable3.png](images/MigrateItemCreateTable3.png)

6. Once done, the table should look like this

![images/MigrateItemCreateTable_res.png](images/MigrateItemCreateTable_res.png)

7. Load the new table into a new map

8. Right click the Table in the TOC -> Sharing -> Share Table

9. Publish the Table as a mapservice with featureservice enabled. You are free to choose the Portal Folder and Server and Folder. Share the service with the GaiaBuilder User group

![images/Migrate_publish_itemregistry.png](images/Migrate_publish_itemregistry.png)

10. Using Add Data from the Ribbon, load the old hosted featureservice in ArcGIS Pro

![images/Migrate_Add_data.png](images/Migrate_Add_data.png)

11. Using the Append tool, copy the data from the input old hosted featureservice into the EGDB Table

![images/Migrate_Append_data.png](images/Migrate_Append_data.png)

12. Review the Append result

![images/Migrate_Append_review_data.png](images/Migrate_Append_review_data.png)

13. Go to the Portal and rename the Portal Title of the old Hosted Table service. GaiaBuilder retrieves the item based on the Portal Title, make sure GaiaBuilder cannot find the old service anymore

![images/Migrate_Append_rename_item.png](images/Migrate_Append_rename_item.png)

## Migrate the GaiaBuilder Environment Registry
1. Open ArcGIS Pro and navigate to the SDE connection where the GaiaBuilder Environment Registry will be stored

2. Right click the connection -> New -> Table

3. In the Create Table Wizard, specify the name and alias

![images/MigrateEnvCreateTable1.png](images/MigrateEnvCreateTable1.png)

4. Specify the fields:
    - name : text(255)
    - alias : text(255)
    - envorder : short
    - json : text(1000)

![images/MigrateEnvCreateTable2.png](images/MigrateEnvCreateTable2.png)

5. Accept the default settings for Storage

![images/MigrateItemCreateTable3.png](images/MigrateEnvCreateTable3.png)

6. Once done, the table should look like this

![images/MigrateEnvCreateTable_res.png](images/MigrateEnvCreateTable_res.png)

7. Load the new table into a new map

8. Right click the Table in the TOC -> Sharing -> Share Table

9. Publish the Table as a mapservice with featureservice enabled. You are free to choose the Portal Folder and Server and Folder. Share the service with the GaiaBuilder User group

![images/Migrate_publish_itemregistry.png](images/Migrate_publish_envregistry.png)

10. Using Add Data from the Ribbon, load the old hosted featureservice in ArcGIS Pro

![images/Migrate_Add_data.png](images/Migrate_Add_data_env.png)

11. Using the Append tool, copy the data from the input old hosted featureservice into the EGDB Table

![images/Migrate_Append_data.png](images/Migrate_Append_data_env.png)

12. Review the Append result

![images/Migrate_Append_review_data.png](images/Migrate_Append_review_data_env.png)

13. Go to the Portal and rename the Portal Title of the old Hosted Table service. GaiaBuilder retrieves the item based on the Portal Title, make sure GaiaBuilder cannot find the old service anymore

![images/Migrate_Append_rename_env.png](images/Migrate_Append_rename_env.png)

