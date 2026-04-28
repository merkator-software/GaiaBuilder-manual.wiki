# GaiaBuilder Settings
The GaiaBuilder Add-In contains a settings menu where you can configure your GaiaBuilder preferences.

In ArcGIS Pro, go to Settings -> Options -> GaiaBuilder

<img width="795" height="566" alt="afbeelding" src="https://github.com/user-attachments/assets/cfd08d86-ca60-4af9-9806-e1ca853f44c7" />

## GIT Settings

### GIT User settings
The GIT user settings show the configured GIT user name and email. When it's not set you'll see a warning. Enter the GIT Username and GIT User email and click 'Set GIT User' to configure the global git settings.
This function is an alternative to:
`git config --global user.name "FIRST_NAME LAST_NAME"`
`git config --global user.email "MY_NAME@example.com`

## GIT Environment settings
* Repository branch name: a default branch name GaiaBuilder to be checked out. When a different branch name is checked out, a warning will pop up.
* Enable warnings for non-GIT-directories when loading/importing files: You will get a warning the file location you're trying to open is not a GIT repository and no GIT functions will be executed
* Enable warnings for non-GIT-directories when saving/exporting files: You will get a warning the file location you're trying to save is not a GIT repository and no GIT functions will be executed
* Enable all GIT notifications: The GIT execution will show as toast notifications when enabled
* GIT External Tool Path: the file location of your favorite GIT tool (VS Code, Source Tree, Github), when configured you can start your tool and open the GIT repo there

## GIT command settings
* GIT Fetch from remote: when enabled, GaiaBuilder will execute a GIT fetch on the repository
* GIT Pull (Autopill) from Remote: when enabled, GaiaBuilder will execute a GIT Pull
* Ask before GIT Pull: when enabled you'll get a popup first to confirm the GIT pull
* GIT Commit local: when enabled, GaiaBuilder will show a GIT Commit window to commit any modified files
* GIT Push to remote: when enabled, GaiaBuilder will push the new commit to the remote

