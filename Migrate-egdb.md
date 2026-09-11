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

    <img src="images/MigrateItemCreateTable1.png" alt="Create Table wizard - name and alias" width="500">

4. Specify the fields:
    - name : text(255)
    - sourceitemid : text(32)
    - targetitemid : text(32)
    - targetenvironment : text(32)
    - copynumber : short
    - url : text(1000)
    - sourceurl : text(1000)

    <img src="images/MigrateItemCreateTable2.png" alt="Create Table wizard - fields" width="500">

5. Accept the default settings for Storage

    <img src="images/MigrateItemCreateTable3.png" alt="Create Table wizard - storage settings" width="500">

6. Once done, the table should look like this

    <img src="images/MigrateItemCreateTable_res.png" alt="Resulting Item Registry table" width="600">

7. Load the new table into a new map

8. Right click the Table in the TOC -> Sharing -> Share Table

9. Publish the Table as a mapservice with featureservice enabled. You are free to choose the Portal Folder and Server and Folder. Share the service with the GaiaBuilder User group

    <img src="images/Migrate_publish_itemregistry.png" alt="Publish the Item Registry table as a service" width="500">

10. Using Add Data from the Ribbon, load the old hosted featureservice in ArcGIS Pro

    <img src="images/Migrate_Add_data.png" alt="Add the old hosted Item Registry featureservice" width="800">

11. Using the Append tool, copy the data from the input old hosted featureservice into the EGDB Table

    <img src="images/Migrate_Append_data.png" alt="Append old Item Registry data into the EGDB table" width="500">

12. Review the Append result

    <img src="images/Migrate_Append_review_data.png" alt="Item Registry append result" width="700">

13. Go to the Portal and rename the Portal Title of the old Hosted Table service. GaiaBuilder retrieves the item based on the Portal Title, make sure GaiaBuilder cannot find the old service anymore

    <img src="images/Migrate_Append_rename_item.png" alt="Rename the old Item Registry service title in Portal" width="800">

## Migrate the GaiaBuilder Environment Registry
1. Open ArcGIS Pro and navigate to the SDE connection where the GaiaBuilder Environment Registry will be stored

2. Right click the connection -> New -> Table

3. In the Create Table Wizard, specify the name and alias

    <img src="images/MigrateEnvCreateTable1.png" alt="Create Table wizard - name and alias" width="500">

4. Specify the fields:
    - name : text(255)
    - alias : text(255)
    - envorder : short
    - json : text(1000)

    <img src="images/MigrateEnvCreateTable2.png" alt="Create Table wizard - fields" width="500">

5. Accept the default settings for Storage

    <img src="images/MigrateItemCreateTable3.png" alt="Create Table wizard - storage settings" width="500">

    <!-- Note: images/MigrateEnvCreateTable3.png is missing from the images folder; reusing the equivalent screenshot from the Item Registry steps above since this is the same dialog. Replace with the real screenshot if you have it. -->

6. Once done, the table should look like this

    <img src="images/MigrateEnvCreateTable_res.png" alt="Resulting Environment Registry table" width="600">

7. Load the new table into a new map

8. Right click the Table in the TOC -> Sharing -> Share Table

9. Publish the Table as a mapservice with featureservice enabled. You are free to choose the Portal Folder and Server and Folder. Share the service with the GaiaBuilder User group

    <img src="images/Migrate_publish_envregistry.png" alt="Publish the Environment Registry table as a service" width="500">

10. Using Add Data from the Ribbon, load the old hosted featureservice in ArcGIS Pro

    <img src="images/Migrate_Add_data_env.png" alt="Add the old hosted Environment Registry featureservice" width="800">

11. Using the Append tool, copy the data from the input old hosted featureservice into the EGDB Table

    <img src="images/Migrate_Append_data_env.png" alt="Append old Environment Registry data into the EGDB table" width="500">

12. Review the Append result

    <img src="images/Migrate_Append_review_data_env.png" alt="Environment Registry append result" width="700">

13. Go to the Portal and rename the Portal Title of the old Hosted Table service. GaiaBuilder retrieves the item based on the Portal Title, make sure GaiaBuilder cannot find the old service anymore

    <img src="images/Migrate_Append_rename_env.png" alt="Rename the old Environment Registry service title in Portal" width="800">

