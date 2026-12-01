This tool creates a new, empty [preset](Presets) on the current logged in Portal. Use [Add Environment to Preset](Add-Environment-to-Preset) afterwards to add the environments that belong to this preset.

This tool can only be run after you've run [Upgrade Environment Registry](Upgrade-Environment-Registry) once on this Portal, to upgrade the existing environment registry to support presets.

1. Select the ArcGIS Enterprise or ArcGIS Online Portal and Sign in to this Portal with Administative Privilege
2. Open the Geoprocessing Pane
3. Open the GaiaBuilder Content Publishing Toolbox

![images/ContentToolbox.png](images/ContentToolbox.png)

4. Open the Add Preset tool
    - Preset Name: enter a unique identifier for the preset, this name should not contain any space or special character
    - Preset Alias: enter the name that will be shown to users wherever the preset can be selected, this can contain spaces
    - Preset Description: enter explanatory text for the preset
    - Preset Order: enter a number to sort the presets wherever they are displayed
    - Filter (from GaiaBuilder 3.16): check the types of items the preset is used for: Configuration, Content, Map services, Image services, Hosted services and/or GP services. The wizards only offer the preset when its filter includes the type of item the wizard creates. Use Select All to check every type. See [Filter](Presets#filter) for details

![images/preset-add.png](images/preset-add.png)

5. Click Run to create the preset
6. Use [Add Environment to Preset](Add-Environment-to-Preset) to add the environments that belong to this preset
