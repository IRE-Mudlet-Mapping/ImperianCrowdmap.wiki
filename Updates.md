This page will document the workflow of getting crowdmap updates to the users. Since it is a crowdsourced map, the workflow aims to be as low tech as possible to include people of many backgrounds.

If you know what you are doing, you can certainly propose changes to the crowdmap in different ways than described here, but this is the only way you will get support uploading your changes.

## Prerequisites

Not much is needed to upload a changed map to use for everyone. You will need:
- a browser (You have one, because you can look at this page)
- a changed map (This is what you want to upload, of course)
- a github account (It's free and lets you collaborate with people in many things in addition to code)
- a fork of the croadmap repository (This is a server side copy in which you can do changes at your whim. The changes won't affect anyone until pulled into the main repository.)

You certainly have the first two. To get a Github account, simply sign up with the button at the top right:

![Sign up here](images/signup_button.png)

To create your fork, go to
https://github.com/IRE-Mudlet-Mapping/ImperianCrowdmap and click on the `Fork` button at the top right:

![Location of the fork button](images/fork_button.png)

Note the URL to your copy of the repository, we will need it later. It should
have the form of `https://github.com/<username>/ImperianCrowdmap` with `<username>` being replaced by your github user name.

After you have done this, you're ready to propose your update!


## Proposing changes to the Crowdmap

Proposing changes is done via something called `Pull Request`. Github uses that term for proposing that a maintainer pulls changes into a main repository. The Pull Request has those changes attached and the maintainer can check the changes for completeness, style and if they are within the scope of the project. All those things can be discussed within the Pull Request and changes can be made. When everybody is happy, the maintainer can `merge` the changes into the main repository, from which it propagates to other developers and into releases. A technical and more thorough explanation can be found at [the github help pages](https://help.github.com/articles/about-pull-requests/).


### Making Changes to the Crowdmap

There are three basic steps to making crowdmap changes:

1. Make sure you have added your name to the "Mapping Lock" page of this wiki. This will let other mappers know you will be making changes.

2. Ensure you have the latest version of the map. This can be done through the IRE mapping script by typing 'rl' in-game and then pressing the 'force map' link. This will download the latest crowdmap from github.

3. Finally, make the changes needed on the map. Here are a few resources for mapping:
* https://wiki.mudlet.org/w/IRE_mapping_script
* https://wiki.mudlet.org/w/Manual:Mapper_Functions


### Creating a Pull Request

This is probably the most important step as it uploads the changed map data to github. The easiest way to export the map after you have made changes is to use the command **map save all map**, this will save the map in your map folder of your Mudlet profile.

Upload only the **binary map file** named `map`. Do not upload the JSON map or explorer files: the shared Crowdmap Platform generates those automatically after merge.

After you have your map files, log into your github account (if you haven't done
so already) and go to
`https://github.com/<username>/ImperianCrowdmap/tree/development/Map` (`<username>` replaced by your github user name), which is a folder in your fork of the crowdmap repository.

Press the `Upload files` button right above the file listing:

![Location of the upload files button](images/upload_files.png)

There are three files that need to be uploaded/changed:

1. `Map/map`: the binary map file saved by Mudlet (use the file named `map`, not its JSON export).
2. `Map/changelog.txt`: add a short description of the change.
3. `Map/version.txt`: increase the existing number by exactly one.

Once you have completed these three changes, commit them in your fork and open a pull request targeting the upstream `development` branch. Automated checks validate the map and provide textual and visual diffs. After maintainer review and merge, the map, generated JSON exports, and explorer are published automatically.

The current [contribution instructions](https://github.com/IRE-Mudlet-Mapping/ImperianCrowdmap/blob/development/CONTRIBUTING.md) are maintained alongside the repository.

![Create new branch ticked](images/commit_changes.png)
