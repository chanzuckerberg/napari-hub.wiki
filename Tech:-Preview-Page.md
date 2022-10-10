![](https://github.com/chanzuckerberg/napari-hub/raw/main/docs/images/plugin_preview_demo.png)

The plugin preview page is a feature that allows plugin developers to view a preview of their plugin page on the napari hub within a pull request. This allows developers to adjust and preview their metadata on the fly, and also to gain insights on the what metadata is missing from their plugin page. This is beneficial because PyPI data is immutable, so the only way to update the metadata is by creating a new version.

The preview page consists of several components to function correctly:

1. Preview page mode:
2. Generating plugin metadata
3. GitHub integration
4. Preview page hosting

## Preview page mode

Preview page mode is a separate build process for the napari hub frontend that builds the napari hub as a static web app. A static web app is pure HTML, CSS, and JS that can be hosted on a webserver vs the napari hub in production which is a Next.js server that requires a Node.js runtime.

The preview page build works by using [Next.js’ static export feature](https://nextjs.org/docs/advanced-features/static-html-export) to compile a static web app. There’s also additional configuration in `next.config.js` that makes it so that the plugin page is the only route that is accessible from the web app, that way we’re not including code for the other pages in the final build.

### Building the preview page

To build the preview page, you’ll need to:

1. Set the `PREVIEW` environment variable
2. Set the `PREVIEW_PULL_REQUEST` environment variable
3. Run `yarn build:preview` in the `frontend` directory

After running the build command, the preview page HTML should be available in the `frontend/preview` directory.

The `PREVIEW` environment variable should be a file path that points to a JSON file that includes the full metadata. To get an idea of what the metadata should look like, check out the data for [napari-demo](https://api.napari-hub.org/plugins/napari-demo) or the [fixture data](https://github.com/chanzuckerberg/napari-hub/blob/main/frontend/src/fixtures/preview.json) for preview page development.

The `PREVIEW_PULL_REQUEST` environment variable should be a URL to the pull request that generated the preview. 

Here’s an example of running the command locally:

```
PREVIEW=src/fixtures/preview.json \
PREVIEW_PULL_REQUEST=https://github.com/chanzuckerberg/napari-demo/pull/5 \
yarn dev
```

This uses the preview page fixture data that’s already included in the repo, and points to an example PR on the napari-demo repo. You can use the above to customize the input for the preview page, but if you just need to run the preview page for development, the `package.json` file already includes scripts for testing in dev mode or running a test build:

```
# Run preview page in dev mode with fixture data
yarn preview:dev

# Build preview page HTML using fixture data
yarn preview:dev:build
```

## Generating plugin metadata

In production, most of the package metadata for a plugin is retrieved from PyPI. This metadata is not available in pull requests, as package distributions (mainly, wheels) are only created on release. To get around this issue and show updated metadata in the preview page, we clone the GitHub repository of the plugin (from the PR branch) and build the wheel ourselves before extracting the metadata.

### Detailed description
The code for cloning the repository, generating the wheel and inspecting metadata is in `napari-hub/backend/preview/preview.py`.

We use GitPython to clone down the plugin's repository into a destination directory. GitPython also allows us to check out a branch in the repository, and this ensures we're using the correct updated code as per the pull request. Note that the preview page can also be built for an already checked out repository that exists locally, in which case the cloning step is skipped.

The wheel for the plugin is built using build. Note that not all plugins must support a wheel distribution, so this step may fail for some plugins. Initial tests on all plugins did not find any for which a wheel couldn't be built, and we have yet to have any reports of the preview page failing for a plugin. If source distributions become popular on the napari hub, we may have to consider supporting them for the preview page.

The package metadata is extracted from the wheel using pkginfo and relies on inspecting the METADATA file inside the generated wheel file. GitHub metadata such as the citation file and plugin categories are inspected using the same functions as the production backend.

Running preview script locally
The preview page functionality is exposed for command-line usage via napari-hub/backend/get-preview.py. The scripts inspects the plugin's metadata and writes it to preview_meta.json, ready for ingestion by the frontend.

To run the script for a plugin you have already locally cloned, run the following command from the napari-hub/backend directory, with your napari hub virtual environment activated:
python get_preview.py /path/to/plugin/napari-demo /path/to/destination/napari-demo-meta --local

The built wheel and extracted metadata will be placed in the given destination directory.
You can also pass in the GitHub URL for a plugin. Note the repository will be cloned locally from GitHub into the destination directory.

python get_preview.py https://github.com/chanzuckerberg/napari-demo /path/to/destination/napari-demo-meta
Finally, to fully support running for a Pull Request, you can specify a branch for the preview script. Note the branch must be present locally (or in the GitHub repository for a remote plugin).
python get_preview.py /path/to/plugin/napari-demo /path/to/destination/napari-demo-meta --local --branch feature-branch

Generating preview in GitHub action
The get_preview.py script is executed in our preview page GitHub action using the --branch option to checkout the Pull Request code.
You can set up a full preview workflow for a demo plugin by following the instructions on the wiki. In general, you can always use pull requests to napari-demo to test your changes.
Note that you can also point to a development branch on the napari-hub to see changes that are yet to be released. To do so, update the hub-ref option of the preview page step in your GitHub actions workflow file e.g.
- name: napari hub Preview Page Builder
uses: chanzuckerberg/napari-hub-preview-action@v0.1
with:
    hub-ref: feature-branch

#### **_Note_**

* Reuse backend functions for parsing additional napari hub metadata. Parsed metadata is saved to JSON file in `dest_dir` alongside the repository itself (if cloned) and the built distribution.
* `GitHub` metadata is still retrieved the same way as usual. Preview page does not have a different implementation.
* If you want to test the full pipeline, you can do so using the [napari-demo](https://github.com/chanzuckerberg/napari-demo) plugin 

## GitHub integration

The GitHub integration consists of a GitHub App and Action to complete the preview page workflow. While many applications are fine with using one of either, we decided to use an App and an Action to leverage benefits for both processes to overcome limitations in using only one of them.

### GH Action

A GitHub action is a script that runs within the GitHub CI so that users can perform long running tasks on their codebase. They’re very similar to Apps and can do many of the same things, but there are a few differences that 

* They’re great for ephemeral and potentially long-running processes.
* They’re also great for workflows like building packages, unit testing, and linting code.
* Actions are composable, allowing developers to integrate actions into complex and varying workflows.
* Actions run on GitHub infrastructure, so we don’t have to worry about building out and scaling a build service for preview pages.
* Running on GH CI means user has visibility and transparency on what’s happening to their plugin and how the metadata is extracted

But using an Action by itself has its limitations:

* It is not possible to view rendered HTML using GitHub’s artifact feature: https://github.com/actions/upload-artifact/issues/14
* While we could delegate the deployment to users, we want to keep configuration as simple as possible so that we can be accommodating to less technical users.
* Because of the above two reasons, we need to upload the preview page HTML somewhere. It’s not possible to have internal secrets for actions, making it impossible to upload a page to something like S3 from an action.
* Similarly if we want to collect metrics using something like Datadog, we’d be unable to since we can’t store access keys for the action.
    * However, we may be able to track events using the Plausible Event API since it doesn’t require an API token.

### GH App

A GitHub App is essentially a registered webhook that gets called by GitHub whenever a user performs an action that the webhook is listening to. For example on the preview page, we listen to events that happen on pull requests so that we can upload the preview page HTML to S3.

Apps are great for a variety of reasons:

* Apps are continuously running, so they can respond to events immediately. Actions require time to spin up the underlying virtual machine.
* Requires setting up infrastructure for deployment. It’ll also need enough resources to build and host the preview page.
* We could potentially build a frontend on-top of the application if we ever need on

* Apps can access internal APIs and collect telemetry data.

Apps are incredibly powerful and anything we can do in Actions can be done in an App. However, if we use only Actions, we lose out on being able to use the GH Actions as a build service, so we would need to create our own on-top of another service like [_AWS CodeBuild_](https://aws.amazon.com/codebuild/).

### GH Action + App

* [Flow Chart](https://lucid.app/lucidchart/7618961e-7700-4de2-b499-21e430c97585/edit?viewport_loc=-367%2C-40%2C3552%2C1878%2CJK0hpL7AXOBv&invitationId=inv_85b0159e-9294-4332-aa51-5bb26c043efa#)

Using both a GitHub Action and App will allow us to leverage the benefits of both. We use the Action as a build service for generating the preview page, and we use an App to upload the preview page HTML on S3 for hosting. The process for this looks like:

1. User creates PR or pushed commit to open PR
2. GH Action starts preview page build process
    1. Preview metadata is generated
    2. Hub frontend is built in preview mode using generated metadata
    3. HTML is uploaded as a GH artifact
3. GH App receives and handles event for preview page build complete
    1. Artifact is downloaded from GH and unzipped in memory
    2. HTML is uploaded to S3 with key `<ORG>/<REPO>/<PR #>`
4. Preview is available at `https://preview.napari-hub.org/<ORG>/<REPO>/<PR #>`.

The GitHub Action is implemented and hosted in a [separate repo](https://github.com/chanzuckerberg/napari-hub-preview-action), and the GitHub app is implemented as a separate endpoint on the backend API.

## Preview page hosting

Preview pages are hosted on S3 and organized using the key format `<ORG>/<REPO>/<PR #>`. Previous preview pages are not maintained, so the above key will always represent the latest PR build. 