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
* `authors`, `visibility`, `conda`, `category` are fetched from `.napari-hub/config.yml`.
* `description` is fetched from `.napari-hub/DESCRIPTION.md`
* `project_urls` will be deprecated soon.


We only look in `napari-hub` if we already do not have the metadata from `PyPI` metadata; we additionally check `.napari/config.yml` and `.napari/DESCRIPTION.md` 

`.napari` is also going to be deprecated

## npe2-enabled Metadata & Manifest Files

Since the release of `npe2` (napari's new of plugin engine), a plugin manifest file distributed with each plugin provides rich metadata about the functionality of the plugin including what type of contributions it provides (e.g. widget, file reader, file writer, theme). The `npe2` library also provides utilities for generating manifest files for plugins implementing the original plugin engine. By ingesting this metadata on the napari hub, we can support a richer filtering & browsing experience for users trying to find the right plugin for their application.

### Architecture

Because discovering plugin manifests requires the fetching and inspection of Python package distributions, the discovery process must happen independently of the data fetch workflow. A separate lambda (the `plugins` lambda) is executed to discover manifests. This lambda is invoked by the data fetching process when a new plugin version is released. It discovers the manifest file for the plugin using `npe2`'s own fetching mechanism, and then writes the manifest to s3 under `cache/{plugin}/{version}-manifest.json`. When `npe2` metadata is requested e.g. by the frontend, the raw manifest is parsed into the appropriate fields. The raw manifest is made available through the API at the `/manifest/{plugin-name}` endpoint.

For more detail on the manifest discovery implementation, see the [tech spec](https://docs.google.com/document/d/1g36PzXafm1vfbWSW2w4-0rX-xO5rv4rBo27e0_dSE1s/edit?usp=sharing) and the diagrams below.

#### Diagrams

![diagram of npe2 manifest discovery overview](https://user-images.githubusercontent.com/17995243/196547908-8e464496-bbb3-4483-b96c-3f9200419164.png)

![detailed sequence diagram of npe2 manifest discovery process](https://user-images.githubusercontent.com/17995243/196547943-e4f604ea-a473-4fff-982c-339d68f1e9e7.png)

#### Relevant code

- The code & tests for the `plugins` lambda are under `napari-hub/plugins`
- The function invoking the `plugins` lambda is `napari-hub/backend/api/model/discover_manifest` 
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

## Fetching New Plugin Data in Backend (Cron Job)

In `model.py -> update_cache()` of the backend codebase, we update the following files on `S3`:

```
excluded_plugins.json
cache/public-plugins.json
cache/hidden-plugins.json
cache/index.json
cache/{plugin}/{version}.json
cache/{plugin}/{version}-manifest.json
```

`CloudWatch` event rule triggers the update event to refresh the cache in `S3` bucket. The schedule is set to once every 5 minutes for production, once every hour for staging, and once every day for dev environments. 


## S3 Data Storage

* `napari-hub-dev,` `napari-hub-staging`, and `napari-hub-prod` are our existing `S3` buckets used by application. Check out https://s3.console.aws.amazon.com/s3/home?region=us-west-2 for more information.
* `S3` buckets napari-hub-{env} are used to hold the files specified in the above section, and are the ground truth data sources that populate the napari hub website: https://www.napari-hub.org/.
* In `napari-hub-dev`, each dev-branch has its own subfolder at the top level, which contains the cache.


## Fetching New Plugin Data in data-workflows (Cron Job)

Architecture spec for the plugin using Dynamo:

![Plugin data architecture](https://github.com/chanzuckerberg/napari-hub/assets/14958785/a61a95e2-e35d-4173-8e71-1a660567c84d)


`CloudWatch` event rule triggers the update to the data stored in DynamoDB. The schedule is set to once every 5 minutes for production, once every hour for staging, and once every day for dev environments. For more information, check out https://us-west-2.console.aws.amazon.com/cloudwatch/home#rules.

For data workflow, the rule publishes the following JSON message to the SQS queue:

`{"type": "plugin"}`


## Dynamo Data Storage
* The dynamo tables are named with the environment name as the prefix. 

### Plugin Table
The aggregated plugin data is stored in the plugin table. The table also has global secondary indices for the latest and excluded plugins.

### Plugin Metadata Table
The data from Pypi, GitHub, and Manifest are all stored for the various versions of the plugins.

### Plugin Blocked Table
Blocked plugins are listed here. The data in this table is filled manually.

## Workflow
The generation of the records for plugins is a two-part process. The first step is to fetch all the required plugin metadata and write it to the plugin metadata table. The second step is to create/update the aggregate record for all of the plugins that have had updates to their metadata. 

### Fetching and Updating plugin metadata

**Fetch the latest plugins from Dynamo:** Get all the plugins currently marked as latest in the plugin table. 

**Fetching plugin list from PyPI:** We make requests to PyPI to fetch all of the latest versions of plugins that are classified with the framework as napari. This helps generate a list of all the latest plugins.

**Identify newly added plugins:** By filtering out those already in the plugin dynamo table marked as latest. For the newly added plugins, fetch metadata from various sources. Also, write a record to plugin-metadata of `type=PYPI` with `is_latest=True`.

**Fetching PYPI metadata:** Get metadata such as the release information, code repository, etc from PyPI.

**Fetching Github Metadata:** If a valid GitHub code repository link exists for the plugin, fetch information from the README and the config files.

**Fetching Manifest Metadata:** Invoke the plugin lambda to capture the data from its manifest as specified [above](https://github.com/chanzuckerberg/napari-hub/wiki/Eng-Tech%3A-Plugin-Metadata#npe2-enabled-metadata--manifest-files).

**Identify stale plugins:** All the plugins not in the latest plugins list fetched from PYPI, or if their version doesn’t match the latest list, are stale. For those plugins, we update their PYPI record by removing the `is_latest` field.

### Writing to Plugin Metadata: 
The metadata is written to the plugin metadata table. The different types of records are as follows:
* The `PYPI` record is used to identify if a specific version of the plugin is the latest version. 
* The `METADATA` record contains the metadata aggregated from PYPI and GitHub if valid code_repository url exists.
* The `DISTRIBUTION` record contains the data from the manifest files.

### Aggregating Plugin Data
* The updates to plugin metadata are tracked using the dynamo streams. 
* For any specific plugins-version that has had any of their metadata records updated, we recompute the plugin aggregation. 
* In addition to the rich metadata, the aggregation also identifies the visibility of a plugin and if it is the latest version.
* The aggregation is written to the plugin table 

## Plugin API

### /plugins/excluded
Returns results from scan on plugin_blocked table, and the scan on excluded_plugins index of plugin table

### /plugins/\<plugin\>
Returns results from query of latest_plugins index on plugin table for the plugin name.
It filters to ensure the plugin visibility is either public or hidden. If no result is found, we return empty map

### /plugins/\<plugin\>/versions/\<version\> 
Returns results from query on plugin table for the plugin name and version. It filters to ensure the plugin visibility is either public or hidden. If no result is found, we return empty map

### /plugins/index/
Returns results from scan on latest_plugins index of plugin table. It filters to ensure the plugin visibility is public. The data for each plugin is formatted to include only the required fields from the data, and total_install from install_activity table.


## Disaster Recovery
Running the regular data-workflow for the plugin will backfill any missing data.

## Troubleshooting

If any issue occurs from backfilling the data, look through Lambda’s execution logs to pinpoint the problem.
