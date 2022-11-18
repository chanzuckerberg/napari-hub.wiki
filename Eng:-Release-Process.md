This documents the steps for creating a new release for the napari hub.

## 1. Compile a change list of features

You can use GitHub to get a list of commits between the most recent release and main. For example: https://github.com/chanzuckerberg/napari-hub/compare/v0.1.0...main (Replace the `v0.1.0` with the most recent version)

## 2. Pre-Deployment smoke test

Make sure there's no objection with the release and that people have reviewed the staging site https://staging.napari-hub.org.

## 3. Draft a release

Draft a new release [here](https://github.com/chanzuckerberg/napari-hub/releases/new). The tag version **and** release title should be the **same**, and the version should follow [semver](https://semver.org/). The description should be the change list.

When everything looks good, click on `Publish` to publish the release! 🎉 🎉

## 4. Post-Deployment smoke test

Wait for the [GitHub action deployment](https://github.com/chanzuckerberg/napari-hub/actions/workflows/deploy.yml?query=event%3Apush+is%3Ain_progress) to complete. Once it's done, review the production site at https://napari-hub.org and verify things are working.

## Cherry picking fixes to production

Sometimes we'll need to create a release outside of the normal production
release schedule so that we can cherry pick urgent fixes. This is a more manual process that'll need to be handled with the git CLI.

After the fix PR has been merged, grab the commit hash and run the following commands:

```sh
# Checkout the latest release with the bug
git checkout <release>

# Checkout branch with new name
git checkout -b <temporary branch name>

# Cherry pick fix PR into the branch
git cherry-pick <commit hash>

# Push branch to repo
git push origin main
```

After the branch has been pushed, create a new release and select the branch you created:

<img width="479" alt="image" src="https://user-images.githubusercontent.com/2176050/202590094-09658dc2-b1b3-44bb-b427-456ded1f0e12.png">

You'll also need to manually fill in the release description since GitHub won't
be able to generate the release notes since it's not targeting main.

When ready, publish the release and it should be deployed to production soon after! After the release has been published, you can delete the branch from the repo:

```sh
git branch -D <temporary branch name>
git push origin --delete <temporary branch name>
```
