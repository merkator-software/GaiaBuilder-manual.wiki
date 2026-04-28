# PortalConfig JSON configuration
The PortalConfig  configuration file contains the instructions for GaiaBuilder on how to configure Portal Resources, Portal Roles and Portal Groups

The example below has been generated for Portal Resources, this will download global Portal Resource files, such as logo images and the Portal Homepage

```yaml 
{
    "action": "configurePortal",
    "portalresources": {
        "config": "portalresources.json",
        "itemIdRewrites": [],
        "rewrites": {
            "arcgis": "https://demo-dev.gaiabuilder.com/arcgis/"
        }
    },
    "servers": {
        "DEV": {
            "rewrites": {
                "arcgis": "https://demo-dev.gaiabuilder.com/arcgis/"
            }
        },
        "PRD": {
            "rewrites": {
                "arcgis": "https://demo.gaiabuilder.com/arcgis/"
            }
        }
    },
    "sourcePortal": "https://demo-dev.gaiabuilder.com/portal/"
}
```

The example below has been generated for Portal Roles, this will download Portal Roles configurationg into the roles subdirectory. The roles list will be filled when the CLI downloads all thje roles, right now there is no option to download a subset of the roles

```yaml 
{
    "action": "configurePortal",
    "roles": [
    ],
    "servers": {
        "DEV": {
            "rewrites": {
                "arcgis": "https://demo-dev.gaiabuilder.com/arcgis/"
            }
        },
        "PRD": {
            "rewrites": {
                "arcgis": "https://demo.gaiabuilder.com/arcgis/"
            }
        }
    },
    "sourcePortal": "https://demo-dev.gaiabuilder.com/portal/"
}
```



The example below has been generated for Portal Groups, this will download Portal Grou configurationg into the subdirectories for each group. 
```yaml 
{
    "action": "configurePortal",
    "groups": [
        {
            "groupConfig": "fbf0369ce2c84c3bad540496e1b6766f.json",
            "groupId": "fbf0369ce2c84c3bad540496e1b6766f",
            "itemIdRewrites": [],
            "name": "Demo Group --DEV--",
            "rewrites": {
                "arcgis": "https://demo-dev.gaiabuilder.com/arcgis/",
                "name": "Demo Group --DEV--"
            },
            "sourceUrl": "https://demo-dev.gaiabuilder.com/portal/home/group.html?id=fbf0369ce2c84c3bad540496e1b6766f",
            "thumbnail": "thumbnail1641565755289.png"
        }
    ],
    "servers": {
        "DEV": {
            "rewrites": {
                "arcgis": "https://demo-dev.gaiabuilder.com/arcgis/",
                "name": "Demo Group --DEV--"
            }
        },
        "PRD": {
            "rewrites": {
                "arcgis": "https://demo.gaiabuilder.com/arcgis/",
                "name": "Demo Group --PRD--"
            }
        }
    },
    "sourcePortal": "https://demo-dev.gaiabuilder.com/portal/"
}
```

## Global settings
The global settings apply to all servers or DTAP Environments. A DTAP Environment setting overrules a global setting.

Key | Type| Values | Description
--- | --- | --- | --- 
action | string | "configurePortal" | Required, must be configurePortal to apply the config
sourcePortal | string |  | The URL of the Portal where the configuration originated from


## Servers
Key | Type | Values | Description
--- | --- | --- | ---
rewrites  | json dictionary {string:string} | {"key: "value", "secondkey": "secondvalue} | Rewrite inputs. The Deploy script will search and replace the input values with the environment values using key mapping. All keys listed in this object should be present in the Environment keys


## Items
The items can be a combination of groups, roles or the portalresources object
Key | Type| Values | Description
--- | --- | --- | --- 
groups | list | json | Optional list of groups to import or configure
roles | list | json | Optional list of roles to import or configure
portalresources | object |  | Optional JSON for the resource configuration

## Groups
list should contain objects with config, id and name
Key | Type| Values | Description
--- | --- | --- | --- 
groupConfig | string | | Required, the filename where the groupConfig is stored
groupId | string | | Required, the groupid
itemIdRewrites | list of string | | Required,  list of itemid \ groupid rewrites, can be an empty list
name | string | | Required, the name of the Group in the portal
rewrites | json dictionary {string:string} | {"key: "value", "secondkey": "secondvalue} | Rewrite inputs. The Deploy script will search and replace the input values with the environment values using key mapping. All keys listed in this object should be present in the Environment keys
sourceUrl | string | | Required, the url of the group
thumbnail | string | | Required, the filename where the group thumbnail is stored

## Roles
list should contain objects with config, id and name
Key | Type| Values | Description
--- | --- | --- | --- 
 config | string | | Required, the filename where the roleconfig is stored
 id | string | | Required, the roleid
 name | string | | Required, the name of the Role in the portal


## Portalresources
Key | Type| Values | Description
--- | --- | --- | --- 
config | string| | Required, filename where the resourceconfig can be found "portalresources.json",
itemIdRewrites | list of string | | Required,  list of itemid \ groupid rewrites, can be an empty list
rewrites | json dictionary {string:string} | {"key: "value", "secondkey": "secondvalue} | Rewrite inputs. The Deploy script will search and replace the input values with the environment values using key mapping. All keys listed in this object should be present in the Environment keys