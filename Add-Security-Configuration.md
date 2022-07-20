This tools adds the Security Info to an existing JSON configuration file.

![images/AddSecurityInfoUI.png](images/AddSecurityInfoUI.png)
* Select json configuration file: navigate to the JSON file where the security settings will be added
* Everyone: makes the Mapservice available to everyone without logging in
* Organization: makes the Mapservice available to users of ArcGIS Enterprise or logged in users
* Servers and Groups: Select the Environment from the dropdown and enter the groupname in the second box. When using Integrated Windows Authentication, add the domain of this group [ domain/group ]
* Append: append the group to the existing list of groups. Unchecked will overwrite the exsting group configuration
* Active Directory: Check this when the ArcGIS Server is standalone and configured with Integrated Windows Authentication
