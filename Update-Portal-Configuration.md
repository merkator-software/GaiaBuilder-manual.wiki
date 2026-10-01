Update Portal Configuration uses an existing [Portal Configuration](Portal-Configuration) deploy configuration file to download the latest values from your Portal.

1. Verify you are logged in to the same Portal which was used to create the Portal Configuration
2. Click Update Portal Configuration in the GaiaBuilder Portal Configuration group of the ribbon and select the deploy configuration file from the file browser
3. The configured Groups and Organizational Settings will be downloaded from the Portal and the existing files on disk will be overwritten

![images/AddInToolbar.png](images/AddInToolbar.png)

Next steps:
1. Commit the changes to your GIT repository if you're using GIT Version control
2. Deploy the configuration to Test, Acceptance or Production with [ConfigurePortalTool](ConfigurePortalTool)
