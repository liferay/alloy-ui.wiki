# Releasing AlloyUI

This page documents the steps that need to be taken when releasing a new version of AlloyUI.

## Releasing master or master-deprecated

1. Update bower.json, package.json and .alloy.json files with the new version. [Diff Example](https://github.com/liferay/alloy-ui/commit/5357c72bc912353b5936c8b0ec6dcf10d8a2dde7).
2. Push the changes (either to master or master-deprecated).
3. Build the project running `gulp build`.
4. Create a commit that includes the **build** folder (you'll need to pass a force flag to git for this to be done, since **build** is ignored by default, like this: `git add build -f`). [Diff Example](https://github.com/liferay/alloy-ui/commit/6937bd466db75bfdb5a971033b319bb01697ed8b).
5. Create a tag for the next version (the tag name should be the version name).
6. Push the tag (but **DO NOT** push the commit with the build files to master nor to master-deprecated).
7. Run `gulp release`, which will create the version's zip file.
8. Add the generated zip file to the release in github. [Release example](https://github.com/liferay/alloy-ui/releases/tag/3.0.2-deprecated.1).

If releasing master, follow the steps indicated on the [next section](#Releasing-master) after this.

## Releasing master

The initial steps are the same for all releases. When releasing master we also need some extra steps though:

1. Update all HISTORY.md files to be ready for the next version and push the changes. While doing this, store all history entries for the past version, since they'll be needed in the next step. [Diff Example](https://github.com/liferay/alloy-ui/commit/42b55cc0a574e8b0b42366cc0fabcaac14cd705e).
2. Update the github release including all HISTORY.md entries for the last version. [Release example](https://github.com/liferay/alloy-ui/releases/tag/3.0.2)
3. Run `gulp release-cdn`, which will create the version's CDN zip file.
4. Connect to AlloyUI's CDN server through an ftp client and copy the build folder from the zip to a new folder on the server named after the version number (for the server credentials talk to [Maira](https://github.com/mairatma)).
