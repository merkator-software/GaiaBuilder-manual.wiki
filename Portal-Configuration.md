Portal Configuration lets GaiaBuilder capture the administrative configuration of ArcGIS Enterprise Portal or ArcGIS Online, store it in Git next to your other deploy configurations, and apply it to your DTAP environments through the same pipelines that deploy your content and services. This covers Groups and Organizational Settings: the organization profile, theme, homepage and resources, gallery, map and scene defaults, item settings, webhooks, utility services, member roles, security and new member defaults.

## Why version Portal configuration instead of configuring it manually
Portal and ArcGIS Online administration is spread across many settings pages, and a DTAP typically means repeating every change by hand on Development, Test, Acceptance and Production. Doing this manually has the same downsides as manually publishing services or content:
* **Consistency**: the exact same configuration is applied to every environment. There's no risk of forgetting a checkbox on Acceptance that was set on Test, which is an easy mistake to make across the many tabs of the Organizational Settings
* **Traceability**: Git records who changed a setting, when and why, something the Portal UI doesn't give you
* **Review before deploy**: configuration changes can be reviewed, for example in a pull request, before they are applied to Acceptance or Production
* **Disaster recovery**: a Portal or ArcGIS Online organization can be rebuilt from Git instead of having to manually reconstruct groups, webhooks and settings from memory or outdated documentation
* **Faster environment setup**: a new Test or Acceptance environment can be brought up to date with a pipeline run instead of a long manual configuration checklist
* **Rollback**: a configuration change that causes problems can be reverted with Git, the same way as any other code change

## Tools
The Portal Configuration tools are in the GaiaBuilder Portal Configuration group on the GaiaBuilder tab of the ribbon in ArcGIS Pro:
* [Create New Portal Configuration](Create-New-Portal-Configuration) captures the current Groups and Organizational Settings from the active Portal into a new deploy configuration
* [Modify Portal Configuration](Modify-Portal-Configuration) changes which Groups and Organizational Settings are included in an existing configuration, and which environments it targets
* [Update Portal Configuration](Update-Portal-Configuration) refreshes the files of an existing configuration with the latest values from the active Portal

The configuration is deployed with [ConfigurePortalTool](ConfigurePortalTool) from your build pipeline. See the [PortalConfig JSON Configuration Reference](PortalConfig-JSON-configuration) for the structure of the generated files.

ArcGIS Online Utility Services are configured as Proxy Items in your Portal rather than through Organizational Settings. Use a [Content Project](Create-New-Content-Project) with a Service Proxy Item for each of them instead.
