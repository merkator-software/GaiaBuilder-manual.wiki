With the release of GaiaBuilder version 3.14.0, a significant structural change has been implemented: the GaiaBuilder Content and Advanced Add-ins have been merged into a single unified package. This consolidation simplifies installation and maintenance but requires specific steps during the upgrade process to ensure proper functionality.

## When do I need to do these steps?
* Is your current version of GaiaBuilder 3.13.1 or lower?
* Are you upgrading to GaiaBuilder 3.14.0 or higher?
When you answer both questions with Yes, you should do the procedure outlined below.

When your current version is 3.14.0 or higher and you are already using the unified Add-In, you can perform a regular upgrade: doubleclick the new Add-In to install, Open ArcGIS Pro and verify the latest version has been installed

## Upgrade steps
1. Open ArcGIS Pro
2. Deinstall the old GaiaBuilder Content Add-in and GaiaBuilder Advanced Add-in
    1. Navigate to the Add-In Manager (typically under Project > Add-Ins)
    2. Locate and remove the following:
    GaiaBuilder Content Add-In
    GaiaBuilder Advanced Add-In
<img width="1055" height="244" alt="afbeelding" src="https://github.com/user-attachments/assets/352fa563-2a46-4f0a-84aa-d16c48b989bd" />

    3. Confirm removal and close ArcGIS Pro again
3. Install GaiaBuilder 3.14.0 or higher using GaiaBuilder3.ProAddIn.esriAddinX
4. Open ArcGIS Pro and verify there is one unified ArcGIS Pro Add-In for GaiaBuilder
<img width="1055" alt="afbeelding" src="https://github.com/user-attachments/assets/78b74b80-1399-449b-b8f8-3bf38f4d024b" />


## Upgrade steps when using a Shared Folder
1. Remove the old Add-Ins from the Shared folder
2. Add the new GaiaBuilder3.ProAddIn.esriAddinX to the Shared Folder
3. Open ArcGIS Pro and verify there is one unified ArcGIS Pro Add-In for GaiaBuilder

## Troubleshoot
When you still see the old Add-Ins in ArcGIS Pro:
1. Select the old Add-In in the ArcGIS Pro Add-In Manager
2. Take note of the File Location on Disk.
3. Close ArcGIS Pro
4. Navigate to the File Location using Windows File Explorer
5. Remove the old Add-In using Windows File Explorer
6. Open ArcGIS Pro and verify the old Add-Ins are removed



