### Publishing for Prod Release

#### Publishing Steps for Prod Release
1. Prep the release branch (**NOTE:** You must have push access for release branches)
   1. Checkout develop
   2. `git checkout -b release/vX.Y.Z`
      * Where vX.Y.Z is an actual version number, e.g., v1.2.3. (This should be greater than whatever the current version is)
   3. `nvm use`
      * Just to make sure you are using the correct node/npm for the app
   3. `npm ci`
   4. `npm version --git-tag-version false X.Y.Z`
      * **NOTE** There is no `v` at the beginning of the version!!
   5. Review the changes to the package.json file to make sure it is only version bumping.
   6. `git commit -am "Bumping package for vX.Y.Z"`
   7. `git push -u origin release/vX.Y.Z`
2. Test and Release
   1. Wait for the build of the release branch to finish.
   2. Go to `https://react-app-dev.cancer.gov/<app_repo_name>/release__vX.Y.Z`
   3. Test the app
   4. Apply bug fixes to release branch as needed. Repeat.
3. (NEED TO BE ADMIN) Merge the release to main
   1. Make a fresh clone of the repo to a temporary location
   2. `git log origin/release/vX.Y.Z` and verify the HEAD commit hash matches what you see for that branch in github.
   3. Checkout main (it might be still called master)
      * `git checkout main`
   4. Make sure you are up to date
      * `git pull`
   3. Merge the release branch
      * `git merge --no-ff origin/release/vX.Y.Z -m "Merging release vX.Y.Z"`
   4. Push the main branch
      * `git push`
3. (NEED TO BE ADMIN) Merge the release to develop
   1. Make a fresh clone of the repo to a temporary location
   2. `git log origin/release/vX.Y.Z` and verify the HEAD commit hash matches what you see for that branch in github.
   3. Checkout develop
      * `git checkout develop`
   4. Make sure you are up to date
      * `git pull`
   3. Merge the release branch
      * `git merge --no-ff origin/release/vX.Y.Z -m "Merging release vX.Y.Z"`
   4. Push the develop branch
      * `git push`
4. Create the release
   1. Go to github actions and find the workflow for the push of main.
   2. Download the `build-artifact` from the Artifacts section of the workflow Summary page to a **temporary location outside of your clone**.
   3. Rename the `build-artifact.zip` file to `<app_repo_name>.vX.Y.Z.zip`
      * e.g. `glossary-app.v1.3.0.zip`
   4. `unzip -p r4r-app.v3.0.0.zip build-info.json` to print the file to your console.
   4. Copy the commit hash in the `build-info.json` out of the artifact
   5. Create the release
      * `hub release create -a <app_repo_name>.vX.Y.Z.zip -t <COMMIT_HASH> -m "vX.Y.Z Release" vX.Y.Z`
        * **NOTE:** Hub must be run from within a GitHub clone. Copy the zip file to this location before running hub.
5. Upload the Application (You need access to Akamai for this and have ssh configured correctly for the upload account)
   1. `scp <zip_file> <NS_HOST>:/<CP_CODE>/<app_repo_name>/<zip_file>`
      * `<zip_file>` is the name of the zipfile you made above
      * `<NS_HOST>` should be the host name of the netstorage host.
      * `<CP_CODE>` should be the CP Code for the storage group. You can find this out by `ssh <NS_HOST> cms` and looking around the directories
      * `<app_repo_name>` this is the app name.
   2. `ssh <NS_HOST> cms` to connect to the host.
   3. `az2z /<CP_CODE>/<app_repo_name/<zip_file>`
      * The placeholders are the same as above
      * The command should return `az2z: successfully indexed: /<CP_CODE>/<app_repo_name/<zip_file>`
   4. Open `https://www.cancer.gov/app-modules/<app_repo_name>/<app_repo_name>.vX.Y.Z/static/js/main.js` in a browser and make sure the file is accessible.
      * e.g. `https://www.cancer.gov/app-modules/glossary-app/glossary-app.v1.1.0/static/js/main.js`
      * **The app module is now deployed and any issues will need to be fixed with a new release (e.g. vX.Y.(Z+1).**
6. Test the deployed app
   1. Go to a dev site and update the app module configuration 
   2. Test
   3. Go update the production app modules 
