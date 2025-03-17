### Publishing for Prod Release

#### Publishing Steps for Prod Release
1. Prep the release branch (**NOTE:** You must have push access for release branches)
   1. Checkout develop
   2. `git checkout -b release/vX.Y.Z`
      * Where vX.Y.Z is an actual version number, e.g., v1.2.3. (This should be greater than whatever the current version is)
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
   2. `git log release/vX.Y.Z` and verify the HEAD commit hash matches what you see for that branch in github.
   3. Checkout main
      * `git checkout main`
   4. Make sure you are up to date
      * `git pull`
   3. Merge the release branch
      * `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
   4. Push the main branch
      * `git push`
4. Create the release
   1. Go to github actions and find the workflow for the push of main.
   2. Download the `build-artifact` from the Artifacts section of the workflow Summary page.
   3. Rename the `build-artifact.zip` file to `<app_repo_name>.vX.Y.Z.zip`
      * e.g. `glossary-app.v1.3.0.zip`
   4. Copy the commit hash in the build.json out of the artifact
   5. Create the release
      * `hub release create -a <app_repo_name>.vX.Y.Z.zip -t <COMMIT_HASH> -m "vX.Y.Z Release" vX.Y.Z`
    
-- SNIP --
4. (NEED TO BE ADMIN) Publish the packages. This uses the version from all the package.json files and avoids running lerna version, as well as skip pushing a commit. I.E. It just publishes. (This will be done on your main branch)
   * `pnpm install`
   * `lerna publish --force-publish --no-push --yes from-package`
5. (NEED TO BE ADMIN) Merge to develop
   1. Checkout develop
      * `git checkout develop`
   2. Make sure you are up to date
      * `git pull`
   3. Merge the release branch
      * `git merge --no-ff release/vX.Y.Z -m "Merging release vX.Y.Z"`
   4. Push the main branch
      * `git push`
6. (NEED TO BE ADMIN) Remove the release branch.
7. Generate release notes
    1. Navigate to the [Releases](https://github.com/NCIOCPL/ncids/releases) page
    2. Click on 'Edit' icon
    3. Click 'Generate Release Notes' Button and Save
8. Publish the documentation site (You need access to Akamai for this) - In this section you should *really* refer to the version in package.json as the vX.Y.Z format below. (e.g., if you are automating these steps, look there)
   1. `git checkout main`
   2. Build the current-release.zip package for https://designsystem.cancer.gov/
      1. `pnpm install`
      2. `CI=true DOCS_PREFIX_PATH=/ STORYBOOK_BASE_HREF=/storybook EXAMPLE_SITE_PUBLIC_PATH=/example-site pnpm run docs-artifact`
         * This will take a number of minutes (over 6min when I ran it) and look like it is hanging.
      3. Verify there were no errors in the build.
      4. `cd dist/documentation-site`
      5. `zip -r ../../current-release.zip .`
         * This will put the file in the repo root. We want this because dist is deleted before a doc-site build starts.
   3. Build an archive for https://designsystem.cancer.gov/past-releases/vX.Y.Z
      1. `cd ../..` - go back to the root of the repo.
      2. `CI=true DOCS_PREFIX_PATH=/past-releases/vX.Y.Z STORYBOOK_BASE_HREF=/past-releases/vX.Y.Z/storybook EXAMPLE_SITE_PUBLIC_PATH=/past-releases/vX.Y.Z/example-site pnpm run docs-artifact`
      3. Verify there were no errors in the build.
      4. `cd dist/documentation-site`
      5. `zip -r ../../vX.Y.Z.zip .`
         * This will put the file in the repo root. We want this because dist is deleted before a doc-site build starts.
   4. Push the zips to test.
      1. `cd ../..` -- go back to the root of the repo
      2. `scp current-release.zip ${NS_HOST}:/${CP_CODE}/current-release.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      3. `scp vX.Y.Z.zip ${NS_HOST}:/${CP_CODE}/past-releases/vX.Y.Z.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      4. `ssh ${NS_HOST} cms` to connect to the host.
      5. `az2z /${CP_CODE}/current-release.zip`
         * You know the deal with `${CP_CODE}`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/current-release.zip`
      6. `az2z /${CP_CODE}/past-releases/vX.Y.Z.zip`
         * You know the deal with `${CP_CODE}` and `vX.Y.Z`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/past-releases/vX.Y.Z.zip`
      7. Clear the Akamai caches for https://designsystem-test.cancer.gov
      7. Test that https://designsystem-test.cancer.gov looks like you expect.
   4. Push the zips to prod.
      1. Go to the repo root.
      2. `scp current-release.zip ${NS_HOST}:/${CP_CODE}/current-release.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      3. `scp vX.Y.Z.zip ${NS_HOST}:/${CP_CODE}/past-releases/vX.Y.Z.zip`
         * ${NS_HOST} should be the host name of the netstorage host.
         * ${CP_CODE} should be the CP Code for the storage group.
      4. `ssh ${NS_HOST} cms` to connect to the host.
      5. `az2z /${CP_CODE}/current-release.zip`
         * You know the deal with `${CP_CODE}`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/current-release.zip`
      6. `az2z /${CP_CODE}/past-releases/vX.Y.Z.zip`
         * You know the deal with `${CP_CODE}` and `vX.Y.Z`.
         * The command should return `az2z: successfully indexed: /${CP_CODE}/past-releases/vX.Y.Z.zip`
      7. Clear the Akamai caches for https://designsystem.cancer.gov
      7. Test that https://designsystem.cancer.gov looks like you expect.
