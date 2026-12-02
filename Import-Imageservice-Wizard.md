_Available from GaiaBuilder 3.16._

The Import Imageservice Wizard provides a streamlined experience to configure an existing image service on ArcGIS Server and Portal for ArcGIS for deployment in your DTAP, in a single flow. It reads the image service from your active Portal, and creates the JSON configuration files, including the path to the imagery the service is built from.

Unlike the [Import Mapservice Wizard](Import-Mapservice-Wizard), this wizard doesn't export an active map: image services aren't built from a map document. Instead, you enter the path to the imagery file or the mosaic dataset the service is built from.

When [presets](Presets) are configured, the wizard lets you pick a preset to select the target environments in one go. When no presets are configured, the wizard defaults to all registered environments. When the repository has a [folder configuration](Folder-Configuration), the generated files are saved in the folder configured for Imageservices.

# Usage
Click the arrow under Import Mapservice Wizard in the GaiaBuilder Map to JSON group on the GaiaBuilder tab of the ribbon, and choose Import Imageservice Wizard

![images/AddInToolbar.png](images/AddInToolbar.png)

The wizard opens and walks through the following steps:

1. **Working Directory**: Choose or create the folder where all generated files will be saved. Select the root of a Git repository, or a folder on the configured path (for example Imageservices), to place the files in the folder from the repository's [folder configuration](Folder-Configuration). If this folder is part of a Git repository, GaiaBuilder will fetch and pull the latest changes automatically.

![images/imageservice-wizard-1.png](images/imageservice-wizard-1.png)

2. **Image Service**: Items are read directly from your active Portal. Filter and select the image service to use as the input. The service URL, item type and owner of the selected item are shown below its name, which helps to tell apart services with the same name. The selected service's name will be suggested as the default file name in the next step.

![images/imageservice-wizard-2.png](images/imageservice-wizard-2.png)

3. **Service Name & Files**: This name is used for every file GaiaBuilder generates and is pre-filled from the URL of the selected service, edit it if needed. When the repository has a folder configuration, the wizard shows the folder configured for Imageservices and the resulting Output Folder. The files to be generated (the \*.aprx.json main configuration file, the \*.server.json and the layer data JSON) are listed below it.

![images/imageservice-wizard-3.png](images/imageservice-wizard-3.png)

4. **Data Source**: Enter the Data Source Path: the path to the imagery file or the mosaic dataset this service is built from. This can be an imagery file or folder path, or a raster dataset inside a file geodatabase, for example `C:\Data\Imagery.gdb\MosaicDataset`.

![images/imageservice-wizard-4.png](images/imageservice-wizard-4.png)

5. **Target Environments**: Pick a Preset from the dropdown to select its environments (only presets with Image services checked in their [filter](Presets#filter) are listed), or leave it on the default to select every registered environment. Then pick the Source Environment the active portal corresponds to, and select one or more target environments to publish to. The ItemID behavior and Import layer config defaults in use are shown above the dropdowns, manage these in [GaiaBuilder Settings](GaiaBuilder-Settings).

![images/imageservice-wizard-5.png](images/imageservice-wizard-5.png)

6. **Import Summary**: Review the working directory, image service and its number of extensions, output document, data source, presets in use, source and target environments before running the import. The Python toolbox will use exactly these settings.

![images/imageservice-wizard-6.png](images/imageservice-wizard-6.png)

Once every step is completed, click Run Import. The GP Messages window shows the result of the import.

When GIT Commit local is enabled in [GaiaBuilder Settings](GaiaBuilder-Settings), the GIT Commit window is presented after the import completes so you can commit the generated files. When GIT Push to remote is also enabled, the same window also lets you push the commit to the remote.
