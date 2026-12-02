# GaiaBuilder Settings
The GaiaBuilder Add-In contains a settings menu where you can configure your GaiaBuilder preferences.

In ArcGIS Pro, go to Settings -> Options -> GaiaBuilder

![images/GaiaBuilder-settings.png](images/GaiaBuilder-settings.png)

## General Settings
* Enable database check on Export map to JSON: when enabled, [Export To JSON](Export-To-JSON) checks the map's database connections against ArcGIS Enterprise before exporting

## Import Wizard Defaults
These defaults are used by the [Import Mapservice Wizard](Import-Mapservice-Wizard), the [Import Imageservice Wizard](Import-Imageservice-Wizard), the [Import Hosted Featureservice Wizard](Import-Hosted-Featureservice-Wizard) and by [Import Mapservice to JSON](Import-Mapservice-to-JSON) when no [Preset](Presets) overrides them.
* Item ID Behavior: how the `sourceitemid` of a new Mapservice is determined, for example "MD5 Hash from URL Path" generates the ItemID as a hash of the URL subfolder, so the same service gets the same ItemID across every environment it's published to
* Import layer configuration: when enabled, layer configurations (such as popups, labels and symbology authored in Portal) are downloaded from Portal along with the Mapservice
* Apply layer metadata from database to portal: when enabled, layer metadata from the Enterprise Geodatabase is applied to the Portal item

## GIT Settings

### GIT User settings
The GIT user settings show the configured GIT user name and email. When it's not set you'll see a warning. Enter the GIT Username and GIT User email and click 'Set GIT User' to configure the global git settings.
This function is an alternative to:
`git config --global user.name "FIRST_NAME LAST_NAME"`
`git config --global user.email "MY_NAME@example.com`

### GIT Environment settings
* Repository branch name: a default branch name GaiaBuilder to be checked out. When a different branch name is checked out, a warning will pop up.
* Enable warnings on path with space: you will get a warning when a file path contains a space, because paths with a space in the name can cause problems with a GIT diff
* Enable warnings for non-GIT-directories when loading/importing files: You will get a warning the file location you're trying to open is not a GIT repository and no GIT functions will be executed
* Enable warnings for non-GIT-directories when saving/exporting files: You will get a warning the file location you're trying to save is not a GIT repository and no GIT functions will be executed
* Enable all GIT toast notifications: The GIT execution will show as toast notifications when enabled
* GIT External Tool Path: the file location of your favorite GIT tool (VS Code, Source Tree, Github), when configured you can start your tool and open the GIT repo there

### GIT Commands settings
These settings build on each other: Pull requires Fetch to be enabled, Commit requires Pull, and Push requires Commit.
* GIT Fetch from remote: when enabled, GaiaBuilder will execute a GIT fetch on the repository
* GIT Pull (AutoPull) from remote: when enabled, GaiaBuilder will execute a GIT Pull, requires GIT Fetch from remote
    * Ask before GIT Pull: when enabled you'll get a popup first to confirm the GIT pull, AutoPull by default when disabled
* GIT Commit local: when enabled, GaiaBuilder will show a GIT Commit window to commit any modified files, requires GIT Pull
    * GIT Pull before Commit & Push: when enabled, GaiaBuilder executes a GIT Pull before it commits and pushes your changes, so your commit is based on the latest changes from the remote. Requires GIT Commit local
* GIT Push to remote: when enabled, GaiaBuilder will push the new commit to the remote, requires GIT Commit local
* Enable GaiaBuilder actions: when enabled, GaiaBuilder shows the [Actions](Actions) of the repository after a GIT push

