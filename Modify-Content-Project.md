Modify Content Project opens the deploy configuration JSON file of an existing content project and lets you change its configuration: add or remove items, change the environment, sharing and delete protection settings, or adjust the advanced options. Unlike [Create New Content Project](Create-New-Content-Project), it does not let you change how the items for the project are sourced (manually, from a Portal Group, a Portal User and Folder, Service Proxy Items or Vertigis Server items), that choice is fixed when the project is created.

## Modify a content project
Open ArcGIS Pro, open a project and go to the GaiaBuilder tab of the ribbon. Click Modify Content Project in the GaiaBuilder Content group

![images/AddInToolbar.png](images/AddInToolbar.png)

1. Select the JSON file location of the existing content project. The WebGIS Content Items already in the project are loaded into the table
2. Optionally add more items with Browse Items or by pasting an Item ID, the same way as described in [Create New Content Project](Create-New-Content-Project). Items added this way are fixed in the configuration, same as items added manually to a project sourced from a Portal Group, Portal User and Folder, Service Proxy Items or Vertigis Server items will still be re-evaluated on every update
3. Use the Items sorting controls to adjust how the items end up in the JSON configuration:
    - **GaiaBuilder sorting**: when checked, GaiaBuilder orders the items by its own default rules, services first, then maps, then apps and other higher level items last
    - **Exclude Item**: for items sourced from a Portal Group or Portal User and Folder, excludes the selected item. The excluded item will not be included now, and will keep being ignored on future updates even when it still matches the group or folder
    - The reset icon clears the item list
    - The up and down arrow buttons manually reorder the selected item, overriding GaiaBuilder sorting
4. The Environments section is pre-filled with the project's current configuration. Change it the same way as described in [Create New Content Project](Create-New-Content-Project):
    - **Configure sharing and folder manually** or **Inherit sharing and folder from the item**
    - Optionally select a **Preset** to quickly select the environments which belong to that [preset](Presets). Only presets with Content checked in their [filter](Presets#filter) are listed
    - The Environment table: the pencil icon (de)selects the environment, 🔒 delete protection, ✔️ authoritative, 🌎 share to anonymous users, 🏢 share with your organization, Groups, Portal Folder, Environment Filter, Hosted Layer Suffix and Hosted Layer Remove Suffix
5. Content User: the user that will own the deployed content, or `__FROM_ITEM__` to derive ownership from the configuration of each individual item
6. Select the source environment from the dropdown menu
7. Advanced options:
    - Overwrite: select 'Overwrite existing unregistered items with the same ItemID' when you want to overwrite the existing content in one or more target portals where the content already has been deployed in another way to these portals
    - Rewrite ItemID's: configure the Rewrite Item ID's. These items will not be downloaded locally, but references to these items will be updated using the GaiaBuilder Item Registry
    - Delete protection: guards against data loss on hosted feature services. When "Allow delete layer on hosted services" or "Allow delete field on hosted services" is disabled (default), the deploy pipeline is not allowed to delete columns, layers or tables from a hosted feature service
8. Click Update to save the changes to the deploy configuration JSON file

![images/modifycontentproject2.png](images/modifycontentproject2.png)

9. A prompt asks whether you want to run the [Update Content Project](Update-Content-Project) process with the changes made. Click Yes to immediately download the data for any newly added items and refresh the existing items from your Portal, or No to only save the configuration and run Update Content Project later

![images/modifycontentproject-runupdate.png](images/modifycontentproject-runupdate.png)
