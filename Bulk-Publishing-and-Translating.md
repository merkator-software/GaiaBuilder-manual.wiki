GaiaBuilder has the option for bulk publishing and translating apps and maps. Only one configuration needs to be maintained and stored into GIT, but can be published many times with minor configuration differences and translations. This streamlines the development and publishing process, while delivering the right configuration to the right user.

To do this, GaiaBuilder introduces the concept of Subenvironments. A Subenvironment depends on a main environment and will take the default settings from the main environment. 

The following options are available when bulk publishing Mapservices with the Enterprise Geodatabase
* Switch the database connectionstring using a unique database username from the Subenvironment configuration
* Switch the database schema using the schema name in the Subenvironment configuration
* Publish the Mapservice to the ArcGIS Server folder from the Subenvironment configuration
* Apply specific service configuration parameters from the Subenvironment configuration

The following options are available when bulk publishing Mapservices and Content
* Publish the Mapservice or Content to the Portal folder from the Subenvironment configuration
* Share with a group specified in the Subenvironment configuration

The following options are available when bulk publishing Content
* Apply specific rewrites from the Subenvironment configuration
* Translate content using the translation CSV file from the Subenvironment configuration

## SubEnvironmentRegistry
The SubEnvironmentRegistry makes it easy to add new Subenvironments. There is no need to reconfigure the GaiaBuilder.ini for a new bulk publishing target or to add a new language. This also avoids changing the GIT configuration for the same reasons. The SubEnvironmentRegistry will configured as a Hosted Table Service On ArcGIS Enterprise

## Configuration
Open ArcGIS Pro and open the GaiaBuilder Content Processing GP Toolbox. The necessary tools to configure and administer the SubEnvironmentRegistry can be found here

![images/ToolboxSubEnv.png](images/ToolboxSubEnv.png)

1. Open the tool Create the Subenvironment registry
    1. Default Schema : the input database schema which will be updated to the target subenvironment database schema when publishing Mapservices
    2. Default User : the input database user which will be updated to the target subenvironment database user when publishing Mapservices
    3. Default Rewrites : the Key and Seach text will will serve as the input when rewriting content to the target subenvironment. The search text should contain text or url's which will be replaced during publishing
    ![images/CreateSubenvregistry.png](images/CreateSubenvregistry.png)
2. Run the tool. Then open ArcGIS Enterprise and locate the published SubEnvironmentRegistry item:
    ![images/SubEnvRegistryStep1.png](images/SubEnvRegistryStep1.png)
3. Open the tool ![images/AddSubEnvironment.png](images/AddSubEnvironment.png)
    1. Identifier : the unique identifier for this Subenvironment
    2. Inifile Base Environment : the main environment which is configured in GaiaBuilder.ini . This setting maps Portal for ArcGIS and low level configuration settings onto the SubEnvironment
    3. GIS Server : The URL of the ArcGIS Server to publish the Mapservices to 
    4. Portal : The URL of the Portal for content publishing
    5. DB Schema : the database schema where Mapservices should switch to for the tables and featureclasses
    6. DB Username: the username of the database user which should used to publish the tables and featureclasses with. A database registration with this username should be present in the ArcGIS Server Datastore configuration
    7. Groups : comma separated list of groupnames the services and content should be shared with
    8. GIS Server folder :  the ArcGIS Server folder where Mapservices for this Subenvironment should be published
    9. Portal folder : the Portal folder where the services and content for this Subenvironment should be published
    10. Service properties : Optional list of service properties which will override any service property configured in the Mapservice JSON configuration
    11. Rewrites : List of rewrite replacements. Make sure that the keys and number of entries match the keys and entries at the default environment. This gisserver is added by default, but can be changed or removed.
    12. Language file : CSV-file containing the translations for the content. The directory where this file is stored must be supplied runtime on the commandline
4. Run the tool. Then verify the result on the published SubEnvironmentRegistry item

## Publishing using the Subenvironment
