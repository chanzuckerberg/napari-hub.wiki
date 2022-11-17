# Release Process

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