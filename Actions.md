# Actions
_Available from GaiaBuilder 3.16._

Actions are follow-up links that GaiaBuilder shows after it has committed and pushed your changes to GIT. Use them to point users to the next step in your deployment process, for example starting a build pipeline in Jenkins or Azure DevOps, opening a pull request page, or opening the Portal.

The actions are stored per GIT repository, in the file `.gaiabuilder/.actions.json` in the root of the repository. Because the file is part of the repository, everyone who works in that repository gets the same actions.

## Requirements
* GIT Push to remote is enabled in the [GIT command settings](GaiaBuilder-Settings#git-command-settings). Push requires GIT Commit local, GIT Pull and GIT Fetch from remote to be enabled as well
* Enable GIT complete actions is enabled in the [GaiaBuilder Settings](GaiaBuilder-Settings#git-environment-settings)
* The repository contains a `.gaiabuilder/.actions.json` file with at least one action

## Enable Actions
1. In ArcGIS Pro, go to Settings -> Options -> GaiaBuilder
2. Under GIT Environment settings, check Enable GIT complete actions
3. Click OK

This setting is stored per user, so every user who wants to see the actions has to enable it.

## Manage the actions
Use the Manage Actions tool to create or edit the actions file of a repository.

1. Open the Geoprocessing Pane
2. Open the GaiaBuilder Content Publishing Toolbox
3. Open the Repository configuration folder and open Manage Actions

![images/Repo-Management.png](images/Repo-Management.png)

4. Fill in the parameters:
    - Repository Folder: any folder inside the GIT repository. When the repository already has an actions file, its actions are loaded into the Actions table
    - Actions: one row per action
        - Name: the text of the link shown to the user. Each name must be unique
        - URL: the web page that opens when the user clicks the link. The URL must start with `http://` or `https://`. URLs are fixed text; placeholders, such as the branch or environment name, aren't supported

    ![images/Repo-Actions-Config.png](images/Repo-Actions-Config.png)

5. Click Run to save the actions. When the repository has no actions file yet, the `.gaiabuilder` folder and the `.actions.json` file are created
6. Commit and push the `.gaiabuilder/.actions.json` file, so the other users of the repository get the actions as well

To remove an action, delete its row from the table and click Run again.

## Using the actions
After GaiaBuilder has committed and pushed your changes from the GIT Commit window, the GaiaBuilder Actions window opens with the text "Changes are committed. Follow-up actions:" and a link for each action.

![images/Repo-Actions-Popup.png](images/Repo-Actions-Popup.png)

* Click a link to open its URL in your default browser. Hover over a link to see the URL
* Click Close to close the window

The window only opens after a push to the remote. It doesn't open when:
* GIT Push to remote is disabled, or the changes are only committed locally
* Enable GIT complete actions is disabled
* The repository has no `.gaiabuilder/.actions.json` file
* The actions file contains no valid actions. Actions without a name, or with a URL that doesn't start with `http://` or `https://`, are skipped

When the actions file isn't valid JSON, GaiaBuilder shows a warning with the reason instead of the actions.

## Actions file reference
You can also create or edit `.gaiabuilder/.actions.json` by hand. The file contains a list of actions, each with a `name` and a `url`:

```json
{
  "actions": [
    {
      "name": "Start the Jenkins build",
      "url": "https://jenkins.example.com/job/gaiabuilder-deploy/build"
    },
    {
      "name": "Open the Portal",
      "url": "https://portal.example.com/portal/home"
    }
  ]
}
```

The actions are shown in the order of the file.
