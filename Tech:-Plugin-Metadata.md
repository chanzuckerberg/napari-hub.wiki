# High-level tech documentation: Plugin Metadata

* * *
Summary: This feature details how we fetch metadata for plugins from various data sources. After aggregating all the metadata we need for plugins in the backend codebase, we display this information on the plugin detail page, e.g. [https://www.napari-hub.org/plugins/{plugin}](https://www.napari-hub.org/plugins/%7Bplugin). See below for more details on type of metadata, the specific fields we pull, and how often this runs.

Check out the napari hub tech diagram for high-level architecture of our system: https://lucid.app/lucidchart/1ad7e89e-7265-4a04-b37b-135e7a57432c/edit?page=0_0&invitationId=inv_045b5080-5a15-4d03-90dd-f6c285fa7c66

Reminder: It may be a good idea to revisit this document in `January 2023`, to ensure it is up to date.

## PyPI Metadata

`pypi.py` contains the logic to get metadata through `PyPI` API for a given plugin and version.

For more information about `PyPI` Metadata, check out https://pypi.org/.

```
# Below are fields returned by PyPI for each plugin and version
name
summary
description
description_content_type
authors
license
python_version
operating_system
release_date
version
first_released
development_status
requirements
project_site
documentation
support
report_issues
twitter
code_repository
```

## GitHub Metadata

`github.py` contains the logic to get metadata through `GitHub` API. 

The following are fields included in GitHub Metadata 

* `citation`
* `license`
* `authors`, `visibility`, `conda`, `category`` are fetched from `.napari-hub/config.yml.`
* `description` is fetched from `.napari-hub/DESCRIPTION.md`
* `project_urls` will be deprecated soon.


We only look in `napari-hub` if we already do not have the metadata from `PyPI` metadata; we additionally check `.napari/config.yml` and `.napari/DESCRIPTION.md` 

`.napari` is also going to be deprecated

## npe2-enabled Metadata & Manifest Files

Since the release of `npe2` (napari's new of plugin engine), a plugin manifest file distributed with each plugin provides rich metadata about the functionality of the plugin including what type of contributions it provides (e.g. widget, file reader, file writer, theme). The `npe2` library also provides utilities for generating manifest files for plugins implementing the original plugin engine. By ingesting this metadata on the napari hub, we can support a richer filtering & browsing experience for users trying to find the right plugin for their application.

### Architecture

Because discovering plugin manifests requires the fetching and inspection of Python package distributions, the discovery process must happen independently of the backend lambda that hosts the napari hub application. A separate lambda (the `plugins` lambda) is executed to discover manifests. This lambda is invoked by the `backend` when a new plugin version is released. It discovers the manifest file for the plugin using `npe2`'s own fetching mechanism, and then writes the manifest to s3 under `cache/{plugin}/{version}-manifest.json`. When `npe2` metadata is requested e.g. by the frontend, the raw manifest is parsed into the appropriate fields. The raw manifest is made available through the API at the `/manifest/{plugin-name}` endpoint.

For more detail on the manifest discovery implementation, see the [tech spec](https://docs.google.com/document/d/1g36PzXafm1vfbWSW2w4-0rX-xO5rv4rBo27e0_dSE1s/edit?usp=sharing) and the diagrams below.

#### Diagrams

![diagram of npe2 manifest discovery overview](https://user-images.githubusercontent.com/17995243/196547908-8e464496-bbb3-4483-b96c-3f9200419164.png)

![detailed sequence diagram of npe2 manifest discovery process](https://user-images.githubusercontent.com/17995243/196547943-e4f604ea-a473-4fff-982c-339d68f1e9e7.png)

#### Relevant code

- The code & tests for the `plugins` lambda are under `napari-hub/plugins`
- The function invoking the `pugins` lambda is `napari-hub/backend/api/model/discover_manifest`
- The function reading a manifest (or the appropriate error message) from S3 is `napari-hub/backend/api/model/get_manifest`
- The function parsing the frontend fields from the raw manifest is `napari-hub/backend/utils/parse_manifest`

#### Metadata fields

The `npe2` manifest specification is being regularly (and sometimes frequently) updated. Refer to the docs on napari.org for a full listing of the [manifest](https://napari.org/stable/plugins/manifest.html) and [contributions](https://napari.org/stable/plugins/contributions.html) specifications.

A subset of this metadata is used for the napari hub:

- `display_name` is simply the manifest field of the same name
- `plugin_types` is retrieved from the different types of contributions declared by the plugin. Currently we look for `readers`, `writers`, `widgets`, `themes` and `sample_data` contributions.
- `reader_file_extensions` are a set of all `filename_patterns` declared in `readers` contributions
- `writer_file_extensions` are a set of all `filename_extensions` declared in `writers` contributions
- `writer_save_layers` are a set of all `layer_types` declared in `writers` contributions
- `npe2` is `True` when the manifest's `npe1_shim` field is `False`, and vice versa

## Fetching New Plugin Data (Cron Job)

In `model.py -> update_cache()` of the backend codebase, we update the following files on `S3`:

```
excluded_plugins.json
cache/public-plugins.json
cache/hidden-plugins.json
cache/index.json
cache/{plugin}/{version}.json
cache/{plugin}/{version}-manifest.json
```

`CloudWatch` event rule triggers the lambda update event every 5 minutes to refresh the cache in `S3` bucket. For more information, check out https://us-west-2.console.aws.amazon.com/cloudwatch/home#rules.

## S3 Data Storage

* `napari-hub-dev,` `napari-hub-staging`, and `napari-hub-prod` are our existing `S3` buckets used by application. Check out https://s3.console.aws.amazon.com/s3/home?region=us-west-2 for more information.
* `S3` buckets napari-hub-{env} are used to hold the files specified in the above section, and are the ground truth data sources that populate the napari hub website: https://www.napari-hub.org/.
* In `napari-hub-dev`, each dev-branch has its own subfolder at the top level, which contains the cache.

