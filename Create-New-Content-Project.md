A content project contains the deploy configuration and the downloaded ArcGIS Enterprise content.

The following item types are officially supported:
* Web Maps
* Web Scenes
* Web Mapping Applications (Webapps)
* Instant Apps
* Experience Builder applications
* Custom Experience Builder Widgets (Portal registration)
* Dashboards
* Storymaps
* Workflow Manager workflows
* Notebooks
* ArcGIS Enterprise Sites and Site Pages
* Registered third party services as Portal Items
* Services with stored credentials (Service Proxy Items)
* Hosted Featureservices published via REST, without the data but with data schema updates
* Hosted Featureservices published via REST, with a source FGDB in the Portal
* Vertigis Studio web applications, Workflows (client and server), Report templates and Classic Print templates (Vertigis Server items)

ArcGIS Pro Templates (APRX templates) and Mobile Map Packages are not deployed through a content project. Publishing these requires arcpy, so they go through [Import Service Configuration](Import-Mapservice-to-JSON) instead.

Binary files, such as Documents (PDF, Excel), Images and Zipped File Geodatabases or Shapefiles, can be included in a content project, but no JSON rewrites (URL's, ItemID's, texts) are applied to them. Because GIT tracks binary files as opaque blobs instead of readable text, changes to these files are difficult to review and track in version control.

## Create a content project
Open ArcGIS Pro, open a project and go to the GaiaBuilder tab of the ribbon. Click Create New Content Project in the GaiaBuilder Content group

From GaiaBuilder 3.16, Create New Content Project opens as a wizard. The wizard covers the most common scenario with a subset of the options of the full form:
* The Portal Items are selected manually, by browsing or by Item ID
* The items are sorted automatically
* Sharing, Portal Folder and owner are inherited from each source item

For any other scenario, click **Switch to classic form** in the top right corner of the wizard to open the full form, see [Classic form](#classic-form). The choices you already made in the wizard are carried over to the classic form.

⚠️ You can't switch back from the classic form to the wizard. Close the window and click Create New Content Project again to start over in the wizard.

### Wizard
The wizard walks through the following steps:

1. **Working Directory**: Choose the directory where the content project will be saved. Select the root of a Git repository, or a folder on the configured path (for example Content\Maps), to place the content project in the folder from the repository's [folder configuration](Folder-Configuration). If this folder is part of a Git repository, GaiaBuilder will fetch and pull the latest changes automatically.

![images/content-wizard-1.png](images/content-wizard-1.png)

2. **Portal Items**: Add the Portal Items from your active Portal with Browse Items, or paste an Item ID and click Add ItemID. Related items are added automatically. Not all item types are supported by the item browser: for Web Apps, go to the Portal, find the item and copy its Item ID, see step 3 of the [classic form](#classic-form). Each selected item shows its Item Type, Item ID, Owner, Date Created and Date Modified, click Remove to remove it again. The items are sorted automatically by item type and relations, then by creation date (oldest first). To select items from a Portal Group or a Portal User and Folder, Service Proxy Items or Vertigis Server items, switch to the classic form.

![images/content-wizard-2.png](images/content-wizard-2.png)

3. **Content Project Location**: The Project Title is proposed from the first selected item, edit it if needed. When the repository has a [folder configuration](Folder-Configuration), the title is used as the folder name for the `{project_title}` placeholder, and the wizard shows which folder is applied and the full path of the Content Project File.

![images/content-wizard-3.png](images/content-wizard-3.png)

4. **Target Environments**: Pick a Preset from the dropdown to select its environments (only presets with Content checked in their [filter](Presets#filter) are listed). Then pick the Source Environment the active portal corresponds to, and expand Target Environments to check the environments to deploy to. Sharing, Portal Folder and owner are inherited from each source item. Switch to the classic form to configure them manually per environment.

![images/content-wizard-4.png](images/content-wizard-4.png)

5. **Import Summary**: Review the Content Project File, the Portal Items, the sharing, folder and owner (Content User `__FROM_ITEM__`), and the source and target environments. The content project will be created with exactly these settings.

![images/content-wizard-5.png](images/content-wizard-5.png)

Expand **Advanced options** to change the JSON formatting, Overwrite, Rewrite ItemID's and Delete protection settings. These work the same as in the classic form, see step 8 of the [classic form](#classic-form).

![images/content-wizard-5-advanced.png](images/content-wizard-5-advanced.png)

Once every step is completed, click Import.

### Classic form
The classic form exposes all options. Open it with **Switch to classic form** in the wizard. The choices made in the wizard, such as the JSON file path, the selected items, the preset, the source environment and the Content User, are filled in:

![images/content-wizard-to-classic.png](images/content-wizard-to-classic.png)

1. Enter the path for the deploy configuration JSON file. The parent directory of this file will be used to save the content files to as well.
2. Choose how the Portal Items for this project are selected:
    - **Manually select the Portal Items**: you pick the items yourself and the selection stays fixed. Use the Browse Items button or paste an Item ID, as described in step 3
    - **Portal Items from a Portal Group**: all items from a Portal Group are loaded. On every update the group is evaluated again and new items in the group are added automatically
    - **Portal Items from a Portal User and Folder**: same as the Portal Group option, but scoped to the items of a user's Portal folder
    - **Service Proxy Items**: a special item used to read or publish a proxy item with stored credentials
    - **Vertigis Server items**: Vertigis Server items, such as server workflows, reports and legacy templates
3. Click Browse Items to select content from the Active Portal. The browse window doesn't show all types of content, Web Mapping Applications are not supported by the browse window of ArcGIS Pro. When the item is not visible in the browse window:
    1. Open a browser and navigate to your portal
    2. Navigate to the item
    3. Copy the item id from the address bar: https://your.portal.com/portal/home/item.html?id=**990c3dba96884f6aac3c989e7ec9b25f**
    4. Paste the item id in the text box and Click Add ItemID
4. The WebGIS Content Items table shows the Item ID, Item Title, Item Type, Parent ID, Creation Date and Last Modified Date of every selected item. Use the Items sorting controls above the table to control the order in which the items end up in the JSON configuration, and therefore the order in which they are deployed:
    - **GaiaBuilder sorting**: when checked, GaiaBuilder orders the items by its own default rules, services first, then maps, then apps and other higher level items last
    - **Exclude Item**: for items sourced from a Portal Group or Portal User and Folder, excludes the selected item. The excluded item will not be included now, and will keep being ignored on future updates even when it still matches the group or folder
    - The reset icon clears the item list
    - The up and down arrow buttons manually reorder the selected item, overriding GaiaBuilder sorting
5. When one or more items are selected from your portal, the Environment registry from the current portal will be loaded. This will populate the Environments table. Choose how sharing and the Portal Folder are configured for the deployed items:
    - **Configure sharing and folder manually**: configure sharing and the Portal Folder per environment in the table below
    - **Inherit sharing and folder from the item**: the sharing and Portal Folder of the deployed items are copied from the source item instead of being configured per environment

    ⚠️ Don't use **Inherit sharing and folder from the item** together with **Portal Items from a Portal Group** or **Portal Items from a Portal User and Folder** when importing into a Virtual DTAP (a single ArcGIS Enterprise deployment where DEV, TEST, ACC and PROD share the same Portal). Inheriting the sharing and folder makes GaiaBuilder create the deployed Test, Acceptance and Production items in the same group or folder as the source item. Since the item selection for that group or folder is re-evaluated on every update, these newly created items will be picked up as additional source items on the next update, duplicating them in the JSON configuration and in Git. Use **Configure sharing and folder manually** with a dedicated Portal Folder or Group per environment on a Virtual DTAP instead.

    Optionally, select a **Preset** to quickly select the environments which belong to that [preset](Presets). Only presets with Content checked in their [filter](Presets#filter) are listed.

    Configure each environment in the table:
    1. The pencil icon (de)selects the environment. An unchecked environment is not written to the configuration
    2. 🔒 will add delete protection to all selected items
    3. ✔️ will mark the items as authoritative
    4. 🌎 will share the items to anonymous users. This checkbox is disabled when the current portal is configured to block sharing with anonymous users.
    5. 🏢 will share the items with your organization
    6. Enter the group names when the items should be shared with one or more groups (optional)
    7. Enter the portal folder (optional)
    8. Environment Filter: enables a broad match across environments on the same stage. For example, filtering on "PROD" will match both a PROD and a PROD_IMAGE environment
    9. Hosted Layer Suffix: a suffix applied to the hosted layer service URL, to avoid a URL collision when the same service name is used by more than one environment on a Virtual DTAP
    10. Hosted Layer Remove Suffix: removes a piece of text from the URL before the hosted layer service is created
6. Content User: the user that will own the deployed content. Use the magic value `__FROM_ITEM__` to derive ownership from the configuration of each individual item instead of a single fixed user
7. Select the source environment from the dropdown menu
8. Advanced options:
    - JSON formatting: controls how the keys in the generated JSON are ordered, "Don't sort keys" (default), "Sort top-level keys alphabetically" or "Sort all keys alphabetically (including nested objects)"
    - Overwrite: select 'Overwrite existing unregistered items with the same ItemID' when you want to overwrite the existing content in one or more target portals where the content already has been deployed in another way to these portals. When unchecked and content with the same ID exists on a portal, GaiaBuilder will deploy the content with a different ItemID and leave the existing content as is.
    - Rewrite ItemID's: Optionally, configure the Rewrite Item ID's. These items will not be downloaded locally, but references to these items will be updated using the GaiaBuilder Item Registry.
    - Delete protection: guards against data loss on hosted feature services. When "Allow delete layer on hosted services" or "Allow delete field on hosted services" is disabled (default), the deploy pipeline is not allowed to delete columns, layers or tables from a hosted feature service. Enable these only when you intend the pipeline to remove columns, layers or tables, since this can result in unwanted data loss.
9. Click Import

![images/createcontentproject2.png](images/createcontentproject2.png)

The deploy configuration file and JSON are stored on disk. Next steps:
1. [Finetune the deploy configuration JSON to optimize your deployment](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Content-JSON-configuration)
2. [Commit the content to a GIT repository](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/)
3. [Update the content from your Development Environment](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Update-Content-Project)
4. [Deploy the content to Test, Acceptance or Production](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/Upload-Content-Project)

Use [Modify Content Project](Modify-Content-Project) afterwards to change the configuration of an existing content project, for example to add items or change the environment, sharing or delete protection settings.

# More informtion 
More information on how URL's, ItemID's and other texts are updated during the deploy process can be found under [JSON rewrite](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/JSON-rewrite)
