# Folder Configuration
_Available from GaiaBuilder 3.16._

The folder configuration enforces a predefined folder structure in a GIT repository. For each item type you define the folder where GaiaBuilder saves its files, for example `Services/Mapservices/{service_server}/{service_folder}/{service_name}`. When you create a new content project or mapservice configuration, GaiaBuilder fills in the placeholders and creates the folder automatically, so every file ends up in the same, predictable place.

The folder configuration is stored per GIT repository, in the file `.gaiabuilder/.config.json` in the root of the repository. Because the file is part of the repository, everyone who works in that repository uses the same folder structure.

> **Note:** the folder configuration is applied by the GaiaBuilder wizards, such as the Create Content Project wizard (including its classic form), the [Import Mapservice Wizard](Import-Mapservice-Wizard), the [Import Imageservice Wizard](Import-Imageservice-Wizard) and the [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard). The geoprocessing tools that you run from the Geoprocessing pane ignore the folder configuration and always write to the folder you specify in the tool.

## Edit the folder configuration
Use the Edit Folder Config tool to create or edit the folder configuration of a repository.

1. Open the Geoprocessing Pane
2. Open the GaiaBuilder Content Publishing Toolbox
3. Open the Repository configuration folder and open Edit Folder Config

![images/Repo-Management.png](images/Repo-Management.png)

4. Fill in the parameters:
    - Content repo root folder: the root folder of the GIT repository. When the repository already has a folder configuration, its folders are loaded into the Folder per item type table
    - Folder per item type: one row per item type
        - Item type: the type of item the folder is used for. The placeholders you can use for that item type are shown between brackets, for example `Mapservices [{service_name}, {service_folder}, {service_server}]`. See [Item types](#item-types) for the full list
        - Folder: the folder, relative to the root of the repository, where GaiaBuilder saves the files for this item type. Use `/` to separate subfolders and the placeholders to create a folder per project or service

    ![images/Repo-Folder-Config.png](images/Repo-Folder-Config.png)

5. Click Run to save the folder configuration. When the repository has no folder configuration yet, the `.gaiabuilder` folder and the `.config.json` file are created
6. Commit and push the `.gaiabuilder/.config.json` file, so the other users of the repository get the same folder structure

To remove a folder for an item type, delete its row from the table and click Run again.

### Item types
Item type | Placeholders | Used for
--- | --- | ---
Content | `{project_title}` | content projects with a mix of item types
Content/Maps | `{project_title}` | content projects where all items are maps
Content/Apps | `{project_title}` | content projects where all items are apps
Content/Vertigis Studio | `{project_title}` | content projects where all items are Vertigis Studio items
Content/Proxy Services | `{project_title}` | content projects where all items are proxy services
Mapservices | `{service_name}`, `{service_folder}`, `{service_server}` | mapservice configurations
Imageservices | `{service_name}`, `{service_folder}`, `{service_server}` | imageservice configurations
Geoprocessingservices | `{service_name}`, `{service_folder}`, `{service_server}` | geoprocessing service configurations
Locatorservices | `{service_name}`, `{service_folder}`, `{service_server}` | locator service configurations
Hosted Featureservices | `{service_name}` | hosted feature service configurations
Packages | `{portal_title}` | ArcGIS Pro packages, such as project templates (`.aptx`) and project packages (`.ppkx`)

When all items of a content project are of one type, but the repository has no folder for that type, for example Content/Maps, the folder configured for Content is used.

### Placeholders
Placeholder | Replaced by
--- | ---
`{project_title}` | the project title entered in the wizard. Characters that can't be used in file names, as well as spaces and brackets such as `(` and `)`, are replaced with an underscore
`{service_name}` | the name of the service
`{service_folder}` | the folder of the service on ArcGIS Server
`{service_server}` | the name of the web adaptor of the ArcGIS Server, which is the first part of the URL path. For example, `server` for `https://gis.example.com/server/rest/services/...`
`{portal_title}` | the title of the package item on the Portal

### Example
The configuration in the screenshot above results in the following folder structure:

```
<repository root>
├── .gaiabuilder
│   └── .config.json
├── Portal_Content
│   └── <project_title>
├── Portal_Maps
│   └── <project_title>
└── Services
    ├── Mapservices
    │   └── <service_server>/<service_folder>/<service_name>
    ├── Imageservices
    │   └── <service_server>/<service_folder>/<service_name>
    └── Locator
        └── <service_server>/<service_folder>/<service_name>
```

## Validate the folder configuration
Use the Validate Folder Config tool to check that the folder configuration of a repository is valid, for example after editing `.gaiabuilder/.config.json` by hand.

1. Open the Geoprocessing Pane
2. Open the GaiaBuilder Content Publishing Toolbox
3. Open the Repository configuration folder and open Validate Folder Config
4. Content repo root folder: the root folder of the GIT repository
5. Click Run

When the configuration is valid, the messages show the number of folder mappings and each item type with its folder:

![images/Repo-Folder-Validate.png](images/Repo-Folder-Validate.png)

## Using the folder configuration in the wizards
When the working directory you choose in a wizard is inside a GIT repository with a folder configuration, the wizard determines the location of the new file from the folder configuration.

For example, in the Create Content Project wizard, the Content Project Location step proposes a project title based on the first selected item. You can edit the title, it's used as the folder name for the `{project_title}` placeholder. The wizard shows which folder configuration is applied and the full path of the content project file. In the example below, the title `DemoMap --DEV--` results in the folder `Portal_Maps\DemoMap_--DEV--`, because the space is replaced with an underscore:

![images/Repo-Folder-Applied-Config.png](images/Repo-Folder-Applied-Config.png)

When the repository has no `.gaiabuilder/.config.json` file, the wizard shows the warning "Folder configuration not applied" and saves the file in the working directory instead:

![images/Repo-Folder-Missing-Config.png](images/Repo-Folder-Missing-Config.png)

## Folder configuration file reference
You can also create or edit `.gaiabuilder/.config.json` by hand. Run [Validate Folder Config](#validate-the-folder-configuration) afterwards to check the file.

Key | Type | Description
--- | --- | ---
version | number | The version of the file format, currently `1`
folderMappings | array | One object per item type
folderMappings[].itemType | string | The item type, exactly as listed under [Item types](#item-types), for example `Content`, `Content/Maps` or `Mapservices`
folderMappings[].folder | string | The folder, relative to the root of the repository, with `/` between subfolders. Can contain the [placeholders](#placeholders) of the item type

The file for the configuration in the screenshots above:

```json
{
  "version": 1,
  "folderMappings": [
    {
      "itemType": "Content",
      "folder": "Portal_Content/{project_title}"
    },
    {
      "itemType": "Content/Maps",
      "folder": "Portal_Maps/{project_title}"
    },
    {
      "itemType": "Mapservices",
      "folder": "Services/Mapservices/{service_server}/{service_folder}/{service_name}"
    },
    {
      "itemType": "Imageservices",
      "folder": "Services/Imageservices/{service_server}/{service_folder}/{service_name}"
    },
    {
      "itemType": "Locatorservices",
      "folder": "Services/Locator/{service_server}/{service_folder}/{service_name}"
    }
  ]
}
```
