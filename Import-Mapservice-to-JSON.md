The ImportMapserviceJSONTool imports the settings from an existing Mapservice and creates a JSON configuration file for deploying this Mapservice. After running this tool, the AddDatabaseInfo tool and the AddSecurityInfo tool can be used to add database configuration and security configuration to the JSON. This tool cannot be run from the command line.

![images/ImportMapserviceJSONTool.png](images/ImportMapserviceJSONTool.png)
* JSON config file: navigate to the folder where the JSON file should be created, this should be the same directory where the ArcGIS Pro file (APRX, Mapx, json) is.
* Map: the filename of the ArGIS Pro document, Mapx document or json map
* Document Type: the type of the Mapdocument
* ArcGIS Server: the ArcGIS Server to read the configuration from
* Administrative user: username with Administrative or Publisher role
* Password: the password of this user
* Service: the full url to the Mapservice. Avoid double slashes in the path





