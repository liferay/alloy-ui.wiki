This page documents the steps that need to be taken when releasing a new version of AlloyUI.

## Version numbers

We use [semver versioning](http://semver.org/) on AlloyUI (MAJOR.MINOR.PATCH).

Note that when releasing master-deprecated, the **deprecated** suffix is used. So, when releasing a patch for master-deprecated, the counter after the **deprecated** suffix is the one that should be updated. For example, the next version after **3.0.3-deprecated.1** should be **3.0.3-deprecated.2**. The first part of the version string will only change when master is released again, causing the counter to reset to 0. There's no need to release master every time master-deprecated is released though, releases from master-deprecated are much more frequent.

## Releasing master

The initial steps are the same for all releases. When releasing master we also need some extra steps though:

1. Update all HISTORY.md files to be ready for the next version and push the changes. While doing this, store all history entries for the past version, since they'll be used in another step. [Diff Example](https://github.com/liferay/alloy-ui/commit/42b55cc0a574e8b0b42366cc0fabcaac14cd705e).
2. Go through all the steps explained in the section named [Releasing master or master-deprecated](#releasing-master-or-master-deprecated).
3. Update the github release including all HISTORY.md entries for the last version. [Release example](https://github.com/liferay/alloy-ui/releases/tag/3.0.2)
4. Run `gulp release-cdn`, which will create the version's CDN zip file.
5. Connect to AlloyUI's CDN server through an ftp client and copy the build folder from the zip to a new folder on the server named after the version number (for the server credentials talk to [Maira](https://github.com/mairatma)).

## Releasing master or master-deprecated

1. Update bower.json, package.json and .alloy.json files with the new version. [Diff Example](https://github.com/liferay/alloy-ui/commit/5357c72bc912353b5936c8b0ec6dcf10d8a2dde7).
2. Push the changes (either to master or master-deprecated).
3. Build the project running `gulp build`.
4. Create a commit that includes the **build** folder (you'll need to pass a force flag to git for this to be done, since **build** is ignored by default, like this: `git add build -f`). [Diff Example](https://github.com/liferay/alloy-ui/commit/6937bd466db75bfdb5a971033b319bb01697ed8b).
5. Create a tag for the next version (the tag name should be the version name).
6. Push the tag (but **DO NOT** push the commit with the build files to master nor to master-deprecated).
7. Run `gulp release`, which will create the version's zip file.
8. Add the generated zip file to the release in github. [Release example](https://github.com/liferay/alloy-ui/releases/tag/3.0.2-deprecated.1).
9. Publish to NPM by running `npm publish` for master, or `npm publish --tag deprecated` for master-deprecated (this will require publishing permissions for NPM, so if you don't have them talk to someone that does, like [@mairatma](https://github.com/mairatma) or [@jonmak08](https://github.com/jonmak08)).
