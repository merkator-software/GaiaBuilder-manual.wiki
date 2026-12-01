Presets group together the GIS environments that can host a piece of content or a service in your DTAP. For example, a `BASE` preset could group the Base Deployment environments (DEV, TEST, ACC, PROD) where Webmaps, Webapps and Dashboards are published, while an `IMAGE` preset could group the federated Image Server environments where Image Services are published.

Wherever GaiaBuilder asks you to pick the environments a piece of content or a service should be deployed to, presets are offered alongside the individual environments. Picking a preset selects (or deselects) all the environments it contains in one go, which streamlines the selection and makes it less error prone than selecting or deselecting each environment individually.

## Example: Base deployment and Image Server
The diagram below shows the `BASE` and `IMAGE` example from above. Every DTAP stage has its own Base Deployment environment, a member of the `BASE` preset, and its own federated Image Server environment, a member of the `IMAGE` preset:

```mermaid
flowchart LR
    classDef presetBase fill:#DCEEFF,stroke:#2b6cb0,stroke-width:1px
    classDef presetImage fill:#FFF1DC,stroke:#c05621,stroke-width:1px

    subgraph DEV["DEV"]
        direction TB
        DEV_BASE["Base Deployment<br/>Preset: BASE"]:::presetBase
        DEV_IMG["Image Server<br/>Preset: IMAGE"]:::presetImage
    end

    subgraph TEST["TEST"]
        direction TB
        TEST_BASE["Base Deployment<br/>Preset: BASE"]:::presetBase
        TEST_IMG["Image Server<br/>Preset: IMAGE"]:::presetImage
    end

    subgraph ACC["ACC"]
        direction TB
        ACC_BASE["Base Deployment<br/>Preset: BASE"]:::presetBase
        ACC_IMG["Image Server<br/>Preset: IMAGE"]:::presetImage
    end

    subgraph PROD["PROD"]
        direction TB
        PROD_BASE["Base Deployment<br/>Preset: BASE"]:::presetBase
        PROD_IMG["Image Server<br/>Preset: IMAGE"]:::presetImage
    end

    DEV ~~~ TEST ~~~ ACC ~~~ PROD
```

Selecting the `BASE` preset when publishing a Webmap selects the Base Deployment environment of every stage. Selecting the `IMAGE` preset when publishing an Image Service selects the Image Server environment of every stage instead.

## Example: one environment serving multiple roles
Presets also help when the same physical environment serves multiple roles in some DTAP stages but not in others. This is common when a smaller stage is not yet split into dedicated environments. In the example below there are three presets, `BASE`, `UN VIEW` (Utility Network View) and `UN EDIT` (Utility Network Edit):
- In DEV there is only one environment, the Base Deployment, which is a member of all three presets
- In TEST the Base Deployment is only a member of the `BASE` preset, and a separate federated Utility Network environment is a member of both the `UN VIEW` and `UN EDIT` presets
- In ACC and PROD each role has its own dedicated environment: Base Deployment is a member of `BASE`, a federated Utility Network View server is a member of `UN VIEW` and a federated Utility Network Edit server is a member of `UN EDIT`

```mermaid
flowchart LR
    classDef envBase fill:#DCEEFF,stroke:#2b6cb0,stroke-width:1px
    classDef envUN fill:#E6FFE6,stroke:#2f855a,stroke-width:1px

    subgraph DEV["DEV"]
        direction TB
        DEV_BASE["Base Deployment<br/>Presets: BASE, UN VIEW, UN EDIT"]:::envBase
    end

    subgraph TEST["TEST"]
        direction TB
        TEST_BASE["Base Deployment<br/>Preset: BASE"]:::envBase
        TEST_UN["Federated Utility Network<br/>Presets: UN VIEW, UN EDIT"]:::envUN
    end

    subgraph ACC["ACC"]
        direction TB
        ACC_BASE["Base Deployment<br/>Preset: BASE"]:::envBase
        ACC_UN_VIEW["Federated Utility Network View<br/>Preset: UN VIEW"]:::envUN
        ACC_UN_EDIT["Federated Utility Network Edit<br/>Preset: UN EDIT"]:::envUN
    end

    subgraph PROD["PROD"]
        direction TB
        PROD_BASE["Base Deployment<br/>Preset: BASE"]:::envBase
        PROD_UN_VIEW["Federated Utility Network View<br/>Preset: UN VIEW"]:::envUN
        PROD_UN_EDIT["Federated Utility Network Edit<br/>Preset: UN EDIT"]:::envUN
    end

    DEV ~~~ TEST ~~~ ACC ~~~ PROD
```

Regardless of how many physical environments back a preset in a given stage, selecting the `UN EDIT` preset always selects the right environment(s) for Utility Network Edit content in every stage, without the user needing to know which stages share an environment and which don't.

Presets are part of the GaiaBuilder Content Publishing Toolbox. Before you can create a preset for the first time, run [Upgrade Environment Registry](Upgrade-Environment-Registry) once on the Portal to upgrade the existing environment registry to support presets.

Presets are managed with four tools:
- [Add Preset](Add-Preset) creates a new, empty preset
- [Add Environment to Preset](Add-Environment-to-Preset) adds one environment to an existing preset
- [Delete Environment from Preset](Delete-Environment-from-Preset) removes one environment from a preset
- [Delete Preset](Delete-Preset) removes a preset entirely

A preset can only contain environments that are already registered, so run [Add Environment](Add-Environment) for every environment you want to add to a preset before configuring the preset.

## Preset properties
- Preset Name: the unique identifier of the preset, this name should not contain any space or special character
- Preset Alias: the name shown to users wherever the preset can be selected, this can contain spaces
- Preset Description: explanatory text for the preset
- Preset Order: a number used to sort the presets wherever they are displayed
- Filter: the types of items the preset is used for, see [Filter](#filter) below

## Filter
_Available from GaiaBuilder 3.16._

The filter decides in which wizards a preset is offered. A wizard only shows the presets whose filter includes the type of item that wizard creates. For example, a preset with only Content checked is offered when you create a content project, but not in the [Import Mapservice Wizard](Import-Mapservice-Wizard), which only shows presets with Map services checked.

Filter | Preset is offered when you work with
--- | ---
Configuration | Portal configurations
Content | content projects
Map services | map services, in the [Import Mapservice Wizard](Import-Mapservice-Wizard)
Image services | image services, in the [Import Imageservice Wizard](Import-Imageservice-Wizard)
Hosted services | hosted feature services, in the [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard)
GP services | geoprocessing services

Use the filter to keep the preset list in each wizard short and relevant. In the [Base deployment and Image Server](#example-base-deployment-and-image-server) example above, you would check Content, Map services and Hosted services for the `BASE` preset and only Image services for the `IMAGE` preset, so the `IMAGE` preset isn't offered when you create a content project.

The filter is stored as a blocklist: GaiaBuilder saves the types that are unchecked. Presets created before GaiaBuilder 3.16 have no blocked types, so they continue to be offered in every wizard until you change their filter.
