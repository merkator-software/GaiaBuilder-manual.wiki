Upload Content deploys the content to the DTAP Environment of your choice. In this process, the URLs and ItemIDs of all the content items in your project are matched to the URLs and ItemIDs in your selected environment when the content has been published before or registed with the GaiaBuilderItemRegistry when it's deployed for the first time. In addition, text rewrite rules from deploy configuration file are applied to all items. The content and log files are saved to a subdirectory of the deploy configuration file location, allowing you to review the deploy process.
1. Verify that you are logged in to the target Portal
2. Click Upload Content and select the deploy configuration file from the file browser
3. Select the target environment to upload the content to and click Upload
4. Wait until the deploy process is complete. You can review the Geoprocessing Task log from ArcGIS Pro or from the LOG folder in you project folder

![images/update_content.png](images/update_content.png)

![images/upload_content.png](images/upload_content.png)

![images/upload_finished.png](images/upload_finished.png)



