Modify Portal Configuration opens the deploy configuration JSON file of an existing [Portal Configuration](Portal-Configuration) and lets you change which Groups and Organizational Settings it includes, and which environments it targets.

## Modify a Portal Configuration
Open ArcGIS Pro, open a project and navigate to the Add-In Section of the Ribbon. Click Modify Portal Configuration in the GaiaBuilder Portal Configuration group

![images/AddInToolbar.png](images/AddInToolbar.png)

1. Select the JSON file location of the existing Portal Configuration
2. Expand **Groups** and **Organizational Settings** to change the selection, the same way as described in [Create New Portal Configuration](Create-New-Portal-Configuration)
3. **Environments**: optionally select a [Preset](Presets) to quickly select its environments (only presets with Configuration checked in their [filter](Presets#filter) are listed), then check the environments to include in the Environment table
4. Select the source environment from the dropdown menu
5. Advanced options: Remove folder content, Rewrite ItemID's, the same way as described in [Create New Portal Configuration](Create-New-Portal-Configuration)
6. Click Modify Portal Configuration to save the changes to the deploy configuration JSON file

![images/Create-Portal-config-org-modify.png](images/Create-Portal-config-org-modify.png)

Run [Update Portal Configuration](Update-Portal-Configuration) afterwards to download the latest values for the configured items from your Portal.
