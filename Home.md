# TaggedLibrary-Flow
TagggedLibrary-Flow is a Git Branching-model for Libraries that is focussed on packages like NuGet, Bower, etc.

## Why do I need TaggedLibrary-Flow?
That's up to you, I personally find that the centralized workflow or Git-Flow do not work for packages.

## How does it Work?
It's essentially very simple:
Just like Git-Flow the Master Branch gets no commit's it's just there for administrative purposes. The master is alsways equal to what package is currently latest.

### Starting a new Release
Because package repositories like NuGet work with versions and do not allow a single version to be uploaded again the TaggedLibrary-Flow only allows Release branches to be made and merged into the Master.
When starting a release you specify for example {Major}.{Minor}.{Patch}(*-{VersionTag})  *=optional.
After you've started the Release all the new branches have to be made from this Release and pulled back into this Release.

### Fixing Bugs and creating new Features
This is the same as any Branching-Model, except you always work from the Release branch.
You just create a Feature/Something or a BugFix/Something, you do your commit's and make a pull request back into the current Release branch. 

### Making the package/finishing the release
Because these package repositories are so dependent on versions you can use the Tag option from git to force this behavior out of the branching model.
To finish a release you merge the Release back into the model and you create a Tag on GitHub with the same version number. Now you are ready to pack and ship your library.
If you wan't you can even automate a build server to build the Tag branches and automatically NuPack or something like that.

After you're done with the release you might as well start a new one because you should only create and fix in Release branches anyway.

If all goes well your history should look somewhat like this:
***
* Create Release 1.1.0-Alpha
* Master
* Tag Release/1.0.0-Final on Github
* Merge Release/1.0.0-Final into-Final Master
	* Merge Feature/B into Release/1.0.0-Final (Pull Request)
		* Some BugFix on Feature/B
	* Merge Release/1.0.0-Final into Feature/B
	* Merge Feature/A into Release/1.0.0-Final (Pull Request)
		* Some Bugfix on Feature/A
		* Some Feature on Feature/B
	* Create Feature/B
	* Create Feature/A
* Create Release 1.0.0-Final
* Master
* Tag Release/1.0.0-Alpha on Github
* Merge Release/1.0.0-Alpha into-Final Master
	* Merge Feature/A into Release/1.0.0-Alpha (Pull Request)
		* Some Bugfix on Feature/A
	* Create Feature/A
* Create Release 1.0.0-Alpha
	* Initial Commit on Master
* Master