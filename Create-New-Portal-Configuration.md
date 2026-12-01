This tool captures Groups and Organizational Settings from the active Portal into a new [Portal Configuration](Portal-Configuration) deploy configuration. The tree structure of Groups and Organizational Settings mirrors the layout of the Organization Settings page in Portal itself, so a setting's place in the tree corresponds to the tab and section you'd find it under in the Portal UI.

It's generally a good idea to create multiple, smaller Portal Configurations instead of one configuration with everything, for example a separate configuration per set of related Groups. This keeps configurations focused and avoids unrelated changes ending up in the same commit or deploy. There are exceptions though: combine a setting with the Groups it references into a single configuration whenever that setting depends on those Groups, for example the Home page and Resources (a Featured Group or a group used in the Gallery), the Basemap gallery, Configurable apps, Web styles or Analysis layers groups under Map and Scene, the Featured Groups under Groups, or the default Groups under New Member Defaults. Deploying a setting without the Groups it references already present can leave it referencing Groups that don't exist yet on the target Portal.

## Create a Portal Configuration
Open ArcGIS Pro, open a project and navigate to the Add-In Section of the Ribbon. Click Create New Portal Configuration in the GaiaBuilder Portal Configuration group

![images/AddInToolbar.png](images/AddInToolbar.png)

1. **Groups**: filter and check one or more Groups to include in the configuration

![images/Create-Portal-config-groups.png](images/Create-Portal-config-groups.png)

2. **Organizational Settings**: expand the tree and check the settings to include

![images/Create-Portal-config-org.png](images/Create-Portal-config-org.png)

    - **General**:
        - Organization Profile: Name, Summary
        - Contact Link, Shared Theme, Logo, Navigation bar
        - Organization Defaults: Language, Number and Date format

        ⚠️ Contact Link, Shared Theme, Logo, Navigation Bar, Search using related terms and Username format are stored as a single underlying Portal property. Checking one of them includes, and when deployed overwrites, all of them together

![images/Create-Portal-config-org-profile.png](images/Create-Portal-config-org-profile.png)

    - **Home page and Resources** and **Gallery** (Show in gallery: Group)

![images/Create-Portal-config-org-resources-gallery.png](images/Create-Portal-config-org-resources-gallery.png)

    - **Map and Scene**: Basemap gallery for maps and scenes (2D Group, 3D Group), Map and scene defaults (Default basemap for maps, Default 3D basemap for scenes, Default extent, Default units), Configurable apps (Group), Web styles (2D web style group, 2D sketch web style group, 3D web style group), Analysis layers (Group)

![images/Create-Portal-config-org-map-scene.png](images/Create-Portal-config-org-map-scene.png)

    - **Items**: Comments, Metadata, Organization categories, Search using related terms

![images/Create-Portal-config-org-items.png](images/Create-Portal-config-org-items.png)

    - **Groups**: Featured Groups, Configurable Apps

![images/Create-Portal-config-org-groups.png](images/Create-Portal-config-org-groups.png)

    - **Webhooks**: Global Settings (Notification Attempts, Notification Elapsed Time, Notification Timeout), then filter and check the individual webhooks to include, or use Select All

![images/Create-Portal-config-org-webhooks.png](images/Create-Portal-config-org-webhooks.png)

    - **Utility Services**: Printing (Service & Templates, Layout template group), Geometry, GeoEnrichment, Hydrology, Orthomapping Elevation, Elevation, Directions and Routing, Cached Elevation Image Service, Symbols, Geocoding

![images/Create-Portal-config-org-utility.png](images/Create-Portal-config-org-utility.png)

    - **ArcGIS Online**: informational only. ArcGIS Online services are configured as Proxy Items in your Portal, create a [Content Project](Create-New-Content-Project) with a Service Proxy Item for each one to deploy these Utility Services to your target Portals instead

![images/Create-Portal-config-org-agol.png](images/Create-Portal-config-org-agol.png)

    - **Member Roles**: the current version always includes all member roles, there is no option to select a subset
    - **New Member Defaults**: User type and role, Add-on licenses, Groups, Credits (ArcGIS Online only), Esri access (ArcGIS Online only), Username format (see the shared Portal property note above)
    - **Security** (Security Info) covers:
        - Policies: password complexity, expiration and account lockout rules for built-in accounts
        - Access notice: a terms-and-conditions style notice shown to members after sign-in, or to all visitors before they can access the site
        - Information banner: a banner shown across the portal pages, for example to announce maintenance or display a classification label
        - Trusted servers: the servers that receive the portal credentials for CORS requests, used to secure feature and OGC services
        - Allow origins: the domains allowed to make cross-origin (CORS) requests to the ArcGIS REST API
        - Portal access: the federated portals members can access using their organization login
        - Apps and blocked apps: the external apps approved to access the organization without a permission prompt, and the Esri apps blocked from use
        - Email settings: the SMTP server used to send notification emails, such as password resets, license expiration and item comments

![images/Create-Portal-config-org-member-security.png](images/Create-Portal-config-org-member-security.png)

3. **Environments**: optionally select a [Preset](Presets) to quickly select its environments (only presets with Configuration checked in their [filter](Presets#filter) are listed), then check the environments to include in the Environment table
4. Select the source environment from the dropdown menu
5. Advanced options:
    - Remove folder content: when enabled, clears the configuration's output folder before writing the newly selected configuration files
    - Rewrite ItemID's: configure the Rewrite Item ID's, these will be updated using the GaiaBuilder Item Registry
6. Click Create Portal Configuration

Next steps:
1. [Commit the configuration to a GIT repository](https://github.com/merkator-software/gispro-python-deploy-manual/wiki/)
2. Deploy the configuration to Test, Acceptance or Production with [ConfigurePortalTool](ConfigurePortalTool)

Use [Modify Portal Configuration](Modify-Portal-Configuration) afterwards to change the Groups, Organizational Settings or environments of an existing configuration.
